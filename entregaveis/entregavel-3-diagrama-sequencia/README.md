# Entregável 3 — Diagramas de Sequência: Concorrência, Pagamento & Compensação

**Responsável:** **Vinícius Simões (Integrante 3)**  
**Tempo estimado no seminário:** ~6 minutos  
**Itens Obrigatórios Cobertos:** Item 3 (Concorrência e TTL) e Item 4 (Compensação e Conciliação)  
**Requisitos Atendidos:** RF2, RF4, RF5, RNF1, RNF3  

---

## 1. Visão Geral do Entregável

Este entregável apresenta a dinâmica temporal e de mensageria da solução para o **Desafio 07 – A reserva de hotel vendida duas vezes**, modelando como o sistema garante consistência eventual, evita *overbooking* em condições de alta concorrência e executa compensações automáticas quando o parceiro externo rejeita a reserva.

### Links dos Artefatos
- **Apresentação Oficial no Canva:** [Link do Canva](https://canva.link/h527mm18g54b52p)
- **Hospedagem das Imagens:** [EdgeOne Pages](https://pages.edgeone.ai/manage?lang=en)

---

## 2. Diagrama 1: Fluxo Principal (Concorrência, Bloqueio TTL e Confirmação Tardia)

Mostra a disputa simultânea pelo último quarto entre dois clientes ($t = 0\text{ ms}$), o isolamento atômico, a retenção temporária via TTL (10 min), a aprovação de pagamento e a confirmação assíncrona do hotel parceiro.

![Fluxo Principal](./fluxo-principal-concorrencia.jpg)

### Arquivos
- **Código PlantUML:** [fluxo-principal-concorrencia.puml](./fluxo-principal-concorrencia.puml)
- **Imagem:** [fluxo-principal-concorrencia.jpg](./fluxo-principal-concorrencia.jpg)

### Passo a Passo Técnico

1. **Disputa Concorrente:** Cliente A e Cliente B disparam requisições simultâneas ao `APIGateway` para o mesmo `quartoId = 101`.
2. **Lock Atômico e Versão:** O `InventarioService` executa um comando atômico no banco:
   ```sql
   UPDATE inventario 
   SET disponivel = disponivel - 1, versao = versao + 1 
   WHERE quarto_id = 101 AND disponivel > 0;
   ```
3. **Resolução de Conflito:**
   - **Cliente A** obtém o bloqueio temporário `BLOQ-01` com TTL de 10 minutos (HTTP 201 Created). A reserva vai para o estado `BLOQUEADA_TTL`.
   - **Cliente B** recebe erro imediato HTTP 409 Conflict ("Último quarto indisponível"), impedindo *double booking*.
4. **Pagamento Válido:** O Cliente A realiza o pagamento dentro do prazo. O `ReservaService` valida que `BLOQ-01` ainda está ativo, aciona o `PagamentoGateway` com chave de idempotência `CHAVE-PAG-01` e transiciona o estado para `PAGAMENTO_APROVADO`.
5. **Confirmação Tardia (Assíncrona):**
   - O `ReservaService` publica o evento `ReservaPagaEvent` no `BrokerEventos` e atualiza o estado para `AGUARDANDO_CONFIRMACAO_HOTEL`.
   - O `HotelAdapter` consome o evento e envia a reserva para o `HotelParceiro`.
   - Quando o parceiro confirma via webhook/callback (`HOTEL-555`), o evento `HotelConfirmouEvent` é emitido, a baixa definitiva é confirmada no estoque e a reserva passa a `CONFIRMADA`.

---

## 3. Diagrama 2: Fluxo de Exceção, Compensação (Saga) e Estorno

Demonstra o tratamento de falha quando o cartão do cliente é cobrado com sucesso, mas o hotel rejeita o pedido (ex.: venda física concorrente no balcão) ou ocorre timeout esgotado de retentativas.

![Fluxo de Exceção](./fluxo-excecao-compensacao.jpg)

### Arquivos
- **Código PlantUML:** [fluxo-excecao-compensacao.puml](./fluxo-excecao-compensacao.puml)
- **Imagem:** [fluxo-excecao-compensacao.jpg](./fluxo-excecao-compensacao.jpg)

### Passo a Passo Técnico

1. **Rejeição pelo Hotel:** O `HotelAdapter` tenta registrar a reserva no `HotelParceiro`, que responde com `409 Conflict ("Sem disponibilidade")` ou atinge `504 Gateway Timeout` após a política de *retry* com *exponential backoff*.
2. **Evento de Falha:** O `HotelAdapter` publica `HotelRejeitouEvent` no `BrokerEventos`.
3. **Orquestração da Compensação (Padrão Saga):**
   - O `ReservaService` consome o evento e marca a reserva como `REJEITADA_HOTEL` no `AuditoriaDB`.
   - Dispara estorno no `PagamentoGateway` com `CHAVE-ESTORNO-01` (garantindo idempotência em caso de retentativas de rede).
   - Comunica o `InventarioService` para cancelar o bloqueio `BLOQ-01` e ajustar o saldo local (`disp=0`), evitando que novos clientes comprem algo já esgotado no parceiro.
   - Atualiza o estado da reserva para `ESTORNADA`.
4. **Notificação & Conciliação:**
   - O cliente recebe aviso imediato via Push/E-mail com o comprovante do estorno.
   - Um *Job* de conciliação periódica (RF5) varre transações pendentes para garantir que 100% das reservas em `REJEITADA_HOTEL` possuam confirmação bancária do estorno.

---

## 4. Respostas para a Defesa Técnica (Perguntas 1 e 2)

Durante o seminário, **Vinícius Simões (Integrante 3)** é o responsável principal por responder às duas primeiras perguntas da banca:

### Pergunta 1: Como evitar reservar duas vezes o último quarto?
> **Resposta:**
> A proteção contra *double booking* ocorre na camada de inventário através de **bloqueio temporário atômico com TTL (Time-To-Live)**. Quando dois clientes tentam comprar o mesmo quarto no mesmo milissegundo, a requisição é serializada no banco de dados via verificação condicional atômica (`UPDATE inventario SET disponivel = disponivel - 1 WHERE disponivel > 0` associado a controle de concorrência otimista por versão/row lock). Apenas uma requisição decrementa o saldo e recebe o token de bloqueio (`BLOQ-01`). A segunda requisição falha imediatamente com HTTP 409 Conflict. Além disso, o cliente possui um tempo limite (ex: 10 minutos) para concluir o pagamento; se o TTL expirar antes do pagamento, o bloqueio é liberado automaticamente, impedindo que o inventário fique travado indefinidamente.

### Pergunta 2: E se o cartão foi cobrado, mas o hotel rejeitou?
> **Resposta:**
> Como não existe transação distribuída ACID entre sistemas de empresas distintas (nossa plataforma e o sistema legado do hotel), adotamos o **Padrão Saga com Ações Compensatórias**. Quando o pagamento é aprovado, a reserva entra no estado intermediário `AGUARDANDO_CONFIRMACAO_HOTEL`. Se o hotel rejeitar a emissão (ou esgotar os retries por timeout), o evento `HotelRejeitouEvent` aciona a saga de compensação: o `ReservaService` efetua o estorno imediato no `PagamentoGateway` usando uma chave de idempotência (`CHAVE-ESTORNO-01`), ajusta o inventário local e move a reserva para `ESTORNADA`, notificando o cliente. Para contingência contra falhas de rede no estorno, um *Job de Conciliação Periódica (RF5)* audita a base garantindo consistência eventual financeira e operacional.

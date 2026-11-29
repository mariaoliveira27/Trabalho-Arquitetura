# Análise do Problema — Contexto, Requisitos, Premissas & Fonte da Verdade

**Responsável:** **Julia Vidal (Integrante 1)**  
**Tempo estimado no seminário:** ~4 minutos (slides 01 a 04)  
**Itens Obrigatórios Cobertos:** Item 2 (Estratégia de integração e sincronização de inventário) e restrições do enunciado (fonte da verdade, ausência de transação única, políticas de expiração e reembolso)  
**Requisitos Atendidos:** levantamento de RF1–RF5 e RNF1–RNF4, com rastreabilidade para os demais entregáveis  

---

## 1. Contexto

A plataforma conecta **hotéis parceiros** a vários **canais de venda** (site, aplicativo e agências parceiras). O mesmo quarto pode ser oferecido em canais diferentes ao mesmo tempo, o hotel confirma a ocupação no próprio tempo e o pagamento é processado por uma **terceira empresa** (adquirente/operadora).

Uma única reserva depende, portanto, de três sistemas independentes:

| Sistema | Papel | Característica relevante |
| :--- | :--- | :--- |
| **`HotelParceiro` (PMS)** | Dono do quarto físico | Pode responder com atraso, ficar indisponível ou vender o quarto por outro canal (ex.: balcão) |
| **Canais de venda** | Origem das reservas | Disputam o mesmo estoque simultaneamente |
| **`PagamentoGateway`** | Cobrança e estorno | Aprova a cobrança em segundos, antes da resposta do hotel |

---

## 2. O Problema

Dois clientes (Cliente A e Cliente B) tentam reservar o **último quarto disponível** para a mesma noite no mesmo instante. A operadora aprova o pagamento rapidamente, mas o hotel pode demorar a confirmar — ou rejeitar, porque o quarto já foi vendido em outro canal.

**Riscos:**
1. **Overbooking:** o mesmo quarto vendido duas vezes.
2. **Cobrança sem reserva:** cliente cobrado por uma reserva que o hotel não confirmou.

**Restrição central:** não existe uma transação única (ACID) entre a plataforma, o hotel e a operadora. Cada empresa confirma no seu próprio tempo, e todas as decisões arquiteturais derivam disso.

As três perguntas orientadoras da defesa técnica decorrem diretamente desse cenário:

| Pergunta | Respondida em |
| :--- | :--- |
| Como evitar reservar duas vezes o último quarto? | [Entregável 3](../../entregaveis/entregavel-3-diagrama-sequencia/README.md) — Vinícius Simões |
| E se o cartão foi cobrado, mas o hotel rejeitou? | [Entregável 3](../../entregaveis/entregavel-3-diagrama-sequencia/README.md) — Vinícius Simões |
| O que acontece quando o hotel atualiza o inventário com atraso? | Seção 6 deste documento + [Entregável 2](../../entregaveis/entregavel-2-diagrama-componentes/README.md) — Sofia Vasconcelos |

---

## 3. Requisitos e Rastreabilidade

### 3.1. Requisitos Funcionais

| ID | Requisito | Como a arquitetura atende | Componente / Artefato |
| :---: | :--- | :--- | :--- |
| **RF1** | Consultar disponibilidade por hotel, categoria de quarto e período | Saldo local por data, sincronizado com o PMS | `InventarioService` |
| **RF2** | Criar bloqueio temporário ou reserva pendente com prazo definido | Bloqueio atômico `BLOQ-XX` com TTL (hipótese: 10 min) | `InventarioService` · ADR-01 |
| **RF3** | Confirmar a reserva com o hotel antes da conclusão definitiva | Estado `AGUARDANDO_CONFIRMACAO_HOTEL`; só passa a `CONFIRMADA` com `HotelConfirmouEvent` | `HotelAdapter` · `ReservaService` |
| **RF4** | Evitar reserva duplicada e pagamentos repetidos | `UPDATE` condicional atômico + chaves `CHAVE-PAG-XX` e `CHAVE-HTL-XX` | `InventarioService` · `PagamentoGateway` · `HotelAdapter` |
| **RF5** | Reverter ou compensar reservas que falharem | Saga orquestrada com estorno idempotente (`CHAVE-ESTORNO-XX`) e job de conciliação | `ReservaService` · ADR-02 |

### 3.2. Requisitos Não Funcionais

| ID | Requisito | Como a arquitetura atende | Componente / Artefato |
| :---: | :--- | :--- | :--- |
| **RNF1** | Proteger consistência do inventário por data | Decremento condicional atômico; uma unidade só é bloqueada se houver saldo | `InventarioService` |
| **RNF2** | Suportar integrações externas lentas ou indisponíveis | Comunicação assíncrona via broker, timeout por parceiro, retry com backoff e circuit breaker | `BrokerEventos` · `HotelAdapter` |
| **RNF3** | Oferecer histórico e rastreabilidade de mudanças de estado | Toda transição de estado gravada com data/hora e motivo em base append-only | `AuditoriaDB` |
| **RNF4** | Assegurar confidencialidade dos dados dos hóspedes | TLS no `APIGateway`, cartão tokenizado no gateway (nunca armazenado), dados criptografados em repouso, envio ao hotel apenas do necessário | `APIGateway` · `PagamentoGateway` · `AuditoriaDB` |

### 3.3. Requisitos Arquiteturalmente Significativos (RAS)

Seguindo o processo visto em aula (levantar → classificar → registrar concerns → filtrar o que impacta atributos de qualidade), dois requisitos se destacam como **RAS**, porque são os que mais restringem a forma da arquitetura:

| RAS | Concern arquitetural | Consequência na arquitetura |
| :--- | :--- | :--- |
| **RNF1** — Consistência do inventário | Duas requisições concorrentes não podem consumir a mesma unidade | Necessidade de um **inventário local** com operação atômica e bloqueio temporário (ADR-01) |
| **RNF2** — Parceiros lentos/indisponíveis | A plataforma não pode travar esperando o PMS | Necessidade de **comunicação assíncrona** e de uma **Saga** que trate confirmação tardia e compensação (ADR-02) |

As restrições do enunciado (sem transação única entre empresas; fonte da verdade explícita) também atuam como RAS, pois eliminam alternativas como 2PC/XA.

---

## 4. Fonte da Verdade do Estoque

| Papel | Sistema | Responsabilidade |
| :--- | :--- | :--- |
| **Fonte da verdade** | `HotelParceiro` (PMS) | Detém a disponibilidade física dos quartos. Uma reserva só está **garantida** quando o PMS confirma. |
| **Cópia local (réplica)** | `InventarioService` | Mantém o saldo por hotel, categoria e data para **resolver a disputa entre os clientes da própria plataforma**. Um bloqueio local **não é** uma reserva. |

**Por que não consultar o PMS a cada reserva?** Porque isso acoplaria a experiência do cliente à latência e à disponibilidade de cada parceiro (viola RNF2), e muitos PMS não oferecem bloqueio temporário. O inventário local responde rápido e serializa a concorrência interna; o hotel confirma depois. A contrapartida aceita é que o saldo local pode divergir do PMS por algum tempo — tratada pela sincronização (seção 6) e pela compensação (Entregável 3).

---

## 5. Premissas e Políticas

| # | Premissa / Política | Definição | Estados envolvidos |
| :---: | :--- | :--- | :--- |
| **P1** | **Sem transação única entre empresas** | Plataforma, PMS e adquirente não compartilham transação (sem 2PC). Adotamos **Saga** e aceitamos **consistência eventual**; transações ACID são usadas apenas *dentro* de cada serviço (ex.: o `UPDATE` atômico do inventário). | — |
| **P2** | **Política de expiração** | Sem pagamento dentro do TTL (hipótese: 10 min), o bloqueio expira e a unidade volta ao estoque. Pagamento que chegue após a expiração é estornado. | `BLOQUEADA_TTL` → `EXPIRADA` (→ `ESTORNADA`) |
| **P3** | **Política para casos incertos** | Pagamento aprovado e hotel sem resposta: o bloqueio **permanece retido** (não expira) enquanto o `HotelAdapter` retenta. A reserva só é concluída com confirmação explícita. | `AGUARDANDO_CONFIRMACAO_HOTEL` |
| **P4** | **Política de reembolso** | Rejeição do hotel ou esgotamento do prazo final de retentativas → estorno automático e idempotente. A reserva só é marcada `ESTORNADA` após confirmação do gateway; falhas de estorno seguem para conciliação. | `REJEITADA_HOTEL` → `ESTORNADA` |

> Os valores de TTL, prazos de retentativa e limites são **hipóteses de projeto**, a calibrar com dados operacionais (orientação do enunciado).

---

## 6. Estratégia de Integração e Sincronização de Inventário (Item 2)

### 6.1. Integração com os parceiros

Toda comunicação com hotéis passa pelo **`HotelAdapter`**, que atua como **Anti-Corruption Layer**: traduz o modelo interno para o protocolo de cada PMS (REST, SOAP, XML OTA etc.) e concentra as políticas de resiliência (timeout por parceiro, retry com backoff e jitter, circuit breaker). Os demais serviços não conhecem detalhes de nenhum parceiro.

### 6.2. Como o saldo local é atualizado

| Mecanismo | Quando é usado | Como funciona |
| :--- | :--- | :--- |
| **Webhook (push)** | Parceiros com integração moderna | O PMS envia atualizações de disponibilidade por hotel, categoria e data; o `HotelAdapter` publica o evento e o `InventarioService` aplica. |
| **Polling** | PMS legados sem webhook | O `HotelAdapter` consulta periodicamente a disponibilidade e publica apenas as diferenças. |
| **Reconciliação completa** *(proposta)* | Periodicamente (ex.: diária) | Carga completa da disponibilidade do parceiro para corrigir divergências acumuladas por mensagens perdidas. |

### 6.3. Regras de aplicação das atualizações

1. **Granularidade por data:** o saldo é mantido por `(hotelId, categoria, data)`. Uma estadia de várias noites só é bloqueada se **todas** as datas tiverem saldo, na mesma operação atômica local (RNF1).
2. **Descarte de mensagens antigas:** cada atualização carrega **versão/timestamp** do PMS. Se a versão recebida for menor ou igual à já aplicada, a mensagem é descartada — evita que uma atualização atrasada sobrescreva uma mais recente.
3. **Bloqueios ativos são preservados:** ao receber o saldo do PMS, a plataforma não “devolve” unidades que estão em `BLOQUEADA_TTL` ou `AGUARDANDO_CONFIRMACAO_HOTEL`, pois elas ainda não foram confirmadas no hotel.
   - *Exemplo:* o PMS informa 2 quartos livres para a noite de 15/12, e há 1 bloqueio ativo na plataforma ainda não enviado ao hotel → o saldo local disponível para venda fica em **1**.
4. **Ajuste após rejeição:** quando o hotel rejeita uma reserva por falta de disponibilidade, o `InventarioService` zera o saldo local daquela data/categoria até a próxima sincronização (comportamento já previsto no Entregável 3).

### 6.4. E se o hotel atualizar o inventário com atraso? (Pergunta 3)

Durante a janela de atraso, o saldo local pode indicar uma unidade que o hotel já vendeu em outro canal. A arquitetura **não elimina** essa janela — ela é inerente à fonte da verdade estar fora da plataforma —, mas **limita o seu efeito**:

1. **Reduz a janela:** webhook/polling com versão.
2. **Nunca confirma sem o PMS:** a reserva fica em `AGUARDANDO_CONFIRMACAO_HOTEL` até a resposta do hotel (P3).
3. **Compensa automaticamente:** se o hotel rejeitar, a Saga executa o estorno (P4) e o saldo local é corrigido (regra 4).


---

## 7. Referências Técnicas

- BASS, L.; CLEMENTS, P.; KAZMAN, R. *Software Architecture in Practice*. 4. ed. Boston: Addison-Wesley, 2021.
- GARCIA-MOLINA, H.; SALEM, K. Sagas. In: *Proceedings of the ACM SIGMOD International Conference on Management of Data*. San Francisco: ACM, 1987. p. 249–259.
- HELLAND, P. Life Beyond Distributed Transactions: An Apostate’s Opinion. *ACM Queue*, v. 14, n. 5, p. 69–98, 2016.
- KLEPPMANN, M. *Designing Data-Intensive Applications*. Sebastopol: O’Reilly Media, 2017.
- KRUCHTEN, P. The 4+1 View Model of Architecture. *IEEE Software*, v. 12, n. 6, p. 42–50, 1995.
- NYGARD, M. T. *Release It!: Design and Deploy Production-Ready Software*. 2. ed. Raleigh: Pragmatic Bookshelf, 2018.
- RICHARDSON, C. *Microservices Patterns*. Shelter Island: Manning, 2018.
- STRIPE. *Idempotent requests*. Documentação da API. Disponível em: https://docs.stripe.com/api/idempotent_requests. Acesso em: 29 nov. 2026.

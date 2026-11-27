# Vocabulário e Padrões Arquiteturais

Este documento define o **vocabulário ubíquo** e as convenções adotadas no projeto para garantir consistência semântica absoluta entre os integrantes (**Julia Vidal, Sofia Vasconcelos, Vinícius Simões e Maria Clara Gomes**), unificando o Diagrama de Componentes (Sofia), os Diagramas de Sequência (Vinícius) e os Quadros de Decisão e Falhas (Maria Clara).

---

## 1. Componentes e Raias do Sistema

| Componente / Raia | Tipo / Natureza | Responsabilidade Arquitetural |
| :--- | :--- | :--- |
| **`APIGateway`** | Ponto de Entrada / Proxy Reverso | Ponto único de entrada para clientes web/mobile. Roteia requisições, gerencia rate limiting, autenticação e resposta rápida ao usuário. |
| **`ReservaService`** | Microsserviço de Negócio (Orquestrador) | Coordena o ciclo de vida da reserva, regras de negócio de reserva, orquestração da Saga (reserva, pagamento e compensação) e auditoria de estados. |
| **`InventarioService`** | Microsserviço de Inventário / Estoque | Gerencia a disponibilidade dos quartos, realiza locks atômicos, controla o prazo de bloqueio temporário (**TTL**) e mantém o cache/saldo sincronizado. |
| **`PagamentoGateway`** | Serviço Externo / Integração Financeira | Interface com operadoras de cartão / adquirentes (ex: Stripe, Cielo, Adyen). Processa cobranças, estornos e validações com suporte a idempotência. |
| **`BrokerEventos`** | Mensageria Assíncrona (Message Bus / Queue) | Middleware de mensageria (ex: Kafka, RabbitMQ, SQS) para desacoplamento de eventos assíncronos (`ReservaPagaEvent`, `HotelConfirmouEvent`, `HotelRejeitouEvent`). |
| **`HotelAdapter`** | Anti-Corruption Layer (ACL) / Conector | Traduz comandos internos da plataforma para os protocolos e formatos específicos de cada rede ou hotel parceiro (REST, SOAP, XML OTA, etc.), isolando a complexidade legada. |
| **`HotelParceiro`** | Sistema Externo de Terceiros | Sistema de Property Management (PMS) do hotel parceiro, detentor final da disponibilidade física dos quartos. |
| **`AuditoriaDB`** | Banco de Dados Append-Only / Log de Auditoria | Base de dados dedicada ao rastreamento imutável de transições de estado, logs de auditoria e conformidade regulatória/conciliação (RNF3). |

---

## 2. Ciclo de Vida e Máquina de Estados da Reserva

```mermaid
stateDiagram-v2
    [*] --> INICIADA : Cliente seleciona quarto
    INICIADA --> BLOQUEADA_TTL : Lock temporário concedido (ex: 10m)
    INICIADA --> REJEITADA_HOTEL : Sem estoque no momento

    BLOQUEADA_TTL --> PAGAMENTO_APROVADO : Pagamento aprovado dentro do TTL
    BLOQUEADA_TTL --> EXPIRADA : Timeout do TTL sem pagamento

    PAGAMENTO_APROVADO --> AGUARDANDO_CONFIRMACAO_HOTEL : Evento ReservaPaga publicado
    
    AGUARDANDO_CONFIRMACAO_HOTEL --> CONFIRMADA : Hotel parceiro confirmou
    AGUARDANDO_CONFIRMACAO_HOTEL --> REJEITADA_HOTEL : Hotel parceiro rejeitou ou timeout final
    
    REJEITADA_HOTEL --> ESTORNADA : Compensação executada (Estorno aprovado)
    
    CONFIRMADA --> [*]
    EXPIRADA --> [*]
    ESTORNADA --> [*]
```

### Detalhamento dos Estados

1. **`INICIADA`**: Requisição de reserva recebida pelo sistema, validando dados preliminares do cliente e do quarto solicitado.
2. **`BLOQUEADA_TTL`**: Bloqueio provisório com tempo de vida definido (ex: 10 minutos). O quarto é reservado temporariamente no inventário local, impedindo que outros clientes o comprem enquanto o checkout ocorre.
3. **`PAGAMENTO_APROVADO`**: Cobrança autorizada e confirmada pelo `PagamentoGateway`.
4. **`AGUARDANDO_CONFIRMACAO_HOTEL`**: Estado assíncrono intermediário em que o pagamento já ocorreu, mas aguarda-se a confirmação formal (webhook ou polling) do PMS do parceiro.
5. **`CONFIRMADA`**: Reserva aceita pelo hotel parceiro (`HOTEL-555`), baixa definitiva confirmada no inventário e voucher emitido ao cliente.
6. **`EXPIRADA`** *(Exceção)*: O cliente não concluiu o pagamento dentro da janela do TTL. O lock provisório é desfeito e o quarto volta a ficar disponível.
7. **`REJEITADA_HOTEL`** *(Exceção)*: O hotel parceiro informou que o quarto não está disponível (ex: venda concorrente no balcão físico) ou esgotou o limite de retentativas.
8. **`ESTORNADA`** *(Exceção/Compensação)*: Ação compensatória do Padrão Saga executada com sucesso. O valor cobrado é estornado no cartão do cliente e o saldo de inventário local é ajustado.

---

## 3. Catálogo de Eventos Assíncronos

- **`ReservaPagaEvent`**: Publicado por `ReservaService` assim que o pagamento é autorizado. Contém `reservaId`, `quartoId`, `clienteId` e dados da estadia.
- **`HotelConfirmouEvent`**: Publicado por `HotelAdapter` após receber confirmação bem-sucedida do parceiro externo. Contém `reservaId` e `codigoConfirmacaoHotel`.
- **`HotelRejeitouEvent`**: Publicado por `HotelAdapter` caso o parceiro rejeite a reserva ou ocorra indisponibilidade definitiva após retentativas. Dispara a orquestração de compensação no `ReservaService`.

---

## 4. Identificadores e Chaves de Idempotência

- **`BLOQ-XX`**: Identificador do lock temporário no inventário (ex: `BLOQ-01`).
- **`RES-XX`**: Identificador global único da reserva (ex: `RES-01`).
- **`CHAVE-PAG-XX`**: Token de idempotência enviado à operadora de pagamento para evitar cobrança duplicada em caso de retentativas de rede.
- **`CHAVE-ESTORNO-XX`**: Token de idempotência para garantir que um estorno nunca seja executado mais de uma vez.
- **`CHAVE-HTL-XX`**: Token de idempotência repassado ao sistema do hotel parceiro para evitar dupla reserva no PMS deles.

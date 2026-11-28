# Entregável 5 — Falhas, Recuperação e Observabilidade

**Responsável:** Maria Clara Gomes · **Itens obrigatórios:** 5 e 7

Os limiares abaixo são valores iniciais sugeridos para um protótipo/apresentação, não SLAs medidos. Em produção, devem ser calibrados com SLO, volume e comportamento de cada parceiro.

## Quadro de falhas

| Cenário | Impacto | Recuperação e prevenção |
|---|---|---|
| **1. PMS do hotel lento, indisponível ou responde após timeout** durante criação/consulta da reserva. | A reserva permanece em `AGUARDANDO_CONFIRMACAO_HOTEL`; cliente aguarda e inventário local fica retido. Timeout não prova que o hotel não criou a reserva: repetir cegamente pode duplicar. | `HotelAdapter` aplica timeout por parceiro, retry exponencial com jitter somente quando apropriado e chave `CHAVE-HTL-XX`. Consultar status pelo identificador idempotente antes de reenviar resultado ambíguo. Persistir tentativas e evento; esgotado o orçamento, encaminhar para DLQ/revisão e manter estado pendente até saber se houve criação. Se confirmação for definitivamente negativa, executar Saga de estorno idempotente e ajustar inventário; notificar o cliente. |
| **2. Pagamento é aprovado após expiração do TTL** ou o callback chega atrasado. | A unidade pode ter sido liberada e vendida para outro cliente; cobrar e confirmar sem validar o bloqueio cria risco de overbooking e prejuízo ao consumidor. | Antes de confirmar/capturar pagamento, o `ReservaService` valida estado e validade de `BLOQ-XX`. Se cobrança já foi aprovada e bloqueio expirou, tentar nova reserva atômica com a mesma regra; se indisponível, estornar com `CHAVE-ESTORNO-XX`, registrar `REJEITADA_HOTEL`/compensação pendente e oferecer alternativa conforme política comercial. Callbacks duplicados ou fora de ordem são deduplicados por `reservaId` e transição permitida. |
| **3. Estorno falha ou fica sem resposta** após rejeição do hotel. | Reserva não será atendida, mas o cliente ainda pode ter sido debitado; risco financeiro, reclamação e divergência de conciliação. A ausência de resposta não significa falha definitiva do gateway. | Registrar compensação como pendente, manter `REJEITADA_HOTEL` com subtarefa de estorno não concluída; repetir com a mesma chave idempotente e consultar status do gateway quando o resultado for ambíguo. Job de conciliação compara reservas, pagamentos e estornos; DLQ e fila operacional para exceções persistentes. Só marcar `ESTORNADA` após confirmação. Alertar e fornecer protocolo/status ao cliente. |

## Métricas e alertas

| Métrica | Alerta inicial proposto | Ação |
|---|---|---|
| **Conflitos de inventário (409) / tentativas**, por parceiro/quarto | > 5% por 5 min ou aumento > 2× da linha de base | Conferir sincronização, estoque e concorrência; 409 isolado não implica incidente. |
| **Confirmação do PMS: latência P95 e timeout**, segmentados por parceiro | P95 > 5 s por 10 min ou timeout > 2% por 5 min | Acionar degradação do parceiro; aplicar limites de retry, fila e comunicação de status. Os números são metas iniciais, não fatos do sistema. |
| **Reservas aguardando confirmação** e idade da mais antiga | Qualquer reserva > 15 min (hipótese) ou fila crescendo continuamente por 10 min | Investigar consumer, broker e parceiro; reconciliação de estado antes de compensar. |
| **Pagamentos aprovados sem reserva confirmada**, contagem e idade | > 0 acima do prazo operacional definido para parceiro; alerta prioritário para casos vencidos | Verificar Saga por `reservaId`, estado do PMS e iniciar compensação se rejeição for definitiva. |
| **Estornos pendentes/falhos** e idade | > 0 por 15 min (hipótese) ou taxa de falha > 1% em 15 min | Abrir incidente financeiro, consultar gateway, reprocessar idempotentemente e acompanhar caso. |
| **Bloqueios TTL expirados / checkout iniciado** | Taxa > linha de base em 30 min; sem limiar universal | Avaliar abandono e calibrar TTL; detectar bloqueio que não foi liberado. |

Alertas devem medir efeito para cliente e negócio e conter janela, limiar, parceiro, consulta/ação operacional e identificadores de correlação (`reservaId`, `BLOQ-XX`, chave de pagamento/estorno). Evitar page por cada 409 esperado ou por métrica interna isolada. Usar logs estruturados e tracing para seguir a Saga ponta a ponta.

# Entregável 4 — Decisões Arquiteturais (ADRs)

**Responsável:** Maria Clara Gomes · **Item obrigatório:** 6

Os valores de TTL e as políticas de retentativa são premissas de projeto e devem ser ajustados com dados operacionais. A fonte final da disponibilidade física é o PMS do hotel; o inventário local controla concorrência na plataforma, mas não elimina divergências originadas em canais externos.

## ADR-01 — Bloqueio temporário local antes da confirmação do parceiro

**Estado:** Proposto · **Contexto:** Durante o checkout, dois clientes podem disputar a última unidade. Consultar o PMS em toda navegação adiciona latência e deixa o fluxo dependente da disponibilidade da API externa. A plataforma precisa proteger sua própria contagem e dar ao cliente uma janela limitada para pagar.

**Decisão:** O `InventarioService` concede um bloqueio temporário atômico com TTL (10 minutos como hipótese inicial). A concessão deve ser uma operação condicional em armazenamento transacional/consistente; só há sucesso para quem decrementa uma unidade disponível. O `ReservaService` revalida o bloqueio imediatamente antes de cobrar. A confirmação do hotel continua pendente e é tratada de forma assíncrona.

**Alternativas consideradas:** (1) reservar diretamente no hotel a cada clique; (2) apenas consultar/cachear disponibilidade sem bloqueio; (3) manter bloqueio local com TTL e confirmação posterior.

**Trade-offs:** O bloqueio local dá resposta rápida, serializa disputas dentro da plataforma e limita o risco de checkout sem disponibilidade local. Em contrapartida, unidades ficam temporariamente indisponíveis em checkouts abandonados; o TTL precisa equilibrar conversão e giro. Além disso, canais de venda externos podem consumir a unidade depois do snapshot local, então ainda pode ocorrer rejeição do PMS e será necessária compensação. A reserva direta reduz essa janela de divergência, mas acopla a UX à latência/indisponibilidade do parceiro e pode não oferecer hold. A consulta sem hold é simples, porém não impede que duas compras locais observem o mesmo último quarto.

**Consequências e controles:** expiração automática libera o bloqueio; pagamento tardio não efetiva reserva sem revalidação; unicidade/idempotência por `reservaId` e `BLOQ-XX`; medir expirações, conflitos e rejeições do parceiro para recalibrar TTL. A implementação do comando atômico depende da tecnologia de persistência escolhida.

## ADR-02 — Saga orquestrada para pagamento e confirmação do hotel

**Estado:** Proposto · **Contexto:** Cobrança, inventário e PMS são domínios e sistemas independentes. Não há transação ACID única que inclua a plataforma, o adquirente e o hotel. Uma cobrança pode ser aprovada antes de uma rejeição ou timeout do parceiro.

**Decisão:** O `ReservaService` orquestra uma Saga persistida: cobrar com chave de idempotência, publicar `ReservaPagaEvent`, solicitar confirmação via `HotelAdapter` e concluir em `CONFIRMADA`; em rejeição definitiva, mover para `REJEITADA_HOTEL`, executar estorno idempotente e ajustar/suspender inventário local. Eventos e etapas pendentes são duráveis, reprocessáveis e auditados; falhas de compensação ficam pendentes para conciliação e alerta, não são registradas como `ESTORNADA` antes da confirmação do gateway.

**Alternativas consideradas:** (1) 2PC/XA entre serviços e empresas; (2) Saga coreografada por eventos; (3) Saga orquestrada pelo `ReservaService`.

**Trade-offs:** A orquestração deixa explícitos estado, ordem, timeout e compensação, facilitando auditoria do fluxo com vários participantes. Exige persistir o estado do orquestrador, tratar duplicidade/ordenação de eventos e proteger o coordenador contra falhas. Consistência é eventual e compensações podem falhar ou demorar. Coreografia reduz o coordenador central, mas distribui a lógica e dificulta acompanhar fluxos com múltiplos passos. 2PC oferece atomicidade sob suporte compatível, mas aumenta acoplamento e bloqueio, e não é uma opção prática para PMS/adquirentes externos sem suporte transacional comum.

**Consequências e controles:** transactional outbox ou mecanismo equivalente para publicação confiável; consumidores idempotentes; retry com backoff e jitter somente para erros transitórios; DLQ após limite; reconciliação financeira; estados pendentes visíveis e alertados. Saga não equivale a rollback instantâneo: compensação é uma nova operação de negócio.

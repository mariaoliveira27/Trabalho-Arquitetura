# Entregável 5 — Quadro de Falhas, Resiliência e Observabilidade

**Responsável:** **Maria Clara Gomes (Integrante 4)**  
**Tempo estimado no seminário:** ~2.5 minutos  
**Itens Obrigatórios Cobertos:** Item 5 (Quadro de Falhas) e Item 7 (Métricas e Alertas)  

---

## 1. Requisitos do Entregável
Mapear no mínimo **3 cenários críticos de falha**, detalhando:
1. Cenário de Falha
2. Impacto no Negócio / Sistema
3. Estratégia de Mitigação / Recuperação Arquitetural

---

## 2. Quadro de Falhas Sugerido

| # | Cenário de Falha | Impacto | Estratégia de Mitigação / Recuperação |
| :-: | :--- | :--- | :--- |
| **1** | **Timeout / Indisponibilidade do Hotel Parceiro** durante a confirmação | Reserva fica em `AGUARDANDO_CONFIRMACAO_HOTEL` além do tempo aceitável. | Retries exponenciais com jitter via `HotelAdapter`; Dead Letter Queue (DLQ); se persistir, acionamento da Saga de estorno automático e notificação de cancelamento. |
| **2** | **Pagamento Aprovado após Expiração do TTL** (ex: delay bancário do Pix/Cartão) | O quarto pode ter sido liberado e comprado por outro usuário antes da confirmação do pagamento. | O `ReservaService` revalida o bloqueio antes de efetivar. Se o quarto já tiver sido alocado para outro cliente, dispara estorno imediato (`ESTORNO-XX`) e oferece crédito/voucher alternativo. |
| **3** | **Falha de Comunicação no Estorno do Pagamento** | Cliente teve reserva rejeitada mas o estorno bancário falhou na rede. | Idempotência garantida via `CHAVE-ESTORNO-XX`; retentativas periódicas pelo *Job de Conciliação Financeira (RF5)* com alerta em dashboard para intervenção operacional. |

---

## 3. Métricas e Observabilidade (Item Obrigatório 7)
- **Taxa de Conflito de Inventário (409 Conflict / min):** Identifica quartos com pico de concorrência.
- **Latência do PMS dos Hotéis (P95 / P99):** Monitora degradação de desempenho por parceiro.
- **Volume de Reservas Expiradas vs. Pagas:** Avalia eficácia do tempo de TTL escolhido.
- **Taxa de Compensação / Estornos Executados:** Alerta se houver aumento anormal de rejeições por descompasso de estoque.

# Entregável 4 — Quadro de Decisões Arquiteturais (ADRs)

**Responsável:** **Maria Clara Gomes (Integrante 4)**  
**Tempo estimado no seminário:** ~2.5 minutos (dividido com Entregável 5)  
**Item Obrigatório Coberto:** Item Obrigatório 6  

---

## 1. Requisitos do Entregável
Documentar no mínimo **2 decisões arquiteturais estruturadas (ADR simplificado)** contendo:
- Contexto e problema
- Decisão adotada
- Alternativas descartadas
- Justificativas e trade-offs (vantagens e desvantagens)

---

## 2. Sugestões de Decisões Prontas para Alinhamento

### Decisão 1: Bloqueio Temporário com TTL no Inventário vs. Reserva Imediata Direta
- **Decisão:** Bloqueio temporário atômico com TTL (ex: 10 minutos) no `InventarioService`.
- **Alternativas descartadas:** Reserva síncrona direta no hotel parceiro a cada clique do cliente.
- **Trade-off:**
  - *Vantagem:* Isola a plataforma da alta latência e instabilidade das APIs dos hotéis durante a navegação; garante que o cliente tenha tempo para preencher os dados de pagamento sem risco de perder o quarto.
  - *Desvantagem:* Risco de inventário preso caso usuários abandonem o checkout até a expiração do TTL.

### Decisão 2: Padrão Saga Orquestrada com Compensação Assíncrona vs. Transação Distribuída 2PC (Two-Phase Commit)
- **Decisão:** Padrão Saga orquestrada com mensageria assíncrona (`BrokerEventos`) e ações compensatórias idempotentes.
- **Alternativas descartadas:** 2-Phase Commit (2PC) / XA distributed transaction.
- **Trade-off:**
  - *Vantagem:* Viabilidade real entre empresas autônomas; alta escalabilidade e tolerância a falhas parciais; não bloqueia recursos distribuídos globalmente.
  - *Desvantagem:* Consistência eventual; exige implementação cuidadosa de ações compensatórias (estorno) e mecanismos de conciliação.

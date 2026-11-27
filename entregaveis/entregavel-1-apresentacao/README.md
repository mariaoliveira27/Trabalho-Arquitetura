# Entregável 1 — Apresentação e Referências Técnicas

**Responsável pela Consolidação:** **Maria Clara Gomes (Integrante 4)** *(com contribuição de toda a equipe: Julia Vidal, Sofia Vasconcelos e Vinícius Simões)*  
**Tempo total da apresentação:** ~20 minutos (4 integrantes x ~5 min)  

---

## 1. Links Oficiais
- **Apresentação no Canva:** [https://canva.link/h527mm18g54b52p](https://canva.link/h527mm18g54b52p)
- **Hospedagem das Imagens:** [https://pages.edgeone.ai/manage?lang=en](https://pages.edgeone.ai/manage?lang=en)

---

## 2. Conteúdo da Apresentação
1. **Capa & Identificação do Grupo:** Desafio 07 – A reserva de hotel vendida duas vezes.
2. **Contexto & Requisitos (Julia Vidal):** Cenário de múltiplos canais, RF1-RF5 e RNF1-RNF4.
3. **Premissas e Fonte da Verdade (Julia Vidal):** Limitações de transações distribuídas (ACID entre empresas) e estratégia de sincronização de inventário.
4. **Visão Estrutural (Sofia Vasconcelos):** Diagrama de Componentes e responsabilidade de cada serviço.
5. **Máquina de Estados (Sofia Vasconcelos):** Ciclo de vida da reserva e auditoria (conforme `docs/vocabulario.md`).
6. **Fluxos de Sequência (Vinícius Simões):** Concorrência pelo último quarto + bloqueio com TTL + confirmação tardia do hotel.
7. **Fluxo de Exceção e Compensação (Vinícius Simões):** Padrão Saga, estorno com idempotência e conciliação periódica.
8. **Decisões Arquiteturais (Maria Clara Gomes):** 2 ADRs simplificados (trade-offs e justificativas).
9. **Quadro de Falhas e Resiliência (Maria Clara Gomes):** 3 cenários de falha, impacto e recuperação.
10. **Métricas e Observabilidade (Maria Clara Gomes):** Métricas operacionais e alertas.
11. **Referências Técnicas:** Livros, padrões e artigos de referência consultados.

---

## 3. Arquivo Final
- Ao término, exportar o PDF da apresentação para esta pasta: `apresentacao-desafio-07.pdf`.

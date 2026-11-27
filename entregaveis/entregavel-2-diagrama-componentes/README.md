# Entregável 2 — Arquitetura Estrutural & Máquina de Estados

**Responsável:** **Sofia Vasconcelos (Integrante 2)**  
**Tempo estimado no seminário:** ~5 minutos  
**Itens Obrigatórios Cobertos:** Item 1 (Estados da Reserva e Auditoria) e Item 2 (Diagrama de Componentes)  
**Pergunta da Defesa Técnica:** Pergunta 3 (*O que acontece quando o hotel atualiza o inventário com atraso?*)  

---

## 1. Atividades de Sofia Vasconcelos
1. **Diagrama de Componentes:** Modelar os componentes da arquitetura usando estritamente o vocabulário padronizado:
   - `APIGateway`
   - `ReservaService`
   - `InventarioService`
   - `PagamentoGateway`
   - `BrokerEventos`
   - `HotelAdapter`
   - `HotelParceiro`
   - `AuditoriaDB`
2. **Diagrama de Máquina de Estados:** Documentar formalmente os estados e transições da reserva conforme definido em [docs/vocabulario.md](../../docs/vocabulario.md).
3. **Resposta à Pergunta 3:** Alinhar a resposta com o guia em [docs/perguntas-defesa.md](../../docs/perguntas-defesa.md).

---

## 2. Estrutura Recomendada para Esta Pasta
- `diagrama-componentes.puml` (ou arquivo de modelagem correspondente)
- `diagrama-componentes.png`
- `maquina-estados.puml`
- `maquina-estados.png`

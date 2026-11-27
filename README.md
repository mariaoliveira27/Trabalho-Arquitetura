# Trabalho de Arquitetura de Software — Desafio 07
> **Desafio 07 – A reserva de hotel vendida duas vezes**  
> Solução arquitetural para prevenção de *overbooking*, concorrência em reservas simultâneas, resiliência e compensação distribuída (Padrão Saga).

---

## 🔗 Links Rápidos do Projeto
- 🎨 **Apresentação de Slides no Canva:** [Acessar Apresentação Canva](https://canva.link/h527mm18g54b52p)
- 🌐 **Hospedagem das Imagens e Diagramas:** [EdgeOne Pages](https://pages.edgeone.ai/manage?lang=en)

---

## 👥 Equipe & Divisão Estratégica (20 min de Apresentação)

| Integrante | Nome | Foco / Responsabilidade | Entregáveis e Itens Obrigatórios |
| :---: | :--- | :--- | :--- |
| **Integrante 1** | **Julia Vidal** | **Problema, Requisitos & Fonte da Verdade** (~4 min) | RF1 a RF5, RNF1 a RNF4, Hipóteses ACID e Sincronização de Inventário (Itens 2 e 4). |
| **Integrante 2** | **Sofia Vasconcelos** | **Arquitetura Estrutural & Ciclo de Vida** (~5 min) | **Entregável 2:** Diagrama de Componentes e Máquina de Estados (Item 1). Pergunta 3 da Defesa. |
| **Integrante 3** | **Vinícius Simões**<br>*(Você)* | **Concorrência, Pagamento & Compensação** (~6 min) | **Entregável 3:** Diagramas de Sequência (Principal e Exceção/Saga), Itens 3 e 4. Perguntas 1 e 2 da Defesa. |
| **Integrante 4** | **Maria Clara Gomes** | **Decisões, Resiliência, Falhas & Slides** (~5 min) | **Entregáveis 1, 4 e 5:** ADRs, Quadro de Falhas, Métricas e Consolidação dos Slides. |

Consulte o detalhamento completo em [docs/divisao-tarefas.md](docs/divisao-tarefas.md).

---

## 📖 Vocabulário Oficial Padronizado
Para garantir total harmonia entre os 4 integrantes na apresentação e nos diagramas, adotamos:

### Componentes / Raias
`APIGateway` | `ReservaService` | `InventarioService` | `PagamentoGateway` | `BrokerEventos` | `HotelAdapter` | `HotelParceiro` | `AuditoriaDB`

### Máquina de Estados da Reserva
- **Fluxo Normal:** `INICIADA` $\rightarrow$ `BLOQUEADA_TTL` $\rightarrow$ `PAGAMENTO_APROVADO` $\rightarrow$ `AGUARDANDO_CONFIRMACAO_HOTEL` $\rightarrow$ `CONFIRMADA`
- **Exceções & Compensação:** `EXPIRADA`, `REJEITADA_HOTEL`, `ESTORNADA`

Consulte a especificação completa e diagrama de estados em [docs/vocabulario.md](docs/vocabulario.md).

---

## 📁 Estrutura de Diretórios do Repositório

```text
Trabalho-Arquitetura/
├── docs/
│   └── vocabulario.md                   # Vocabulário padrão (componentes, estados, eventos, IDs)
│
├── entregaveis/
│   ├── entregavel-1-apresentacao/       # Slides consolidados, PDF e referências (Maria Clara Gomes / Todos)
│   ├── entregavel-2-diagrama-componentes/ # Diagrama de componentes e máquina de estados (Sofia Vasconcelos)
│   ├── entregavel-3-diagrama-sequencia/   # [CONCLUÍDO] Diagramas de sequência e fluxos (Vinícius Simões)
│   │   ├── README.md                    # Documentação técnica e respostas às Perguntas 1 e 2
│   │   ├── fluxo-principal-concorrencia.puml # Código PlantUML do Fluxo 1
│   │   ├── fluxo-principal-concorrencia.jpg  # Renderização do Fluxo 1
│   │   ├── fluxo-excecao-compensacao.puml    # Código PlantUML do Fluxo 2
│   │   └── fluxo-excecao-compensacao.jpg     # Renderização do Fluxo 2
│   ├── entregavel-4-quadro-decisoes-adr/ # Quadros de decisão arquitetural (ADRs) (Maria Clara Gomes)
│   └── entregavel-5-quadro-falhas/      # Cenários de falha, impacto, mitigação e métricas (Maria Clara Gomes)
│
└── assets/
    └── diagramas/                       # Cópias de suporte das imagens geradas
```

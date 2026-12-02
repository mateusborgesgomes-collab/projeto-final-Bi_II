# VoltDrive Brasil — Inteligência de Mercado e Intenção de Compra de Veículos Elétricos (EV)

Projeto Final da disciplina **Business Intelligence II** (UniCEUB — 2026/2), desenvolvido como uma solução corporativa *end-to-end* de BI: definição do problema de negócio, KPIs e OKRs, modelagem dimensional (*Star Schema*), ETL em Power Query, medidas DAX (incluindo *Time Intelligence*), governança com *Row-Level Security* (RLS), dashboard executivo e versionamento em `.pbip`[cite: 1].

---

## 1. Autor e Informações Acadêmicas
- **Integrante:** Mateus Borges Gomes — RA: `22552802` (`mateus.borgesgomes@sempreceub.com`)[cite: 2]
- **Professor Orientador:** MSc. Pedro H. Mello[cite: 1]
- **Instituição:** Centro Universitário de Brasília (UniCEUB) — Ciência de Dados / BI II[cite: 1]

---

## 2. Contexto e Problema de Negócio
Assumindo o papel da equipe de Business Intelligence da **VoltDrive Brasil**, o projeto investiga os fatores que impulsionam ou bloqueiam a intenção de compra de veículos elétricos em uma amostra de **668.665 consumidores**[cite: 1].

> **Pergunta Central:** *"Quais fatores demográficos, financeiros, comportamentais e de infraestrutura mais impulsionam ou bloqueiam a intenção de compra de veículos elétricos, e onde a VoltDrive deve concentrar seus esforços comerciais e investimentos em pontos de recarga?"*

### Principais Descobertas (Insights)
- **Incentivo Fiscal é decisivo:** A intenção de compra salta de **0,58%** (sem subsídio) para **27,47%** (com subsídio).
- **Ansiedade de Autonomia bloqueia vendas:** Consumidores com ansiedade *High* convertem apenas **0,14%**, contra **18,90%** no grupo *Low*.
- **Consciência Ambiental acelera a conversão:** Clientes no nível 5 de preocupação ambiental atingem **51,83%** de intenção de compra (vs. **0,57%** no nível 1).
- **Infraestrutura Residencial:** Possuir carregamento em casa eleva a conversão de **12,71%** para **19,58%**.

---

## 3. Principais KPIs e Metas (OKRs)

| KPI | Fórmula | Baseline Atual | Meta |
|---|---|---|---|
| **Taxa de Intenção de Compra (%)** | `DIVIDE([Total Comprara EV], [Total Entrevistados])` | 17,46% | **22,00%** |
| **Volume de Leads Qualificados** | `SUM(fPesquisaEV[Flag_Compra_EV])` | 116.779 | **145.000** |
| **Prontidão de Home Charging (%)** | `% clientes com carregamento residencial = Yes` | 69,19% | **75,00%** |
| **Índice de Cobertura de Recarga** | `Média(Estações Casa + Estações Trabalho)` | 12,14 | **14,00** |
| **Taxa de Conversão sob Subsídio (%)** | `Conversão filtrada para Subsídio = Yes` | 27,47% | **32,00%** |
| **Taxa de Risco por Ansiedade (%)** | `% clientes com ansiedade High ou Medium` | 9,68% | **< 6,00%** |

---

## 4. Base de Dados Utilizada
- **Dataset:** *Predicting Electric Vehicle Purchase* (Kaggle)[cite: 2]
- **Link:** https://www.kaggle.com/datasets/nouralhalwagy/predicting-electric-vehicle-purchase[cite: 2]
- **Volumetria:** 668.665 registros e 16 variáveis (enriquecidas com `Data_Resposta` entre `01/01/2023` e `31/12/2025` para suporte a *Time Intelligence*).

---

## 5. Estrutura do Repositório

```text
├── README.md                          # Visão geral do projeto e instruções de uso
├── docs/
│   ├── problema_de_negocio.md         # Contexto, stakeholders, hipóteses e critérios de sucesso
│   ├── kpis_okrs.md                   # Definição detalhada dos 6 KPIs e 2 OKRs
│   ├── decisoes_de_modelagem.md       # Arquitetura Star Schema, granularidade e surrogate keys
│   ├── modelo_dimensional.png         # Diagrama de relacionamentos exportado do Power BI
│   └── rls_seguranca.md               # Documentação e evidências dos papéis de Row-Level Security
├── data/
│   └── README.md                      # Dicionário de dados, origem e licença do dataset
├── pbip/
│   ├── voltdrive_ev_analytics.pbip    # Arquivo principal do Power BI Project
│   ├── voltdrive_ev_analytics.Report/ # Definições visuais e páginas do dashboard
│   └── voltdrive_ev_analytics.SemanticModel/ # Modelo tabular, Power Query, DAX e RLS
└── apresentacao/
    └── slides.pdf                     # Apresentação executiva em PDF para banca final
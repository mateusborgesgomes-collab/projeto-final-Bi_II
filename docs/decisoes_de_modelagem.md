# Decisões de Modelagem Dimensional (Star Schema)

## 1. Visão Geral da Arquitetura
O dataset original é disponibilizado em formato tabular único (*flat table*) com 668.665 linhas. Para atender às boas práticas de Business Intelligence, otimizar a compressão do motor VertiPaq no Power BI e evitar filtros bidirecionais, o modelo foi estruturado em **Star Schema** composto por **1 Tabela Fato** e **4 Tabelas Dimensão** (incluindo a `dCalendario` obrigatória).

## 2. Granularidade da Tabela Fato (`fPesquisaEV`)
- **Grão definido:** 1 registro por entrevistado único (`id_resposta`) na data da coleta (`Data_Resposta`).
- **Justificativa:** Preserva o nível atômico das respostas individuais, permitindo cruzar qualquer combinação demográfica, comportamental ou temporal sem perda de precisão estatística.

## 3. Tabelas do Modelo e Chaves Substitutas (Surrogate Keys)

| Tabela | Tipo | Chave Primária (PK) | Atributos Principais | Justificativa de Modelagem |
|---|---|---|---|---|
| **`fPesquisaEV`** | Fato | `id_resposta` | `SK_Perfil`, `SK_Veiculo`, `SK_Infra`, `Data_Resposta`, `Renda_Anual_USD`, `Deslocamento_Diario_km`, `Qtd_Carros`, `Estacoes_Casa`, `Estacoes_Trabalho`, `Nivel_Ambiental`, `Flag_Compra_EV` | Centraliza as métricas quantitativas e flags binárias (1/0) para cálculos de alta performance em DAX. |
| **`dCalendario`** | Dimensão | `Data` | `Ano`, `Semestre`, `Trimestre`, `Mes_Num`, `Mes_Nome`, `Ano_Mes`, `Dia_Semana` | Tabela de tempo contínua (2023–2025) exigida para funções de *Time Intelligence* (YTD, YoY, MoM). |
| **`dPerfilDemografico`** | Dimensão | `SK_Perfil` | `Tipo_Cidade`, `Genero`, `Faixa_Etaria` | Agrupa atributos do consumidor e reduz a cardinalidade de strings repetidas na tabela fato. |
| **`dVeiculoAtual`** | Dimensão | `SK_Veiculo` | `Tipo_Veiculo_Atual`, `Perfil_Deslocamento` | Isola o contexto de mobilidade atual do motorista (Sedan, SUV, Hatchback, Truck e perfil de uso diário). |
| **`dFatoresInfra`** | Dimensão | `SK_Infra` | `Carregamento_Casa`, `Ansiedade_Autonomia`, `Subsidio_Disponivel`, `Perfil_Ambiental` | Consolida os fatores habilitadores e barreiras de adoção (infraestrutura, incentivo fiscal e comportamento). |

## 4. Cardinalidade e Direção de Filtro
- Todos os relacionamentos entre Dimensões (`1`) e Fato (`*`) foram configurados como **Um-para-Muitos (`1:*`)** com **direção de filtro única** (Dimensão $\rightarrow$ Fato), garantindo integridade referencial e evitando ambiguidades.
- As medidas DAX foram isoladas em uma tabela dedicada (`_Medidas`).
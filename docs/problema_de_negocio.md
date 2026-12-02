# Definição do Problema de Negócio

## 1. Contexto Organizacional
Assumimos o papel da **equipe de Business Intelligence da VoltDrive Brasil**, uma montadora e distribuidora de veículos elétricos (EVs) que planeja expandir sua operação comercial e sua rede de parceiros de recarga. Apesar do crescimento global da eletromobilidade, a conversão de interessados em compradores efetivos ainda enfrenta barreiras financeiras, comportamentais e de infraestrutura.

## 2. Problema de Negócio
> **"Quais fatores demográficos, financeiros, comportamentais e de infraestrutura mais impulsionam ou bloqueiam a intenção de compra de veículos elétricos, e onde a VoltDrive deve concentrar seus esforços comerciais e investimentos em pontos de recarga?"**

## 3. Stakeholders (Público-Alvo do Dashboard)
- **Diretoria Executiva (CEO / CMO):** Busca visão consolidada da taxa de conversão, evolução temporal e retorno potencial de políticas de incentivo.
- **Gerência Comercial Regional (Urban, Suburban, Rural):** Necessita identificar perfis de clientes com maior propensão de compra por tipo de localidade e veículo atual para direcionar campanhas.
- **Gerência de Infraestrutura e Parcerias:** Precisa mapear regiões onde a ausência de carregamento residencial (`Home_Charging_Possible`) ou baixa densidade de eletropostos está travando vendas.

## 4. Hipóteses Iniciais (Validadas na Análise Exploratória)
1. **Subsídio Governamental é determinante:** Consumidores sem acesso a subsídios apresentam intenção de compra quase nula (~0,58%), enquanto com subsídio a taxa salta para ~27,47%.
2. **Ansiedade de autonomia (Range Anxiety) bloqueia a conversão:** Clientes com ansiedade *High* praticamente não compram (0,14%), contra 18,90% nos de ansiedade *Low*.
3. **Consciência ambiental acelera a decisão:** O nível máximo de preocupação ambiental (nível 5) atinge 51,83% de intenção de compra, contra apenas 0,57% no nível 1.
4. **Carregamento domiciliar eleva a propensão:** Ter carregador em casa aumenta a intenção de compra de 12,71% para 19,58%.

## 5. Critérios de Sucesso do Projeto
- Entregar um modelo dimensional (*Star Schema*) performático capaz de processar 668 mil registros sem lentidão.
- Disponibilizar indicadores executivos claros que permitam segmentar o público-alvo em grupos de alta, média e baixa propensão de compra.
- Garantir governança e segurança de acesso por perfil regional via *Row-Level Security* (RLS).
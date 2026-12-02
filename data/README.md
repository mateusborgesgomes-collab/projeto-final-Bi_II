# Base de Dados — Intenção de Compra de Veículos Elétricos (EV)

## Origem e Licença
- **Fonte:** Kaggle Datasets — *Predicting Electric Vehicle Purchase*
- **Link original:** https://www.kaggle.com/datasets/nouralhalwagy/predicting-electric-vehicle-purchase
- **Uso:** Acadêmico (Projeto Final — Business Intelligence II, UniCEUB).

## Descrição do Dataset
A base contém **668.665 registros** de potenciais consumidores e **16 atributos** divididos em cinco blocos lógicos:
1. **Identificação:** `id` (0 a 668.664).
2. **Perfil Demográfico:** `Age` (25 a 69 anos), `Gender` (Male, Female, Other), `City_Type` (Urban, Suburban, Rural), `Annual_Income_USD` ($30.000 a $188.549).
3. **Mobilidade e Veículo:** `Current_Car_Type` (Sedan, SUV, Hatchback, Truck), `Number_of_Cars_Owned` (1 a 4), `Daily_Commute_km` (5,0 a 98,7 km).
4. **Infraestrutura:** `Home_Charging_Possible` (Yes/No), `Charging_Stations_Near_Home` (0 a 14), `Charging_Stations_Near_Work` (0 a 19).
5. **Fatores, Incentivos e Alvo:** `Environmental_Concern_Level` (1 a 5), `Range_Anxiety_Level` (Low, Medium, High), `Subsidy_Available` (Yes/No), `Will_Buy_EV` (Yes/No).
6. **Dimensão Temporal (Enriquecimento):** `Data_Resposta` (01/01/2023 a 31/12/2025), gerada de forma controlada (seed 42) para viabilizar análises de *Time Intelligence* no Power BI.

> **Nota de Versionamento:** O arquivo bruto `.xlsx`/`.csv` não é versionado diretamente no Git devido ao tamanho (668 mil linhas). Para reproduzir o modelo, baixe a base no link acima e aponte o parâmetro de caminho no Power Query.
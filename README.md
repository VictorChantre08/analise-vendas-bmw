# 🚗 Análise Global de Vendas e Influência Energética - BMW

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-CC292B?style=for-the-badge&logo=sqlite&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

## 📌 Visão Geral
Projeto de Business Intelligence e Análise de Dados sobre as vendas globais da BMW (2015-2024). O objetivo foi extrair e tratar os dados brutos com Python e SQL, gerando uma base estruturada para consumo no Power BI. O dashboard final avalia os fatores de influência na compra de veículos, com destaque para o impacto da transição energética (preferências por veículos elétricos, híbridos e a combustão).

## 🗂️ Base de Dados
O arquivo `bmw_global_sales_dataset.csv` está incluído no repositório e reúne 1.000 registros mensais, de 10 países e 10 modelos, entre 2015 e 2024. As colunas incluem preço, unidades vendidas, tipo de motor, gasto em marketing e indicadores econômicos (PIB, juros, preço do combustível).

## 📊 Visualização do Dashboard
![Dashboard Preview](dashboardBMW.png)

## 🛠️ Tecnologias Utilizadas
* **Python (Pandas):** Limpeza de dados, formatação de datas, remoção de duplicatas e engenharia de features (cálculo de faturamento total).
* **SQLite3 & SQL:** Banco de dados em memória para consultas de agregação (ranking de país e modelo por receita).
* **Power BI:** Construção do relatório visual, modelagem de dados e criação de medidas DAX.

## ⚙️ Principais Funcionalidades e KPIs
* **Cartões de KPI:** Receita Total ($47.97bn), Unidades Vendidas (633K) e Variação YoY por ano (por exemplo, 2024: +16,84%).
* **Análise de Influência Energética:** Gráfico de rosca com a distribuição de vendas por tipo de motor (Electric 26.96%, Hybrid 25.21%, Diesel 24.89%, Petrol 22.94%).
* **Top Performers:** Ranking interativo dos modelos que mais geram receita (X3, i4, 3 Series, etc.).
* **Filtros Dinâmicos:** Segmentação por país (menu lateral de bandeiras) e por período (2015 a 2024).

## 🚀 Como Executar o ETL
1. Clone este repositório.
2. Instale o pandas: `pip install pandas`.
3. Mantenha o arquivo `bmw_global_sales_dataset.csv` na raiz do projeto (já incluído).
4. Execute o script principal: `python analise_bmw.py`.
5. O terminal exibirá o Top 10 de vendas por país e modelo (consulta SQL), e o arquivo limpo `bmw_sales_cleaned.csv` será gerado para uso no Power BI.

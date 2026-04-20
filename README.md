# Analise-de-Dados-climaticas-entre-An-polis-e-Rio-Quente-DB

# 🌦️ Análise Climática — Anápolis x Rio Quente (2010–2023)

Este projeto tem como objetivo analisar dados climáticos históricos de duas cidades brasileiras: **Anápolis (GO)** e **Rio Quente (GO)**, utilizando dados reais obtidos por meio da API pública **(https://www.latlong.net/)**.

A proposta é identificar padrões de temperatura, chuva e possíveis relações entre variáveis ao longo do tempo.

## 📍 Cidades analisadas

- **Anápolis (GO)**  
- **Rio Quente (GO)**  

As cidades foram escolhidas por fazerem parte da rotina familiar, tornando a análise mais significativa e próxima da realidade.

## 📅 Período analisado

**2010 a 2023**

## Tecnologias utilizadas

- Python  
- Pandas  
- Matplotlib  
- Requests  
- Jupyter Notebook  


## Fonte dos dados

Os dados foram obtidos através da API pública:

https://archive-api.open-meteo.com/v1/archive
https://www.latlong.net/

## 📊 Análises realizadas

O projeto responde às seguintes perguntas:

### 1.Tendência de temperatura
- Avaliação da variação da temperatura máxima ao longo dos anos  
- Uso de gráfico de linha com linha de tendência  

### 2. Sazonalidade da chuva
- Identificação dos meses com maior volume de precipitação  
- Comparação mensal ao longo dos anos  

### 3. Comparação entre períodos
- Comparação entre os períodos:
  - 2010–2016  
  - 2017–2023  
- Análise da distribuição das temperaturas  

### 4. Anomalias extremas
- Identificação de valores fora do padrão  
- Uso de desvio padrão para detectar extremos  

### 5. Correlação entre variáveis
- Relação entre:
  - velocidade do vento  
  - precipitação  

## Principais insights

- Existe um padrão claro de sazonalidade da chuva (período chuvoso no verão)  
- As temperaturas se mantêm relativamente estáveis ao longo dos anos  
- Foram identificados alguns eventos extremos fora da média  
- Não foi observada uma correlação forte entre vento e precipitação

# Projeto Zuber - Análise de Corridas e Impacto do Clima

## Descrição do Projeto

Este projeto foi desenvolvido como parte da conclusão do curso de SQL, com o objetivo de aplicar conhecimentos em análise de dados em um cenário real.

Atuando como analista de dados da empresa fictícia **Zuber**, uma plataforma de compartilhamento de caronas em Chicago, o objetivo é:

* Identificar padrões no comportamento dos passageiros
* Analisar dados de concorrentes
* Avaliar o impacto de fatores externos (como clima) nas corridas

---

## Objetivo

Investigar como fatores como **empresa de táxi**, **localização** e **condições climáticas** influenciam:

* A quantidade de corridas
* A duração das viagens
* A popularidade de regiões

---

## Descrição dos Dados

O projeto utiliza um banco de dados com informações sobre corridas de táxi em Chicago:

### neighborhoods

* `name`: nome do bairro
* `neighborhood_id`: identificador

### cabs

* `cab_id`: ID do veículo
* `vehicle_id`: identificação técnica
* `company_name`: empresa

### trips

* `trip_id`: ID da corrida
* `start_ts`: início
* `end_ts`: fim
* `duration_seconds`: duração
* `distance_miles`: distância
* `pickup_location_id`: origem
* `dropoff_location_id`: destino

### weather_records

* `ts`: data/hora
* `temperature`: temperatura
* `description`: descrição do clima

> Não há chave direta entre `trips` e `weather_records`, sendo necessário usar JOIN pelo horário.

---

## Etapas do Projeto

### 🔹 1. Coleta de Dados (Web Scraping)

Foi utilizado Python para extrair dados climáticos do seguinte site:

https://practicum-content.s3.us-west-1.amazonaws.com/data-analyst-eng/moved_chicago_weather_2017.html

---

### 🔹 2. Análise Exploratória (SQL)

Foram realizadas consultas para:

* Identificar número de corridas por empresa
* Filtrar empresas específicas ("Yellow" e "Blue")
* Comparar empresas mais populares
* Agrupar dados para análise

---

### 🔹 3. Preparação para Teste de Hipótese

* Identificação dos bairros **Loop** e **O'Hare**
* Classificação das condições climáticas em:

  * `Bad` → chuva/tempestade
  * `Good` → demais condições
* Junção de dados de corridas com clima

---

### 🔹 4. Análise Exploratória (Python)

Foram utilizados arquivos CSV para:

* Carregar e validar dados
* Identificar os 10 bairros com mais destinos
* Criar visualizações:

  * Corridas por empresa
  * Corridas por bairro
* Gerar insights a partir dos gráficos

---

### 🔹 5. Teste de Hipótese

Hipótese analisada:

> "A duração média das corridas do Loop até o Aeroporto O'Hare muda em sábados chuvosos."

Etapas:

* Definição de hipótese nula e alternativa
* Escolha do teste estatístico
* Definição do nível de significância (α)
* Análise dos resultados

---

## Tecnologias Utilizadas

* **SQL** (PostgreSQL)
* **Python**

  * pandas
  * matplotlib
  * seaborn
* Web Scraping (BeautifulSoup)
* Jupyter Notebook

---

## Principais Análises

* Distribuição de corridas por empresa
* Identificação de empresas dominantes
* Impacto do clima nas corridas
* Comparação de duração de viagens

---

## Critérios Avaliados

Este projeto foi desenvolvido considerando os seguintes critérios:

* Uso correto de SQL (JOIN, GROUP BY, filtros)
* Organização e clareza do código
* Formulação e teste de hipóteses
* Análise exploratória consistente
* Interpretação dos resultados
* Documentação e comentários

---

## Conclusão

Este projeto demonstra a aplicação prática de:

* Análise de dados com SQL
* Manipulação de dados com Python
* Testes estatísticos
* Interpretação de dados reais
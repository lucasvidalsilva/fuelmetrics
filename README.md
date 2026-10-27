# FuelMetrics — custo e eficiência de veículos

Estudo em notebooks Databricks que combina um dataset público de veículos com preços de gasolina e diesel extraídos do site da Petrobras.

**Estado:** protótipo não validado. As três camadas estão codificadas, mas os notebooks não contêm outputs versionados, dependências declaradas, testes ou evidência de execução recente.

## Fluxo

```mermaid
flowchart LR
    KAGGLE["Kaggle · veículos"] --> BRONZE["Delta Bronze"]
    BRONZE --> SILVER["limpeza + média por veículo/combustível"]
    PETRO["site Petrobras<br/>web scraping"] --> PRICE["preço por combustível"]
    SILVER --> GOLD["custo por km<br/>km por real<br/>índice de eficiência"]
    PRICE --> GOLD
```

## Notebooks

1. `01_bronze_ingestao.ipynb`: baixa `nehalbirla/vehicle-dataset-from-cardekho` e grava em Volume Delta.
2. `02_silver_tratamento.ipynb`: limpa consumo, remove CNG/LPG, traduz Petrol e agrega média.
3. `03_gold_enriquecimento.ipynb`: faz scraping de preços e calcula indicadores de custo/eficiência.

## Executar

Importe os notebooks em um workspace Databricks com:

- acesso ao KaggleHub e à internet;
- pandas, requests, BeautifulSoup e kagglehub;
- Volume `/Volumes/projetos/fuel/veiculos/` existente e gravável;
- sessão Spark.

Execute na ordem numérica.

## Limitações

- caminhos, catálogo e schemas estão fixos no código;
- scraping depende do HTML atual do site e pode quebrar sem aviso;
- preço nacional/estadual precisa de definição e data de referência;
- o dataset de consumo pode misturar unidades e condições de medição;
- não há preservação do bruto da página, timestamp ou proveniência do preço;
- CNG e LPG são descartados sem relatório;
- a escrita usa overwrite e não mantém histórico;
- não há reconciliação, testes, CI ou outputs versionados.

Não use os resultados para decisão financeira sem validar fonte, unidade, região e data dos preços.

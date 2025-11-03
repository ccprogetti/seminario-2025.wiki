# Ambiente Google Colab
`https://colab.research.google.com/`

## Creare un nuovo notebook con AI Gemini
`File -> new notebook in drive`

**Prompt 1:**

`Visualizza in tabella il file csv https://datasets-documentation.s3.eu-west-3.amazonaws.com/1brc/stations.csv`
`Aggiungi una cella che spiega cosa hai fatto`
`La cella deve essere all'inizio`
`Usa gli header e il separatore «,»`


**Prompt 2:**
`filtra la stazione di Rome`


# Query finale per verifica delle performance
`
SELECT city,
	min(temperature),
	avg(temperature),
	max(temperature)
FROM weather
GROUP BY city
ORDER BY city ASC
`
# Esempi notebook python

* [Notebook per creare la tabella con i dati (seminario.ipynb)](https://colab.research.google.com/drive/1-FjwDyx6MxDDUBEG6AMt2m7UO8-e8Msp)
* [Notebook per generare 1 bilion records (generate-1bln-records.ipynb)](https://colab.research.google.com/drive/1bBcEOORecF-2Bh-iMR_WE6MFZFd2uGRX?usp=copy)

# Clickhouse
## Registrazione 
Per utilizzare il servizio cloud è necessario registrarsi con account google.
[Clickhouse Cloud](https://clickhouse.com/ai) -> "Start Free Trial"

* Codice per generare 1 miliardo di record con la query finale

`-- table with memory engine are always empty`
`-- Using Memory engine instead of MergeTree`
`DROP TABLE IF EXISTS weather;`

`CREATE TABLE weather`
`(`
    ``city` String,`
    ``temperature` Decimal(8, 1)`
`)`
`ORDER BY city;`

`INSERT INTO weather`
`WITH (`
    `SELECT groupArray((station, avg)) FROM s3('https://datasets-documentation.s3.eu-west-3.amazonaws.com/1brc/stations.csv')`
`) AS averages`
`SELECT`
    `averages[floor(randUniform(1, length(averages)))::Int64].1 as city,`
    `round(averages[floor(randUniform(1, length(averages)))::Int64].2 + (10 * SQRT(-2 * LOG(randCanonical(1))) * COS(2 * PI() * randCanonical(2))), 2) as temperature`
`FROM numbers(1_000_000_000)`
`SETTINGS format_custom_field_delimiter=';', format_custom_escaping_rule='Raw';`

`SELECT`
    `city,`
    `min(temperature),`
    `avg(temperature),`
    `max(temperature)`
`FROM weather`
`GROUP BY city`
`ORDER BY city ASC;`


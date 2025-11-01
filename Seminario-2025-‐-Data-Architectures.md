# Ambiente Google Colab
`https://colab.research.google.com/`

## Creare un nuovo notebook con AI Gemini
`File -> new notebook in drive`

**Prompt:**

`Visualizza in tabella il file csv https://datasets-documentation.s3.eu-west-3.amazonaws.com/1brc/stations.csv`
`Aggiungi una cella che spiega cosa hai fatto`
`La cella deve essere all'inizio`
`Usa gli header e il separatore «,»`
Run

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
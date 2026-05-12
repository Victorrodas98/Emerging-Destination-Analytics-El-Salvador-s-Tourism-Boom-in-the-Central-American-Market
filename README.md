# Emerging Destination Analytics: Il boom del turismo in El Salvador

## Obiettivo del progetto

Questo progetto analizza la crescita del turismo in El Salvador dal 2018 al 2025 per i principali indicatori CORSATUR, con particolare attenzione alla ripresa post-COVID-19 e al posizionamento del Paese nel mercato turistico centroamericano.

L’analisi utilizza dati ufficiali del Ministerio de Turismo (MITUR/CORSATUR) per descrivere l’andamento di visitatori, turisti ed escursionisti, integrandoli con indicatori regionali SICA/SITCA e con la serie storica di arrivi turistici internazionali pubblicata da OWID.

L’obiettivo è costruire una lettura chiara e documentata dell’evoluzione recente del turismo salvadoregno, distinguendo correttamente tra fonti nazionali, confronti regionali e dati internazionali.

## Domande di analisi

- Come si sono evoluti gli arrivi di visitatori, turisti ed escursionisti in El Salvador tra il 2018 e il 2025?
- In che misura il Paese ha recuperato e superato i livelli pre‑pandemia del 2019?  
- Quali sono i principali mercati di origine dei turisti (2022‑2025) e quanto contribuiscono gli Stati Uniti rispetto ai Paesi vicini?
- Come sono cambiate le modalità di ingresso (aereo vs. terrestre) dopo la pandemia?  
- Qual è l’andamento delle entrate turistiche, della spesa media giornaliera e della durata media della permanenza?  
- Come si collocano gli indicatori di El Salvador rispetto agli altri Paesi SICA (arrivi di viaggiatori, spesa media, permanenza e occupazione alberghiera)?  
- Come si inserisce la performance di El Salvador nel contesto più ampio degli arrivi turistici internazionali pubblicati da OWID?

## Fonti dati

1. **CORSATUR/MITUR** – Dati ufficiali salvadoregni sul turismo receptor: visitatori, turisti, escursionisti, entrate, spesa media, permanenza media, mercati di origine, modalità di ingresso e occupazione alberghiera.  
2. **SICA/SITCA** – Indicatori regionali manualmente estratti da dashboard Power BI: arrivi di viaggiatori, spesa media giornaliera, durata media della permanenza e tasso di occupazione alberghiera per i Paesi membri.  
3. **Our World in Data (OWID)** – Serie storica di arrivi di turisti internazionali per i Paesi SICA, utilizzata come confronto aggiuntivo.  
4. **source_log.csv** – File di log che documenta l’origine, il metodo di estrazione e lo status dei dati utilizzati.

## Metodologia

L’analisi segue questi passaggi:

1. **Ispezione e validazione dei dati** – Ogni file CSV è caricato con `pandas` e controllato per struttura, colonne, dimensioni e valori mancanti. Per CORSATUR si verifica che vi siano tre righe per anno nelle tabelle receptor e spending, che i mercati di origine contengano dieci righe per anno, che le percentuali delle modalità di ingresso sommino a 100 % e che l’occupazione alberghiera comprenda la voce “Global”. Le tabelle SICA vengono controllate per l’anno (2019, 2023 e 2024) e per la presenza di indicatori rilevanti.  
2. **Preparazione dati** – I dataset vengono trasformati in tabelle pivot o formati più analizzabili. Ad esempio, i dati sulle modalità di ingresso sono pivotati per avere una colonna per l’entrata via aerea e una per quella via terra. Tutti i dataset puliti vengono salvati in `Data/processed/` per garantire la riproducibilità.  
3. **Analisi esplorativa** – Utilizzando `matplotlib`, vengono create visualizzazioni semplici (linee e barre) in italiano che illustrano l’andamento degli arrivi, la ripresa post‑pandemica, l’evoluzione della spesa turistica e delle permanenze, i mercati di origine e le modalità di ingresso.  
4. **Confronti regionali** – Gli indicatori SICA sono utilizzati per confrontare El Salvador con gli altri Paesi membri (Belize, Costa Rica, Guatemala, Honduras, Nicaragua, Panamá e Repubblica Dominicana). Le definizioni SICA (“travelers”) non sono combinate direttamente con visitatori o turisti CORSATUR, ma analizzate come contesto regionale.  
5. **Confronto internazionale** – La serie OWID viene analizzata dal 2015 al 2024 per visualizzare la performance di El Salvador in un orizzonte temporale più ampio e confrontarla con i partner regionali.  
6. **Sintesi dei risultati** – L’ultima parte riassume i principali risultati e le limitazioni metodologiche dell’analisi.

## Struttura del repository

```
Emerging_Destination_Analytics/
├── .gitignore
├── requirements.txt
├── analysis.ipynb
├── README.md
├── Data/
│   ├── raw/
│   ├── processed/
│   └── source_log.csv
└── outputs/
    └── figures/
```

## Come eseguire il notebook

1. Assicurarsi di avere installato Python ≥ 3.9 con i pacchetti `pandas` e `matplotlib`.  
2. Aprire il file `analysis.ipynb` con un ambiente compatibile con Jupyter (ad esempio VS Code o JupyterLab).
3. Eseguire tutte le celle dall’inizio alla fine. I dataset puliti verranno creati automaticamente in `Data/processed/` se non esistono e i grafici saranno esportati in `outputs/figures/`.  
4. In caso di problemi con la visualizzazione dei grafici, assicurarsi che la variabile di ambiente `ENABLE_MATPLOTLIB_JUPYTER_SERVER` sia impostata su `false` per disattivare l’integrazione automatica.

## Risultati principali

* **Ripresa degli arrivi:** dopo il crollo dovuto alla pandemia nel 2020, El Salvador ha recuperato rapidamente e nel 2025 registra quasi il 195 % dei turisti rispetto al 2019. I visitatori totali superano i 4,1 milioni, trainati da turisti e excursionisti.  
* **Trend delle entrate e spesa media:** le entrate turistiche (receipts) mostrano una ripresa forte, passando da circa 771 milioni USD nel 2020 a oltre 3,6 miliardi di USD nel 2023 e nel 2025; la spesa media giornaliera raggiunge 156 USD nel 2025.  
* **Mercati di origine:** gli Stati Uniti rimangono il mercato principale, seguiti da Guatemala, Honduras e Nicaragua. Nel 2025, gli arrivi dagli USA raggiungono circa 1,28 milioni di turisti.  
* **Modalità di ingresso:** dopo la pandemia la quota di arrivi via terra è diminuita al minimo nel 2021 (circa 33 %) e torna a crescere nel 2025, mentre quella via aerea scende al 44%.  
* **Occupazione alberghiera:** l’occupazione globale degli hotel raddoppia dal 2020 al 2023, attestandosi intorno al 48 % nel 2023‑2024.  
* **Confronto regionale SICA:** nel 2024 la Repubblica Dominicana guida l’area in termini di arrivi di viaggiatori, mentre El Salvador si colloca a metà classifica ma con una spesa media competitiva.  
* **Confronto OWID:** la serie OWID mostra la forte resilienza di El Salvador rispetto ai vicini nella ripresa post‑pandemica e un trend di crescita a lungo termine più marcato rispetto a Belize, Honduras e Nicaragua.

## Limitazioni

* La copertura temporale non è uniforme: CORSATUR arriva al 2025 per gli indicatori principali, l’occupazione alberghiera resta disponibile fino al 2024, e SICA/OWID sono usati come contesto regionale fino al 2024.  
* Le definizioni di **visitatori**, **turisti**, **escursionisti** e **travelers** differiscono tra CORSATUR e SICA; i dati non sono stati aggregati insieme ma analizzati separatamente.  
* La raccolta dei valori SICA è manuale da dashboard Power BI, quindi potrebbero esserci imprecisioni di trascrizione; eventuali righe 2022 sono incomplete e non influenzano la comparazione principale.  
* La serie OWID può utilizzare definizioni diverse da quelle nazionali; i risultati devono essere interpretati come tendenze relative, non come cifre assolute perfettamente allineate.  
* Le visualizzazioni sono generate con `matplotlib` in modalità non interattiva; eventuali problematiche di backend richiedono l’impostazione dell’ambiente.

## Strumenti utilizzati

- **Python** con le librerie `pandas` per la manipolazione dei dati e `matplotlib` per le visualizzazioni;  
- **Jupyter Notebook** per l’analisi interattiva e la narrazione;  
- **Markdown** per la redazione della documentazione;  
- **CSV** come formato di archiviazione dati;  
- **VS Code** per la modifica del codice e del notebook.

## English Summary

**Project scope:** this analysis examines tourism growth in El Salvador between 2018 and 2025 for the main CORSATUR indicators, focusing on post-COVID recovery and regional positioning within the Central American market.
Official statistics from CORSATUR/MITUR are complemented by SICA/SITCA indicators and OWID tourist arrivals.  
**Key findings:** tourist arrivals recover strongly after 2020, surpassing 2019 levels by 2025; tourism receipts and average spending rebound strongly; the United States remains the dominant source market; land entry returns to the pre-pandemic pattern in 2025; hotel occupancy doubles from its pandemic low; El Salvador shows competitive spending levels compared with other SICA countries and robust long‑term growth in the OWID series.  
**Limitations:** data definitions differ across sources (visitors vs. travelers), some values are preliminary, and SICA data are manually extracted from dashboards.  
Overall, the analysis provides a documented view of El Salvador’s recent tourism growth, highlighting both the strength of the post-pandemic recovery and the main methodological limits of comparing national, regional and international tourism indicators.
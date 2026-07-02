# TESI-TRIENNALE

# Ottimizzazione di una microrete a idrogeno verde per una flotta di autobus a celle a combustibile

> Progetto di tesi triennale in Ingegneria Meccanica — Università degli Studi di Salerno (UNISA)

Dimensionamento ottimo, simulazione e digital twin di una microrete **100% rinnovabile** (eolico + fotovoltaico) per la produzione di idrogeno verde destinato a una flotta di **10 autobus a celle a combustibile (FCEB)** sull'Isola d'Elba (Portoferraio).

Il lavoro combina modellazione fisica ed economica, ottimizzazione euristica e sviluppo di un'interfaccia interattiva, traducendo un problema ingegneristico reale in un framework computazionale completo, dal dato grezzo alla decisione di investimento.

---

## Il problema

Elettrificare il trasporto pubblico locale tramite idrogeno verde richiede di rispondere a una domanda progettuale non banale: **quanti pannelli, quante turbine e quale capacità di stoccaggio** servono per alimentare la flotta al minor costo, garantendo la continuità del servizio lungo tutto l'anno?

La difficoltà nasce dall'intreccio di tre fattori: la variabilità oraria delle fonti rinnovabili (8.760 ore di dati), la non-linearità dei componenti elettrochimici e il vincolo di sostenibilità economica dell'investimento. È un problema di ottimizzazione tecnico-economica sotto incertezza.

---

## La soluzione in breve

Il framework si articola in due fasi:

- **Motore di ottimizzazione offline** — un ottimizzatore evolutivo dimensiona i componenti dell'impianto minimizzando il tempo di rientro dell'investimento.
- **Dashboard interattiva + Digital Twin** — un'interfaccia web che espone la configurazione ottima e stima le prestazioni dell'impianto in tempo reale, connettendosi a dati meteo live.

---

## Risultati principali

L'ottimizzazione ha individuato una configurazione d'impianto economicamente sostenibile:

| Indicatore | Valore |
|---|---|
| **Simple Payback Period (SPB)** | ~4,0 anni |
| **Pannelli fotovoltaici** | ~3.900 |
| **Turbine eoliche** | ~82 |
| **Serbatoio di idrogeno** | ~3.500 kg |
| **Total Cost of Ownership (TCO)** | ~3,63 M€ |
| **LCOH (Levelized Cost of Hydrogen)** | ~4,24 €/kg |

La robustezza dell'ottimo è stata verificata su 10 seed indipendenti, quantificando la stabilità della soluzione rispetto alla casualità dell'algoritmo.

<!-- 
SCREENSHOT — inserisci qui le immagini della dashboard.
Per aggiungerle: carica i file .png nella cartella del repository (es. /img)
e richiamali così:

![Configurazione ottima dell'impianto](img/dashboard_config.png)
![Analisi economica e confronto TCO](img/dashboard_economia.png)
![Digital Twin — stima in tempo reale](img/digital_twin.png)

Suggerimento: 2-3 screenshot ben scelti valgono più di qualsiasi descrizione.
-->

---

## Approccio tecnico

**Ottimizzazione.** Il dimensionamento impiega un algoritmo di **Differential Evolution** (ottimizzatore evolutivo). La scelta è motivata: le non-linearità della curva di efficienza dell'elettrolizzatore e la presenza di variabili discrete (numero di pannelli e turbine) introducono discontinuità che fanno fallire strutturalmente un ottimizzatore a gradiente, destinato a restare intrappolato in minimi locali. I vincoli operativi (livelli minimo e massimo del serbatoio, ciclicità annuale del sistema) sono gestiti tramite un **metodo delle penalità** a più termini, che trasforma i vincoli rigidi in una banda di funzionamento ammissibile.

**Modellazione fisica.** L'impianto è simulato ora per ora sull'intero anno. Il modello dell'elettrolizzatore **PEM** non usa un'efficienza fissa ma interpola dati sperimentali; una logica di gestione dell'energia (EMS) devia il surplus in una batteria tampone quando la potenza rinnovabile scende sotto la soglia di accensione, evitando lo spreco di energia. La produzione fotovoltaica è modellata con proiezione della radiazione sul piano inclinato e derating termico delle celle.

**Valutazione economica.** Il framework calcola LCOH e TCO su orizzonte pluriennale, confrontando lo scenario a idrogeno con le alternative Diesel ed elettrico a batteria, e stima il Net Present Value dell'investimento attualizzando i flussi di cassa.

**Performance.** I cicli di calcolo orari (8.760 passi) sono compilati Just-In-Time, riducendo a frazioni di secondo la valutazione di migliaia di scenari durante l'ottimizzazione.

**Digital Twin.** Una seconda interfaccia si connette a un'**API meteo** per stimare in tempo reale la produzione dell'impianto nelle condizioni attuali e proiettarla fino a 14 giorni, uno strumento pensato per la pianificazione operativa dei rifornimenti.

---

## Stack tecnologico

**Linguaggio:** Python

**Librerie principali:** SciPy (ottimizzazione), NumPy & Pandas (calcolo numerico e serie temporali), Numba (compilazione JIT), pvlib (modellazione solare), Streamlit (dashboard web), Matplotlib & Seaborn (visualizzazione).

**Metodi:** ottimizzazione euristica, modellazione elettrochimica, analisi tecnico-economica, gestione di serie temporali orarie, integrazione API.

---

## Contesto e crediti

Lavoro di tesi svolto presso l'Università degli Studi di Salerno, sotto la supervisione del relatore Prof. Marco Sorrentino e con la collaborazione dell'Ing. Giovanni Bove. Il modello si ispira alla metodologia presentata in Bove et al., *SAE International Journal of Electrified Vehicles* (2026).

> **Nota:** questo repository presenta una descrizione del progetto a scopo di portfolio. Il codice sorgente non è pubblico in quanto legato ad attività di ricerca del gruppo.

---

📫 **Francesco Ruggiero** — [LinkedIn](https://linkedin.com/in/francesco-ruggiero-ing)

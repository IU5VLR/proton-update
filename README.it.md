[English](README.md) · **Italiano** · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [中文](README.zh.md)

# PROTON

**Una stazione FT8, FT4 e JTTY completa per Windows: ricevitore, trasmettitore, operatore automatico, logbook e comando dal telefono in un solo programma.**

by IU5VLR · Gabriele Ciampalini

**[⬇ Scarica](https://github.com/IU5VLR/proton-update/releases/latest)** · gratis per 30 giorni

[![PROTON](docs/img/cover.it.jpg)](https://iu5vlr.github.io/proton-update/?lang=it)

![PROTON](docs/img/radio.png)

*La schermata Radio (interfaccia in inglese). Le stazioni vengono da registrazioni pubbliche di prova.*

## Che cos'è PROTON

PROTON è un programma per radioamatori con licenza. Colleghi il ricetrasmettitore al PC con il suo cavo USB e PROTON fa tutto quello che serve a una stazione per i modi digitali: ascolta la banda, decodifica i segnali, trasmette le tue risposte, sintonizza la radio e scrive il log.

Non ha bisogno di nessun altro programma per i modi digitali: decoder e trasmettitore sono suoi.

## Che cosa fa, in pratica

- **Decodifica FT8 e FT4** con il suo ricevitore e mostra ogni stazione con bandiera, paese, distanza e direzione.
- **Fa il QSO al posto tuo, se vuoi.** In AUTO sceglie chi chiamare, porta a termine il collegamento e lo registra. In MANUALE clicchi tu e lui ti segue, come nei programmi che già conosci.
- **Ti dice chi conviene chiamare.** La schermata Classifica ordina le stazioni di ogni periodo: prima i paesi nuovi e gli altri continenti, e chi ti sta chiamando sempre in cima.
- **Ti mostra dove ti stanno sentendo**, dal vivo su una mappa, dai rapporti di ricezione pubblici.
- **Non perde chi ti chiama.** Chi arriva mentre sei in QSO resta in coda e riceve risposta subito dopo.
- **Comanda la radio da solo**: trova la porta, imposta banda, modo e frequenza, legge potenza e ROS.
- **Tiene il log**: esportazione ADIF ed Excel, con eQSL, logbook di QRZ.com e spot sul DX cluster inviati appena il QSO è registrato.
- **Funziona dal telefono.** Inquadri un QR e comandi la stazione da ovunque, anche in 4G e 5G, con l'audio della radio. Sul telefono non si installa niente.
- **JTTY**, il nuovo modo a testo libero, con la registrazione dei QSO.
- **Nove lingue**: italiano, inglese, tedesco, spagnolo, francese, portoghese, russo, giapponese, cinese.

## Sa chi ti risponderà.

Ogni 15 secondi PROTON guarda ogni stazione che sente e stima la probabilità che il QSO si chiuda davvero dalla tua stazione, oggi, su questa banda. Poi pesa quanto quel collegamento vale per te.

- **In AUTO è il tuo operatore.** Chiama, risponde, chiude e registra da solo. Dà la precedenza a chi chiama da un altro continente, mette in coda chi arriva durante un QSO e smette di insistere quando nessuno risponde.
- **In Classifica comandi tu.** Le stesse previsioni diventano una lista ordinata, con la probabilità di risposta accanto a ogni nominativo. Scegli con un clic, e PROTON non prende mai il comando.
- **Ti dice perché.** Ogni suggerimento arriva con le sue ragioni in parole semplici: ha appena finito un QSO, nessun altro lo chiama, paese nuovo.

**Quando PROTON dice un numero, succede quello.** Verificato su 525.742 casi di regioni e giorni che non aveva mai visto.

| PROTON dice | 20 % | 40 % | 60 % | 80 % |
|---|:---:|:---:|:---:|:---:|
| È successo | **20 %** | **38 %** | **57 %** | **77 %** |

**Due stazioni chiamano, una riceve risposta.** PROTON indovina quale 81 volte su 100. Provato su 67.419 chiamate che non aveva mai visto.

![Ranking](docs/img/ranking.png)

*La schermata Classifica: chi chiamare adesso, con la probabilità di risposta (interfaccia in inglese).*

## Misurato, non promesso

Abbiamo fatto girare PROTON e i due programmi FT8 più diffusi sulle stesse registrazioni. **A** è il più usato, **B** l'alternativa più conosciuta. Tutti e due erano regolati sulla decodifica più sensibile.

### 1. Registrazioni di banda vera

62 periodi da 15 secondi di una raccolta pubblica di prova per FT8, 38 dei quali da una banda dei 20 m affollata.

| | Messaggi decodificati | Vantaggio di PROTON |
|---|---:|---:|
| PROTON, ogni periodo per conto suo | **1.836** | |
| Programma B | 1.645 | **+12 %** |
| Programma A | 1.460 | **+26 %** |
| PROTON come lo usi tu (ricorda i periodi precedenti) | **2.038** | **+24 %** su B · **+40 %** su A |

Dei messaggi decodificati da A, a PROTON ne è sfuggito l'1,3 %. Di quelli decodificati da B, il 3,0 %.

### 2. Segnali deboli, con verità nota

600 segnali generati a livelli esatti nel rumore bianco, 60 per ogni livello.

![sensitivity](docs/img/sensitivity.png)

| Livello del segnale | PROTON | A | B |
|---|:---:|:---:|:---:|
| −21 dB | **59 / 60** | 30 / 60 | 3 / 60 |
| −22 dB | **50 / 60** | 2 / 60 | 0 / 60 |
| −23 dB | **32 / 60** | 0 / 60 | 0 / 60 |
| −24 dB | **16 / 60** | 0 / 60 | 0 / 60 |
| Metà dei segnali decodificata a | **−23 dB** | −21 dB | −20 dB |

### 3. Banda affollata, con verità nota

1.200 segnali generati, 40 per periodo, da molto deboli a molto forti.

| | PROTON | A | B |
|---|:---:|:---:|:---:|
| Tutti i segnali | **95,9 %** | 85,6 % | 83,6 % |
| Segnali deboli (sotto −15 dB) | **86 %** | 56 % | 46 % |

### Che cosa significa per te

PROTON decodifica segnali **2 dB più deboli di A e 3 dB più deboli di B**. Per farsi decodificare dagli altri programmi, la stessa stazione dovrebbe avere circa il 60 % di potenza in più (A) o il doppio della potenza (B). Vale per la ricezione: non cambia quanto lontano arriva il tuo segnale.

### Come abbiamo misurato, e i limiti

- Gli altri programmi sono stati usati così come vengono distribuiti, senza modifiche, nelle versioni incluse in Ubuntu 24.04 LTS (dicembre 2026). Versioni più recenti possono comportarsi diversamente.
- I segnali generati sono messaggi standard nel rumore gaussiano, con il rapporto segnale/rumore riferito a 2500 Hz come d'uso. Le bande vere hanno anche evanescenza e interferenze: per questo mostriamo tutti e due i tipi di prova.
- I tuoi risultati dipendono dalla tua antenna, dal tuo rumore e dalla propagazione. Il mese gratuito serve a questo.

## Il nostro trasmettitore funziona meglio.

Decodificare di più è metà del lavoro. L'altra metà è far passare la tua chiamata quando in dieci chiamano la stessa stazione. PROTON gestisce la trasmissione al posto tuo.

- **Prenota la chiamata.** Con Prenota la tua chiamata aspetta mentre la stazione è occupata e parte appena può ascoltarti.
- **Segnale pulito, in automatico.** PROTON tiene sotto controllo il livello audio perché l'ALC resti dove deve, e mostra potenza e ROS mentre trasmetti.
- **Non spreca un periodo.** Le risposte partono nel periodo subito dopo, e quando un QSO finisce chi ti chiamava sta già ricevendo risposta.

| | risposte ogni 100 chiamate | |
|---|:---:|:---:|
| PROTON | **17** | |
| Programma B, impostazioni predefinite | 10 | **+70 %** |
| Programma A, impostazioni predefinite | 15 | **+13 %** |

Calcolato dalle percentuali di risposta misurate su 172.596 chiamate vere fatte da 13.434 stazioni, nello stesso periodo e a parità di segnale. Gli altri due programmi sono con le impostazioni di trasmissione predefinite.

## Costruito come un sistema di controllo

- **Nucleo scritto in Rust**: velocità nativa, niente da installare a parte, memoria sicura. La finestra usa tecnologia web, così PC, tablet e telefono hanno la stessa interfaccia.
- **Un progetto preso dai sistemi in tempo reale usati nelle auto e negli impianti industriali**: tanti piccoli processi, ognuno con un solo compito, che si parlano solo con messaggi controllati. Se uno si ferma viene riavviato da solo e gli altri continuano a lavorare.
- **Un guardiano sopra tutto**, con una regola: nel dubbio, il trasmettitore è spento. Ogni trasmissione ha una scadenza, e se il programma muore la radio torna in ricezione.
- **Chiudi la finestra e si ferma tutto** in meno di un secondo (0,6 s misurati).
- **Protezione del trasmettitore**: un limite regolabile ai minuti di trasmissione per ora.
- **Collegamento remoto cifrato** da capo a capo, diretto fra telefono e stazione.
- **Più di 800 controlli automatici** prima di ogni versione.
- **Nessun codice preso da altri programmi**: il decoder è stato scritto da zero. Le licenze delle parti di terzi sono elencate nel pacchetto.

![Dashboard](docs/img/dashboard.png)

*La Dashboard: il QSO in corso e la mappa di dove ti sentono.*

<img src="docs/img/phone.png" width="300" alt="PROTON on a phone">

*La stessa stazione sul telefono.*

## Provalo gratis per 30 giorni

1. [Scarica l'installatore](https://github.com/IU5VLR/proton-update/releases/latest) e avvialo.
2. Collega la radio con il suo cavo USB.
3. Scrivi nominativo e locatore. PROTON trova la radio da solo.

È la versione completa: nessuna carta di pagamento, nessuna registrazione. Durante la beta pubblica anche il codice di licenza dopo i 30 giorni è gratuito: chiedilo a IU5VLR.

### Che cosa serve

- Windows 10 o 11 a 64 bit.
- Un ricetrasmettitore Icom (CI-V) o Yaesu (CAT) con USB. PROTON è sviluppato e provato in aria con un Icom IC-7300.
- Internet solo per le mappe, i rapporti di ricezione e il collegamento dal telefono.

---

PROTON è una beta pubblica, non commerciale, fornita senza alcuna garanzia. Ogni copia è personale e non può essere ridistribuita. La trasmissione è responsabilità dell'operatore titolare di licenza: segui le regole del tuo paese, comprese quelle sul funzionamento automatico.

© 2026 IU5VLR · Gabriele Ciampalini

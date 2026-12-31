# Napoli Folks — sito (napolifolks.com)

## Regola principale: non inventare nulla

Non scrivere descrizioni del progetto, nomi di gruppi, luoghi, tradizioni,
strumenti, attrezzature, date o testi che Bruno non abbia fornito.
Vale anche per sottotitoli, slogan, didascalie, testi alternativi e meta description.

Dove manca un'informazione:
- metti un segnaposto tra parentesi quadre, per esempio `[descrizione del progetto]`;
- nelle pagine usa il componente `<Segnaposto>` (`src/components/Segnaposto.astro`),
  che lo rende ben visibile nell'anteprima;
- chiedi il dato a Bruno.

Gruppo e luogo di una sessione **non si deducono dal titolo del video**:
si inseriscono solo dopo la conferma di Bruno.

## Cosa sappiamo (solo questo)

- Napoli Folks registra gruppi folk in esterna.
- I video sono registrati tutti a Napoli: è il punto comune del progetto. Si registrano gli
  artisti che si trovano a passare per Napoli; raramente fuori città (è successo a Sessa Aurunca).
- Squadra (pagina "Chi siamo"): Marcello Squillante, direzione artistica; Luca Lanzano,
  filmmaker; Bruno Belardi, fonico. Bio brevi in `about.astro` (mestiere + attività
  principale, niente premi: scelta di Bruno). Una persona per riga: foto piccola a sinistra,
  bio a destra (anche su telefono). Foto: da ricevere.
- Instagram: https://www.instagram.com/napoli_folks_live/
- YouTube: https://www.youtube.com/@napolifolkslive (ID canale `UCgBHZocloDLg_bqVOI0iddA`).
- Email: napolifolks@gmail.com
- Tutti i video e i materiali stanno su Instagram e YouTube.

## Lingua

Il sito è in **inglese** (testi, menu, indirizzi delle pagine, segnaposti): all'apertura si vede
sempre l'inglese. C'è la **traduzione italiana** sotto `/it/`, con gli stessi indirizzi
(`/it/about/`, `/it/sessions/NN/`…). Nella barra in alto una bandierina porta alla stessa pagina
nell'altra lingua (bandiera italiana sul sito inglese, britannica su quello italiano).
Questo file e i commenti nel codice restano in italiano.
Pagine: `/` (tutti i video), `/sessions/NN/`, `/map/`, `/about/`, `/suggest/`, `/privacy/`.
Come è fatto: le pagine vere stanno in `src/pagine/` e ricevono la lingua `l`; i file in
`src/pages/` (inglese) e `src/pages/it/` (italiano) le pubblicano. Testi comuni (menu, pulsanti)
in `src/i18n.ts`; testi di una sola pagina in cima al suo file in `src/pagine/`.
Ogni testo nuovo va scritto in entrambe le lingue.
La pagina archivio `/sessions/` è stata tolta: i video sono già tutti in home. La sezione Artists è stata tolta per ora (i dati dei gruppi restano in
`src/content/gruppi/`, pronti se si rimette). Nell'interfaccia i "gruppi" si chiamano "Artists".
Ruoli in About: Art Director, Filmmaker, Sound Engineer (decisi con Bruno: non usare
le diciture dei titoli di coda dei video né quelle di Instagram/YouTube).

## Tecnica

- Astro, sito statico. Pubblicazione su Cloudflare Workers (solo file statici): build `npm run build`,
  cartella `dist`, configurazione in `wrangler.jsonc`. Non togliere quel file: senza, Cloudflare aggiunge
  da solo il suo adattatore per Astro e la pubblicazione fallisce.
- Contenuti in `src/content` (schema in `src/content.config.ts`):
  - `sessioni/NN.md`: un file per sessione (video). Titolo, ID, durata, data e descrizione
    vengono solo da YouTube; `gruppo` e `luogo` restano `null` finché Bruno non li conferma.
  - `gruppi/<slug>.md`: un file per gruppo, solo con dati forniti da Bruno.
  - `luoghi.json`: elenco dei luoghi con `id` e `nome`.
- Video YouTube: si caricano solo al clic, da `www.youtube-nocookie.com`
  (`src/components/VideoYouTube.astro`). Le miniature sono salvate in `public/miniature/`,
  così il sito non contatta Google prima del clic.
- Font installati localmente con @fontsource: DM Serif Display (titoli e numeri) e DM Sans (menu, dettagli e testo).
- Un solo colore d'accento: variabile `--accento` in `src/styles/global.css`.
- Dati fissi del sito (email, link social) in `src/config.ts`. Icone social in `src/components/Icona.astro`.
- Deve funzionare bene da telefono: verifica sempre a 360–400 px di larghezza.

## Importare i video

`npm run importa-youtube` legge il feed RSS pubblico del canale e:
- completa `dataPubblicazione` e `descrizione` dove sono ancora `null`;
- crea una bozza per ogni video nuovo, con gruppo e luogo da definire.
Il feed contiene solo gli ultimi 15 video; la durata non è nel feed e va completata a parte.
Dietro un proxy (es. ambiente cloud) lanciare con `NODE_USE_ENV_PROXY=1`.
Descrizioni: `descrizioneOriginale` = testo YouTube completo (italiano e inglese insieme),
non mostrato sul sito. `descrizione` = solo inglese, mostrato sul sito: la parte inglese
copiata da YouTube; dove manca, tradotta fedelmente dall'italiano (segnalato nel file).
`descrizioneIt` = solo italiano, mostrato su `/it/`: la parte italiana copiata da YouTube
(senza i titoli di coda); dove manca, tradotta fedelmente dall'inglese (segnalato nel file).
Mai italiano e inglese nella stessa pagina.

Anteprime dei video: il logo Napoli Folks è stampato dentro i video, quindi le
anteprime sono fotogrammi automatici di YouTube (maxres1/2/3) ritagliati per lasciare
fuori il logo. Le scelte (fotogramma e ritaglio) stanno in `src/data/fotogrammi.json`;
`python3 scripts/fotogrammi.py` le applica, salva in `public/miniature/` e aggiorna
`src/data/miniature.json`. Per un video nuovo: aggiungi una voce in `fotogrammi.json`
scegliendo fotogramma e ritaglio guardando dove sta il logo.
(`scripts/ritaglia-miniature.py` resta per le copertine intere senza bande nere.)
Quando arriveranno fotogrammi originali senza logo, sostituiscono questi.

## Grafica

- Sito minimale, centrato sui video ("quadri"): la home contiene solo i video, senza spazi
  tra i riquadri. Da telefono una colonna. Da computer (≥ 900 px): l'ultima uscita a tutta
  larghezza, poi le altre su tre colonne (`src/components/GrigliaSessioni.astro`).
- Col mouse i riquadri piccoli si ingrandiscono davvero (scala 1.35, sopra i vicini),
  crescendo verso l'interno della pagina (origine a sinistra/centro/destra secondo la colonna).
  La crescita è graduale (1,2 s), il ritorno dura 0,7 s; un riquadro nuovo cresce solo
  quando il precedente è tornato normale (script in GrigliaSessioni.astro).
  Resta animato anche con "Riduci movimento" attivo nel sistema: scelta di Bruno.
- Tutti i riquadri hanno lo stesso formato 2,39:1 (`object-fit: cover`, ritaglio al centro).
- Il titolo compare sopra il video scurendolo: al passaggio del mouse, e su telefono
  solo mentre il dito tocca il video (nessuna comparsa automatica scorrendo).
  Su telefono, nello stesso momento, il riquadro si ingrandisce un po' sopra i vicini.
- Nei titoli mostrati non si ripete "Napoli Folks Live #N": restano numero e il resto
  del titolo del video (`titoloBreve` in `src/lib/sessioni.ts`). Il numero si scrive `#1`
  (non `01`); tra artista e brano c'è una lineetta ` – ` al posto della prima virgola.
  Se il titolo non entra in una riga, il brano va a capo intero invece di spezzarsi
  (`src/components/TitoloSessione.astro`, usato in home, pagina del video e pop-up della mappa).
- Logo provvisorio preso dall'immagine del canale YouTube: `public/logo/logo.png`
  (ritagliato e reso trasparente). Va sostituito con il file originale.
- Mappa (`/map/`, voce "Map"/"Mappa" nel menu): frecce dalle città di provenienza degli artisti
  fino a Napoli. Solo gli artisti internazionali (scelta di Bruno). Dati in `src/data/provenienze.json`
  (solo provenienze confermate da Bruno); disegno in `src/components/MappaProvenienze.astro`,
  SVG statico generato in build con d3-geo e i confini Natural Earth (`world-atlas`): niente servizi esterni.
  Linee tratteggiate senza punta (il tratteggio scorre verso Napoli). All'apertura si vedono solo i punti:
  toccando una città la sua linea si disegna fino a Napoli (1,4 s), poi compare il pop-up (prova da far vedere a Bruno). È disegnato tutto il mondo (confini 50m
  semplificati con topojson-simplify, per tenere la pagina leggera): si apre inquadrata sulle città e si
  può rimpicciolire fino al mondo intero e ingrandire fino a 10×. Rotellina, pizzico, doppio clic,
  pulsanti +/− (centrati su Napoli) e trascinamento. Clic su una città: pop-up con miniatura, titolo
  e link alla pagina del video. Per ogni città `allinea` (inizio/fine) tiene il nome dentro lo schermo;
  `destra` mette il nome di fianco al punto (luoghi vicini a Napoli, es. Serbia).
  Dove la città non è certa si scrive solo il paese confermato da Bruno e il punto è indicativo:
  #9 Serbia, #10 Tibet (genitori rifugiati; lui è nato a Dharamsala, India), #11 Brasile (Pazsarinha:
  le fonti concordano solo sull'infanzia nell'entroterra di Bahia, dove sta il punto).

## Lavoro

- Lavora su un ramo, apri una pull request, scrivi nella PR cosa controllare nell'anteprima.
- Prima di aprire la PR: `npm run build` deve passare.

## Versione di Node

Astro 7 richiede Node >= 22.23.4. Il file `.nvmrc` indica Node 24 (Cloudflare Pages lo legge in automatico).

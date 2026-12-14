# 🎬 Video Studio

App web per **unire due o più file video** in un unico MP4 — e per **dividere
un video** nel punto che scegli — **direttamente nel browser**. Nessuna
installazione, nessun server: i video vengono elaborati sul tuo dispositivo
grazie a **[ffmpeg.wasm](https://ffmpegwasm.netlify.app/)**.

> 🔒 **Privacy:** i video **non vengono mai caricati online** — restano sul tuo
> dispositivo e l'elaborazione avviene interamente nel browser.

## Caratteristiche

- Selezione di **2 o più video** (clic o trascinamento).
- **Miniature e durata** di ogni clip, con totale complessivo dell'elenco.
- **Riordino** dei file prima dell'unione: **trascinali** nella posizione
  desiderata oppure usa le frecce su/giù; rimozione singola o svuota tutto.
- **Taglio dei video (✂️):** carica un video, premi le forbici e indica il
  **minuto e secondo** del taglio (o metti in pausa il player nel punto giusto
  e premi *"Usa il punto attuale"*): il video viene **diviso in due parti**.
  Ogni parte può essere ritagliata di nuovo, riordinata, unita alle altre o
  **salvata da sola** col pulsante 💾.
- **Copertina** opzionale: un'immagine mostrata per N secondi all'inizio del
  video finale.
- **Transizioni** tra un clip e l'altro (copertina compresa): dissolvenza
  incrociata, dissolvenza al nero o al bianco, scorrimento, tendina, cerchio,
  zoom — con durata regolabile; l'audio sfuma insieme al video. Se un clip è
  troppo corto, la transizione viene accorciata automaticamente.
- **Apertura e chiusura dal nero**: il filmato parte dal nero e finisce al
  nero, con audio in dissolvenza — l'effetto classico da proiezione.
- **Unione intelligente:**
  - se i video hanno **stesso formato/risoluzione** vengono uniti senza
    riconversione (veloce e senza perdita di qualità);
  - se hanno **formati o risoluzioni diversi**, vengono riconvertiti in un MP4
    standard (H.264/AAC), adattando le dimensioni a un formato comune e
    aggiungendo una traccia audio silenziosa dove manca.
- **Avanzamento dettagliato** durante l'elaborazione: passaggi (motore, caricamento,
  analisi, elaborazione, anteprima), barra con percentuale, minuti di video già
  elaborati, **tempo rimanente stimato** e orario di fine previsto, tempo trascorso.
  La percentuale appare anche nel titolo della scheda del browser (con "✓ Pronto"
  a fine lavoro), e "Dettagli tecnici" mostra in diretta i messaggi del motore video.
  Se provi a chiudere la scheda durante un'elaborazione, il browser chiede conferma.
- **Anteprima del risultato** direttamente nella pagina: guarda il video unito
  prima di decidere se salvarlo o scartarlo.
- **Nome del file personalizzabile** al salvataggio, con dialogo
  **"Salva con nome"** su Chrome/Edge (sugli altri browser il file viene
  scaricato nella cartella Download).
- **Tema chiaro/scuro** automatico in base alle preferenze di sistema.

## Come si usa

L'app è un **unico file HTML** (`docs/index.html`): non serve installare nulla.

### Opzione 1 — Apri il file in locale
Fai doppio clic su `docs/index.html` (o aprilo dal browser). Serve una
connessione a internet **solo al primo utilizzo**, per scaricare il motore
ffmpeg.wasm.

### Opzione 2 — Pubblicala online gratis (GitHub Pages)
1. Vai in **Settings → Pages** del repository.
2. In *Build and deployment*, scegli **Deploy from a branch**.
3. Seleziona il branch `main` e la cartella **`/docs`**, poi salva.
4. Dopo qualche istante l'app sarà raggiungibile all'URL indicato da GitHub.

Poi:
1. Clicca sull'area tratteggiata (o trascina i video) per aggiungere i file.
2. Riordina i file trascinandoli (o con le frecce ▲ ▼); taglia i video con ✂️
   se serve; aggiungi una copertina, scegli una transizione e, se vuoi,
   l'apertura e chiusura dal nero.
3. Clicca **"Unisci"**, guarda l'anteprima del risultato, scegli il nome del
   file e premi **"Salva"** — oppure salva una singola parte con 💾.

## Note e limiti

- L'elaborazione avviene **nel browser**: è adatta a video **piccoli/brevi**.
  File molto grandi o lunghi possono essere lenti o esaurire la memoria della
  scheda del browser.
- Formati supportati in ingresso: i più comuni (MP4, MOV, MKV, WEBM, AVI, …).
  L'uscita è sempre MP4.
- Consigliati i browser basati su Chromium (Chrome, Edge) per il dialogo di
  salvataggio "Salva con nome".

## Struttura del progetto

```
.
├── docs/
│   └── index.html   # L'intera app (HTML + CSS + JS) in un unico file
└── README.md
```

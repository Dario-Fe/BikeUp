Specifica Tecnica: indoor-voice-coach (PWA)

1\. Obiettivo e Vincoli Architetturali



&#x20;   Scopo: WebApp PWA mobile-first (target principale: Android Chrome) che guida una sessione di ciclismo indoor tramite cronometro anti-drift, sintesi vocale in italiano (it-IT) e feedback sonori sintetizzati.



&#x20;   Stack: HTML5, CSS3, Vanilla JavaScript (ES6+), zero dipendenze esterne (no framework, no bundler, no librerie NPM, no asset audio esterni).



&#x20;   Hosting \& PWA: Deploy statico su Netlify da repository GitHub (HTTPS nativo). Installabile su Android tramite manifest.json e sw.js (Service Worker per cache offline dell'app e dei workout).



2\. Struttura del Repository GitHub

Plaintext



/

├── index.html          # UI mobile-first + logica player/timer/parser/TTS

├── manifest.json       # Configurazione PWA (display: standalone, orientation: portrait)

├── sw.js               # Service Worker (cache-first per shell app, network-first con fallback per .md)

├── icon-192.png        # Icona PWA (o SVG inline nel manifest se preferito per zero asset)

└── workouts/

&#x20;   ├── index.json      # Indice dei piani disponibili per popolare il menu a tendina

&#x20;   ├── agilita-40.md   # Piano di default (variazioni di cadenza 40 min)

&#x20;   └── scarico-30.md   # Piano recupero attivo 30 min



(Nota architetturale: sui siti statici come Netlify non esiste directory listing automatico; workouts/index.json risolve il caricamento del <select> in modo deterministico e offline-friendly, con in più un <input type="file" accept=".md"> opzionale per caricare file locali al volo).

3\. Schema Dati: workouts/index.json e File .md



workouts/index.json:

JSON



\[

&#x20; { "id": "agilita-40", "title": "Rulli Agilità 40 Minuti", "file": "workouts/agilita-40.md" },

&#x20; { "id": "scarico-30", "title": "Scarico Attivo 30 Minuti", "file": "workouts/scarico-30.md" }

]



Sintassi dei file .md (es. workouts/agilita-40.md):

Supporto a step sequenziali e blocchi ripetuti (xN) per evitare duplicazioni:

Markdown



\# Rulli Agilità 40 Minuti



\- 08:00 | Riscaldamento | Resistenza minima, cadenza 80-85 RPM

\- 02:00 | Piramide 1 | Porta la cadenza a 90 RPM

\- 02:00 | Piramide 2 | Sali a 95 RPM, pedalata rotonda

\- 02:00 | Piramide 3 | Picco a 100 RPM, zero forza sui pedali

\- 02:00 | Piramide 4 | Scendi a 95 RPM

\- 02:00 | Piramide 5 | Torna a 85 RPM

\- 02:00 | Pausa attiva | Rapporto leggero, 10 secondi in piedi a metà blocco



\## x3

\- 03:00 | Ritmo costante | 85 RPM, catena in tiro

\- 01:00 | Rilancio agile | 95-98 RPM, agilità pura

\## end



\- 06:00 | Defaticamento | Scala un rapporto ogni 90 secondi fino a 75 RPM



Regole del Parser JS:



&#x20;   Ignora righe vuote e commenti.



&#x20;   # Titolo: estrae il nome del workout.



&#x20;   - MM:SS | Titolo | Istruzione vocale: converte MM:SS in secondi totali e crea un oggetto step { durationSec, title, cue }.



&#x20;   ## xN ... ## end: espande in sequenza gli step racchiusi per N volte, aggiungendo automaticamente il contatore al titolo (es. "Ritmo costante (1/3)").



4\. Motore Temporale, Audio e Wake Lock



&#x20;   Cronometro Anti-Drift:



&#x20;       Tick UI ogni 200ms via setInterval o requestAnimationFrame.



&#x20;       Calcolo del tempo reale tramite delta su performance.now() (gestendo correttamente pause() ed evitando slittamenti se il thread rallenta).



&#x20;       Tracciamento sia del tempo rimanente dello step corrente sia del tempo totale trascorso / rimanente dell'intera sessione.



&#x20;   Sintesi Vocale (window.speechSynthesis):



&#x20;       Lingua: it-IT, rate: 1.05.



&#x20;       Gestione asincrona di getVoices() tramite onvoiceschanged con normalizzazione lang.replace('\_', '-').toLowerCase().startsWith('it').



&#x20;       Chiamare sempre speechSynthesis.cancel() prima di ogni nuovo speak() per evitare accodamenti su Android.



&#x20;       All'ingresso di ogni step pronuncia: "<Titolo>. <Istruzione vocale>".



&#x20;       A metà step (opzionale, solo per step con durationSec >= 120): annuncia "Metà blocco, <Titolo>".



&#x20;       A fine sessione: "Allenamento completato. Ottimo lavoro.".



&#x20;   Beep di Pre-Avviso (AudioContext):



&#x20;       Nessun file .mp3. Oscillatore sintetizzato (sine o triangle, 880Hz, durata 120ms) negli ultimi 3 secondi di ogni step (3, 2, 1 con tono più acuto sul cambio step) per preparare la variazione di cadenza prima della voce.



&#x20;       Sblocco esplicito di AudioContext.resume() e speechSynthesis sul primo evento click dell'utente (Avvia o Test Audio).



&#x20;   Schermo Sempre Acceso (Screen Wake Lock API):



&#x20;       Richiesta navigator.wakeLock.request('screen') allo stato RUNNING; rilascio su PAUSED o COMPLETED; ri-acquisizione automatica su evento visibilitychange quando la pagina torna visibile.



5\. Interfaccia Utente (Mobile-First, Uso in Sella)



&#x20;   Tema: Dark mode ad alto contrasto (sfondo #0f172a, testo chiaro, accenti cromatici per fase) leggibile al volo con sudore o luci basse.



&#x20;   Header:



&#x20;       <select> per scegliere il workout da workouts/index.json (con persistenza dell'ultima scelta in localStorage).



&#x20;       Pulsante compatto Test Audio (verifica al volo voce + beep prima di iniziare a pedalare).



&#x20;   Area Centrale (Focus):



&#x20;       Badge step corrente (es. Step 4 / 13) + tempo totale rimanente.



&#x20;       Timer gigante (font-variant-numeric: tabular-nums) con i secondi rimanenti dello step.



&#x20;       Barra di progresso visuale dello step.



&#x20;       Titolo fase attuale (grande) + testo istruzione vocale.



&#x20;       Box anteprima "Prossimo step" (titolo, durata, cadenza) per sapere in anticipo cosa sta per arrivare.



&#x20;   Controlli Bottom (Touch Target >= 56px):



&#x20;       Prev (torna a inizio step o step precedente) | Avvia / Pausa (pulsante primario grande) | Next (salta allo step successivo) | Reset (con conferma o doppio tap).



6\. Criteri di Accettazione



&#x20;   Funziona interamente offline dopo la prima visita su Netlify.



&#x20;   Selezionando un piano dal menu a tendina, carica e parsa il relativo .md in meno di 100ms.



&#x20;   Su Android Chrome mantiene lo schermo acceso per tutta la durata della sessione e pronuncia chiaramente ogni cambio step senza accumulare ritardi.

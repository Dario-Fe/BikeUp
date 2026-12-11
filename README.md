<div align="center">

<img src="icon-512.png" width="104" alt="Icona BikeUp: ghiera cyan, bici e badge play">

# BikeUp · Indoor Voice Coach

**Il coach vocale per le tue sessioni di ciclismo indoor.**

Cronometro anti-drift, sintesi vocale italiana (it-IT) e beep sintetizzati.
Zero dipendenze, zero build, funziona offline.

<img src="docs/screenshot.png" width="300" alt="Schermata dell'app: cronometro, step corrente, anteprima del prossimo step e controlli">

</div>

---

## Cosa fa

| | |
|---|---|
| ⏱️ **Timer anti-drift** | Legge il tempo da `performance.now()`: non perde secondi dopo un blocco del thread o un ritorno in primo piano. |
| 📊 **Step e totale** | Durata residua dello step, tempo totale rimanente, barre di progresso di step e sessione. |
| 🗣️ **Voce italiana** | Annuncia titolo e istruzione a ogni cambio step, avvisa a metà dei blocchi lunghi e chiude la sessione. |
| 🔔 **Beep sintetizzati** | Tre bip negli ultimi secondi e un tono più acuto al cambio step. Nessun file audio: tutto da `AudioContext`. |
| 🔆 **Schermo acceso** | Screen Wake Lock attivo durante la sessione, riacquisito automaticamente al ritorno in primo piano. |
| 📄 **Piani in Markdown** | Workout leggibili e modificabili, con blocchi ripetuti `xN`. Caricabili anche da file locale. |
| ✏️ **Crea piani nell'app** | Wizard integrato: nome, step con durata e istruzione, riordino e duplicazione. I piani restano sul dispositivo. |
| 📶 **Offline** | Service Worker: dopo la prima visita l'app e i piani restano disponibili senza rete. |
| 📱 **PWA installabile** | Manifest standalone/portrait, icone anche maskable, esperienza a tutto schermo su Android. |

---

## Avvio in locale

Il Service Worker, la Screen Wake Lock API e l'installazione PWA richiedono un contesto
sicuro: `localhost` oppure HTTPS.

```bash
python -m http.server 8765
# apri http://localhost:8765
```

In alternativa qualsiasi server statico (`npx serve`, Live Server di VS Code, ecc.).

---

## Deploy su Netlify

1. Repository GitHub: `git push -u origin main`.
2. Netlify → **Add new site** → **Import an existing project** → GitHub.
3. Build command: *(vuoto)* — Publish directory: `.` (la root del repo).
4. Dopo il deploy apri il sito su Chrome Android e usa **Installa app** dal menu.

Da quel momento **ogni `git push` su `main` ri-deploya il sito**; i rami diversi da
`main` generano i Deploy Preview.

`netlify.toml` imposta `Cache-Control: must-revalidate` su `sw.js`, così il browser
controlla gli aggiornamenti del Service Worker ad ogni visita.

### Flusso Git

```bash
git status                        # cosa è cambiato
git add -A && git commit -m "feat: descrizione"
git push                          # allinea GitHub (e Netlify)
git pull                          # allinea il locale
```

Per una nuova feature:

```bash
git switch -c feat/nome-feature   # ramo di lavoro
# ... modifiche + test in locale ...
git commit -am "feat: nome-feature"
git switch main && git merge feat/nome-feature
git push
```

L'identità Git è impostata a livello di repository (modificabile con
`git config user.name "..."` e `git config user.email "..."`).

---

## Struttura

```
index.html               UI + parser + timer + TTS + beep + wake lock
manifest.json            configurazione PWA
sw.js                    Service Worker (shell cache-first, workout network-first)
icon-192.png             icona PWA
icon-512.png             icona PWA
icon-512-maskable.png    icona PWA maskable
workouts/
  index.json             indice dei piani mostrati nel menu
  *.md                   piani di allenamento
docs/screenshot.png      immagine di anteprima per questo README
netlify.toml             configurazione hosting statico
```

---

## Formato dei workout

I file `.md` sono letti dal parser dell'app. Regole:

- `# Titolo` → nome del workout (la prima riga di livello 1).
- `- MM:SS | Titolo | Istruzione vocale` → uno step. Ogni riga con `|` separa durata,
  titolo e cue vocale (la cue può contenere altri `|`).
- `## xN` … `## end` → ripete `N` volte gli step racchiusi, aggiungendo il contatore al
  titolo (es. `Ritmo costante (1/3)`). I blocchi possono essere annidati.
- Righe vuote, `// commenti`, `<!-- commenti -->` e `>` vengono ignorati.
- Sono accettati anche `H:MM:SS` e il markdown "escapato" (`\#`, `\-`).

Esempio:

```markdown
# Rulli Agilità 40 Minuti

- 08:00 | Riscaldamento | Resistenza minima, cadenza 80-85 RPM
- 02:00 | Piramide 1 | Porta la cadenza a 90 RPM

## x3
- 03:00 | Ritmo costante | 85 RPM, catena in tiro
- 01:00 | Rilancio agile | 95-98 RPM, agilità pura
## end

- 06:00 | Defaticamento | Scala un rapporto ogni 90 secondi fino a 75 RPM
```

Per aggiungere un piano: crea il `.md` in `workouts/`, aggiungi una voce in
`workouts/index.json` (`id`, `title`, `file`) e includi entrambi i file nella lista
`CORE` di `sw.js` per averli disponibili offline già alla prima installazione.

In alternativa puoi caricare un `.md` al volo dall'icona in alto.

> **Il file resta sul tuo dispositivo:** viene letto in memoria dal browser e mai
> inviato in rete o salvato. Al reload viene dimenticato e si torna al piano del menu.

### Creare un allenamento nell'app

Toccando la stessa icona puoi scegliere **Crea allenamento**: una procedura
guidata in cui dai un nome al piano e aggiungi gli step con durata (minuti e
secondi), titolo e istruzione vocale. Puoi duplicare, riordinare ed eliminare gli
step; il totale si aggiorna mentre scrivi.

<div align="center">
<img src="docs/screenshot-crea.png" width="300" alt="Procedura guidata: nome allenamento, step con durata, titolo e istruzione, totale aggiornato e pulsanti Scarica .md e Salva">
</div>

I piani creati così restano **solo su questo dispositivo**: vengono salvati in
`localStorage`, compaiono in cima al menu con ✏️ e si possono modificare o
eliminare dallo stesso pannello. Nessun dato lascia il telefono e non serve
conoscere il formato Markdown.

**Scarica .md** genera il file nel formato del parser: utile come copia di
sicurezza, per condividerlo o per ricaricarlo da un altro dispositivo.

> Cancellare i dati del sito (o "svuota cache") elimina anche i piani personali:
> in quel caso restano i piani del repository.

### Limiti di sicurezza

Evitano che un file anomalo blocchi la scheda:

| Limite | Valore |
|---|---|
| Dimensione file | 256 KB |
| Step per piano | 800 |
| Caratteri per titolo step | 80 |
| Caratteri per istruzione vocale | 300 |

Se un piano supera gli 800 step viene caricato troncato, con un avviso a schermo.

---

## Note Android / Chrome

- Installa una voce italiana di sistema: **Impostazioni → Sistema → Lingue e input →
  Sintesi vocale**. Senza voce `it-IT` il testo viene letto dalla voce predefinita.
- Usa **Test audio** prima di partire: sblocca `AudioContext` e `speechSynthesis` e
  verifica beep + voce.
- La Screen Wake Lock API tiene lo schermo acceso durante la sessione; se il browser
  la revoca (es. cambio app), viene riacquisita al ritorno in primo piano.

---

## Aggiornamenti e cache

La shell è servita cache-first: dopo aver modificato `index.html`, `manifest.json` o
gli asset, **incrementa `VERSION` in `sw.js`** (es. `bikeup-v1` → `bikeup-v2`).
Il nuovo Service Worker installa la nuova cache e prende il controllo alla visita
successiva. I workout sono invece network-first, quindi le modifiche ai `.md` si vedono
subito online e restano disponibili offline con l'ultima copia scaricata.

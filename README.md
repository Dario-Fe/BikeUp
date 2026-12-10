# BikeUp · Indoor Voice Coach

WebApp PWA mobile-first per guidare sessioni di ciclismo indoor con cronometro anti-drift,
sintesi vocale italiana (it-IT) e beep sintetizzati. Zero dipendenze: solo HTML, CSS e
JavaScript vanilla; nessun asset audio esterno.

## Avvio in locale

Il Service Worker, la Screen Wake Lock API e l'installazione PWA richiedono un contesto
sicuro: `localhost` oppure HTTPS.

```bash
python -m http.server 8765
# apri http://localhost:8765
```

In alternativa qualsiasi server statico (`npx serve`, Live Server di VS Code, ecc.).

## Git: repo locale e remoto

La cartella è un repository Git (branch `main`) con il primo commit già fatto.

```bash
git status          # cosa è cambiato
git add -A
git commit -m "feat: descrizione"
git push            # allinea GitHub (e Netlify)
git pull            # allinea il locale
```

Flusso consigliato per una nuova feature:

```bash
git switch -c feat/nome-feature   # ramo di lavoro
# ... modifiche + test in locale ...
git commit -am "feat: nome-feature"
git switch main && git merge feat/nome-feature
git push
```

Identità Git impostata a livello di repository (modificabile con
`git config user.name "..."` e `git config user.email "..."`).

## Deploy su Netlify

1. Repository GitHub già creato: `git push -u origin main`.
2. Netlify → **Add new site** → **Import an existing project** → GitHub.
3. Build command: *(vuoto)* — Publish directory: `.` (la root del repo).
4. Dopo il deploy apri il sito su Chrome Android e usa **Installa app** dal menu.

Da quel momento **ogni `git push` su `main` ri-deploya il sito**; i rami diversi da
`main` generano i Deploy Preview.

`netlify.toml` imposta `Cache-Control: must-revalidate` su `sw.js`, così il browser
controlla gli aggiornamenti del Service Worker ad ogni visita.

## Struttura

```
index.html               UI + parser + timer + TTS + beep + wake lock
manifest.json            configurazione PWA
sw.js                    Service Worker (shell cache-first, workout network-first)
icon-192.png             icona PWA
icon-512.png             icona PWA
icon-512-maskable.png    icona PWA maskable
workouts/index.json      indice dei piani mostrati nel menu
workouts/*.md            piani di allenamento
netlify.toml             configurazione hosting statico
```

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

In alternativa puoi caricare un `.md` al volo dall'icona di upload nell'header.

**Il file resta sul tuo dispositivo:** viene letto in memoria dal browser e mai
inviato in rete o salvato. Al reload viene dimenticato e si torna al piano del menu.

Limiti applicati per sicurezza (evitano che un file anomalo blocchi la scheda):

| Limite | Valore |
|---|---|
| Dimensione file | 256 KB |
| Step per piano | 800 |
| Caratteri per titolo step | 80 |
| Caratteri per istruzione vocale | 300 |

Se un piano supera gli 800 step viene caricato troncato, con un avviso a schermo.

## Note Android / Chrome

- Installa una voce italiana di sistema: **Impostazioni → Sistema → Lingue e input →
  Sintesi vocale**. Senza voce `it-IT` il testo viene letto dalla voce predefinita.
- Usa **Test audio** prima di partire: sblocca `AudioContext` e `speechSynthesis` e
  verifica beep + voce.
- La Screen Wake Lock API tiene lo schermo acceso durante la sessione; se il browser
  la revoca (es. cambio app), viene riacquisita al ritorno in primo piano.

## Aggiornamenti e cache

La shell è servita cache-first: dopo aver modificato `index.html`, `manifest.json` o
gli asset, **incrementa `VERSION` in `sw.js`** (es. `bikeup-v1` → `bikeup-v2`).
Il nuovo Service Worker installa la nuova cache e prende il controllo alla visita
successiva. I workout sono invece network-first, quindi le modifiche ai `.md` si vedono
subito online e restano disponibili offline con l'ultima copia scaricata.

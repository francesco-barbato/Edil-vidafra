# Biglietto da visita digitale — Edil Vi.Da.Fra

Repository statica zero-build (HTML5, CSS3, Vanilla JS) pronta per **GitHub Pages** e pensata per essere collegata a un tag NFC (**NTAG215**).

## Struttura della repository

```text
.
├── index.html          # Landing page mobile-first + OpenGraph + Web Share API
├── style.css           # Foglio di stile puro (tema chiaro minimalista, palette logo)
├── contatto.vcf        # vCard 3.0 (UTF-8, terminatori CRLF) per iOS e Android
├── assets/
│   ├── logo.svg              # Logo vettoriale estratto dal PDF originale
│   ├── favicon.svg           # Favicon vettoriale
│   ├── favicon-32x32.png     # Favicon PNG 32×32
│   ├── apple-touch-icon.png  # Icona iOS 180×180
│   └── og-image.png          # Immagine anteprima social 1200×630
├── .nojekyll           # Disabilita Jekyll su GitHub Pages
├── .gitattributes      # Preserva CRLF su *.vcf nei commit Git
└── .gitignore          # Ignora file di sistema (.DS_Store, Thumbs.db)
```

> **Nota su `logo.pdf`:** il file originale `logo.pdf` presente nella cartella non è necessario online e contiene ulteriore grafica di stampa oltre l'area ritagliata del logo (`CropBox`). Se pubblichi la repository come pubblica su GitHub, valuta di rimuovere `logo.pdf` prima del primo commit (il sito usa già `assets/logo.svg`).

---

## 1. Pubblicazione su GitHub Pages

1. Crea una nuova repository su GitHub (es. `edil-vidafra-card`).
2. Dal terminale, dentro questa cartella, inizializza Git e carica i file:
   ```bash
   git init -b main
   git add index.html style.css contatto.vcf assets/ .nojekyll .gitattributes .gitignore README.md
   git commit -m "Prima versione biglietto da visita digitale Edil Vi.Da.Fra"
   git remote add origin https://github.com/<TUO-USERNAME>/<TUA-REPO>.git
   git push -u origin main
   ```
3. Su GitHub vai in **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)`
   - Clicca **Save**.
4. Dopo 1–2 minuti il biglietto sarà online all'indirizzo `https://<TUO-USERNAME>.github.io/<TUA-REPO>/`.

### Aggiornamento anteprima WhatsApp / LinkedIn (consigliato)
Una volta ottenuto l'URL pubblico `https://...`, aggiorna in `index.html`:
- il meta tag `og:image` e `twitter:image` usando l'URL completo (`https://<TUO-USERNAME>.github.io/<TUA-REPO>/assets/og-image.png`);
- aggiungi `<meta property="og:url" content="https://<TUO-USERNAME>.github.io/<TUA-REPO>/">`.

---

## 2. Scrittura sul tag NFC (NTAG215)

1. Installa **NFC Tools** (iOS o Android) sullo smartphone.
2. Apri l'app → scheda **Scrivi** → **Aggiungi un record** → **URL / URI**.
3. Seleziona il prefisso `https://` e incolla il link completo pubblicato su GitHub Pages (senza `https://`), ad esempio:
   `<TUO-USERNAME>.github.io/<TUA-REPO>/`
   *(Assicurati che l'URL finale sia esattamente `https://...` per attivare l'apertura istantanea su iOS e Android).*
4. Tocca **Scrivi** e avvicina il retro dello smartphone al tag **NTAG215**.
5. **Verifica prima di bloccare:** prova il tap sia su iPhone sia su Android e verifica l'apertura della pagina e il pulsante **Salva in Rubrica**. Solo dopo il test positivo puoi eventualmente impostare la protezione da scrittura (sola lettura) se il tag è definitivo.

---

## 3. Aggiornare dati o aggiungere nuovi social

- **Dati di contatto:** aggiorna sia `index.html` sia `contatto.vcf` per mantenere pagina e rubrica allineati.
- **Formato `.vcf`:** `contatto.vcf` deve mantenere la codifica **UTF-8** e i terminatori di riga **CRLF** (`\r\n`). Il file `.gitattributes` già garantisce che Git li preservi al push.
- **Instagram / Facebook / Sito Web:** quando avrai gli URL definitivi, puoi aggiungerli nella sezione `.social` o nelle azioni rapide di `index.html` (e il sito in `URL:` dentro `contatto.vcf`).

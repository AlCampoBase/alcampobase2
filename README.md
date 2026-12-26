[readme_al_campo_base (1).md](https://github.com/user-attachments/files/36858667/readme_al_campo_base.1.md)
# Al Campo Base – Casa Vacanze

Sito web statico single-page per **Al Campo Base**, casa vacanze situata in Via Castello 28 a **Civitella Alfedena (AQ)**, nel cuore del Parco Nazionale d'Abruzzo, Lazio e Molise.

Progettato per presentare la struttura, il territorio e permettere agli ospiti di calcolare un preventivo indicativo e inviare una richiesta di prenotazione diretta senza commissioni.

## Caratteristiche principali

- **Palette stagionale automatica:** i colori del sito cambiano automaticamente via JavaScript in base alla data corrente (Primavera, Estate, Autunno, Inverno).
- **Hero con slideshow dinamico:** rotazione casuale delle foto panoramiche con effetto *Ken Burns* e dissolvenza (sono disponibili anche gli effetti `iris-wipe` e `pan-drift`).
- **Fotogallery filtrabile con Lightbox:** griglia di 33 immagini suddivise per categorie (*Camere e Bagni*, *Cucina e Pranzo*, *Relax e Camini*, *I vicoli del borgo*) con modale a tutto schermo e navigazione da tastiera (`←`, `→`, `Esc`).
- **Calcolatore di preventivo integrato:** barra di ricerca rapida in alto e form di prenotazione con calcolo automatico delle notti (minimo 2), tariffe per ospite, sconti per soggiorni lunghi (≥ 7 e ≥ 14 notti) e supplemento animali.
- **Bollettino meteo e neve in tempo reale:** widget integrato con le API gratuite di **Open-Meteo** per Civitella Alfedena, Passo Godi, Pescasseroli e Roccaraso.
- **Mappa interattiva e contatti rapidi:** mappa OpenStreetMap incorporata, pulsante copia-email, link diretto a WhatsApp e collegamenti alle recensioni su Booking.com e Google.
- **Conformità GDPR e sicurezza:** banner cookie con salvataggio delle preferenze in `localStorage`, modale Privacy/Cookie Policy e meta tag di sicurezza di base (`X-Content-Type-Options`, `referrer-policy`).

## Struttura del progetto

Per far funzionare correttamente tutte le immagini e la pagina principale, organizza i file in questo modo:

```text
/
├── index.html          # Pagina principale del sito (HTML, CSS e JS integrati)
├── README.md           # Questa documentazione
└── webp/               # Cartella contenente tutte le immagini in formato .webp
    ├── 001ingresso.webp
    ├── ...
    ├── 033vicoli.webp
    ├── 1000civitella.webp
    ├── 1001civitella.webp
    ├── 1002civitella.webp
    ├── 1003civitella.webp
    ├── 1004civitella.webp
    ├── 1007civitella.webp
    ├── 2001lago.webp
    ├── 2003lago.webp
    ├── 3002animali.webp
    └── 4001camosciara.webp
```

## Tecnologie utilizzate

- **HTML5 & CSS3** (con variabili CSS custom per i temi stagionali)
- **Tailwind CSS** (via CDN)
- **JavaScript Vanilla** (nessun framework o build step richiesto)
- **Google Fonts:** *Fredericka the Great*, *Cormorant Garamond*, *Josefin Sans*
- **Icone:** [Lucide Icons](https://lucide.dev/)
- **Servizi esterni:** Open-Meteo API (meteo/neve) e OpenStreetMap (mappa)

## Avvio in locale

Essendo un sito statico senza dipendenze di build, non serve installare nulla. Puoi aprirlo direttamente nel browser oppure avviare un piccolo server locale per testare correttamente il caricamento dei file:

```bash
# Con Python 3
python3 -m http.server 8000

# Oppure con Node.js (npx)
npx serve .
```

Poi visita `http://localhost:8000` nel tuo browser.

## Personalizzazione e manutenzione

- **Aggiornare le tariffe:** modifica l'oggetto `RATE_PER_GUEST` nello script in fondo alla pagina (indica il prezzo a persona per notte in base al numero di ospiti).
- **Modificare le foto della galleria:** aggiorna l'array `galleryData` e carica i corrispondenti file `.webp` nella cartella `./webp/`.
- **Cambiare l'effetto dello slideshow Hero:** modifica l'attributo `data-effect` sull'elemento `.hero-media-wrap--lg` scegliendo tra `kenburns-crossfade`, `iris-wipe` o `pan-drift`.
- **Contatti e dati struttura:** email (`alcampobase.civitella@gmail.com`), WhatsApp (`+39 333 5204790`), `CIN` e `CIR` sono configurati direttamente nell'HTML e nella funzione di invio del form.

## Note notevoli nel codice

> Nel blocco `<script>` dello slideshow Hero sono presenti alcuni apici tipografici (`’` e `‘`) al posto degli apici dritti (`'`) e un refuso (`Civitella Alfedenda`). Conviene correggerli prima della pubblicazione per evitare errori di sintassi JavaScript che bloccherebbero la rotazione delle immagini.

## Licenza e contatti

Tutti i diritti riservati © Al Campo Base – Casa Vacanze, Via Castello 28, 67030 Civitella Alfedena (AQ).  
**CIN:** `IT066035C2H68FBT4` | **CIR:** `066035CVP0013`

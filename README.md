# Francesco Bendini

Sito personale di Francesco Bendini, pubblicato con GitHub Pages su [francescobendini.com](https://francescobendini.com/).

## Pagine

| Pagina | File |
| --- | --- |
| Home | `index.html` |
| About / CV | `about/index.html` |
| Portrait | `portrait/index.html` |
| Pasta | `pasta/index.html` |
| Gorgos | `gorgos/index.html` |
| Work Work Work | `work-work-work/index.html` |

## Aggiornamenti

- **Mostre nel CV.** In `about/index.html`, aggiungi un paragrafo nella sezione `Solo / duo exhibitions` o `Group exhibitions`, seguendo il formato delle altre voci e l’ordine dalla più recente.
- **Portfolio ITA e ENG.** Sostituisci i PDF nel [repository portfolio](https://github.com/frabendini/portfolio) mantenendo i nomi `Francesco_Bendini_Portfolio_ITA.pdf` e `Francesco_Bendini_Portfolio_ENG.pdf`. La home li collega tramite `portfolio.francescobendini.com`, dove un Worker Cloudflare invia l’intestazione `X-Robots-Tag: noindex, nofollow`.
- **Fotografie di Pasta.** Le immagini in `images/pasta/carousel/` sono le anteprime. Quelle in `images/pasta/full/` si aprono quando si ingrandisce una foto.

## Struttura tecnica

`styles.css` contiene gli stili condivisi. `navigation.js` gestisce la navigazione e le gallerie. `sculpture.js` carica il modello dal [repository delle sculture](https://github.com/frabendini/3dsculptures).

`CNAME` associa il sito al dominio personalizzato. `robots.txt` indica ai motori di ricerca dove trovare `sitemap.xml`, che elenca le sei pagine del sito.

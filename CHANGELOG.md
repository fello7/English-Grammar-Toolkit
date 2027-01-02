# Changelog

## v2027.1.15
- Fixed the Simple Past `used to` paragraph indentation using a selector with sufficient CSS specificity, so its left offset is no longer overridden by the general `.card p` rule.
- Updated the visible version and synchronized the versioned HTML file with `index.html`.
- Verified the CSS selector, JavaScript syntax, and exact identity of the two HTML files; a full visual browser test was not performed.

## v2027.1.14
- Adjusted the separate `used to` explanation to align with the text of the third Simple Past bullet, while remaining on a new line without a bullet marker.
- Updated the visible version and synchronized the versioned HTML file with `index.html`.
- Verified JavaScript syntax and file identity; a full visual browser test was not performed.

## v2027.1.13
- Separated the third Simple Past use case from the explanation of `used to + base verb`.
- Kept the Simple Past example (`played`) in the first tooltip and added a second question-mark tooltip for the `used to` example.
- Placed the explanatory sentence on a normal new line, without a bullet or indentation.
- Updated the visible version and synchronized the versioned HTML file with `index.html`.
- Verified JavaScript syntax and key content; a full visual browser test was not performed.

## v2027.1.12
- Moved the explanation of `used to + base verb` into the third Simple Past use case, in both English and Italian.
- Moved the `used to` example into that use case’s question-mark tooltip.
- Removed the separate `used to` paragraph from the Simple Past useful-note area.
- Updated the visible version and synchronized the versioned HTML file with `index.html`.
- Verified JavaScript syntax and key content; a full visual browser test was not performed.

## v2027.1.11
- Fixed the Simple Future tooltip: it now displays the cinema dialogue on two separate lines, matching the updated example in the static markup.
- Removed the outdated “The phone is ringing. I'll answer it.” example from the Simple Future example data.

Tutte le modifiche rilevanti a **English Grammar Toolkit** vengono documentate qui.
Il progetto usa una numerazione progressiva nel formato `v2027.1.N`.

## [Unreleased] — branch `development`

## v2027.1.10 — produzione

- Sostituito il primo esempio del tooltip del Simple Future con un breve scambio realistico: “Are you going to the cinema tonight? Great! I'll come with you.” L'esempio mostra una decisione presa sul momento, espressa con `will`.
- Aggiornati indicatore versione e nome del file HTML versionato.
- Verificata la sintassi JavaScript e la coerenza tra `index.html` e file versionato. Il test visuale completo in browser reale resta da eseguire.

## v2027.1.9 — produzione

- Rimossa l'altezza massima e lo scorrimento interno dai tooltip: l'altezza ora segue il contenuto e non viene mostrata alcuna barra di scorrimento.
- Mantenuto il posizionamento dinamico sopra o sotto l'icona e l'allineamento entro i margini orizzontali della finestra.
- Verificata la sintassi JavaScript e la coerenza tra `index.html` e file HTML versionato. Il test visuale completo in browser reale resta da eseguire.

## v2027.1.8 — produzione

- Ridotti gli equivalenti italiani dei quattro Conditional alla sola proposizione introduttiva: “se lavoro troppo...”, “se domani lavoro...”, “se lavorassi meno...” e “se avessi lavorato meno...”.
- Reso dinamico il posizionamento dei tooltip: apertura sopra o sotto in base allo spazio disponibile, allineamento orizzontale entro i margini della finestra e altezza massima con scorrimento interno quando necessario.
- Aggiunto il riposizionamento al ridimensionamento e allo scorrimento della pagina, mantenendo il comportamento utilizzabile anche tramite focus da tastiera e touch.
- Verificata la sintassi JavaScript e la presenza delle quattro formulazioni aggiornate. Il test visuale completo in browser resta da eseguire.

## v2027.1.7 — produzione

- Spostati gli esempi delle regole del Simple Present e della formazione in -ing nei tooltip attivati dall'icona `?`, mantenendo nel box principale le regole sintetiche.
- Ampliati gli esempi nei tooltip per entrambe le lingue.
- Verificata la sintassi JavaScript, il rendering HTML generato dalle due funzioni, la presenza di 6 tooltip Simple Present e 8 tooltip Present Continuous per entrambe le lingue, e la coerenza tra `index.html` e file versionato.
- Nota di verifica: non è stato eseguito un test visuale completo in un browser reale.


## v2027.1.6 — in preparazione

- Semplificato il titolo del tooltip dei verbi irregolari in “Common irregular verbs”, rimuovendo il conteggio anche dall'etichetta accessibile.
- Riorganizzate in elenchi puntati le spiegazioni sulla terza persona singolare del Simple Present e sulla formazione della forma in -ing, in inglese e italiano.
- Aggiornato il disclaimer in entrambe le lingue: “alcuni aspetti della grammatica inglese” e “questo strumento”.
- Verifiche previste: sintassi JavaScript, contenuti aggiornati, versioni linguistiche e coerenza tra `index.html` e file versionato.


## v2027.1.5 — produzione

- Ampliato il tooltip del Simple Past da 30 a 40 verbi irregolari comuni, in inglese e italiano.
- Disposti i 40 esempi su due colonne per rendere il tooltip più compatto e leggibile.
- Verificata la sintassi JavaScript, la presenza di 40 verbi in entrambe le lingue e la coerenza tra `index.html` e file versionato.
- Ripristinata nel disclaimer la formulazione approvata: “ripasso e approfondimento di alcuni aspetti della grammatica inglese”.
- Nota di verifica: non è stato eseguito un test visuale completo in un browser reale.


- Avviata una struttura di lavoro più sicura: le modifiche future vengono preparate sul branch `development` e pubblicate su `main` solo dopo le verifiche.
- Aggiunta la specifica funzionale del progetto in `PROJECT_SPEC.md`.
- Nessuna modifica al codice dell'applicazione in questa attività.

## v2027.1.4 — produzione

- Corretto un errore di sintassi JavaScript nella funzione di approfondimento del Simple Past, che impediva l'esecuzione dello script.
- Verificata la sintassi JavaScript e confrontati `index.html` e il file HTML versionato: i contenuti risultano identici.
- Verificata la presenza dei tre filtri e della logica di apertura delle schede su desktop.
- Nota di verifica: non è stato eseguito un test visuale completo in un browser reale.

## v2027.1.3

- Estesa la guida sulla formazione del Simple Past con esempi per `love`, `smoke`, `stop`, `prefer`, `permit`, `offer`, `travel`, `play` e `study`.
- Ampliato il tooltip dei verbi irregolari con 30 verbi di uso frequente.
- Chiarita la differenza tra le grafie britannica e americana di `travelled/traveled`.

## v2027.1.2

- Introdotta una guida sulla formazione del Simple Past: verbi regolari, variazioni ortografiche, raddoppiamento della consonante, verbi irregolari e uso di `did/didn't`.
- Aggiunte note separate per il verbo `to be`.

## Regole di rilascio

1. Recuperare sempre l'ultima versione da GitHub; non partire da copie locali non verificate.
2. Preparare le modifiche su `development`, mantenendo `main` come versione pubblicata.
3. Fare modifiche circoscritte e non rimuovere funzionalità consolidate senza approvazione esplicita.
4. Prima della pubblicazione verificare almeno sintassi JavaScript, filtri, ricerca, cambio lingua, schede desktop/mobile, contenuti, disclaimer e crediti.
5. Quando cambia l'HTML, incrementare sia la versione visibile sia il nome del file versionato; aggiornare anche `index.html`.
6. Verificare che `index.html` e il file HTML versionato siano identici.
7. Aggiornare questo changelog con le modifiche effettivamente realizzate e i test realmente eseguiti.
8. Pubblicare su `main` solo dopo la revisione della versione preparata su `development`.


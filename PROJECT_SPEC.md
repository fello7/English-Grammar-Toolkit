# English Grammar Toolkit — Project Specification

## 1. Scopo

English Grammar Toolkit è uno strumento personale di consultazione, ripasso e approfondimento di alcuni aspetti della grammatica inglese. È pensato come supporto didattico di livello intermedio e non sostituisce lezioni, libri di testo o materiali didattici originali.

## 2. Struttura e navigazione

- Applicazione web in un singolo file HTML.
- Tre aree principali: **Tenses**, **Modal Verbs** e **Phrasal Verbs** (la terza area è identificata nell'interfaccia dal relativo tab).
- Inglese come lingua predefinita; italiano disponibile come supporto.
- Selettore lingua tramite bandiere, senza etichette testuali EN/IT.
- Layout responsive per desktop, tablet e smartphone.

## 3. Tenses: ricerca e filtri

- Ricerca testuale libera, indipendente dai filtri.
- Filtri per riferimento temporale, tipo di costruzione e funzione comunicativa.
- Ricerca e filtri sono cumulativi.
- Le opzioni dei filtri devono riflettere le combinazioni disponibili; non devono indurre l'utente a selezionare combinazioni senza risultati.
- La ricerca può filtrare già dai primi caratteri; evidenziazione e apertura automatica di approfondimenti partono dal terzo carattere.
- Gli stati aperti manualmente dall'utente non devono essere annullati dalla pulizia degli stati generati dalla ricerca.

## 4. Modal Verbs e Phrasal Verbs

- Entrambe le aree dispongono di ricerca e filtri dedicati.
- Le schede mantengono una struttura coerente con l'area Tenses.
- Su desktop le informazioni principali delle schede sono visibili; su mobile le schede possono essere aperte e chiuse.
- I titoli, le etichette e gli esempi devono essere coerenti con la lingua selezionata.

## 5. Contenuti didattici

- Spiegazioni chiare e sintetiche, adatte a un livello intermedio.
- Dare priorità alla sezione **When to use / Quando si usa**.
- Includere esempi in inglese e, dove previsto, traduzioni o supporti in italiano.
- Presentare le strutture affirmative, negative, interrogative e negative interrogative quando pertinenti.
- Gli approfondimenti devono chiarire regole, eccezioni e forme, senza trasformare le schede in capitoli eccessivamente lunghi.
- I tooltip devono essere utilizzabili anche da tastiera tramite focus.

## 6. Requisiti responsive e di usabilità

- Nessuno scorrimento orizzontale indesiderato della pagina.
- Filtri disponibili e inizialmente aperti su mobile, ma comprimibili dall'utente.
- Su desktop le schede informative restano aperte e non devono chiudersi cliccando accidentalmente sull'intestazione.
- Controlli e testi devono rimanere leggibili su schermi stretti.
- Evidenziazioni e aperture automatiche generate dalla ricerca devono essere reversibili quando la query cambia o viene cancellata.

## 7. Disclaimer e crediti

- Il disclaimer deve descrivere il progetto come strumento personale di consultazione, ripasso e approfondimento di alcuni aspetti della grammatica inglese.
- Mantenere i ringraziamenti a teacher Matteo e a Cassetto Culturale.
- Mantenere il riferimento per segnalazioni e suggerimenti e il credito a Francesco Felletti.
- Il testo deve essere presente e coerente in entrambe le lingue.
- Prima di ogni rilascio, verificare esplicitamente disclaimer e crediti: non considerarli dettagli accessori.

## 8. Versionamento e repository

- Repository: `fello7/English-Grammar-Toolkit`.
- Branch `main`: versione pubblicata da GitHub Pages.
- Branch `development`: preparazione e verifica delle modifiche non ancora pubblicate.
- Pagina pubblica: https://fello7.github.io/English-Grammar-Toolkit/
- Ogni modifica all'HTML incrementa la versione visualizzata e il nome del file versionato, mantenendo lo stesso numero.
- `index.html` e il file HTML versionato devono essere identici al termine di ogni rilascio.
- Ogni rilascio deve essere descritto in `CHANGELOG.md`.

## 9. Procedura di modifica e controllo

1. Leggere l'ultima versione presente su GitHub e identificare il commit di partenza.
2. Creare o aggiornare la modifica su `development`; non intervenire direttamente su `main` durante la preparazione.
3. Limitare il diff alle parti richieste. Evitare riscritture o riformattazioni non necessarie.
4. Eseguire i controlli automatici disponibili: sintassi JavaScript, presenza dei componenti attesi, coerenza di versione e confronto dei file.
5. Verificare manualmente in browser desktop e mobile quando l'ambiente lo consente. Se il test visuale non è stato eseguito, dichiararlo.
6. Aggiornare `CHANGELOG.md` con esito e limiti dei controlli.
7. Dopo approvazione, trasferire la versione verificata su `main` e controllare la pubblicazione.

## 10. Criteri di accettazione prima di un rilascio

- [ ] JavaScript senza errori di sintassi.
- [ ] Tab e cambio lingua funzionanti.
- [ ] Ricerca libera e filtri funzionanti in ciascuna area.
- [ ] Opzioni filtro coerenti con i risultati disponibili.
- [ ] Evidenziazione e apertura automatica solo dalla terza lettera.
- [ ] Schede e approfondimenti corretti su desktop e mobile.
- [ ] Nessuno scorrimento orizzontale indesiderato.
- [ ] Contenuti e regole grammaticali verificati.
- [ ] Disclaimer, ringraziamenti e crediti presenti in entrambe le lingue.
- [ ] Versione visibile e nome file coerenti.
- [ ] `index.html` identico al file HTML versionato.
- [ ] Changelog aggiornato.


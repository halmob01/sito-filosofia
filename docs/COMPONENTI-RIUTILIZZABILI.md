# Inventario dei componenti riutilizzabili — Dentro o fuori? — storia dell'interiorità

Analisi 2026-12-01 del ramo main (istantanea di origine del ramo della PR). Richiesta del docente: inventario trasversale. Solo documentazione, nessuna modifica a runtime, deploy o dati.

Percorso di lettura scorrevole con esercizi riflessivi, mappe e animazioni. Utile come riferimento per longform didattico, non come motore gestionale. La grafica è già fonte di riuso per Autocorso secondo il suo inventario.

## Legenda

P = portabile dopo verifica; E = estrarre/adattare; D = riferimento progettuale o dati; X = non riutilizzare l'implementazione. A = prioritario, B = utile, C = solo se necessario. I riferimenti sono ai sorgenti presenti o, quando dichiarato, a contratti/documentazione; non equivalgono a test eseguiti.

## Componenti

| ID | Sorgente | API/elementi | Funzione | Applicazione | Valutazione e vincoli |
|---|---|---|---|---|---|
| SF01 | [css/tokens.css](../css/tokens.css) | Palette, scala tipografica, griglia 4/8/12 | Token editoriali e responsivi, lettura chiara/scura | Lezioni e laboratori con identità coerente | P/A: isolare token, verificare contrasto e licenze dei caratteri |
| SF02 | [css/base.css](../css/base.css) | Stili base (link in index) | Fondamenta CSS della pagina | Template editoriale | E/B: verificare regole effettive prima di estrarre |
| SF03 | [css/layout.css](../css/layout.css) | Layout (link in index) | Impaginazione scorrevole | Longform didattico | E/B: controllare leggibilità mobile e navigazione |
| SF04 | [css/components.css](../css/components.css) | Componenti (link in index) | Stile dei controlli e pannelli | UI esercizi e lettura | E/B: dipendenze da token e DOM |
| SF05 | [js/main.js](../js/main.js) | avvia, initNav, initAsseEsercizio, initScene | Bootstrap ESM, navigazione e animazioni | Percorso scorrevole con ancore | E/B: dipendenze nav.js, scenes.js, GSAP/ScrollTrigger; fallback accessibile |
| SF06 | [js/esercizi.js](../js/esercizi.js) | aggiornaFrecce, fontiTesto, scelta, risposte | Raccolta di voci e scelta riflessiva | Educazione civica, letteratura e riflessione | E/A: estrarre schema e interazioni; nessuna correzione automatica del pensiero |
| SF07 | [js/esercizi.js](../js/esercizi.js) | costruisciMappa, mappaTesto | Mappa delle risposte, sintesi testuale | Visualizzazione concettuale personalizzata | E/A: separare dati, renderer e export; garantire alternativa testuale |
| SF08 | [js/form.js](../js/form.js) | parseLink, raccogli, segna, pulisciSegni | Validazione UI, composizione elaborato, integrazione moduli | Raccolta di risposte su richiesta | E/B per validazione; X per endpoint/trasporto non verificato; evitare false conferme di invio |
| SF09 | [index.html](../index.html) | Tappe #t1…#t9 e #domande | Navigazione diretta alle sezioni | Proiezione in classe, ripresa di una lezione | D/A: non imporre lettura integrale per esercizio |
| SF10 | [index.html](../index.html) | Asset locali, vendor GSAP, font, contatore remoto | Dipendenze di distribuzione e motion | Requisiti di build del template | X per tracking; P/B solo asset con licenza verificata, animazioni non necessarie per comprensione |

## Adozione

Per un nuovo longform: riusare token, schema di navigazione e mappa concettuale, non copiare il testo filosofico. Verificare che gli esercizi siano utili anche senza animazioni o rete. Non trasferire Google Form/config, servizi di analytics o dati.

## Limiti e manutenzione

Analisi statica di sorgenti e contratti selezionati; non eseguiti test, browser, partite, verifiche di licenza, sicurezza o servizi remoti. Prima di importare fissare commit, licenze, dipendenze, schema, API e test; preferire moduli canonici condivisi a fork divergenti. Registrare adattamenti ed evidenze nel progetto ricevente. Aggiornare questo inventario quando cambiano le componenti.

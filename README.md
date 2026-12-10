# Itinerario viaggio

Web app per organizzare l'itinerario di viaggio, pensata per il telefono ma utilizzabile su qualsiasi dispositivo.

## Obiettivi
- **Gratis al 100%**: nessun server, nessuna API a pagamento, nessuna chiave da gestire.
- **Ovunque**: si apre dal browser (iPhone, Android, PC) e si può installare sulla schermata Home (PWA), funziona anche offline.

## Funzioni previste
- **Tappe giorno per giorno**: programma per data, con orari e luoghi.
- **Mappa dei luoghi**: tappe, alloggi e punti d'interesse su mappa (Leaflet + OpenStreetMap, senza chiavi API).
- **Prenotazioni e documenti**: voli, alloggi, biglietti in un unico posto.
- **Budget e spese**: tenere traccia di quanto si spende.

## Stack
- HTML, CSS e JavaScript statici, senza build obbligatoria.
- Dati salvati sul dispositivo (localStorage), con esportazione/importazione su file per spostarli tra dispositivi.

## Pubblicazione
- Codice in un repository GitHub privato.
- Sito pubblicato gratis su **Cloudflare Pages**, collegato al repository (deploy automatico a ogni push su `main`).

> Non inserire nel repository dati personali (numeri di documento, codici di prenotazione): restano solo sul dispositivo.

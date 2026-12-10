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
- Una sola pagina statica (`index.html`), senza build. Immagini in `img/` (estratte dal PDF dell'itinerario).
- Mappa: Leaflet + OpenStreetMap, senza chiavi API. Se non si carica, compare una mappa statica con gli stessi punti.
- Le spunte delle tappe restano solo nel browser di chi guarda (localStorage).

## Pubblicazione
- Repository pubblico, sito su **GitHub Pages** (gratis) dal branch `main`.
- Il PDF originale e le note in `docs/` sono esclusi dal repository (`.gitignore`) e restano solo in locale.

> Non inserire nel repository dati personali (numeri di documento, codici di prenotazione).

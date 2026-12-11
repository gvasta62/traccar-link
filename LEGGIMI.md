# Link Traccar Client (configura, avvia, ferma)

Tre pagine statiche che aprono Traccar Client sul telefono dell'autista, da mandare su WhatsApp
(che rende cliccabili solo i link https). Nate l'11/11/2026 sul modello dei link
`traccar-auto.vercel.app` di un amico, ma con l'invio **ogni 5 secondi** (la prima versione dell'11/11 era a 5 minuti).

Pubblicate con GitHub Pages dal repository pubblico `gvasta62/traccar-link`, **dal 26/11/2026 sul dominio aziendale
`https://qrbirs.fsbusitalia.com/`** (record DNS CNAME verso `gvasta62.github.io` creato dal collega Caimmi, file `CNAME`
nel repository, certificato HTTPS di GitHub, «Enforce HTTPS» attivo). Gli indirizzi `gvasta62.github.io/traccar-link/...`
qui sotto restano validi: rimandano al nuovo dominio, con il `#` (codice dei QR) e senza ristampe.
Da usare nei messaggi nuovi: `https://qrbirs.fsbusitalia.com/configura/`, `/avvia/`, `/ferma/`.
Indirizzi originali:

- https://gvasta62.github.io/traccar-link/configura/  (solo la prima volta)
- https://gvasta62.github.io/traccar-link/avvia/      (prima di partire)
- https://gvasta62.github.io/traccar-link/ferma/      (a fine servizio)

Come funzionano: ogni pagina apre lo schema `org.traccar.client://` (su Android con un
`intent://`, che porta al Play Store se l'app manca): `action/start`, `action/stop`, oppure
`config?...` con le impostazioni. La configurazione l'app la chiede in conferma e non avvia il
tracciamento. Nessun link porta l'ID del telefono.

Impostazioni (in `apri-traccar.js`, `IMPOSTAZIONI`; chiavi da `lib/preferences.dart` di
traccar-client):

| chiave | valore | perché |
|---|---|---|
| url | http://supporto.fsbusitalia.com:5055 | lo stesso dei link dell'amico, scelto dall'utente |
| interval | 5 | 5 secondi, voluto dall'utente |
| distance | 0 | di serie l'app manda anche ogni 75 m: a 0 conta solo il tempo |
| angle | 0 | niente invii extra in curva |
| heartbeat | 300 | almeno una posizione ogni 5 minuti anche a bus fermo |
| accuracy | highest | su iPhone l'intervallo vale solo con la precisione massima |
| buffer | true | memorizza quando manca la rete |
| stop_detection | false | dal 30/11/2026: acceso, a bus fermo l'app spegneva il GPS e su iPhone il telefono restava muto 47-50 minuti; spento manda ogni 5 s anche da fermo (più batteria: telefono in carica). I conducenti già configurati devono ritoccare «configura» |

Per cambiare qualcosa: si modifica `apri-traccar.js`, poi commit e push; GitHub Pages pubblica
da solo in un paio di minuti. Le pagine sono pubbliche: contengono solo l'indirizzo del server.
Funziona uguale su Mac e Windows (solo file statici, nessuna compilazione).


## QR posizione del bus (23/11/2026)

- `posizione/`: la mappa pubblica che si apre dal QR di una linea (`#t=<codice>`, il codice non è nel repository).
- `abbina/`: l'abbinamento dei telefoni alle linee. Parte comune in `abbina.js` e `abbina.css`; una pagina per linea in
  `abbina/<linea>/`, generata da `modello_linea.html` con `qr_posizione/crea_linea.py` (nome e colore in
  `qr_posizione/linee.json`); `abbina/` elenca le linee ed è la pagina dell'amministratore.
- `percorsi/<linea>.json`: percorso (una shape per direzione), fermate, e per ogni direzione fermate con i metri lungo il
  percorso, corse con gli orari e calendario, dal GTFS, scritti da `qr_posizione/gtfs_percorsi.py` (24/11/2026); li
  disegnano la mappa pubblica e la mappa di abbinamento, e la mappa pubblica ne ricava i minuti all'arrivo alla fermata
  scelta dal passeggero («Quanto manca alla tua fermata?»).
- `bus/<nome>/`: link brevi per i biglietti in app (26/11/2026), `https://qrbirs.fsbusitalia.com/bus/<nome>`; aprono
  `posizione/#t=<codice>`. **Contengono il codice della linea** (pubblico come le locandine, scelta dell'utente); li scrive
  `qr_posizione/crea_linea.py`.
- `sala/`: la mappa della sala operativa (26/11/2026), tutte le linee insieme in sola lettura; i codici stanno nel
  collegamento dopo il `#`, scritto da `qr_posizione/crea_sala.py`; `sala/linee.json` ha solo nomi e colori.
- `storico/`: **verifica su storico** (28/11/2026), `https://qrbirs.fsbusitalia.com/storico/`: linea e giorno, replay del
  viaggio da 1x a 20x con l'orario, check-in e check-out alle fermate confrontati con l'orario GTFS. Accesso con l'utenza
  dell'operatore della linea o di amministratore. Dettagli in `qr_posizione/LEGGIMI.md`.
- `img/`: logo bianco e scia del piede (grafica Busitalia 05_2026).

Nessuna credenziale nelle pagine: l'operatore scrive la sua utenza, che resta nella scheda del browser. Dettagli in
`tracker_corse_sostitutive/qr_posizione/LEGGIMI.md`.

## Pagina principale (30/11/2026)

`https://qrbirs.fsbusitalia.com/` (`index.html`) con la grafica Busitalia (blu 18213E, verde 00665B, rosso DD052B, logo
e scia del piede), tema scuro e adatta al telefono. Due sezioni separate, su richiesta dell'utente: **Per il
conducente** (1 scarica l'app: Google Play e App Store, con i QR che si vedono solo su schermi larghi; 2 configura;
3 avvia; 4 ferma: ognuno con la figura della sua pagina, cliccabile) e **Per la sala operativa** (abbinamento e verifica
su storico, figure con dati dimostrativi). La mappa della sala non c'è: senza i codici non mostra nulla. Figure in `img/`
(`cmd_*.webp` dalle schermate di `qr_posizione/img_manuale`, `qr_*.png` fatti con segno).

## Tre aree: autisti, gestori delle linee, amministratori (30/11/2026)

Richiesta dell'utente: il sito diviso per pubblico, e la mappa di tutte le linee e lo storico **solo per gli amministratori**.

- `/` pagina iniziale con le tre aree (stile comune in `home.css`).
- `/autisti/`: scarica l'app (Google Play, App Store), configura, avvia, ferma. I link `/configura/`, `/avvia/`, `/ferma/` dei
  messaggi WhatsApp non cambiano.
- `/gestori/`: le quattro linee, ognuna con «Abbina il telefono» (`/abbina/<linea>/`, utenza `op-<linea>`) e la mappa dei passeggeri.
- `/amministratori/`: accesso con l'utenza Traccar di amministratore (controllo sul campo `administrator` di `/api/users`), poi
  «Tutte e quattro le linee insieme» (`/sala/`) e «Verifica su storico» (`/storico/`). La chiave resta in `sessionStorage`
  (`admin_chiave`, solo quella scheda) ed è condivisa con sala e storico, che rifanno lo stesso controllo: con l'utenza di un
  gestore rispondono «Pagina riservata agli amministratori».
- **Collegamento della sala, senza credenziali** (chiesto dall'utente lo stesso giorno: gli operatori BIRS non sono
  amministratori): `/sala/#<linea>=<codice>&…&storico=<codice>`, fatto da `qr_posizione/crea_sala.py`. Mappa con i codici dei
  QR (come prima); il link «Verifica su storico» apre `/storico/` con lo stesso «#»: dati dell'utente QR (registro
  `abbinamenti`, punti notevoli) col codice della linea, percorso ed eventi col codice dell'utenza **`storico-linee-qr`**
  (`qr_posizione/crea_utente_storico.py`): sola lettura, vede solo i telefoni passati dalle linee QR, che `abbina.js` le
  aggiunge a ogni abbinamento e non le toglie con «Interrompi».
- **Senza «#»** sala e storico chiedono l'utenza di amministratore: per ogni linea l'utente `qr-<linea>` (telefoni con
  `/api/devices?userId=`, ultima posizione con `/api/positions?deviceId=`, attributi da `/api/users/<id>`). Gli operatori
  `op-<linea>` non entrano più nello storico con la loro utenza.
- Provato il 30/11 con Traccar simulato (Playwright): amministratore dentro su tutte e tre le pagine, operatore respinto.
- Restano raggiungibili senza accesso solo le pagine pubbliche (QR, `/bus/`, `/posizione/`, i tre link del conducente):
  la protezione delle pagine riservate è l'accesso a Traccar, i file HTML sono comunque pubblici su GitHub.

## Verona – Orio con tre bus (11/12/2026)

La linea `bergamo` ha tre bus (più uno di scorta, che si abbina al posto di uno dei tre): caselle **«Bus 1», «Bus 2»,
«Bus 3»** (attributo `direzioni` dell'utente qr-bergamo, scritto da `crea_linea.py --direzioni "Bus 1" "Bus 2" "Bus 3"`,
telefoni già abbinati conservati). I tre bus girano nei due sensi: il verso non sta nella casella ma si riconosce dal
GTFS. `posizione/`: se il nome della casella non contiene «→», l'etichetta aggiunge il verso della corsa riconosciuta
(elenco: «Bus 1 · verso Verona Porta Nuova»; sulla mappa la forma breve col capolinea GTFS, «Bus 1 → Verona PN»);
un `ResizeObserver` avvisa Leaflet quando la scheda dei bus sotto la mappa si allunga (con tre righe i bus finivano fuori
inquadratura). `sala/`: «<linea> · Bus 1 · verso …», etichetta sotto per chi va nel secondo verso GTFS. Le linee con
caselle già col verso («Crotone → Perugia») restano come prima.

## Mantieni attiva la CPU (11/12/2026)

`apri-traccar.js`: `wakelock: true` nella configurazione del link `configura/` (Traccar Client › Impostazioni avanzate ›
«Mantieni attiva la CPU», solo Android; `buffer: true` = «Memorizzazione offline» c'era già). Nota Android nella pagina
configura, nella pagina `autisti/` e un passo nuovo in `autisti/telefono/`. Chi era già configurato ritocca configura.

## Prepara il telefono (30/11/2026)

`autisti/telefono/`: istruzioni per batteria, sospensione e posizione (Samsung verificato su A55, altri Android, iPhone),
perché nessun link le può impostare. Collegata dall'area autisti. Dettagli in `qr_posizione/LEGGIMI.md`.

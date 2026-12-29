# Ultima Carta

Gioco di carte online per gruppi di amici: si apre nel browser, senza installare nulla e senza registrarsi.

![Il tavolo di gioco su PC](tavolo-desktop.png)

## Cosa fa

- Stanze private con un codice da condividere
- Un mazzo in più ogni 10 giocatori, fino a 50 per stanza
- Regole della casa attivabili, comprese carte speciali aggiuntive
- Rientro automatico se un giocatore perde la connessione
- Musica, effetti sonori e animazioni, su telefono e PC

<img src="tavolo-telefono.png" alt="Il tavolo di gioco su telefono" width="260">

## Come funziona

Non c'è un server di gioco: i browser si collegano tra loro con WebRTC, tramite la libreria PeerJS. Il browser di chi crea la stanza fa da arbitro e invia a ogni giocatore solo le proprie carte. Le regole sono separate dalla rete e dall'interfaccia, così si possono provare da sole.

Tutto il gioco è in un solo file, `index.html`. Le impostazioni si cambiano nel blocco `CONFIG` in cima al file.

**Tecnologie:** HTML, CSS, JavaScript, WebRTC (PeerJS 1.5.5, licenza MIT).

## Come è stato realizzato

Ho definito l'idea, le regole e le funzionalità. Il codice è stato generato da un assistente AI (Claude).

# AutoHub 2.2.5 · VPN per AutoHub · edizione con motore Firefox

By Zicspanico · 13 dicembre 2026

Aggiornamento per **AutoHub Connect Parking** e **AutoHub Connect**, edizione con motore Firefox (**2.2.5**, telefoni ARM a 64 bit). Stesse novità dell'edizione normale 2.1.7. Si installa **sopra** la versione attuale, senza disinstallare: dati, prova e attivazione restano. Parking propone l'aggiornamento da sola e aggiorna anche Connect.

## Novità della 2.2.5 · VPN per AutoHub
- Nuova pagina **VPN** sul telefono: **solo AutoHub** passa dalla tua VPN (pagine web, TV, radio e playlist). Il resto del telefono e **Android Auto restano sulla connessione normale**: l'app della VPN si lascia spenta e Android Auto non dà più errore.
- **WireGuard (consigliata, cifrata)**: carichi il file WireGuard del tuo servizio VPN (per esempio NordVPN › Configurazione manuale › WireGuard › Scarica configurazione; vanno bene anche Proton, Surfshark, Mullvad…). Con NordVPN scegli il **Paese**: Italia, Germania, Regno Unito, Stati Uniti, Paesi Bassi, Svizzera, Francia, Spagna.
- **SOCKS5** in alternativa, con le credenziali di servizio del tuo VPN: cambia il Paese da cui risulti, ma non è cifrata. Funziona su tutti i telefoni.
- Pulsante **Prova la VPN**: mostra da dove risulti collegato con e senza VPN.
- Attivazione, aggiornamenti e servizi di AutoHub restano sempre sulla connessione normale.
- Serve un tuo abbonamento VPN: AutoHub non include server VPN. Lo Streaming con motore Firefox per ora usa la connessione normale.

## Già incluso dalla 2.2.4
- **Nuova sigla di AutoHub**: all'avvio sullo schermo dell'auto parte la sigla animata di **10 secondi con la musica**, la stessa dell'edizione privata. Se è in corso una telefonata o un'altra app sta usando l'audio, la sigla resta muta; con le indicazioni del navigatore la musica si abbassa. Si salta toccando lo schermo, come prima.

## Già incluso dalla 2.2.3
- **Tasti avanti/indietro dello stereo e del volante**: **un clic** va avanti o indietro di **5 secondi**; **doppio clic veloce** passa al video, brano o file successivo / precedente. Vale per YouTube, pagine web, musica e video del telefono, film e serie della TV. Sul telefono, nella pagina principale, si sceglie quanti secondi (3, 5, 10, 30) oppure «Solo cambio brano». Radio e canali in diretta cambiano stazione con un clic.
- **Radio con video**: il tasto «📺 Guarda il video» ora si vede anche su Parking (prima restava nascosto sotto il logo sugli schermi larghi) e il collegamento al video vale per tutte le radio che ce l'hanno, anche quelle aggiunte a mano.
- **Radio a schermo intero**: nuovo tasto **‹ Indietro** accanto a ⏮ ⏯ ⏭; cambiando radio si resta a schermo intero se anche la successiva ha il video; tasto **proporzioni** (Adatta, Riempi, Allunga, 16:9, 4:3).

## Correzioni già incluse dalla 2.2.2
- **Radio**: l'elenco delle radio pronte mancava nella Parking 2.1.3 (la Radio partiva vuota). Ora c'è.
- **Telefonate e messaggi vocali**: la radio va in pausa e riparte da sola alla fine; con le indicazioni del navigatore si abbassa soltanto.
- **Radio con Maps**: passando a un'altra app di Android Auto la radio continua in sottofondo; scollegando l'auto si mette subito in pausa e dopo 30 secondi si ferma.
- **Un suono alla volta**: aprendo YouTube, Web, TV o Mirroring la radio si ferma.

## Novità

### 📻 Radio
- Nuovo riquadro **Radio** sullo schermo dell'auto e pagina **Radio** sul telefono, dove scegli le radio da avere in auto, l'ordine e i preferiti. Puoi aggiungere qualsiasi radio con il suo link.
- Centinaia di web radio italiane già pronte, con i **loghi ufficiali**.
- **Brano in onda** e **brani trasmessi**, anche per le radio che usano lo streaming HLS (RTL 102.5, RDS, Radio Italia, m2o…).
- **Radio con video** (📺): per le radio che trasmettono anche le immagini dallo studio, «Guarda il video» e schermo intero.
- **Testi delle canzoni** quando sono disponibili, a tempo con la musica (servizio aperto LRCLIB).
- Si ricollega da sola se la rete cade per un momento.

### 📺 TV · le tue playlist
- Nuovo riquadro **TV** sullo schermo dell'auto e pagina **TV** sul telefono.
- Aggiungi le **tue** playlist **M3U / M3U plus**: con il link del tuo server oppure con un file sul telefono.
- Con i servizi di tipo **Xtream** (link `get.php?username=…&password=…`) AutoHub chiede al server, una categoria alla volta:
  - **TV in diretta**, con i loghi e la **guida programmi** (in onda ora e dopo);
  - **Film**, con le locandine;
  - **Serie TV**, divise per **stagioni ed episodi**.
- **Ricerca** con tastiera grande sullo schermo e **microfono** per dettare.
- **Preferiti** (tieni premuto), ultimo canale ricordato, cambio canale anche dai tasti del volante.
- **Proporzioni** del video: Adatta, Riempi, Allunga, 16:9, 4:3.
- Riconnessione automatica se il segnale cade.

**Importante:** AutoHub è **solo un lettore**, come VLC. Non contiene canali, film o playlist: ognuno usa le playlist che possiede, solo con contenuti che ha il diritto di vedere. Il link della playlist, che spesso contiene nome utente e password, resta **solo sul telefono**.

Per dettare nella ricerca serve il permesso del microfono: sul telefono, AutoHub › **Microfono**.

## Download

- [AutoHub Connect Parking 2.2.5](https://github.com/zicspanico-cmd/zikar-midi-privacy/releases/download/autohub-radio-tv-2.2.5/AutoHub-Connect-Parking-2.2.5.apk) (versionCode 225)
- [AutoHub Connect 2.2.5](https://github.com/zicspanico-cmd/zikar-midi-privacy/releases/download/autohub-radio-tv-2.2.5/AutoHub-Connect-2.2.5.apk) (versionCode 285) · si installa da Parking: «Installa AutoHub Connect con Firefox»

Certificato originale. Si installa sopra la versione attuale, senza disinstallare.

SHA-256 APK:
- Parking 2.2.5 `a68559132d587958155d1bf87630518319ec06721dddeb5ef0743237915b5683`
- Connect 2.2.5 `cb01fff23816821d8eb9150d1dbb61cbaa6c000b1f6f8193c3981e3e5e0860fd`

Supporto: zikarmidi.support@gmail.com

[English](README.md) · **Italiano**

# Check Impact

**Scacchi 2D puliti, con l'impatto di un picchiaduro arcade.** Demo gratuita per Windows.

### [Scarica la demo per Windows](https://github.com/0xdevpp/check-impact/releases/latest/download/CheckImpact-demo-windows.zip)

115 MB, Windows 10/11 a 64 bit, nessuna installazione. In inglese, italiano, tedesco e francese.

![Partita contro il bot](partita.png)

| Scacco matto | Forchetta | Menu |
|---|---|---|
| ![Scacco matto](scacco-matto.png) | ![Forchetta](forchetta.png) | ![Menu](menu.png) |

### Game Review con Stockfish
![Game Review](game-review.png)

Precisione dei due giocatori, grafico del vantaggio, voto di ogni mossa e mossa migliore con la freccia verde.

## Come si avvia
1. Estrai tutto lo zip in una cartella dal percorso corto, per esempio `C:\Giochi\CheckImpact`.
2. Apri `CheckImpact.exe`.
3. Il gioco parte in inglese: per l'italiano apri **SETTINGS** e scegli **ITALIANO**.

Il gioco non ha una firma digitale, quindi Windows può mostrare l'avviso SmartScreen. Se lo hai scaricato da questa
pagina, scegli **Ulteriori informazioni** e poi **Esegui comunque**.

## Cosa c'è nella demo
- **Vs Bot**, da principiante a gran maestro.
- **Online**: crea una stanza e manda il codice di 5 lettere a un amico, ovunque sia, oppure gioca una partita rapida. Niente da configurare.
- **Nome ed ELO**: parti da 400 e dopo 3 partite di piazzamento il gioco calcola il tuo livello vero. Gli amici lo vedono online.
- **Titoli** da mostrare accanto al nome: **GM** in argento a 2500 ELO, e uno segreto per chi finisce la Storia.
- **Storia**: 5 boss con regole speciali.
- **2 giocatori** sullo stesso computer.
- Fermo immagine, slow motion, crepe e callout per catture, scacchi, forchette e inchiodature.
- **Game Review** a fine partita, con Stockfish 19 già incluso.
- **Frecce e caselle segnate** col tasto destro.
- **Annulla mossa** permesso o vietato, a scelta prima di iniziare.
- **Lingua**, **schermo** (intero, finestra o senza bordi) ed **effetti** (pieni, ridotti o spenti) dalle Impostazioni.
- Un giudizio su ogni tua mossa: `!!` `!` `?!` `?` `??`

Le mosse online passano da un servizio di messaggi pubblico e gratuito (MQTT): nome e mosse non sono privati.

## Comandi
- **Muovere**: clic o trascinamento. Durante il turno dell'avversario puoi preparare la mossa: tasto destro per annullarla.
- **Frecce**: trascina col tasto destro. Clic destro su una casa per segnarla. Lo stesso gesto le toglie, un clic sinistro le toglie tutte. Shift, Ctrl e Alt cambiano colore.
- **Game Review**: tasti freccia, pulsanti, oppure clic sulle mosse o sul grafico.

## Crediti
- Pezzi: grafica di un altro gioco, usata con il permesso dell'autore.
- Font, effetti e suoni: originali, creati per Check Impact.
- [Stockfish 19](https://stockfishchess.org), motore libero con licenza GPL-3.0: incluso non modificato, con licenza e autori nella sua cartella ([codice sorgente](https://github.com/official-stockfish/Stockfish/tree/sf_19)).
- Realizzato con Unity 6. Caratteri di riserva: Liberation Sans (SIL Open Font License).

Questa pagina contiene solo la demo, non il codice sorgente.

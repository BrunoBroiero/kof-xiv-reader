# KOF XIV Reader

[English](README.md) · [Español](README.es.md) · [Deutsch](README.de.md) ·
[Français](README.fr.md) · **Italiano** · [Português](README.pt.md) ·
[日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) ·
[繁體中文](README.zh-TW.md)

> Questa traduzione non è stata controllata da una persona di lingua italiana. Le
> correzioni sono benvenute.

Una mod con lettore di schermo per **THE KING OF FIGHTERS XIV** (Steam, PC). Legge i menu,
la storia, le liste di comandi, le prove e il testo a schermo con il lettore di schermo che
già usi (NVDA, JAWS, ...), nella lingua in cui gira il gioco.

Di Bruno Broiero, con l'aiuto di Claude.

## Cosa fa

- **Menu e opzioni**: la schermata in cui sei, la voce selezionata e la sua descrizione,
  ogni impostazione e il suo valore.
- **Comandi**: quale dispositivo usa ogni giocatore e a cosa è assegnata ogni azione, tasti
  della tastiera e pulsanti del controller.
- **Modalità storia**: ogni riga di dialogo e ogni finale.
- **Liste di comandi**: come si esegue ogni mossa, in cinque notazioni (F10 le cambia).
- **Prove e tutorial**: la combo richiesta, passo per passo, e il testo di ogni lezione.
- **Selezione del personaggio, dati del giocatore, galleria, menu online e replay.**
- **Descrizioni**: con il cursore su un personaggio o su uno scenario, F2, F3 o la levetta destra dicono che aspetto ha.
- **Il combattimento, a richiesta**: vita, barre di potenza e il cronometro della modalità
  a tempo (vedi i tasti).
- **Avvisi, conferme e messaggi di sistema**, ovunque compaiano.

## Download

L'ultima versione è in [Releases](../../releases): uno zip con i tre file qui sotto e
questo README in tutte le lingue del gioco.

## Installazione

Servono la versione Steam per PC di KOF XIV, Windows x64 e un lettore di schermo in
esecuzione.

**Sono supportate solo le copie ufficiali.** Il mod è fatto per la versione ufficiale attuale del gioco. Su una copia craccata, modificata o non aggiornata può funzionare male, e i problemi che si verificano solo lì non verranno corretti.

Copia i tre file dello zip nella cartella del gioco, accanto a `kofxiv.exe`:

```
winmm.dll
prism.dll
tolk.dll
```

Avvia il gioco. La mod dice "KOF XIV Reader" appena è in funzione. Nessun file del gioco
viene modificato o rinominato.

Per disinstallare, elimina quei tre file, e la cartella `docs` se c'è.

## Tasti

Fuori da un incontro:

| Tasto | Cosa fa |
|-------|---------|
| F1, o stick destro a sinistra o a destra | Legge tutto ciò che la schermata ha da leggere |
| F2, o stick destro in su | Elemento precedente |
| F3, o stick destro in giù | Elemento successivo |
| Su / Giù | Come F2 e F3, nelle schermate in cui le frecce non muovono nulla: liste comandi, tabelle, titoli di coda |
| F10, o clic dello stick destro | Cambia come si dicono i comandi, tra cinque notazioni |

In un incontro, gli stessi tasti leggono la vita e le barre power (POWER) del gioco:

| Tasto | Cosa fa |
|-------|---------|
| F1, o clic dello stick destro | Entrambi i giocatori: vita e power. In Sfida a tempo, il tempo trascorso |
| F2, o stick destro a sinistra | Vita del giocatore 1 |
| F3, o stick destro in su | Power del giocatore 1 |
| F4, o stick destro a destra | Vita del giocatore 2 |
| F5, o stick destro in giù | Power del giocatore 2 |
| F10 | Cambia la notazione dei comandi |

In una prova e nel tutorial i tasti continuano a leggere la combo e la lezione, non la
vita: vedi la sezione seguente.

Sempre:

| Tasto | Cosa fa |
|-------|---------|
| F11, o i due clic degli stick insieme | Spegne il lettore e lo riaccende. Ogni avvio parte con il lettore acceso |
| F7 | Smette di parlare |
| F8 | Dice quale screen reader ha trovato la mod |
| F9 | Segna questo momento nel log, in silenzio: "il problema è qui" |

## Cosa leggono F1, F2, F3 e lo stick destro

Molte schermate mostrano più di ciò che c'è sotto il cursore: una lista comandi, la
tabella di un risultato, i titoli di coda, la combo di una prova. La mod non legge tutto
all'arrivo, perché sarebbe lunghissimo. Lo conserva e lo consegna con questi tasti: F3
passa all'elemento successivo, F2 torna al precedente, F1 dice tutto in una volta. Alla
fine, F3 non dice nulla: così sai che non c'è altro. Sul pad, lo stick destro fa lo
stesso: giù è F3, su è F2, sinistra o destra è F1.

Cosa sia un elemento dipende dalla schermata:

- **Lista comandi** (dal menu pausa): ogni mossa con il suo input. Funzionano anche Su e
  Giù. Sinistra e Destra cambiano pagina, come nel gioco. F10 cambia la notazione e
  ripete la mossa nella nuova.
- **Prova**: ogni passo della combo. All'inizio la combo viene detta per intero. Durante
  l'incontro, tasti e stick restano sulla combo invece che sulla vita: F3 o stick giù il
  passo successivo, F2 o stick su il precedente, F1 o stick di lato la combo intera, e il
  clic cambia la notazione. Le frecce muovono il lottatore, non il lettore. Se apri la
  lista comandi dalla pausa, i tasti leggono la lista; chiudendola torna la combo.
- **Tutorial**: ogni frase della lezione. Tasti e stick come in una prova.
- **Risultato**, alla fine di un incontro: la battuta del vincitore viene detta da sola,
  ed è anche la prima riga di ciò che resta conservato, quindi i tasti la ripetono.
  Seguono bonus e punti, una riga per elemento.
- **Titoli di coda**: troppo lunghi per leggerli alla velocità dello schermo. F3 e F2 li
  scorrono per pagine.
- **Dati giocatore**: i dati del personaggio e i gradi, una riga per elemento. Il profilo
  si legge solo con F1-F3, perché lì le frecce muovono il menu.
- **Scegli l'ordine**: F1 ripete contro chi si combatte.
- **Avvisi**: F1 dice il messaggio, i suoi dettagli se ne ha, e l'opzione selezionata.
  F2, il messaggio e l'opzione. F3, solo i dettagli.

## I cinque modi di dire un comando

Nel gioco un comando è una fila di immagini: frecce, tasti, un più. La mod la trasforma in
parole e, poiché i giocatori arrivano da posti diversi (la sala giochi, i forum, o nessuno
dei due), offre cinque modi di sentire la stessa cosa. F10, o un clic dello stick destro,
passa da uno all'altro, e quello scelto resta per la volta successiva.

Lo stesso comando, un quarto di cerchio avanti e pugno forte, in tutti e cinque:

| Notazione | Come suona |
|---|---|
| Normal | giù, diagonale giù avanti, avanti più Pugno forte |
| Arcade | quarto di cerchio avanti, Pugno forte |
| Arcade semplificato | QCF, C |
| FGC | 2 3 6, Pugno forte |
| FGC semplificato | 2 3 6, C |

- **Normal** nomina ogni freccia e non dà nulla per scontato. Il più lungo da sentire e
  quello da cui partire: una diagonale si chiama diagonale, così un input non viene mai
  preso per due.
- **Arcade** nomina la forma che disegna la mano invece delle frecce che attraversa:
  quarto di cerchio, mezzo cerchio, dragon punch e i loro inversi. È come i giocatori si
  dicono un comando a voce.
- **FGC** usa le cifre del tastierino numerico, quelle che scrive la comunità: 2 è giù, 6
  è avanti, 3 la diagonale tra le due. Avanti è dove guarda il tuo lottatore, quindi le
  cifre non cambiano quando cambi lato.
- **Semplificato** non aggiunge nulla di suo, accorcia i due di sopra: la forma diventa
  quello che un giocatore scrive (QCF, HCB, DP) e i tasti diventano le lettere del cabinato,
  A pugno leggero, B calcio leggero, C pugno forte, D calcio forte. Il più rapido da
  sentire, una volta che l'abbreviazione è tua.

Due tasti disegnati attaccati si premono insieme, e sono uniti da un più in ogni
notazione. Una serie di frecce che nessuna forma spiega viene letta freccia per freccia:
più lunga, ma mai sbagliata.

## Segnalare un problema

Premi **F9** nel momento in cui qualcosa viene letto male, chiudi il gioco normalmente e
invia `KofXIVReader.log` dalla cartella del gioco (la sessione precedente è conservata come
`KofXIVReader.prev.log`). Non serve annotare cosa hai sentito: il registro ha le parole
esatte.

## Codice sorgente

Il codice non è ancora pubblico; lo sarà quando la mod si sarà assestata nell'uso. Quello
che viene pubblicato qui è libero da scaricare e usare.

La mod contiene due file non suoi, `prism.dll` e `tolk.dll`, entrambi da
[PRISM](https://github.com/ethindp/prism) con licenza Mozilla Public License 2.0: vedi
[THIRD-PARTY.md](THIRD-PARTY.md).

## Traduzioni

Questo README è fornito in tutte le lingue del gioco. Solo le versioni inglese e spagnola
sono state controllate da un parlante; le correzioni alle altre sono benvenute.

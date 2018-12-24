Benvenuto nella Poker wiki! <br> <br>
Se sei curioso/a di comprendere meglio il progetto puoi leggere la seguente guida, strutturata in varie parti che copriranno tutti i suoi aspetti. Buona lettura!

# Iniziamo!
Il corso da cui è nato questo progetto copre molti aspetti avanzati di Java, di cui ne cito alcuni: programmazione server-side tramite Sockets, programmazione concorrente, interfacce grafiche con Swing. Pertanto, per applicare questi concetti Poker è stato pensato e realizzato per questa piattaforma.

# Funzionamento del gioco
La variante su cui ci si è focalizzati è la Texas Hold'em, poiché sufficientemente complessa da progettare e implementare e perché è piuttosto popolare in tutto il mondo. In particolare, a seconda del contesto, esistono alcune modalità di questa variante. <br>
Quelle implementate in questo progetto sono la **Fixed Limit**, molto praticata dai principianti, e la **No Limit**, praticata dai professionisti. La seconda, a titolo informativo, è quella che viene adottata in quasi tutti i casinò. <br>
In ogni caso, saranno approfondite nei prossimi paragrafi. 

# Logica server-side
Lato server è in esecuzione un Thread, denominato **Game**, incaricato di gestire la logica del gioco. Essendo i turni del Poker composti da fasi differenti fra loro è molto intuitivo modellare il match mediante un automa a stati finiti: <br>
<p align="center">
<img src="https://github.com/Pool97/Poker/blob/master/state_chart.png" alt=octocat/>
</p>
<p>
Game implementa quindi lo <a href="https://en.wikipedia.org/wiki/State_pattern"> State pattern</a> per integrare in stile OOP la logica dell'automa. <br>
Nel momento in cui il Server è istanziato viene avviato il Thread e impostato allo stato iniziale *StartGame* per poi essere messo in pausa. Lo stato riprendere a essere eseguito una volta che tutti i giocatori sono intenzionati a iniziare il match.
Prima di commentare il funzionamento generale dell'automa è opportuno elencare, con un breve commento, tutti gli stati di cui è composto: 
* _StartGame_: è lo stato iniziale. Si occupa di configurare il match e informare i giocatori che il match può iniziare;
* _StartTurn_: l'automa si trova in questo stato ogni qualvolta termina un turno. Decreta il vincitore del match, nell'eventualità che ci sia, e in caso contrario aggiorna i blinds, le posizioni dei giocatori e trasmette ad ognuno di essi la nuova mano;
* _ForcedBets_: si occupa di ritirare i blinds relativi al turno e gli ante ad ogni giocatore;
* _XRound_: la "X" intende raggruppare tutti gli stati dell'automa che si occupano di gestire un giro di puntate. Infatti, a seconda della modalità e della fase del turno, le regole sulle puntate possono variare e l'ereditarietà OOP è indispensabile per tenere a un livello più astratto gli aspetti in comune dei vari stati di Round;
* _Flop_: è lo stato in cui vengono scoperte le prime tre Community Cards;
* _River_: è lo stato in cui viene scoperta la quarta Community Card;
* _Turn_ : è lo stato in cui viene scoperta la quinta e ultima Community Card;
* _Showdown_ : si occupa di stabilire chi è il vincitore del turno, ossia chi ha fatto la miglior combinazione tra le carte della propria mano e le Community Cards;
* _TurnEnd_ : simboleggia il termine del turno attuale. Vengono trasmessi i nomi dei giocatori che hanno perso il match, se ve ne sono, e vengono restituite al dealer tutte le carte per essere rimescolate. 

Il Game contiene al suo interno un oggetto PokerState, ossia lo stato in cui si trova ad un certo istante l'automa.
Ogni stato aderisce all'interfaccia PokerState, quindi implementa il metodo goNext che permette di eseguire ciò per cui lo stato è stato progettato e impostare il prossimo stato. <br>
Quando il metodo termina la propria esecuzione, Game effettua una transizione dallo stato attuale a quello successivo. 


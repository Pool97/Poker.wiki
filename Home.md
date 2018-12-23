Benvenuto nella Poker wiki! <br> <br>
Se sei curioso/a di comprendere meglio il progetto puoi leggere la seguente guida, strutturata in varie parti che copriranno tutti i suoi aspetti. Buona lettura!

# Iniziamo!
Il corso da cui è nato questo progetto copre molti aspetti avanzati di Java, di cui ne cito alcuni: programmazione server-side tramite Sockets, programmazione concorrente, interfacce grafiche con Swing. Pertanto, per applicare questi concetti Poker è stato pensato e realizzato per questa piattaforma.

# Funzionamento del gioco
La variante su cui ci si è focalizzati è la Texas Hold'em, poiché sufficientemente complessa da progettare e implementare e perché è piuttosto popolare in tutto il mondo. In particolare, a seconda del contesto, esistono alcune modalità di questa variante. <br>
Quelle implementate in questo progetto sono la **Fixed Limit**, molto praticata dai principianti, e la **No Limit**, praticata dai professionisti. La seconda, a titolo informativo, è quella che viene adottata in quasi tutti i casinò. <br>
In ogni caso, saranno approfondite nei prossimi paragrafi. 

# Logica server-side
Lato server è in esecuzione un Thread, denominato Game, incaricato di gestire la logica del gioco. Essendo i turni del Poker composti da fasi differenti fra loro è molto intuitivo modellare il match mediante un automa a stati finiti. <br>
Per tale thread, si è deciso quindi di adottare lo [State pattern](https://en.wikipedia.org/wiki/State_pattern) in modo da integrare in stile OOP la logica dell'automa. <br>
Prima di commentare il funzionamento generale dell'automa è opportuno elencare, con un breve commento, tutti gli stati di cui è composto:

* _StartGame_: è lo stato iniziale. Si occupa di configurare il match e informare i giocatori che il match può iniziare;
* _StartTurn_: l'automa si trova in questo stato ogni qualvolta termina un turno. Decreta il vincitore del match, nell'eventualità che ci sia, e in caso contrario aggiorna i blinds, le posizioni dei giocatori e trasmette ad ognuno di essi la nuova mano.
* _ForcedBets_: si occupa di ritirare i blinds relativi al turno e gli ante ad ogni giocatore
* _XRound_: la "X" intende raggruppare tutti gli stati dell'automa che si occupano di gestire un giro di puntate. Infatti, a seconda della modalità e della fase del turno, le regole sulle puntate possono variare e l'ereditarietà OOP è indispensabile per tenere a un livello più astratto gli aspetti in comune dei vari stati di Round. 






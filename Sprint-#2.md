## Sprint goal
L'obiettivo che ci siamo prefissati in questo secondo sprint è riuscire a completare le funzionalità che avevamo listato in sede di stesura del product backlog. Una volta che lo sprint sarà terminato, desideriamo possedere un prodotto che, pur essendo ancora un MVP per via di una UI approssimativa, sia sostanzialmente completo e stabile nelle sue funzionalità core e di contorno e, nonostante conservi indubbiamente notevole margine di miglioramento, possa essere utilizzato nell'ambito per cui era stato inizialmente concepito.

## Sprint Planning
### Sprint backlog
Analogamente a quanto fatto nel primo sprint report, alleghiamo qui un link drive allo sprint backlog che abbiamo impostato, compilato e corredato di burndown chart: [questo link al Google sheets](https://drive.google.com/file/d/1LJR3sjYrmAKZr6SoqEQ0CGh1glevayiI/view?usp=sharing).

Si noti che questo Google Sheet contiene sia lo sprint backlog #1 sia lo sprint backlog #2; per visualizzare l'uno o l'altro sarà sufficiente selezionare il foglio corrispondente.

### Project Board
Qui si può trovare la project board del progetto [questo link](https://github.com/Pappol/UniBuk/projects/2).

## Sprint
### Problemi branching strategy
Memori dei problemi contro cui ci siamo scontrati durante la prima iterazione, abbiamo deciso di sperimentare una nuova strategia di branching: anziché creare branch diversi per ogni momento di sviluppo (api, fronten, etc), abbiamo deciso di suddividere i branches per features, in modo che in ognuno di questi branch si potesse lavorare più flessibilmente a ogni fase dello sviluppo. Inizialmente pensavamo di far corrispondere le ‘features’ con le user stories, ma abbiamo subito abbandonato l’idea in quanto ci avrebbe portati ad avere fin troppi branches, rendendo la repository del progetto confusionaria e difficile da mantenere. 
 
Abbiamo quindi deciso di raggruppare ulteriormente le varie user stories in cluster; questi ultimi erano contenitori di diverse user stories (non più di 3) che andavano a lavorare su feature simili, o comunque erano logicamente collegate. Alcune user stories (si vedano la 03 o la 09) sono rimaste spaiate proprio per via del fatto che non rientravano completamente in nessuno dei clusters e risultavano scollegate anche fra di loro: per mantenere organica e consistente la struttura dei cluster, abbiamo deciso quindi di tenere quelle user stories separate.
 
A questo punto abbiamo creato un branch per ogni cluster o user story spaiata, in cui siamo andati a fare tutto il lavoro relativo al contenuto degli stessi. Il risultato ha premiato il maggior lavoro e tempo impiegati in sede di progettazione, dal momento che il lavoro, la gestione e il mantenimento dei branches sono risultati notevolmente più semplici rispetto a quanto non fossero nella prima iterazione, e cci ha risparmiato le confusionarie sedute di merging che avevamo precedentemente affrontato.


### Sprint Planning
La gestione del Github project è stata portata avanti in maniera molto simile a quanto già avevamo fatto nella prima iterazione. Abbiamo concordato che il raggruppamento di user stories in cluster fosse utile solo per quanto riguarda la strategia di branching, per cui non lo abbiamo trasportato anche nella gestione delle task nel project, che risulta ancora diviso in singole user stories. Abbiamo anche avuto modo di impiegare un’interessante funzionalità di Github, ossia la possibilità di modificare lo stato delle issues inserendo delle specifiche keywords all’interno dei messaggi dei commit. Nonostante sia un dettaglio, poter chiudere delle issue semplicemente aggiungendo “Closes #[numero_issue]” si è rivelato molto comodo, specialmente nell’ottica di migliorare quanto più possibile efficienza e mantenibilità del progetto.

### Organizzazione del team

Considerato quanto emerso nella sprint retrospective della prima iterazione, abbiamo deciso di cambiare organizzazione in merito alla compilazione dello sprint backlog: anziché aggiornarlo ogni tre giorni, come avevamo fatto durante nel precedente sprint, abbiamo scelto di utilizzare le prescrizioni classiche di scrum e compilare gli aggiornamenti quotidianamente. Al pari della precedente iterazione, nessun membro del team ha ricoperto il ruolo di scrum master.

Considerati inoltre le inconsistenze che si sono create nel corso della precedente iterazione, abbiamo cercato di aggiustare il nostro metodo: abbiamo fatto in modo ogni membro del gruppo, di volta in volta, scegliesse una user story e ci lavorasse individualmente fino al completamento; successivamente, il lavoro compiuto su ciascuna user story è stato revisionato a quattro mani dall’autore e un altro membro del team. Questo ci ha aiutato in svariati modi:
* ha permesso di assicurarci che ogni membro del team avesse sempre modo di lavorare a tutte le fasi dello sviluppo, evitando la creazione di figure come potrebbero essere un esperto di backend o un esperto di UI;
* ha permesso di svolgere un lavoro più focalizzato e meno dispersivo, dal momento che abbiamo limitato le situazioni in cui un membro del team si trovasse costretto a passare da una user story all’altra;
* ha permesso, sul lungo andare, di ottenere un codice più pulito e complessivamente di qualità migliore, grazie al continuo cross-checking e sano scambio di feedback che avevamo.


### Testing
Per quanto riguarda il testing abbiamo utilizzato Jest, come spiegato a lezione, e l’abbiamo integrata con la CI di Travis. Abbiamo scritto principalmente test nella forma di unit testing per le singole funzionalità che di volta in volta ci trovavamo a testare; la maggior parte di questi sono relativi alle funzionalità del database, in quanto volevamo essere certi di non avere inconsistenze in una componente così fondamentale dell’applicazione. I dati che andiamo a utilizzare nei test sono valori boundaries, che abbiamo derivato da test precedenti, garantendoci quindi di avere controllo sui dati da ottenere.

Per quanto riguarda i test white box, questi sono stati scritti in ottica di quelle che sono le funzionalità presenti nell’applicazione al momento del deployment da consegnare per questa milestone del 25 novembre. Tutti questi sono basati su azioni che un utente reale può compiere in un browser durante un normale utilizzo dell’applicazione (con le dovute eccezioni nel caso di funzionalità non ancora del tutto implementate) e vanno a verificare il corretto funzionamento e interazioni tra le business logic del backend e del frontend.

Il foglio di calcolo contenente i test cases è disponibile a [questo link](https://docs.google.com/spreadsheets/d/1CxF83CzOBNEM9Ys7kumlXBnd-onojzcZ8FbrxoXrynA)

## Product backlog refinement (backlog grooming)
Parlando del product backlog, la modifica più evidente risulta essere la nuova colonna che abbiamo inserito a sinistra della tabella. Questa serve per raggruppare le varie user stories in cluster, secondo i criteri e per i motivi che abbiamo già illustrato qui sopra quando abbiamo parlato della strategia di branching che abbiamo deciso di mettere alla prova in questo sprint.

Inoltre, al pari di quanto già avevamo fatto durante la prima iterazione, abbiamo subito provveduto a fornire delle stime più realistiche per le varie user stories, dal momento che queste rimaste dal primo sprint erano ancora contrassegnate da quelle fin troppo conservative e naïve che avevamo assegnato in sede della prima compilazione del product backlog. Per fare questa seconda stima, inoltre, abbiamo fatto tesoro dell’esperienza accumulata, e abbiamo speso ben più tempo per stendere delle stime affidabili.

Il risultato si vede bene soprattutto per quanto concerne lo sviluppo del frontend. A differenza della prima iterazione, durante la quale l’apprendimento del framework ReactJS ha rallentato di molto i tempi di sviluppo e ci ha visti costretti ad aumentare le stime fatte inizialmente dei tempi di sviluppo UI, non abbiamo avuto sorprese notevoli in termini di stime residue. Si nota infatti dallo sprint backlog: non ci sono user story (o suddivisioni di user story) da cui si possa evincere un notevole divario rispetto ai tempi stimati. 

Questo non significa che durante lo sprint non si siano verificati imprevisti. È capitato numerose volte che ci vedessimo costretti a (o comunque fortemente agevolati dal) tornare a lavorare ai primi modelli e ai primi metodi REST implementati. Questi ultimi, infatti, durante la prima iterazione erano stati scritti in un periodo in cui ancora eravamo nella fase di apprendimento della tecnologia NodeJS e del database MongoDB, per cui sono risultati fin troppo acerbi e poco efficaci nel sostenere lo sviluppo delle funzionalità cui abbiamo lavorato in questo secondo sprint.

## Sprint Demo #1

I link alla demo su Heroku sono stati forniti in cima alla pagina.
Si può testare l'applicazione per esempio in /resources.
Bisogna aspettare che carichi sia il frontend che il backend. Una volta caricato la pagina (frontend) bisogna aspettare altri 30 secondi che il backend parta, una volta passati 30 secondi ricaricare la pagina /resources.

## Sprint retrospective
Una prima osservazione su cui tutto il gruppo concorda è che il nostro esperimento di aggiornare lo sprint backlog ogni tre giorni non ha portato i risultati che speravamo: la maggiore flessibilità è stata irrisoria rispetto alle maggiori difficoltà di gestione del tempo rimanente; inoltre, le variazioni degli estimates nelle burndown charts risulta poco indicativa del lavoro effettivamente svolto. Per tutti questi motivi, abbiamo stabilito che nel prossimo sprint ci atterremo a un’applicazione più rigorosa di scrum e tracceremo l’evoluzione degli estimates non più una volta ogni tre giorni, ma una volta al giorno.

Nella sezione del backlog grooming abbiamo spiegato come siamo stati costretti a ripensare gli estimate dello sviluppo UI per via del fatto che apprendere la tecnologia di ReactJS ha richiesto più tempo del previsto. Seppur il più notevole, non è stato un caso unico (sezione Architettura per lista completa). Sono stati numerose le giornate in cui ci siamo ritrovati interamente a fare commit con cambiamenti non relativi a qualche user story in particolare, ma bensì ad alcuni dettagli tecnici, come ad esempio l’apprendimento e l’implementazione delle tecnologie CI/CD con Travis, il testing con Jest, il deployment su Heroku, o il setup dell'ambiente Docker e Docker Compose. Tutto questo ha contribuito a rendere compilazione dello Sprint Backlog molto difficile da mantenere e forse poco indicativa del lavoro effettivamente svolto, poiché appunto tiene conto solo del lavoro svolto su delle specifiche User Stories, quando invece gran parte del lavoro che abbiamo svolto, a conti fatti, è stato legato all’apprendimento delle tecnologie da impiegare e all’implementazione di di dettagli tecnici come quelli sopra citati. Confidiamo nel fatto che questa disconnessione sia fortemente ridimensionata durante il secondo sprint, dal momento che abbiamo un livello di confidenza con le tecnologie impiegate sensibilmente superiore.

## NOTA: Comportamenti anomali in Github Insights
Poco prima di finalizzare il materiale per la consegna abbiamo notato alcune anomalie nella sezione “Insights” del repository: il numero di righe aggiunte e cancellate, per alcuni dei collaboratori, sono assolutamente sproporzionate rispetto a quello che, ragionevolmente, sono quelle effettive. Inoltre, il numero di clones e views del repository appaiono sproporzionati allo stesso modo. Non abbiamo idea di quale sia il motivo di questo comportamento, ma nessun’altra funzionalità di Github appare compromessa; confidiamo che questo non causi difficoltà al Professore in sede di valutazione.






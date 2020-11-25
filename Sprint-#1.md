## Sprint goal
Il nostro obiettivo per questo sprint era principalmente prendere confidenza con le tecnologie da impiegare mediante l’implementazione delle funzionalità core del servizio. In particolare ci siamo prefissati di terminare lo sprint con un MVP che permettesse di inserire la gestione basilare degli utenti e dell’autenticazione, oltre che la visualizzazione delle varie risorse del servizio.

## Sprint Planning
### Sprint backlog
The first sprint backlog google spreadsheet is available at this [link to Google sheets](https://drive.google.com/drive/folders/1tFRNYrzsSe88g_QydGvigGaCU0ZWVac3)

### Project Board
The project board is available at this [link](https://github.com/Pappol/UniBuk/projects/1)

## Problemi branching strategy
Durante il corso dello sprint ci siamo accorti di aver create alcuni branch che sono successivamente risultati inutili, uno in particolare è stato quello di deploy in cui abbiamo inserito feature di continuous deployment del frontend e del backend. Ci siamo accorti che non c'era alcuna necessità di creare un branch separato per l'implementazione di questa feature, quindi dopo aver fatto il merge nel branch develop siamo andati a cancellare quello specifico branch per evitare di creare confusione (seguendo sempre la self-explanatory naming convension discussa sopra). 
Altro problema relativo alla branch strategy riguarda sempre l'implementazione del Continuous Deployment, in cui il workflow react-deploy va a fare il build del frontend e a mettere i file generati nel branch gh-pages. Ci siamo accorti che questo branch è stato appunto inutile e lo abbiamo eliminato dato che abbiamo fatto il deploy sia del frontend che del backend su Heroku.

## Sprint Planning
Sprint backlog: TODO: add link to sprint backlog
Github project: https://github.com/Pappol/UniBuk/projects/1

Per quanto riguarda il Github Project, abbiamo innanzitutto predisposto una colonna “User stories”, dove abbiamo inserito tutte le user stories che abbiamo pensato durante la fase preliminare. Successivamente abbiamo creato una Issue per ciascuna delle 5 user stories che abbiamo deciso di realizzare in questo primo sprint, e all’interno di ciascuna di queste abbiamo inserito delle checkbox per monitorare lo stato di avanzamento della singola user stories; fatto ciò, abbiamo inserito queste issue in una colonna “In Progress” all’interno del progetto. Abbiamo infine predisposto un’ultima colonna, “Done”, in cui saremmo andati a inserire tutte le user stories completate. Il comportamento di queste colonne, fornito da Github, ci permette di trasferire delle issue (e quindi delle user stories) in Done semplicemente aggiungendo determinati tag nella pull request dei merge sul master, conseguendo un alto livello di automazione e agilità nella manutenzione del progetto stesso.

## Product backlog
* Abbiamo mantenuto gli id uguali al report precedente, ma e abbiamo ordinate per grandezza mettendo all'inizio quelle più grosse (considerate come epics) e alla fine quelle più piccole (che impiegano meno tempo).
* La maggior parte delle user stories hanno impiegato da 1 a 3 giorni, mentre alcune (le epics) hanno dato le fondamenta al progetto e di conseguenza hanno impiegato più tempo.
* La nostra strategia utilizzata per il product backlog è stata di strutturare in 5 user story più grandi (considerate come epics) e 6 user story più piccole

## Sprint

Abbiamo fin dal principio deciso di non aggiornare il daily scrum meeting ogni giorno, bensì ogni tre, strategia ritenuta più compatibile con la nostra carriera da studenti universitari e non full time web developers. 
Nei daily scrum meeting non è mai emersa una personalità che avesse in tutto e per tutto i tratti di uno scrum master, abbiamo preferito lavorare come team vero e proprio e dare egual voce in capitolo e spazio per iniziativa a tutti e quattro i membri.

Ogni membro del gruppo, di volta in volta, si è fatto carico di lavorare su uno specifico punto di qualche user story, ma è stato estremamente frequente che una medesima funzionalità venisse rifinita progressivamente da più membri, o che si lavorasse insieme alla realizzazione della stessa. [Questo ha portato spesso a un’apparente confusione nel determinare chi fosse l’effettivo autore di una modifica e, per chi si dovesse trovare a osservare l’andamento del progetto da un punto di vista esterno, potrebbe sembrare che alcune funzionalità siano state implementate da una sola persona; non è invece così, in quei casi l’autore del cambiamento è solamente colui che ha inserito nel progetto delle modifiche realizzate a quattro (o anche più) mani. Per arginare questo problema, abbiamo iniziato a incentivare di più il lavoro individuale, e questo ha dato una svolta in positivo sia alla suddivisione progressiva dei compiti, sia alla composizione di un’efficace history dei cambiamenti.]

(dinamiche di gruppo: problemi emersi durante il daily scrum e come li avete risolti, team working, organizzazione del team organization; prescrizioni scrum; burndown chart Sprint#1, test cases)

## Product backlog refinement (backlog grooming)

Ci siamo premurati di rimodulare le stime pensate inizialmente nella prima milestone, a nostro giudizio fin troppo conservative. 

La più grande variazione che siamo stati costretti a fare rispetto allo sprint planning iniziale è stato l’aumento del tempo stimato per la realizzazione della UI, che risulta molto evidente anche solo guardando le varie burndown charts. La motivazione è da individuarsi nella curva di apprendimento della libreria ReactJS utilizzata per il frontend; prendere confidenza con questa tecnologia, infatti, si è rivelato essere molto più dispendioso del previsto in termini di tempo. 

Seppur il più notevole, non è stato un caso unico. Sono stati numerose le giornate in cui ci siamo ritrovati interamente a fare commit con cambiamenti non relativi a qualche user story in particolare, ma bensì ad alcuni dettagli tecnici, come ad esempio l’apprendimento e l’implementazione delle tecnologie CI/CD con Travis, il deployment su Heroku, o il setup dell'ambiente Docker e Docker Compose. Tutto questo ha contribuito a rendere compilazione dello Sprint Backlog molto difficile da mantenere e forse poco indicativa del lavoro effettivamente svolto, poiché appunto tiene conto solo del lavoro svolto su delle specifiche User Stories, quando invece gran parte del lavoro che abbiamo svolto, a conti fatti, è stato legato all’apprendimento delle tecnologie da impiegare e all’implementazione di di dettagli tecnici come quelli sopra citati.

Inoltre, questo ci ha trattenuti dall’apporre ulteriori raffinamenti allo sprint plan: inizialmente, a fronte di una fase iniziale di progettazione DB e progettazione API piuttosto snella, ci siamo interrogati sulla possibilità di inserire altre user stories al piano, dietro il timore di essere stati troppo conservativi nella quantità di user stories da implementare in questo sprint. Fortunatamente abbiamo scelto di prendere tempo e, per i motivi di cui abbiamo parlato prima, abbiamo abbandonato l’idea e ci siamo concentrati sul perfezionamento delle funzionalità previste.

## Sprint Demo #1

I link alla demo su Heroku sono stati forniti in cima alla pagina.
Si può testare l'applicazione per esempio in /resources.
Bisogna aspettare che carichi sia il frontend che il backend. Una volta caricato la pagina (frontend) bisogna aspettare altri 30 secondi che il backend parta, una volta passati 30 secondi ricaricare la pagina /resources.

### How to demo
Requirements to demo offline:
* Docker Engine ( >= 19.03 ) per creare immagini con all'interno il codice che poi verranno lanciate in container
* Docker Compose ( versione >= 1.27 ) per orchestrare i container Docker specificando environment variables per il testing
How to build: una volta dentro la root directory del progetto bisogna fare il build delle immagini docker utilizzando il seguente comando:
docker-compose build
Successivamente lanciare i container con il seguente comando:
docker-compose up
Cercare nel browser l'indirizzo specificato dal log.




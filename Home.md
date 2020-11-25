# Software Engineering II Project
## Bachelor's degree in Computer Science, DISI, University of Trento
This is going to be a web application we will develop as both project and exam for the "Software Engineering II" course. It is based on `node.js` as a backend server plus some more stuff I'm really not sure about.

## Statement of our main project idea
> We need to develop an online service for e-commerce that will allow University students to sell, buy and search for used books, notes and resources. We want to deliver a web	version of this service and a client application.

## Resource diagram
[[https://github.com/Pappol/UniBuk/blob/master/resource-diagram.png]]


## Mockup UI
Come strumento per realizzare il mockup abbiamo scelto Figma, in modo da facilitare la collaborazione da remoto. Il progetto è disponibile, sempre aggiornato,  a questo link: https://www.figma.com/file/xhdmM3btgecZYUBP0xJzaj/Untitled?node-id=0%3A1
Per le foto degli utenti abbiamo utilizzato il sito https://thispersondoesnotexist.com/, che sfrutta un AI per creare volti di individui che non esistono realmente.

## Gitflow workflow 
Come flusso di lavoro abbiamo deciso di usare Gitflow con struttura mostrara in figura qui sotto


[[https://github.com/Pappol/UniBuk/blob/master/img/gitFlow.png]]


Abbiamo però deciso di omettere l'hotfix poiché il nostro lavoro non ne necessita non essendo un servizio in utilizzo.

## Emoji-coded commits legend
- 📝 `:memo:` New stuff has been added
- 👀 `:eyes:` Something has been updated
- 🔨 `:hammer:` Some technical fix has been made
- 🌵 `:cactus:` Some fine details have been appointed

## Our team
``` plaintext
Riccardo Parola     202343  riccardo.parola@studenti.unitn.it    @Pappol
Riccardo Peron      202369  riccardo.peron@studenti.unitn.it     @RiccardoPeron
Marco Di Francesco  202351  marco.difrancesco@studenti.unitn.it  @MarcoDiFrancesco
Filippo Daniotti    204679  filippo.daniotti@studenti.unitn.it   @filippodaniotti
```

## Project timeline
| Date             | Milestone                    | What to deliver                      |
| :--------------: | :--------------------------: | :----------------------------------: |
|  5 - 12 October  | Group Registration           | Team members name                    |
| 15 October       | Main idea                    | Short Statement of the idea          | 
| 31 October       | Design                       | Product backlog, Mockup              |
| 25 - 30 November | Implementation (1st release) | Sprint #1                            |
| 15 December      | Implementation (2nd release) | Sprint #2                            |

## Sprint #1

### Sprint goal
Il nostro obiettivo per questo sprint era principalmente prendere confidenza con le tecnologie da impiegare mediante l’implementazione delle funzionalità core del servizio. In particolare ci siamo prefissati di terminare lo sprint con un MVP che permettesse di inserire la gestione basilare degli utenti e dell’autenticazione, oltre che la visualizzazione delle varie risorse del servizio.
### Sprint backlog
The first sprint backlog google spreadsheet is available at this [link to Google sheets](https://docs.google.com/spreadsheets/d/1FdjwFWMSTsr-Jd67pO4KDM2L1Rir6ZWr/edit#gid=531505628)

## Definizione di DONE
Quando tutti i punti della user story sono stati completati ed il prodotto è stato testato per quella sezione. I membri che hanno partecipato in quella user story devono revisionare il codice e controllare che sia stato implementato nel modo inteso da loro.

## Organizzazione della repository

* La lista delle nostre cartelle sono:> app: in questa directory si trova tutto il frontend dell’applicazione, sviluppato utilizzando il framework ReactJS;> src: qui invece si trova la business logic del backend, in NodeJS

* Il nostro progetto è strutturato in più directories, sicché ognuna di queste contenga una tecnologia differente; quanto alle  best practices per la strutturazione, ci siamo rifatti a questi contenuti: [LINK](https://stackoverflow.com/a/5193206/7924557) . Entrambe le cartelle (app e src) contengono un Dockerfile, che sarà utilizzato da Docker Compose per la creazione del container e la gestione dello stesso (affinché sia runnato e, conseguentemente, bloccato con docker-compose up e docker-compose down). Abbiamo deciso di tener separate le varie tecnologie per questioni di costi e performance. Abbiamo fatto il deploy del frontend (in React) su github actions [LINK TODO: da trovare] viste le performance in confronto degli altri servizi, mentre abbiamo fatto il deploy della parte di backend (in NodeJS) su Heroku, come da consegna.

## Architettura
* Abbiamo preferito utilizzare React al posto dei framework Vue e Angular data la gestione degli stati e la conseguente prevedibilità del codice, oltre che agilità in sede di debugging.
* Abbiamo utilizzato la tecnica di continuous deployment andando a fare il deploy dei vari container nel caso in cui tutti i test passassero.
* Abbiamo create i file .gitignore e .dockerignore in modo che il nostro sistema di versioning non vada a inserire all'interno della nostra repository i file non voluti (come il contenuto della cartella node_modules).

## Strategia di branching

La nostra strategia di branching è stability and feature based, ovverto abbiamo deciso di dare nomi ai branch a seconda delle feature e della stabilità del codice. Come regola regeneralee abbiamo voluto dare dei nomi spcifici che andassero a descrivere la stabilità in un certo branch, oppure la discrizione di una certa feature, non abbiamo creato dei branch che andavano a descrivere dei fix, unit testing o feature poco importanti dato che abbiamo voluto rendere i nomi dei branch self-explanatory, ovvero che sia leggibile da tutti la lista di branch senza andarsi a leggere il significato di quel branch nella documentazione.

Abbiamo innanzitutto separato il branch di production (master) e il branch in cui siamo andati a sviluppare le nuove feature (develop). Abbiamo fatto questa suddivisione nell'ottica di avere avere in master solamente una versione del nostro prodotto funzionante e stabile fruibile da tutti, ed avere una versione instabile in cui è possibile aggiungere feature che possono potenzialmente rendere il prodotto instabile.
Nel branch develop abbiamo creato 2 branch contenenti codice per il backend e il frontend. Abbiamo adottato questa suddivisione nel primo sprint dato che abbiamo implementato separatamente il backend e il frontend, andando ad unirli solamente una volta implementate tutte le funzioni. Più in dettaglio:
* api in cui siamo andati ad implementare le api nel backend in NodeJS
* frontend in cui abbiamo implementato il frontend in React
Oltre a questi 2 branch abbiamo suddiviso ulteriormente in branch che contengono feature specifiche. Abbiamo deciso di nominarli secondo la naming convention "feature-speficfeature" [LINK](https://stackoverflow.com/a/6065944/7924557) . Più in particolare i branch sono:
* api-users che contengono le api relative alla gestione degli utenti come login, signup e cancellazione account
* api-resources che contengonole api relative alla gestione dei libri e delle risorse come aggiunta, aggiornamento e cancellazione di una risorsa
* frontend-users che contengono commit relativi ai component implementati in React relativi agli utenti come login, signup e cancellazione account
* frontend-resources che contengono commit relativi ai component per la gestione dei libri e delle risorse
Non abbiamo create un branch release (dividendolo da develop) dato che tutti gli sviluppatori si sono concentrati nella release, e non ci sarebbero stati commit contemporaneamente in release e in develop, rendendo appunto quel branch inutile.

# Problemi branching strategy
Durante il corso dello sprint ci siamo accorti di aver create alcuni branch che sono successivamente risultati inutili, uno in particolare è stato quello di deploy in cui abbiamo inserito feature di continuous deployment del frontend e del backend. Ci siamo accorti che non c'era alcuna necessità di creare un branch separato per l'implementazione di questa feature, quindi dopo aver fatto il merge nel branch develop siamo andati a cancellare quello specifico branch per evitare di creare confusione (seguendo sempre la self-explanatory naming convension discussa sopra). 
Altro problema relativo alla branch strategy riguarda sempre l'implementazione del Continuous Deployment, in cui il workflow react-deploy va a fare il build del frontend e a mettere i file generati nel branch gh-pages. Ci siamo accorti che questo branch è stato appunto inutile e lo abbiamo eliminato dato che abbiamo fatto il deploy sia del frontend che del backend su Heroku.

## Committing strategy
Abbiamo voluto evitare di creare commit inutili come commit relativi a Work In Progress (WIP) che renderebbero la history della repository difficile da leggere, e per ogni commit che abbiamo creato abbiamo deciso che il la compilazione del progetto sarebbe dovuta andare a buon fine, in modo che sia possibile fare il checkout in qualsiasi commit e far partire la specifica versione.
I messaggi sono stati limitati a 50 caratteri secondo le good practices di git-gsm [LINK]. Abbiamo talvolta fatto il rebase dei commit per unire il contenuto di commit multipli in uno solo nel caso in cui non sia stato fatto il push nella repository. Questo si può notare in alcuni commit che hanno all'interno 2 o più messaggi [EXAMPLE].

## Security
Abbiamo pensato a molti aspetti di sicurezza del prodotto dato che in questi giorni. 
Innanzitutto tutti i servizi sono lanciati dentro a dei container isolati e questi container sono creati con una immagine ufficiale di Docker Hub: questo va ad evitare problemi di immagini contenenti codice malevolo [LINK](https://cloudberry.engineering/article/dockerfile-security-best-practices/#2-only-use-trusted-base-images) . Inoltre vengono utilizzate le immagini su Docker hub ufficiali anche per l'aggiornamento costante e per il rollout delle patch di sicurezza. Un’importante motivazione è sempre relativa sempre al remote code execution e, nello specifico, per evitare l'attacco di privilege escalation, che quindi permettere di uscire dall'utente che ha fatto partire l'entry point (nel nostro caso utente chiamato node) per poi accedere ai permessi di root e passare al controllo della macchina che ha fatto partire il container Docker [LINK](https://docs.docker.com/engine/security/#docker-daemon-attack-surface) . Le immagini vengono create in Rootless Mode, ossia un utente chiamato node (al posto dell'utente root) si occuperà di lanciare l’applicazione (ad esempio "npm start") sicché sia più difficile risalire alla macchina che ha lanciato il Docker container in caso di attacchi come remote code execution. Dalla documentazione ufficiale [LINK](https://docs.docker.com/engine/security/rootless/) :
Rootless mode allows running the Docker daemon and containers as a non-root user to mitigate potential vulnerabilities in the daemon and the container runtime.

Abbiamo pensato anche alla sicurezza dei dati relativi all'utente e siamo andati a cifrare le password utilizzando hashing e salting. Più in particolare nel metodo POST che supervisiona la creazione di un’istanza di utente e la sua conservazione nel db, la password inserita viene fatta passare per una funzione di hash, in modo che non venga vista in chiaro nel db; inoltre, per evitare falle di sicurezza dovute dall’eventuale presenza di passwords in rainbow tables, abbiamo fatto in modo di inserire un salt nella procedura di hashing. Per effettuare entrambe queste operazioni abbiamo utilizzato la libreria bcrypt.js [LINK](https://www.npmjs.com/package/bcrypt) di Node.

Fintantoché ci troviamo in development environment, le credenziali di accesso al database MongoDB Atlas sono conservate in un file nodemon.json, in modo da poterle referenziare come variabili d’ambiente dichiarate esplicitamente in un file. Il database di development in questione non ha all'interno alcun dato sensibile e l'acesso da persone non autorizzate non comporterebbe problemi.
Le credenziali di accesso al database in production sono invece passate come variabili d'ambiene e sono state specificate per quella macchina in particolare.





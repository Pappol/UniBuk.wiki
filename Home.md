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
| 31 October       | Design                       | Product backlog, Mockup |
| 25 - 30 November | Implementation (1st release) | Back-end aspects                     |
| 15 December      | Implementation (2nd release) | Front-end aspects                    |

## Sprint #1

### Sprint goal
Il nostro obiettivo per questo sprint era principalmente prendere confidenza con le tecnologie da impiegare mediante l’implementazione delle funzionalità core del servizio. In particolare ci siamo prefissati di terminare lo sprint con un MVP che permettesse di inserire la gestione basilare degli utenti e dell’autenticazione, oltre che la visualizzazione delle varie risorse del servizio.
### Sprint backlog
The first sprint backlog google spreadsheet is available at this [[link] https://docs.google.com/spreadsheets/d/17zU9adktai3o01ijxaInEgUw9bpfkN635sQg5Wu9L7M/edit#gid=0)]

## Definizione di DONE
Quando tutti i punti della user story sono stati completati ed il prodotto è stato testato per quella sezione. I membri che hanno partecipato in quella user story devono revisionare il codice e controllare che sia stato implementato nel modo inteso da loro.

## Organizzazione della repository

* La lista delle nostre cartelle sono:> app: in questa directory si trova tutto il frontend dell’applicazione, sviluppato utilizzando il framework ReactJS;> src: qui invece si trova la business logic del backend, in NodeJS

* Il nostro progetto è strutturato in più directories, sicché ognuna di queste contenga una tecnologia differente; quanto alle  best practices per la strutturazione, ci siamo rifatti a questi contenuti: [LINK1 LINK2]. Entrambe le cartelle (app e src) contengono un Dockerfile, che sarà utilizzato da Docker Compose per la creazione del container e la gestione dello stesso (affinché sia runnato e, conseguentemente, bloccato con docker-compose up e docker-compose down). Abbiamo deciso di tener separate le varie tecnologie per questioni di costi e performance. Abbiamo fatto il deploy del frontend (in React) su github actions [LINK TODO: da trovare] viste le performance in confronto degli altri servizi, mentre abbiamo fatto il deploy della parte di backend (in NodeJS) su Heroku, come da consegna.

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
Oltre a questi 2 branch abbiamo suddiviso ulteriormente in branch che contengono feature specifiche. Abbiamo deciso di nominarli secondo la naming convention "feature-speficfeature" [LINK]. Più in particolare i branch sono:
* api-users che contengono le api relative alla gestione degli utenti come login, signup e cancellazione account
* api-resources che contengonole api relative alla gestione dei libri e delle risorse come aggiunta, aggiornamento e cancellazione di una risorsa
* frontend-users che contengono commit relativi ai component implementati in React relativi agli utenti come login, signup e cancellazione account
* frontend-resources che contengono commit relativi ai component per la gestione dei libri e delle risorse
Non abbiamo create un branch release (dividendolo da develop) dato che tutti gli sviluppatori si sono concentrati nella release, e non ci sarebbero stati commit contemporaneamente in release e in develop, rendendo appunto quel branch inutile.


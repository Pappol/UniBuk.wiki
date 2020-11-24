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
The first sprint backlog google spreadsheet is available at this [link ](https://docs.google.com/spreadsheets/d/17zU9adktai3o01ijxaInEgUw9bpfkN635sQg5Wu9L7M/edit#gid=0)

## Definizione di DONE
Quando tutti i punti della user story sono stati completati ed il prodotto è stato testato per quella sezione. I membri che hanno partecipato in quella user story devono revisionare il codice e controllare che sia stato implementato nel modo inteso da loro.

## Organizzazione della repository

* La lista delle nostre cartelle sono:> app: in questa directory si trova tutto il frontend dell’applicazione, sviluppato utilizzando il framework ReactJS;> src: qui invece si trova la business logic del backend, in NodeJS

* Il nostro progetto è strutturato in più directories, sicché ognuna di queste contenga una tecnologia differente; quanto alle  best practices per la strutturazione, ci siamo rifatti a questi contenuti: [LINK1 LINK2]. Entrambe le cartelle (app e src) contengono un Dockerfile, che sarà utilizzato da Docker Compose per la creazione del container e la gestione dello stesso (affinché sia runnato e, conseguentemente, bloccato con docker-compose up e docker-compose down). Abbiamo deciso di tener separate le varie tecnologie per questioni di costi e performance. Abbiamo fatto il deploy del frontend (in React) su github actions [LINK TODO: da trovare] viste le performance in confronto degli altri servizi, mentre abbiamo fatto il deploy della parte di backend (in NodeJS) su Heroku, come da consegna.


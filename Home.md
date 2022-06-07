# Trentino Eventi

## Sezione Introduttiva

### Team Members
* Thomas Lazzerini, 209325, TLZ2000
* Samuele Cappelletti, 209195, SamueleCappelletti
* Alice Debbia, 193433, alidebbia
* Francesca Michieletto, 188786, FraMichi

### Project Idea
L’applicazione TRENTINO EVENTI è pensata per progettare vacanze sul territorio trentino. I turisti potranno utilizzare
l’applicazione per visualizzare gli eventi in corso sul territorio e gli alloggi disponibili. Se il turista è registrato alla
piattaforma potrà iscriversi/disiscriversi agli eventi oppure effettuare/disdire prenotazioni per gli alloggi. Potrà inoltre
visualizzare la lista di eventi a cui è iscritto, la lista di alloggi prenotati e la lista dei trasporti in trentino. Come ultima
cosa, potrà lasciare delle recensioni agli eventi a cui ha partecipato e agli alloggi in cui ha soggiornato. L’applicazione offre
anche ai gestori la possibilità di pubblicare annunci per i propri eventi e mettere a disposizione i loro alloggi, in modo che
possano essere prenotati dai turisti. Il gestore potrà annullare gli eventi da lui creati e togliere la disponibilità dei suoi
alloggi oltre a poter rispondere ad eventuali recensioni.

### Links
* GitHub Repository: https://github.com/FraMichi/ProgettoTrentinoEventi
* Apiary: https://trentinoeventi1.docs.apiary.io/
* Heroku: https://trentino-eventi.herokuapp.com/index.html

## Sezione generale

### Organizzazione repository
* _documenti: contiene documenti relativi al progetto;
* app: cartella che contiene 
  * le implementazioni delle varie api;
  * cartella models: contiene i modelli usati da Mongoose per interfacciarsi con il DB;
* static: contiene le pagine statiche del progetto e il file "script.js" che contiene le funzioni JS utilizzate da tali pagine;

### Strategia di branching
Dopo una discussione nel meeting iniziale, è stato deciso di adottare una strategia "Git Feature Branch Workflow" leggermente modificata: ogni membro del team si creerà un branch locale personale dal master su cui creerà a sua volta i branch delle proprie features. Una volta completate tali features, queste verranno incorporate all'interno del branch personale. Al momento di caricare le proprie modifiche sul master, si incorporerà quest'ultimo all'interno del branch locale personale, in modo da non causare conflitti sul master. Una volta risolti eventuali conflitti e/o problemi sul branch locale, si effettuerà il merge del branch locale sul master e si procederà con il push sul repository condiviso. In questo modo, il master conterrà soltanto codice funzionante.

### Product Backlog
https://github.com/FraMichi/ProgettoTrentinoEventi/blob/main/_documenti/Product%20Backlog.pdf

### Definition of Done
Durante il primo meeting abbiamo discusso diverse "Definiton of Done", arrivando a queste conclusioni:

* il codice è stato scritto e adeguatamente commentato;
* il codice è stato testato;
* il codice è stato caricato sul sistema di controllo di versione distribuito;
* la documentazione è stata prodotta e revisionata dai membri del team;
* i criteri di accettazione delle user story sono soddisfatti.

## Sprint \#1

### Goal
L'obiettivo del primo sprint è quello di creare un'applicazione che fornisca le funzionalità minime. In particolare:

* la possibilità di effettuare il login/logout;
* la possibilità ai gestori di caricare alloggi ed eventi;
* la possibilità agli utenti di visualizzarli;
* la possibilità agli utenti di iscriversi/disiscriversi dagli eventi;
* la possibilità agli utenti di prenotare/annullare prenotazione degli alloggi.

### Sprint Planning

Durante lo Sprint Planning siamo giunti alla conclusione che:

* Manca la user story relativa alla registrazione dell'utente, dunque verrà inserita all'interno dello sviluppo della User Story 1. login;
* Per la pagina di selezione del periodo per la ricerca di eventi/alloggi realizzeremo una prima versione in cui l'utente può selezionare la data di inizio e la data di fine e, se alla fine del secondo sprint avremo tempo, realizzeremo la selezione del periodo direttamente sul calendario (è una feature che verrà implementata interamente nello Sprint 2);
* Gli alloggi verranno inizialmente considerati singolarmente e, se alla fine del secondo sprint avremo tempo, daremo al gestore la possibilità di caricare più alloggi dello stesso tipo (es. camere di albergo).

Link allo Sprint Backlog: https://docs.google.com/spreadsheets/d/1Z17mLM6Kz3b_PHHOSKuqEDz9Aw28E8fes8xOSAoQhUc/edit#gid=0

### Test cases
https://docs.google.com/spreadsheets/d/1p9AnrNMJFAwSGqOuNDfyCm3Yj9SDCEVMBXUv4jGU-jQ/

### Sprint review
Durante l'ultimo meeting dello Sprint 1 abbiamo appurato che delle 10 User Story che avevamo inserito nel primo Sprint, solo 8 soddisfano la Definition of Done e quindi possono considerarsi completate. Le restanti due "8. Disiscrizione eventi" e "10. Annullare prenotazione alloggi" sono state in parte implementate, ma dato che non sono completamente funzionanti e bisogna risolvere ancora alcuni errori, abbiamo deciso di finire di svilupparle nello Sprint 2 in modo da poter consegnare alla fine dello Sprint 1 un prodotto funzionante. 
Viene inoltre rimandata l'implementazione dei test cases stabiliti durante lo Sprint 1 allo Sprint 2.

### Product Backlog refinement
Abbiamo seguito passo a passo ciò che avevamo inserito nel Project Backlog rispettando la "Importance" assegnata alle User Story; ci siamo però resi conto che mancava la User Story dedicata alla registrazione e quindi l'abbiamo inserita nella User Story 1 del Login. Inoltre, riguardando il Product Backlog nell'ultimo meeting dello Sprint 1, abbiamo notato che mancava una User Story relativa a una funzione che andremo ad implementare nello Sprint 2: le recensioni; manca infatti la possibilità da parte dell'utente di voler eliminare una recensione già scritta. 

### Sprint retrospective
La scelta della tipologia di branching si è rivelata ottima per il nostro gruppo: ognuno ha lavorato su una feature diversa in modo da permettere a tutti quanti di imparare ogni singolo passaggio necessario per la creazione di una Web Service. Questo però ha creato un ritardo nel lavoro dei primi due giorni dello Sprint 1 proprio perchè ci siamo imbattuti in nozioni che molti di noi non conoscevano (come ad esempio l'utilizzo di Express e di MongoDB), ma, nonostante questo ritardo sulla tabella di marcia, una volta imparati i nuovi concetti abbiamo recuperato il ritmo.

## Sprint \#2

### Goal
L'obiettivo del secondo sprint è quello di aggiungere delle funzionalità all'applicazione. In particolare:

* la possibilità agli utenti di visualizzare le proprie iscrizioni ad alloggi ed eventi;
* la possibilità agli utenti di filtrare la ricerca di alloggi ed eventi;
* la possibilità agli utenti di visualizzare e scrivere le recensioni;
* la possibilità agli utenti di eliminare le proprie recensioni;
* la possibilità ai gestori di rispondere alle recensioni;
* la possibilità ai gestori di visualizzare gli alloggi ed eventi caricati;
* la possibilità ai gestori di eliminare gli alloggi ed eventi caricati;
* la possibilità ai gestori di visualizzare le iscrizioni agli alloggi ed eventi caricati;
* la possibilità agli utenti di visualizzare gli orari dei trasporti.

Dal primo sprint rimane da completare la possibilità agli utenti di prenotare/annullare prenotazione degli alloggi.

### Sprint Planning

Link allo Sprint Backlog: https://docs.google.com/spreadsheets/d/1ZVttIWu0vuH5V9sb4286tb3tGIETxbB-gJZynBLlfYc

### Test cases
https://docs.google.com/spreadsheets/d/1lWRvWYwIVHQZcwg2c9wX1fhd63MX5tiwghvEN4InGnc/edit?usp=sharing

### Sprint review

Delle 17 User Story che avevamo inserito nel secondo Sprint:

* 15 soddisfano la Definition of Done e quindi possono considerarsi completate;
* la "13. visualizzare orari trasporti" è stata eliminata;
* la "25. eliminare recensioni" non soddisfa la Definition of Done, pertanto sarà implementata in uno Sprint successivo.

Ogni membro del team ha inserito nella tabella dei Test Case tutti i test relativi alle features implementate nel secondo Sprint, nonostante ciò, per questioni di tempistiche, abbiamo deciso che ogni membro del team avrebbe dovuto implementatare i Test Case relativi a due sue User Stories.
Per quanto riguarda la pratica di Human Testing, ci siamo serviti della sezione "Issues" di Github: durante il controllo del codice degli altri membri del team, ognuno ha creato degli Issue per ogni problema riscontrato, in modo che l'autore del codice potesse poi implementare le correzioni.

### Product Backlog refinement
Dopo una attenta discussione abbiamo deciso di apportare le seguenti modifiche al product backlog:

* incentrarsi più sulle API tralasciando tutte le componenti di interfaccia grafica non necessarie;
* togliere la User Story "13. visualizzare orari trasporti" in quanto non legata al discorso API;
* permettere ad entrambe le tipologie di utente di iscriversi ad eventi/alloggi, e, di conseguenza, poter effettuare tutte le azioni collegate;
* permettere agli utenti di scrivere più di una recensione per un singolo evento/alloggio.

### Sprint retrospective
Come per il primo Sprint, anche per il secondo la strategia di branching si è rivelata ottima, nonostante ci siano stati alcuni problemi alla fine dello Sprint2. Per quanto riguarda la tabella dei Test Case, durante l'implementazione degli stessi, ci siamo resi conto che la loro descrizione era troppo incentrata sull'interfaccia grafica. Abbiamo quindi deciso di scrivere la definizione dei Test Case più orientata alle API, tralasciando il discorso GUI in quanto non obiettivo principale del progetto.


## Sezione finale

### Diagramma infrastrutturale del deploy finale, CI/CD, stack tecnologico utilizzato

![temp drawio](https://user-images.githubusercontent.com/104492017/172403381-3a655420-ea21-4c6a-8736-bf1fbcf875b4.png)

### Conclusioni
Nonostante manchino ancora alcune componenti che avevamo deciso di inserire all'inizio, siamo comunque soddisfatti di come abbiamo sviluppato il nostro lavoro. Realizzare il progetto ci ha permesso di capire cosa vuol dire lavorare in team e soprattutto ci ha insegnato ad utilizzare strumenti utili per la progettazione e lo sviluppo di software.

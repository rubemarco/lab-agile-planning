# lab-agile-planning

# Guida alla Kanban Board, User Stories e Sprint Planning

## Cos'è una Kanban Board?

Una **Kanban board** è un sistema visivo per tracciare il progresso delle attività attraverso diverse fasi. Essa permette di vedere chiaramente:
- **Cosa bisogna fare**
- **Cosa si sta facendo**
- **Cosa è stato fatto**

Il flusso di lavoro è semplice: le attività si spostano da sinistra a destra per mostrare l'avanzamento del lavoro.

### Esempio di Kanban Fisico
Immagina una lavagna con post-it che si spostano da una colonna all'altra, rappresentando visivamente il flusso di lavoro, proprio come nel metodo Kanban originale.

### Pipeline Predefinite
flusso del progetto:

1. **New Issues**: La "posta in arrivo" delle issue appena create. Vanno analizzate e smistate rapidamente.
2. **Icebox**: Un archivio per le attività a lungo termine. Le attività che non devono essere dimenticate, ma nemmeno visualizzate ogni giorno.
3. **Product Backlog**: L'elenco di tutto ciò che si vuole fare in futuro. Le attività più lontane nel tempo possono essere spostate nell'Icebox.
4. **Sprint Backlog**: Le attività pianificate per il prossimo sprint. Sono ciò su cui il team si concentra nel breve termine (es. prossime due settimane).
5. **In Progress**: Le attività attualmente in corso. Quando un sviluppatore inizia a lavorare su una issue, la sposta qui.
6. **Review/QA**: Quando il lavoro è completato, viene fatto un pull request e l'attività passa alla revisione.
7. **Done**: Attività completate dal punto di vista dello sviluppo. Non significa che siano state accettate dal product owner, ma che lo sviluppatore ha finito.

### Flusso di Lavoro
Il flusso di lavoro inizia da **New Issues** (a sinistra) e termina a **Done** (a destra). Le attività vengono spostate man mano che progrediscono, offrendo una visione chiara e aggiornata dello stato del progetto.

---

## Cos'è una User Story?

Una **user story** rappresenta un valore di business che il team può consegnare all’interno di un incremento completato. Non è solo un "requisito", ma include:
- **Chi la richiede**
- **Cosa vuole**
- **Perché lo vuole** (il valore che ne deriva)

### Cosa Deve Contenere una Buona User Story?

1. **Descrizione**:
   - **Chi è l’utente** (ruolo/persona)
   - **Cosa vuole** (funzionalità)
   - **Perché lo vuole** (valore di business)

   📝 **Esempio**:
   “Come marketing manager, voglio una lista di clienti con email, in modo da inviar loro promozioni”.

2. **Assunzioni e Dettagli**:
   - Informazioni note o decisioni tecniche già prese (es. "useremo un database relazionale").
   - Aiutano lo sviluppatore a capire il contesto.

3. **Criteri di Accettazione (Definition of Done)**:
   - Specificano quando la storia può essere considerata "completa".
   - Usano la sintassi **Gherkin**:
     - **Given** (dato un contesto iniziale)
     - **When** (quando accade qualcosa)
     - **Then** (allora deve succedere un risultato osservabile/testabile)

   ✅ **Esempio**:
   - **Given** che ci sono 100 clienti, di cui 90 hanno accettato di ricevere email
   - **When** chiedo la lista di email
   - **Then** ottengo solo le 90 email opt-in

---

## INVEST: Le Caratteristiche di una Buona User Story

L'acronimo **INVEST** definisce le caratteristiche fondamentali di una buona user story:
- **I** - **Independent**: indipendente da altre storie
- **N** - **Negotiable**: può essere discussa e adattata
- **V** - **Valuable**: apporta valore reale all’utente
- **E** - **Estimable**: può essere stimata (dimensione, sforzo)
- **S** - **Small**: abbastanza piccola da essere completata in uno sprint
- **T** - **Testable**: testabile attraverso criteri chiari

---

## Cos'è un Epic?

Un **Epic** è una grande idea o funzione che non può essere completata in uno sprint. Un Epic viene scomposto in **user stories** più piccole, che possono essere pianificate e completate.

Gli **Epic** vengono utilizzati per:
- Raccogliere idee complesse
- Organizzare grandi funzionalità o richieste

---

## Cos'è uno Story Point?

Gli **story points** sono una misura astratta utilizzata per stimare la difficoltà (non la durata!) di realizzazione di una user story. Non rappresentano ore o giorni, ma una valutazione relativa, basata su:
- **Sforzo richiesto**
- **Complessità**
- **Incertezza**

### Cosa Considerare per Assegnare gli Story Points?

1. **Effort (Sforzo)** – Quanto lavoro ci vuole?
2. **Complessità** – È semplice o complicato?
3. **Incertezza** – L’abbiamo già fatto prima o è qualcosa di nuovo?

Gli **story points** sono una **stima relativa**, non assoluta: si confrontano le storie tra loro, non con il tempo effettivo.

---

## Perché Non Usare il Tempo (Ore/Giorni)?

- Gli esseri umani sono pessimi a stimare il **tempo reale** (wall clock time).
- Le stime temporali possono portare a impegni irrealistici e scadenze mancate.
- Gli **story points** sono simili alle taglie delle magliette (S, M, L, XL), e non si riferiscono a un tempo specifico.

### Come si Usano gli Story Points?

Spesso si utilizza la **sequenza di Fibonacci** (1, 2, 3, 5, 8, 13, …) per evitare troppa precisione e aiutare la scelta di grandezze chiare:
- **3** → storia piccola
- **5** → storia media
- **8** → storia grande
- **13** → storia molto grande

Ogni team deve definire cosa significa una valutazione di **5** (es. una storia media completabile in pochi giorni), e poi confrontare le altre storie in modo relativo.

---

## Cos'è la Sprint Planning?

La **Sprint Planning** è una riunione in cui il team Scrum decide:
- **Quali user story** verranno incluse nello sprint successivo
- **Quanto lavoro** è realistico completare nel tempo disponibile (di solito 2 settimane)

L'obiettivo è creare lo **Sprint Backlog** a partire dal **Product Backlog**.

### Chi Partecipa?
Solo il team Scrum:
- **Product Owner**
- **Scrum Master**
- **Development Team** (sviluppatori, tester, analisti, DevOps…)
  
Non partecipano **stakeholder esterni**.

### L'importanza dell'Obiettivo di Sprint
Ogni sprint deve avere un obiettivo chiaro, definito dal **Product Owner**. Le user stories selezionate devono contribuire direttamente a questo obiettivo, aiutando il team a rimanere focalizzato ed evitare **overengineering**.

---

## Meccanica della Sprint Planning

Durante la riunione di Sprint Planning:
1. Il team seleziona le user stories dal **Product Backlog**.
2. Le aggiunge nello **Sprint Backlog**.
3. Discute e assegna le **stime** (story points).
   - Utilizza metodi come **Planning Poker** per confrontare le stime.
4. Verifica che ogni story abbia abbastanza dettagli per iniziare a lavorarci subito.
5. Ferma l’inserimento delle storie una volta raggiunta la **velocity** del team.

---

## Cos'è la Velocity?

La **velocity** è la capacità del team, misurata in story points completati per sprint. La velocity cambia nel tempo con l'esperienza e la coesione del team. **⚠️ Non confrontare la velocity tra team diversi**: ogni team ha la propria scala di stima.

---

### Conclusioni
Questi strumenti (Kanban board, User Stories, Story Points, Sprint Planning) sono essenziali per la gestione agile dei progetti, aiutando il team a rimanere organizzato, efficiente e focalizzato sugli obiettivi di business.


# Scrum Process Guide

## Quando e Dove si Tiene il Daily Stand-Up
Il **daily stand-up** deve avvenire ogni giorno alla stessa ora e nello stesso luogo, in modo che tutti sappiano dove e quando partecipare. Il meeting deve essere sempre tempestivo e prevedibile.

### Cos'è il Daily Stand-Up?
Il **daily stand-up** è un incontro breve in cui ogni membro del team risponde a tre domande fondamentali:
1. **Cosa ho fatto ieri?**
2. **Cosa farò oggi?**
3. **Ci sono impedimenti o blocchi?**

Il meeting dura 15 minuti e ogni membro deve essere preparato a rispondere a queste domande. I partecipanti devono stare in piedi per mantenere l'incontro conciso e mirato.

### Ruolo del Scrum Master
Il **Scrum Master** deve essere sempre presente al meeting per facilitare la rimozione di eventuali blocchi. Se qualcuno del team è bloccato, il Scrum Master è lì per aiutare a risolvere il problema e permettere al team di andare avanti.

### Ruolo del Product Owner
Il **Product Owner** può partecipare, ma non dovrebbe mai parlare a meno che non venga interpellato. Il daily stand-up non è un meeting di aggiornamento sullo stato del progetto per il Product Owner, ma piuttosto un incontro per il team di sviluppo. Il Product Owner è quindi opzionale e non deve "drillare" il team con domande o approfondimenti.

### Domande Fondamentali da Rispondere
Ogni membro del team deve rispondere alle seguenti tre domande:
1. **Cosa ho fatto ieri?**
2. **Cosa farò oggi?**
3. **Ci sono impedimenti o blocchi?**

Queste risposte permettono al team di allinearsi e comprendere chi sta lavorando su cosa. Se qualcuno è bloccato, il Scrum Master interviene per rimuovere gli ostacoli e far proseguire il lavoro.

### Gestione degli Argomenti Non Rilevanti
Se durante il meeting emergono argomenti non direttamente legati alle tre domande, questi devono essere "messi da parte" o "messi nel parcheggio" (tabled). Il Scrum Master deve annotare questi argomenti per non dimenticarli, ma non devono interferire con la durata del meeting. Dopo il meeting, chi è interessato può rimanere per discutere ulteriormente.

---

## La Sprint Review in Scrum

### Cos'è una Sprint Review?
La **Sprint Review** è il momento in cui il team di sviluppo presenta il lavoro completato durante lo sprint. È il momento per dimostrare le funzionalità implementate, con una demo dal vivo di ciò che è stato sviluppato. Ogni funzionalità viene mostrata al **Product Owner** e agli **stakeholder**, che valutano se soddisfa i criteri di accettazione. Se una funzionalità è approvata, la relativa storia viene spostata dalla colonna **Done** alla colonna **Closed**.

### Chi Dovrebbe Partecipare alla Sprint Review?
La Sprint Review dovrebbe coinvolgere tutti i membri del team Scrum:
- **Product Owner**
- **Scrum Master**
- **Sviluppatori**
- **Stakeholder**
- **Clienti**

Chiunque sia interessato a vedere la demo può partecipare a questa riunione, che è il momento in cui gli sviluppatori "brillano" mostrando il loro lavoro.

### Come Gestire il Feedback Durante la Sprint Review
Durante la Sprint Review, i feedback degli stakeholder e del Product Owner sono fondamentali. Le osservazioni emerse durante la demo possono portare alla creazione di nuove storie nel backlog, che potrebbero aggiungere funzionalità o modificare l'orientamento del prodotto. Questo approccio iterativo consente di sviluppare funzionalità che non sarebbero state pensate in fase di pianificazione iniziale.

### Cosa Fare con le Storie Rifiutate
Se una storia viene rifiutata dal Product Owner, non va semplicemente spostata al prossimo sprint. È importante trattarla con attenzione. Una pratica comune è:
1. **Chiudere la storia** per non influire sulla velocità (velocity) del team.
2. **Aggiungere un'etichetta** per segnare che la storia è incompleta o errata.
3. **Creare una nuova storia** con i criteri di accettazione corretti per il prossimo sprint.

Questo approccio permette di mantenere la velocità accurata, evitando di falsare i dati di sprint successivi.

---

## La Sprint Retrospective in Scrum

### Cos'è una Sprint Retrospective?
La **Sprint Retrospective** è un incontro in cui il team riflette su come è andato lo sprint. È un'occasione per analizzare la salute del processo e del team, per identificare cosa è andato bene e cosa potrebbe essere migliorato. Questa riunione è cruciale per il miglioramento continuo.

### Chi Dovrebbe Partecipare alla Sprint Retrospective?
Solo il **team di sviluppo** e il **Scrum Master** devono partecipare alla Sprint Retrospective. Il **Product Owner** non viene invitato in modo che i membri del team possano parlare liberamente, senza sentirsi intimiditi o preoccupati di non dire qualcosa che potrebbe risultare negativo per il Product Owner.

### Le Tre Domande Fondamentali
Durante la Sprint Retrospective, vengono fatte tre domande chiave per riflettere sullo sprint:
1. **Cosa abbiamo fatto bene?**
   Cosa è andato bene durante lo sprint e che dovremmo continuare a fare in futuro?
2. **Cosa non è andato bene?**
   Cosa non ha funzionato e che dovremmo smettere di fare?
3. **Cosa dobbiamo cambiare?**
   Quali cambiamenti possiamo introdurre nel prossimo sprint per migliorare?

Il ruolo del **Scrum Master** è quello di documentare i cambiamenti suggeriti e garantire che vengano messi in pratica nel prossimo sprint. Non è necessario implementare tutti i cambiamenti proposti, ma è importante che qualcosa venga effettivamente modificato per dimostrare che il feedback è stato preso seriamente.

### L'Obiettivo della Sprint Retrospective
Il goal della Sprint Retrospective è il miglioramento continuo. La squadra deve sentirsi motivata e ascoltata, con la consapevolezza che i cambiamenti suggeriti porteranno a un miglioramento concreto nel prossimo sprint. Se non ci sono cambiamenti tangibili, il valore della riunione potrebbe essere messo in discussione.

---

## Gestire il Lavoro Non Completato

### Storie Non Iniziate
Le storie **non toccate** durante lo sprint vanno spostate in cima al **product backlog**. Evita di spostarle direttamente nel prossimo sprint, perché potrebbero non essere più una priorità. Se una nuova funzionalità è emersa durante lo sprint, potrebbe essere necessario darle la priorità rispetto a quelle non completate.

### Storie Non Completate
Se una storia è stata **parzialmente completata**, non spostarla nel prossimo sprint. Questo potrebbe alterare la velocità del team. Ecco cosa fare:
- **Ridurre il punteggio della storia**: Se il lavoro su una storia era stato stimato per 8 punti, ma è stato completato solo per 4, riduci il punteggio a 4.
- **Creare una Nuova Storia**: Scrivi una nuova storia per il lavoro restante, assegnandole i punti che erano rimasti da completare.

In questo modo, il team riceve il credito per i punti completati, e la velocità sarà correttamente riflessa.

---

## Prepararsi per il Prossimo Sprint
Ecco come prepararti al meglio per il prossimo sprint:
1. **Chiudere tutte le Storie dello Sprint Attuale**: Assicurati che tutte le storie del sprint in corso siano chiuse.
2. **Gestire le Storie Non Completate**: Tutte le storie non completate devono essere gestite correttamente:
   - Se sono completamente non iniziate, spostale nel backlog.
   - Se sono parzialmente completate, assegnale i punti giusti e crea una nuova storia per il lavoro rimanente.
3. **Chiudere il Milestone dello Sprint**: Se hai utilizzato un milestone, rimuovi le storie da esso e spostale nel backlog. Creerai un nuovo milestone per il prossimo sprint.


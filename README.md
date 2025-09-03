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

### Pipeline Predefinite in ZenHub
ZenHub organizza il lavoro in **colonne** per seguire il flusso del progetto:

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

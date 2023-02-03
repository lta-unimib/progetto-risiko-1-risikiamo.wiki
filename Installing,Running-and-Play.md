# Sviluppo e testing è stato svolto su Visual Studio Code

# Installing
## SetUp
### BackEnd:
- Installare Maven da Versione 3.6.3 fino alla più recente

### FrontEnd:
- Installare NPM sul proprio dispositivo
- Entrare nella cartella del frontend fino al path: ..\progetto-risiko-1-risikiamo\frontend\progetto-risiko-risikiamo-frontend
- Utilizzare il comando npm install da console

(PS: per maggiori informazioni visitare [Tech Stack](https://github.com/lta-unimib/progetto-risiko-1-risikiamo/wiki/Tech-Stack))

## Testing:
-se si volesse eventualmente attuare del testing basterà attivare per il BackEnd il comando:
mvn clean jacoco:prepare-agent install jacoco:report

-se si volesse eventualmente attuare del testing basterà attivare per il FrontEnd il comando:
npx jest --coverage

## Running
- Lanciare prima il BackEnd dalla cartella: ..\backend\progetto-risiko-risikiamo-backend
- Usare da console il comando: mvn spring-boot:run
- Lanciare dunque il FrontEnd dalla cartella: ..\progetto-risiko-1-risikiamo\frontend\progetto-risiko-risikiamo-frontend
- Usare da console il comando: npm run serve
(PS: per usare sia FrontEnd che BackEnd serviranno 2 console una per ciascuno e il tutto si troverà alla porta http://localhost:8080 del vostro browser scelto)
- Assicurarsi che i Pop-Up siano attivi sul browser, il sistema è stato testato su Windows 10 & Mac Monterey con Firefox, Chrome & Brave


## Come Creare e Partecipare ad una partita:
- Dopo aver fatto accesso alla porta 8080 del localhost
### creare partita:
- Premere sul tasto "scegli file" e selezionare la mappa in formato json che si preferisce(le mappe preimpostate sono HardMap.json o EasyMap.json in ..\progetto-risiko-1-risikiamo\frontend\progetto-risiko-risikiamo-frontend\src\assets)
- Scrivere lo username del proprio giocatore
- Scegliere il colore
- Premere il tasto "Crea Partita"
- Scorrere fino al fondo della pagina e cliccare il tasto "LoadGame"
### Accedere ad una Partita con codice:
- Scendere nella schermata fino alla sezione login
- Scrivere il proprio username
- Scegliere il colore
- Scrivere il codice partita della partita a cui si vuole partecipare
- Cliccare sul tasto "Create Player"
- Scorrere fino al fondo della pagina e cliccare il tasto "LoadGame"
### in caso di errori:
- Apparirà sempre una finestra con messaggi di conferma o errore per ognuna delle azioni sopraccitate

## Svolgimento del turno:
- Appena si avrà inserito il numero minimo di giocatori si potrà cliccare sul tasto "Start Match" per avviare la Partita

### fase iniziale:
- Ogni giocatore uno per volta seguendo l'ordine del turno posizionerà il rinforzo iniziale su uno dei territori posseduti
- Al posizionamento il gioco passerà automaticamente il turno tra i giocatori

## funzionamento turno comune:
- Riscattare se possibile digitando il nome delle carte in una Combo(come da Regolamento del Risiko Classico) nel menu infondo alla pagina e premere il tasto "ok"
- Posizionare i rinforzi che appariranno a schermo sotto la dicitura "current reinforcement:", se non verranno posizionati tutti non si potrà procedere col resto del gioco
- Per posizionare i rinforzi utilizzare il menu posto sotto il tasto "skip Turn" e selezionare dal menu "Bullet-Point" la dicitura "Piazza"
- Scrivere nella prima box di input il nome del territorio sul quale si vogliono posizionare i rinforzi  e con l'ultima box inserire il valore di rinforzi da posizionare
- Cliccare sul tasto "ok" e verranno posizionate se il territorio è del giocatore di turno
- analogamente per le azioni di spostamento e attacco con la differenza che vanno riempiti tutti i campi del dei territori
- Per visualizzare tutte queste azioni si deve usare la tabella posta sotto la Mappa
(PS: nel caso che non si sappia chi si possa attaccare dal territorio scelto si può puntarlo sulla mappa con il mouse e verrà a cambiare la dicitura sopra la mappa stessa con nome del territorio + vicini al territorio stesso)
- Nel caso di uno Spostamento il turno terminerà subito dopo averlo attuato
- Per l'attacco si può svolgere ogni qual volta si abbiano più di un carrarmato sul territorio scelto per l'attacco
- Nel caso non si possano effettuare spostamenti ma si voglia passare il turno si può utilizzare il tasto "Skip Turn"
- Per arrendersi si può cliccare il tasto "Bandiera Bianca"

## Conclusione della Partita
Il gioco avrà fine sotto queste condizioni:
- Uno dei giocatori raggiungerà il suo obbiettivo (che appare in partita vicino alla dicitura "obbiettivo :").
- Tutti i giocatori a meno di uno si arrendono e l'ultimo sarà il vincitore.
- Il giocatore sconfigge i nemici prima di aver eseguito il suo obbiettivo.

## Notazioni Extra
- La dicitura "winner :" segnalerà il vincitore
- La dicitura "id partita:" contiene il codice partita da dare per inserire i giocatori nel match
- La dicitura "current player :" segnala di chi sia il turno corrente

## Per Creare Una Mappa
- Scegliere un SVG
- Creare un foglio json in cui seguendo la struttura data dalle mappe predefinite si avranno tutti i continenti e territori nel corpo della map (se non compilati tutti il gioco non accetterà il json)
- Nell'ultima riga inserire la mappa SVG linearizzata con tutte le " sostituite da \" come negli esempi delle mappe predefinite fornite dal gioco stesso


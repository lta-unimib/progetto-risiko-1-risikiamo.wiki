# Installing
## SetUp
### BackEnd:
- Installare Maven da Versione 3.6.3 fino alla più recente

### FrontEnd:
- Installare NPM sul proprio dispositivo
- Entrare nella cartella del frontend fino al path: ..\progetto-risiko-1-risikiamo\frontend\progetto-risiko-risikiamo-frontend
- Utilizzare il comando npm install da console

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

## Come Creare e Partecipare ad una partita:
-Dopo aver fatto accesso alla porta 8080 del localhost
### creare partita:
-Premere sul tasto "scegli file" e selezionare la mappa in formato json che si preferisce(le mappe preimpostate sono HardMap.json o EasyMap.json)
-Scrivere lo username del proprio giocatore
-Scegliere il colore
-Premere il tasto "Crea Partita"
-Scorrere fino al fondo della pagina e cliccare il tasto "LoadGame"
### Accedere ad una Partita con codice:
-Scendere nella schermata fino alla sezione login
-Scrivere il proprio username
-Scegliere il colore
-Scrivere il codice partita della partita a cui si vuole partecipare
-Cliccare sul tasto "Create Player"
-Scorrere fino al fondo della pagina e cliccare il tasto "LoadGame"
### in caso di errori:
-Apparirà sempre una finestra con messaggi di conferma o errore per ognuna delle azioni sopraccitate

## Svolgimento del turno:



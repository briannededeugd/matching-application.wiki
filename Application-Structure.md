## Client / server flow
Mijn gebruiker moet een simpel proces doorlopen. Het begint allemaal bij het startscherm, waar een korte introductie van de app staat en een CTA. De gebruiker hoeft simpelweg op 'Laten we starten!' te klikken om het proces te starten.

### Gevoelens aangeven
Deze knop leidt ze naar de 'voelen' pagina, waar ze aan kunnen geven hoe ze zich voelen. Ze kunnen hier zo veel opties kiezen als ze willen. Gevoel is namelijk bijna nooit zo simpel als een enkel woordje. Als de gebruikers opties hebben aangeklikt en op de 'verder'-knop klikken, wordt aan de client-side de waardes van de checkboxes met name = "moods" opgeslagen en wordt de gebruiker geredirect* naar de volgende pagina.

### Features aangeven
De feature, of muziekelement, pagina heeft dezelfde structuur als de gevoelenspagina. Checkboxes met dezelfde naam (name = "feature") en een redirection* naar de volgende pagina.

### Taalvoorkeur aangeven
Als laatste kunnen gebruikers aangeven in welke taal zij het liefst naar muziek luisteren. Ook deze pagina heeft dezelfde structuur. Als gebruikers nu op de verder-knop klikken, komen zij terecht op de resultatenpagina.

### De resultatenpagina
Alle waardes van de user inputs met de naam "moods", "feature" en "language" werden verwerkt zodra de gebruiker op de knop voor de volgende pagina klikte. Op de resultatenpagina gebeurt er heel veel. Die waardes worden vergeleken met waardes van liedjes in de database en er worden scores berekend op basis van hoe goed elk lied in de database overeenkomt. Uit die berekeningen komt een beste match, waarvan vervolgens de titel, artiest, cover foto en het audio bestand worden ingeladen op de client-side pagina met behulp van de templating engine EJS.

Stel dat een gebruiker naar het lied luistert en niet vindt dat het bij hun input past, kunnen zij linksonderaan de waardes van "moods", "feature" en "language" opnieuw definiëren op dezelfde manier waarop zij eerder hun lied hebben verkregen. De waardes die zij aan deze fields linken worden vervolgens geüpdatet in de database met behulp van $set. Hebben zij dit proces doorlopen, dan eindigen zij op een confirmatiescherm waarop staat dat hun feedback is verwerkt en zij weer terug naar start kunnen.

## De data: client naar server
De applicatie leest maar drie dingen van de client af: hun keuzes voor de "moods", hun keuzes voor de "feature" en hun keuzes voor de "language". Deze names komen overeen met fields in het schema van mijn MongoDb database en worden daarmee vergeleken. Omdat de keuzes worden weergegeven als checkboxes (die wegens de vormgeving wel wat minder 'checkboxes' en wat meer 'selectieboxes' zijn), staan deze in een formulier met de method "POST". Dit staat mij toe om een bestemming (action="") te definiëren waar ik de data kan verzamelen.

## Wat er gebeurt met de data op de server
*Er gebeuren een paar dingen met de data op de server. Ten eerste wordt deze verzameld. Dit bereik ik met req.body.[data]. Met de functie handleUserPost(req, res) verzamel ik het `let` variabel formData, wat req.body is. In de functie handleUserPost kan ik bijvoorbeeld nextPage aanroepen.
> nextPage is de naam van een onzichtbaar form element, waarmee ik bepaal wat de volgende pagina moet zijn door nextPage een value te geven. Het staat in het formulier zodat hij tegelijkertijd ook als submit-knop dient. In mijn EJS ziet dat er zo uit: <img width="601" alt="Screenshot 2023-03-14 at 19 19 23" src="https://user-images.githubusercontent.com/92082302/225100722-5d2398a1-424d-4bef-9d76-5246abbde3eb.png">

In mijn server.js verzamel ik de data door buiten de scope van handleUserPost `let` variabelen te maken van de gekozen opties van de gebruiker. Ik doe dat buiten de scope omdat ik deze variabelen ook op andere plekken in mijn code gebruik, en het zijn `let` variabelen omdat ze veranderen. Bijvoorbeeld van undefined naar defined in handleUserPost:

<img width="344" alt="Screenshot 2023-03-14 at 19 22 34" src="https://user-images.githubusercontent.com/92082302/225101459-3946886b-2fd7-4e8f-8294-1a0067b590cd.png">

Naast de formulieren met `action="/userPost"` heb ik nog een andere POST: het laatste formulier (de taal). Na dit formulier wordt de gebruiker namelijk naar een volgend formulier geredirect, maar naar de resultatenpagina. En omdat dit geen `action="/userPost"` is maar `action="/resultaat"`, wordt de waarde van 'language' alleen hierheen gestuurd.

Die `app.post("/resultaat", async (req, res) => {})` is een grote. Hierin zitten niet alleen de user inputs, maar ook meerdere functies die de allerbeste match berekenen. Met als eerste,

### Filter

Eerst heb ik een variabele genaamd 'songs' gemaakt: `const songs: await Song.find({})`. Deze vindt (en 'pakt') mijn 'songs' collectie uit mijn rhythm_roulette database op MongoDb. Toen heb ik een functie gemaakt met 'songs' als de parameter. 

De eerste functie hierin is om te kijken of de selectedLanguages, oftewel de talen waar mijn gebruiker voor heeft gekozen, overeenkomen met liedjes in mijn database waarvan de waarde van het 'language' veld de gekozen taal is. Alle liedjes waar dit voor klopt worden gereturned. Daarna doe ik hetzelfde met de moods, maar in plaats van dat ik daarvoor kijk naar de hele 'songs' collectie, kijk ik alleen naar de uitkomsten van 'filterOnLanguages' om verder te filteren, en als laatste doe ik dat ook voor de features.

<img width="1086" alt="Screenshot 2023-03-14 at 19 50 41" src="https://user-images.githubusercontent.com/92082302/225107745-bfd5d696-4653-4ec4-bc00-fc9ffdcfc629.png">

### Bereken beste match

Om de beste match te vinden gebruik ik een score-systeem. Ik heb een functie met als parameters de user input en de lijst van liedjes die uit de filters kwam. Hierbinnen maak ik een `let` variabele 'score', waarvan de beginwaarde 0 is. Ik kijk op een vergelijkbare manier als het filteren per categorie of inhoud van de Array of String van de user input overeenkomt met dat van een lied. Is dat zo, dan verhoogt de score.

Nu alle liedjes een score hebben, maak ik een nieuwe array met `map` van het lied en de score ervan. Daarna kan ik die sorteren van hoogste score naar laagste score, en vervolgens kan ik het lied met de hoogste score (wat dan dus nummer 0 in de array is) eruit pikken om te definiëren als beste match.

<img width="1225" alt="Screenshot 2023-03-14 at 19 58 09" src="https://user-images.githubusercontent.com/92082302/225109431-dac48411-9dd0-464b-bb98-1e724772bd79.png">

Die beste match laadt ik vervolgens op de 'resultaat'-pagina. In EJS roep ik verschillende fields van het lied aan wat de beste match is, en zo krijgt de client die te zien!

<img width="1225" alt="Screenshot 2023-03-14 at 20 02 13" src="https://user-images.githubusercontent.com/92082302/225110204-dbc462c2-c1c9-435e-99d2-2e91d5a94f8f.png">

### Update data in database

Naast het ophalen van de data heb ik echter nog een tweede CRUD operation: het updaten van een lied. Wanneer gebruikers eenmaal hun match hebben, kan het zijn dat zij het helemaal niet vinden passen bij wat ze hebben ingevuld. In dat geval kunnen zij een nieuw formulier invullen wat in essentie hetzelfde doet, maar in plaats van dat het door de songs filtert, updatet het de 'moods', 'feature' en 'taal' velden met de input van de gebruiker.

## Hoe ik mijn routes gestructureerd heb
De routes heb ik zo simpel mogelijk gehouden. Omdat dit de allereerste stap was tijdens het schrijven van de code in server.js, heb ik dit voor mijn begrip even los van elkaar gehouden, dus niet de functie in de eventListener geplaatst. Uiteindelijk was mijn applicatie af, en was ik bang dat ik het stuk zou maken als ik het plotseling anders zou doen.

<img width="479" alt="Screenshot 2023-03-14 at 20 11 00" src="https://user-images.githubusercontent.com/92082302/225112076-023b4494-16bd-4c07-bc10-2c552881f870.png">

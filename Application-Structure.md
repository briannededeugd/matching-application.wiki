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


What do you do with the data on the server? (clean / filter etc.)
How did you structure your routes (did you mvc)?
## Wat is een API?
API staat voor 'Application Programming Interface', een hulpmiddel dat helpt bij de communicatie tussen verschillende software toepassingen. Met behulp van een API kunnen softwaretoepassingen bijvoorbeeld gegevens uitwisselen, waarbij er ook een handig soort interface is dat ze toestaat gestructureerd samen te werken. 

Denk bijvoorbeeld aan een applicatie waarin je als developer op het homescherm elke dag een andere afbeelding van een kat wil laten zien. In plaats van dat je het internet afstruint op zoek naar passende plaatjes, kan je een API gebruiken om kattenplaatjes in je website te implementeren. Alles blijft up-to-date en door de API gaat de communicatie supersnel en soepel, wat je veel codeerwerk scheelt.

## Onderzochte APIs
Mijn applicatie, Rhythm Roulette, is natuurlijk _first and foremost_ een muziek-app. Omdat de hoofdfunctionaliteit van Rhythm Roulette matching (en ook een beetje filtering) is, wist ik dat het nodig zou zijn om veel informatie van liedjes en artiesten moest hebben. Het lastige was alleen:

Op welke manier?

Om het voor mezelf iets makkelijker te maken, ben ik op zoek gegaan naar wat voor muziek APIs er überhaupt beschikbaar zijn. Een belangrijke eis hierbij was dat de API gratis is. In mijn zoektocht ben ik de volgende APIs tegengekomen:

1. De Spotify API
Van wat ik had gehoord zou het erg moeilijk zijn om muziek APIs te vinden, met Spotify aan de top van de moeilijkheidsgraad. Echter kwam ik al gauw tijdens mijn onderzoek terecht bij [Spotify for Developers](https://developer.spotify.com/documentation/web-api/reference/#/). Het leeks zelfs wel alsof het gebruik van de API gratis zou zijn! Met de Spotify API zou ik talloze informatie van Spotify kunnen gebruiken in Rhythm Roulette, zoals informatie over artiesten, hun muziek, verschillende genres en zo voorts. Al deze informatie zou erg waardevol zijn voor mijn applicatie.

Er was alleen een probleem...

De Spotify API ging niet om de implementatie van muziekdata-- het ging over de implementatie van het luistergedrag en daarop afgestemde filters van de gebruiker. De API vereiste dat de eerste zaak die mijn gebruikers tegen zouden komen een Spotify inlog-scherm was, waarin ze Rhythm Roulette toegang verlenen tot hun persoonlijke gedrag en ik die informatie zou kunnen gebruiken in de app. Maar dat is helemaal niet de bedoeling. Uiteraard moet mijn applicatie starten met mijn applicatie en niet slechts werkend zijn indien mijn gebruiker op een derde-partij applicatie heeft ingelogd. Rhythm Roulette is geen Spotify-app, het is een muziekapp, en uiteraard is het hele principe dat gebruikers gloednieuwe muziek ontdekken. Niet muziek die ze waarschijnlijk al in het 'Aanbevolen' tabje van hun playlists te zien krijgen.

Spotify werd dus geëlimineerd.

2. The AudioDB
[De AudioDB API](https://www.theaudiodb.com) is een API die ontzettend veel metadata bevat over diverse audiobestanden. Met de API kan je niet alleen audiofiles implementeren in je website, maar ook data zoals de lyrics van het lied, de songwriters, de album covers en zelfs hitlijsten, zowel globaal als gebaseerd op een gebied dat zelf in te vullen is. Daarbij is het ook een API die verder reikt dan alleen liedinformatie. Ze hebben bijvoorbeeld ook allerlei logos beschikbaar, 3D faces en cover art (als in, het soort thumbnails die je op Netflix en Disney+ voor series ziet). Er is zoveel beschikbaar dat ik niet eens zou weten waar ik zou kunnen beginnen.

3. Deezer API
Ook vond ik de [Deezer API](https://developers.deezer.com/login?redirect=/api). Deezer biedt ook heel veel informatie over de muziek in hun bibliotheek: infos, verwante radios, genres, zoekopties, playlists, artiesten, tracks, comments en albums.

## Material Icons API

Ik had eerder online in projecten gezien dat mensen wel eens Material Icons gebruikte. Dat snapte ik dan nooit. In hun HTML zeiden ze dan als textContent "play_arrow" en dat leek er dan gewoon maar te komen, als magie.

Dat blijkt dus helemaal geen magie te zijn. Gewoon een API.

Material Icons, een API van Google, is eigenlijk gewoon een grote database met iconen erin, geschikt voor (het bouwen van) webapps en gratis in gebruik. Je importeert Material Icons als een stylesheet met het `<link>` element:

<img width="708" alt="Screenshot 2023-03-14 at 16 39 10" src="https://user-images.githubusercontent.com/92082302/225055077-ded06973-7f2f-4749-b495-c5c08be80e13.png">

En je verwijst vervolgens naar items in de database door 1) het <i> element te gebruiken, 2) deze de class "material-icons" te geven en 3) de naam van het icoon zoals het in de database staat als textContent te gebruiken. Dat ziet er ongeveer zo uit:

<img width="427" alt="Screenshot 2023-03-14 at 16 42 39" src="https://user-images.githubusercontent.com/92082302/225056124-9cfea8b4-f53b-464b-8020-5f5c31946ddd.png">

Op de site ziet het er dan zo uit:

<img width="292" alt="Screenshot 2023-03-14 at 16 43 16" src="https://user-images.githubusercontent.com/92082302/225056363-490b55d6-056d-4dc3-abb5-cd499ad9c975.png">

En zo gebruik ik de Material Icons API.


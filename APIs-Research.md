## Wat is een API?
API staat voor 'Application Programming Interface', een hulpmiddel dat helpt bij de communicatie tussen verschillende software toepassingen. Met behulp van een API kunnen softwaretoepassingen bijvoorbeeld gegevens uitwisselen, waarbij er ook een handig soort interface is dat ze toestaat gestructureerd samen te werken. 

Denk bijvoorbeeld aan een applicatie waarin je als developer op het homescherm elke dag een andere afbeelding van een kat wil laten zien. In plaats van dat je het internet afstruint op zoek naar passende plaatjes, kan je een API gebruiken om kattenplaatjes in je website te implementeren. Alles blijft up-to-date en door de API gaat de communicatie supersnel en soepel, wat je veel codeerwerk scheelt.

## Onderzochte APIs
Mijn applicatie, Rhythm Roulette, is natuurlijk _first and foremost_ een muziek-app. Omdat de hoofdfunctionaliteit van Rhythm Roulette matching (en ook een beetje filtering) is, wist ik dat het nodig zou zijn om veel informatie van liedjes en artiesten moest hebben. Het lastige was alleen:

Op welke manier?

Om het voor mezelf iets makkelijker te maken, ben ik op zoek gegaan naar wat voor muziek APIs er überhaupt beschikbaar zijn. Een belangrijke eis hierbij was dat de API gratis is. In mijn zoektocht ben ik de volgende APIs tegengekomen:

1. De Spotify API
Van wat ik had gehoord zou het erg moeilijk zijn om muziek APIs te vinden, met Spotify aan de top van de moeilijkheidsgraad. Echter kwam ik al gauw tijdens mijn onderzoek terecht bij [Spotify for Developers](https://developer.spotify.com/documentation/web-api/reference/#/). Het leeks zelfs wel alsof het gebruik van de API gratis zou zijn! Met de Spotify API zou ik talloze informatie van Spotify kunnen gebruiken in Rhythm Roulette, zoals informatie over artiesten, hun muziek, verschillende genres en zo voorts. Al deze informatie zou erg waardevol zijn voor mijn applicatie.

2. The AudioDB
[De AudioDB API](https://www.theaudiodb.com) is een API die ontzettend veel metadata bevat over diverse audiobestanden. Met de API kan je niet alleen audiofiles implementeren in je website, maar ook data zoals de lyrics van het lied, de songwriters, de album covers en zelfs hitlijsten, zowel globaal als gebaseerd op een gebied dat zelf in te vullen is. Daarbij is het ook een API die verder reikt dan alleen liedinformatie. Ze hebben bijvoorbeeld ook allerlei logos beschikbaar, 3D faces en cover art (als in, het soort thumbnails die je op Netflix en Disney+ voor series ziet). Er is zoveel beschikbaar dat ik niet eens zou weten waar ik zou kunnen beginnen.

3. Deezer API
Ook vond ik de [Deezer API](https://developers.deezer.com/login?redirect=/api). Deezer biedt ook heel veel informatie over de muziek in hun bibliotheek: infos, verwante radios, genres, zoekopties, playlists, artiesten, tracks, comments en albums.

## Gebruikte APIs en manier van gebruik
Eén groot ding was erg lastig voor mij als ik nadacht over het gebruik van een API in relatie met mijn app en de functie ervan: ik ben een beginner en vooral omdat ik een matching-systeem bouw, wil ik het in de eerste plaats allemaal overzichtelijk maken voor mezelf. Dat is ook waarom ik in de conceptfase van het project al had bedacht hoe ik mijn database zou inrichten (afhankelijk van hoe MongoDb werkte, want dat wist ik toen nog niet). Eén lied werd één 'bestand' met een paar velden: de belangrijkste metadata, bestaande uit
1. De songtitel;
2. De artiest;
3. De albumcover,
En aanvullende informatie die aansloot op de werking van mijn applicatie: moods, de beste features van het lied, en de talen waarin deze gezongen werd.

Ik besloot om de Spotify API te gebruiken. Toen ik naar de installatie-tutorial keek, bleek dat ik een account zou moeten hebben voor het gebruik van de API in mijn applicatie, en Spotify is de enige (de voornaamste) muziekapp die ik gebruik.

Er was alleen een probleem...

De Spotify API ging niet om de implementatie van muziekdata-- het ging over de implementatie van het luistergedrag en daarop afgestemde filters van de gebruiker. De API vereiste dat de eerste zaak die mijn gebruikers tegen zouden komen een Spotify inlog-scherm was, waarin ze Rhythm Roulette toegang verlenen tot hun persoonlijke gedrag en ik die informatie zou kunnen gebruiken in de app. Maar dat is helemaal niet de bedoeling. Uiteraard moet mijn applicatie starten met mijn applicatie en niet slechts werkend zijn indien mijn gebruiker op een derde-partij applicatie heeft ingelogd. Rhythm Roulette is geen Spotify-app, het is een muziekapp, en uiteraard is het hele principe dat gebruikers gloednieuwe muziek ontdekken. Niet muziek die ze waarschijnlijk al in het 'Aanbevolen' tabje van hun playlists te zien krijgen.

Spotify werd dus geëlimineerd. Deezer en AudioDB ook, toen ik erachter kwam dat het daar net zo werkte. 
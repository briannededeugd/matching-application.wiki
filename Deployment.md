## Researched Services

Voordat ik aan de slag ging met deployment, was het voor mij van belang dat ik wist waar ik aan begon. Daarom heb ik online gezocht naar deployment services, specifiek hun relaties tot of verschillen ten opzichte van Git, die ik de eerste vier weken gebruikte om mijn werk te committen. Hieruit leerde ik het volgende:

* Deployment gaat over het overzetten van lokale veranderingen naar de online versie. In mijn geval houdt dit in: mijn lokale code versturen of pushen om de versie die momenteel op Github staat bij te werken / te vervangen.
* In het verleden heb ik voor schoolopdrachten CyberDuck gebruikt, wat qua deployment een drag-and-drop systeem was. Maar daar heb je bijvoorbeeld geen functies zoals het terugdraaien van wat je eerder (fout) hebt gedaan of een functie waardoor je zeker weet dat je de meest recente en correcte code upload. Daarom moet ik een deployment service vinden.
* Ik heb er even aan gedacht om Heroku te gebruiken, omdat dit populair was bij studenten uit vorige jaren. Uit mijn onderzoek bleek daarbij dat Heroku je toestaat om automatisch je werk naar Github te pushen, wat mij in eerste instantie wel handig leek, maar toen weer niet. Ik heb namelijk een beetje een systeem als het op deployment aankomt: ik push mijn werk als 1) iets heel moeilijks mij eindelijk gelukt is, 2) ik feedback of hulp zoek en de meest up-to-date versie naar Github wil sturen zodat degene die mij helpt mee kan kijken, 3) ik na een 'sessie' (zoals een lange dag) stop en het niet alleen lokaal op wil slaan. Om deze redenen zou het niet fijn zijn om automatisch te pushen, want dan zou ik het overzicht kwijtraken of ongewenste versies op Github zetten. En Heroku heeft wel de mogelijkheid om het handmatig te doen, maar dat doe ik al met Git, waarmee ik nu bekend ben. Ik zag niet het punt om over te schakelen naar een andere service puur om over te schakelen naar een andere service. Ergens hoort dat ook wel een beetje bij mijn optimale dev environment.


## Deployment method

Uit mijn onderzoek kwam dat Git een goede basis is, maar niet aangeraden om aan gewend te raden voor _the long run_. Het is bijvoorbeeld niet aangeraden voor team hosting omdat het slechts op de lokale server wordt gesteund en door veel gedeelde hosting services helemaal niet. Daarbij upload Git enkel files en daar stopt het. Het doet geen andere dingen die goed zouden zijn voor webapp development zoals database migratie of code compilations.

Maar! Ik weet nauwelijks iets over database migratie of code compilations. Mijn voornaamste eis voor een deployment method was immediate feedback, snelheid en efficiëntie. Om niet te veel van het app ontwikkelingspad af te dwalen, besloot ik om mij te houden bij de deployment method waar ik inmiddels al bekend mee ben, en dat is Git.

Om Git te configureren hoefde ik slechts mijn Github te koppelen en in te loggen. Dit bleek nog best moeilijk aan het begin, want het liet me niet inloggen met mijn Github wachtwoord, waardoor ik een personal token moest instellen en gebruiken. Maar nadat ik eenmaal 'binnen' was, was dat het. De commands vind ik logisch en het deployen gaat erg snel.

## Errors & Problems
Naast het feit dat ik de moeite moest nemen een personal token in te stellen, kwam er nog een andere error om de hoek kijken. `Fatal: Not possible to fast-forward, aborting` in de terminal. Wat bleek: dit kwam omdat ik op Github mijn README.md aanpaste en vervolgens lokaal veranderingen doorvoerde en probeerde te pushen naar mijn Github repository. Er bestonden dan twee verschillende versies van hetzelfde project en `git push` werkte niet (`git pull` ook niet).

De oplossing was een command `git pull origin main --rebase`. Ik heb daar heel lang naar moeten zoeken. Die command betekent eigenlijk dat je de `main` branch rebased naar je local branch, zodat de veranderingen gemerged worden. Zodra ik dat deed, was het probleem weg en stonden mijn meest recente veranderingen op Github.

Dat vond ik trouwens ook heel fijn aan Git. Het heeft misschien niet veel functionaliteiten waar developers in teamverband wel naar op zoek gaan, maar online staan er talloze documentaties over, ook van tien jaar geleden. Voor ieder probleem is er een oplossing (als je maar goed zoekt).
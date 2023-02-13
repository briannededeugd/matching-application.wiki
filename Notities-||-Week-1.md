## Git

**Version Control**

Version control is een systeem dat alle eerdere gemaakte versies bewaard zodat je altijd eerdere versies terug kan vinden. Je kan versies terughalen, je hele site terughalen, veranderingen vergelijken, zien wie wat heeft veranderd, etc.

**Local Version Control Systems**

Het is simpel om files gewoon in een andere directory te plakken, alleen is het makkelijk om hier fouten te maken. Om daarmee te dealen zijn er VCS gemaakt, hele simpele databases die de veranderingen bijhouden. Je had bijvoorbeeld een systeem ‘RCS’, die alle veranderingen tussen bestanden bijhield in een speciale format en die dan allemaal optelde om een versie terug te halen.

**Centralized Version Control Systems**

Om samen met andere devs aan andere systems te werken is ook een probleem geweest, en daarom zijn Centralized Version Control Systems (CVCSs) gemaakt. Die hebben een server die alle versie bestanden heeft en een aantal cliënten die zo’n versie ‘lenen’ of ‘uitchecken’ van die centrale plek. Het is dus gewoon een VCS, maar dan met een Central ervoor.

*Voordelen van CVCS:*

- Iedereen weet van elkaar wat iedereen doet aan het project
- Administratoren hebben de leiding over wie wat kan doen
- Het is makkelijk om een CVCS te beheren dan dat het is om voor elke cliënt aparte lokale databases te hebben

*****************Nadelen van CVCS:*****************

- Als de server crasht, kan je niet samenwerken of wijzigingen opslaan
- Als de harddisk waar de centrale database opstaat corrupted wordt en er geen backups zijn, raak je alles kwijt. Dit is ook zo bij VCSs.

**************************************Distributed Version Control Systems**************************************

Dan zijn er nog DVCSs. Deze kijken niet gewoon naar een snapshot, maar houden een spiegel voor de hele repository incl de geschiedenis ervan. Als een server dan doodgaat en de systemen via daar samenwerkten, kan de repository weer opnieuw gekopieëerd worden naar de server. Dus eigenlijk heb je een server computer en twee computers waar alle versies zijn opgeslagen. Die drie hangen samen.

Git is een tool waarmee alle code bij elkaar gebracht kan worden. Als meerdere mensen aan één site werken, eindig je uiteindelijk met een boel versies van dezelfde site: vet onhandig!

Daarom heb je versiebeheer. Iedereen die aan één project werkt slaat hun werk op een centraal punt, in ons geval de repository, op. Dus alle wijzigingen komen bij elkaar in één versie van het project. 

Binnen Git heb je allerlei **branches** waarin bepaalde versies van de code staan, of bijvoorbeeld features die nog afgemaakt moeten worden. Een repository heeft de master branch, oftewel de live website, en de development branche, waarin alleen code staat.

Het werk van een developer wordt vaak opgedeeld in stukjes. Zo doe je op een dag misschien de header en op een andere dag de body. Elke keer verandert er dus iets, en dat wordt bijgehouden in **commits**: elke stap die je maakt ‘commit’ je, zodat je een mooi overzicht hebt van je voortgang.

Uiteindelijk heb je als team misschien wel allemaal individueel andere features gemaakt. Die wil je dan samenvoegen met de code van de andere teamleden (die dus allemaal in hun eigen branch staan). Het samenvoegen heet **************mergen.**

Dat kan eerst even in de development branch. Die zet je dan over in een dev omgeving om het te testen, dan test je het in een andere omgeving (de stage), en die kan je overzetten naar de live-omgeving, die op de master branch draait.

## 
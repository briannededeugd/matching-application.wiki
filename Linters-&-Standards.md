## Linters

### Onderzoek naar linters

#### ESLint

ESLint is een Javascript Linter die verschillende regels afdwingt en helpt bij het formatten van code + verbeteren van de code kwaliteit.

Voordelen ESLint:
* Configureerbaar met veel beschikbare rules
* Kan problemen opmerken met de syntax en de stijl van de code
* Stelt 'best practices' voor
* Beschikbaar als plugin op Visual Studio Code

Nadelen ESLint:
* Correct configureren kan heel lastig zijn
* Regels kunnen overweldigend of verwarrend zijn om in te stellen voor beginners. 

#### Stylelint

Stylelint is geen serverside linter, maar een CSS-linter die controleert op syntaxfouten en inconsistenties in de stijl (en meer andere problemen). Ook hierin kan veel gecustomized worden.

Voordelen: 

* Kan syntax fouten, stijl inconsistenties en andere problemen in CSS en SCSS opmerken 
* Aanpasbaar met veel beschikbare rules
* Ook beschikbaar in VS-code
 
Nadelen: 

* Geen serverside / JS linter
* Latig om op de juiste manier te configureren

#### JSHint

JSHint is een JavaScript-linter die helpt bij het vinden van fouten en het incorporeren van codeerstijlen. Het heeft een makkelijkere configuratie dan ESLint. 

Voordelen: 

* Makkelijke configuratie en rules
* Kan fouten opsporen en basisconventies voor codeerstijl uitvoeren
* Kan goed worden geïntegreerd met veel Visual Studio Code 

Nadelen: 

* Minder aanpassingsopties dan ESLint 
* Beperkte mogelijkheid voor best practices of verbeteringen

#### StandardJS

StandardJS is een makkelijke JavaScript-linter. Het heeft een set regels die al 'besloten' zijn en die je als gebruiker niet aan mag passen.

Voordelen: 

* Omdat het allemaal al geregeld en gedefinieerd is hoef je niet de moeite te nemen om rules in te stellen
* Beschikbaar als plugin op Visual Studio Code 

Nadelen: 

* Beperkte mogelijkheid om regels of configuratie aan te passen 
* Niet voor iedereen / elk project / elke codeerstijl geschikt

### Gekozen linter
De linter die ik gebruik is ESLint. Via het CLI heb ik aangegeven hoe mijn code geformat moet worden, zoals met een TAB als indentation en dubbele quotes in strings. Via de instellingen in VSCode heb ik ingesteld dat mijn code geformat mag worden zodra ik op opslaan 'COMMAND + S' klik. Het analyseert snel de code en geeft in de terminal en in het CLI weer wat de inconsistenties zijn en of ik bijvoorbeeld variabelen heb aangemaakt die nergens gebruikt worden.

## Formatters / standards
### Prettier
Ik heb ook Prettier van Microsoft geïnstalleerd. Hier heb ik bepaalde instellingen overeen heb moeten laten komen met mijn ESLint, maar de hoeveelheid viel reuze mee.

### Beautify
Beautify had ik al in mijn VSCode sinds internetstandaarden in het eerste jaar en het is dus nog mijn eerste instinct deze te gebruiken. Echter mist Beautify de flexibiliteit van Prettier en andere linters en heeft deze recentelijk een waarschuwing bij de extensie staan, omdat hij al langer niet is onderhouden door de devs.
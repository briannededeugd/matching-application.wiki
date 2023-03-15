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

Stylelint is een CSS-linter die controleert op syntaxfouten, stijlschendingen en andere problemen. Het heeft veel regels die kunnen worden aangepast aan uw codeerstijl. 

Voordelen: 

kan syntaxisfouten, stijlschendingen en andere problemen in CSS en SCSS opsporen 
Zeer aanpasbaar met veel beschikbare regels Kan 
goed worden geïntegreerd met veel editors, waaronder Visual Studio Code 
Nadelen: 

kan moeilijk zijn om correct te configureren 
Regels kunnen overweldigend of verwarrend zijn voor beginners.

### Gekozen linter
De linter die ik gebruik is ESLint. Via het CLI heb ik aangegeven hoe mijn code geformat moet worden, zoals met een TAB als indentation en dubbele quotes in strings. Via de instellingen in VSCode heb ik ingesteld dat mijn code geformat mag worden zodra ik op opslaan 'COMMAND + S' klik. Het analyseert snel de code en geeft in de terminal en in het CLI weer wat de inconsistenties zijn en of ik bijvoorbeeld variabelen heb aangemaakt die nergens gebruikt worden/

## Formatters / standards
### Prettier
Ik heb ook Prettier van Microsoft geïnstalleerd. Hier heb ik bepaalde instellingen overeen heb moeten laten komen met mijn ESLint, maar de hoeveelheid viel reuze mee.

### Beautify
Beautify had ik al in mijn VSCode sinds internetstandaarden in het eerste jaar en het is dus nog mijn eerste instinct deze te gebruiken. Echter mist Beautify de flexibiliteit van Prettier en andere linters en heeft deze recentelijk een waarschuwing bij de extensie staan, omdat hij al langer niet is onderhouden door de devs.
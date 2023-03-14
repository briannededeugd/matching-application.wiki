## Formulieren
Eén van de belangrijkste elementen op mijn site zijn de formulieren en hiervoor gebruik ik client-side Javascript om de ervaring voor mijn client, de gebruiker te verbeteren. Toen ik de basis van de formulieren eenmaal had gelegd, mocht ik na gaan denken over op welke manier ik de ervaring kon verbeteren. Ik kwam op een principe die mij tijdens CMD moeilijk ontgaan zou kunnen zijn: user feedback.

De basis HTML (EJS) van de form wijst erop dat de opties die mijn gebruiker heeft checkbox elementen zijn. Dit gaf mij een kans om te differentiëren tussen niet-gecheckt en wel-gecheckt. Dit is hoe zo'n formulier eruitziet in mijn EJS-bestand:

<img width="670" alt="Screenshot 2023-03-14 at 15 27 08" src="https://user-images.githubusercontent.com/92082302/225032618-7baf0d07-6f5d-48f2-93d7-957cde2ded4a.png">    

Die ID's zijn er niet zonder reden. Elke optie in een formulier heeft een eigen ID voor het label en voor de afbeelding zodat ik deze allemaal individueel aan kon roepen in mijn Javascript. Om mijn gebruiker namelijk de specifieke feedback te geven waar zij naar op zoek zijn, moet elke mogelijkheid aangekaart worden. Javascript heb ik dus gebruikt om te bepalen wat er moet gebeuren als een checkbox 'gecheckt' is.

<img width="670" alt="Screenshot 2023-03-14 at 15 31 33" src="https://user-images.githubusercontent.com/92082302/225033873-feaeea6d-6dd4-4869-9bf5-31ec69facbd9.png">

### Wat zie je in deze code?
Eerst bepaal ik wat de checkbox is en wat de afbeelding is die hierbij hoort.

`const optimistisch = document.getElementById("optimistisch"); // checkbox`  
`const optimistischImage = document.getElementById("optimistischImage"); // image`

Daarna maak ik een if-statement die bekijkt of de gebruiker wel op de pagina staat waar deze elementen aanwezig zijn. Doe ik dit niet, dan zou er een error tevoorschijn komen in de console, omdat de browser de code wel wil uitvoeren maar de elementen niet zou kunnen vinden.

`if (optimistisch && optimistischImage) {`

Alleen als de elementen er zijn voeg ik een eventListener toe op de checkbox. Als deze namelijk verandert (`change`) moet de volgende functie uitgevoerd worden die bepaalt dat de afbeelding moet veranderen.

`optimistisch.addEventListener("change", function () {`  
`	if (this.checked) {`  
`		optimistischImage.src = "./img/voel-optimistisch-select.png";`  
`	} else {`  
`		optimistischImage.src = "./img/voel-optimistisch.png";`  
`	}`  
`});`    

### Uitkomst
Als gevolg veranderen de images als een checkbox is geselecteerd!

Normaal vs met JS:

<img width="307" alt="Screenshot 2023-03-14 at 15 54 45" src="https://user-images.githubusercontent.com/92082302/225041242-4efd9fdb-17be-424d-9faf-97acc0c8399b.png">
<img width="307" alt="Screenshot 2023-03-14 at 15 55 51" src="https://user-images.githubusercontent.com/92082302/225041556-1a41ffdb-1d07-435c-bc50-706aaa54b66d.png">

## Muziekspeler
Zodra een gebruiker zijn/haar resultaat heeft ontvangen, moet hij/zij deze uiteraard kunnen afspelen en weer die feedback ontvangen over het spelen van de muziek. Daarom heb ik een custom muziek-player gebouwd.

Dit is hoe de muziek-player eruitziet in mijn EJS:

<img width="954" alt="Screenshot 2023-03-14 at 16 01 23" src="https://user-images.githubusercontent.com/92082302/225043259-bc0ce393-4af7-407a-813f-05e968eb66af.png">

<img width="954" alt="Screenshot 2023-03-14 at 16 01 40" src="https://user-images.githubusercontent.com/92082302/225043314-a1fe99d5-71e9-4e36-b689-4c79d53eacf8.png">

En dit is de bijbehorende JS:

<img width="763" alt="Screenshot 2023-03-14 at 16 30 48" src="https://user-images.githubusercontent.com/92082302/225052567-a6fd8033-7218-4a39-b5e9-8a5621123b4f.png">

<img width="572" alt="Screenshot 2023-03-14 at 16 31 11" src="https://user-images.githubusercontent.com/92082302/225052702-2515df1f-c60b-4837-ad8a-e6261cab854e.png">

### Uitkomst
Als gevolg verplaatst de time-indicator, telt de tijd door en verandert de speel/pauze-knop!
<img width="309" alt="Screenshot 2023-03-14 at 16 29 16" src="https://user-images.githubusercontent.com/92082302/225052050-a1edd235-d33a-4785-84fa-1b95d675755f.png">
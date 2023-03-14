## Server-side + Client-side
Het liefste werkt mijn site altijd. Om te bepalen wat van belang is en dus altijd moet kunnen werken, heb ik Rhythm Roulette weer helemaal teruggebracht naar het concept waaruit ik deze applicatie ben gaan ontwikkelen en ben ik opnieuw naar de requirements gaan kijken. Dit vertelde mij wat de _core_ van dit project is: de matching. Ik vind mezelf niet alleen een 'techie', dus in het design moesten ook elementen zitten die de UX verbeterden.

Het beste voorbeeld van progressive enhancement in Rhythm Roulette zijn de formulieren. Nog specifieker: de opmaak van de labels. Met JS is het klik-effect groter en verandert de afbeelding van het label van een wit icoon met een cirkel eromheen en een transparante achtergrond naar hetzelfde icoon op een mooie blauwe kleurovergang. Zonder JS blijft de afbeelding hetzelfde, maar is er met HTML wel nog een significant verschil: het hele label wordt witter, er komt een blauwe rand omheen en de tekst verandert van kleur.

Met JS vs zonder JS:

<img width="303" alt="Screenshot 2023-03-14 at 20 43 51" src="https://user-images.githubusercontent.com/92082302/225119079-1d4db978-4dc8-49da-b292-ad84aa8eab6c.png">
<img width="303" alt="Screenshot 2023-03-14 at 20 45 30" src="https://user-images.githubusercontent.com/92082302/225119474-bf2e0ab8-1267-46bb-8eb4-1e05a062a79b.png">

Aan de server-side zit ik erg op de performance van mijn applicatie, zoals het gebruik van async en await:

<img width="345" alt="Screenshot 2023-03-14 at 20 47 44" src="https://user-images.githubusercontent.com/92082302/225119928-3046b3e3-4fde-430d-ae4a-a9afd5c6f0dd.png">

## APIs voor een betere UX

Om de UX te verbeteren, wil ik heel erg op het visuele gaan zitten. Ik wil sowieso niet te afhankelijk zijn van mijn client-side Javascript, dus ik wil kijken hoe ik bepaalde aspecten van de applicatie zoveel mogelijk in EJS en CSS kan verwerken. Een API die ik daarvoor al gebruik is Material Icons van Google. Dat is eigenlijk een volledige HTML API, en zou dus nog werken als mijn JS wegviel (en zelfs als mijn CSS weg zou vallen!).

<img width="568" alt="Screenshot 2023-03-14 at 20 52 45" src="https://user-images.githubusercontent.com/92082302/225121054-c3e09772-1910-4f59-9db6-9c117bcb82cb.png">

Als JavaScript weg zou vallen, zou er alleen een probleem zijn met het spelen van de audio op de resultatenpagina. Al heb ik wel een knop naar het lied op Spotify rechts onderaan het scherm, dus de gebruiker zou nog steeds snel naar het lied kunnen luisteren!
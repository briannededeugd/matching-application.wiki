Ik was in eerste instantie heel erg geïntimideerd door MongoDb en de stappen die ik moest nemen om überhaupt een account te maken (in het huiswerk en de slides werd goed benadrukt dat één foutje al fataal kon zijn: stress!) maar tot mijn grote geluk bleek het allemaal reuze mee te vallen.

Dit was geheel te danken aan MongoDb's _noSQL_-systeem. Het was voor mij daardoor heel makkelijk om de eerste stappen te nemen binnen het bouwen van een database. Eén van de dingen die ik zo makkelijk vond, was dat alle documenten in MongoDb geformat zijn als objects, waar ik al bekend mee was door Inleiding Programmeren in het propedeuse jaar. Daarbij heeft MongoDb bij zo'n document voor elk veld de optie om te kiezen wat voor iets de waarde moet zijn, bijvoorbeeld een string of een array. Dat kon ik makkelijk invullen voor elk lied. 

<img width="660" alt="Screenshot 2023-03-14 at 20 20 43" src="https://user-images.githubusercontent.com/92082302/225114281-e52f3a47-6345-47ef-b1a1-7edb68f1562a.png">

In mijn documenten is 'language' ook een array, omdat sommige liedjes in meerdere talen gezongen worden. Daarnaast, als gebruikers de talen opnieuw uitkiezen, kunnen zij dit ook verbeteren door een lied wat eerst als één taal gecategoriseerd werd nu op te hogen naar twee talen.

In mijn Javascript staat uiteraard het schema van zo'n document:

<img width="361" alt="Screenshot 2023-03-14 at 20 24 14" src="https://user-images.githubusercontent.com/92082302/225115083-fbc10e38-8f51-4ed8-9fd5-9ba715a114ba.png">

Op die manier behoud ik een constante format van de data.


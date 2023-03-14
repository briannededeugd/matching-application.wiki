**Feedback op werk week 1 + 2**  
Lekker op weg, maar het is onduidelijk waarom ik path.join gebruik voor de routes.
> path.join was de manier die ik online vond en werkte voor mijn index. Voor de andere routes kon ik het makkelijk aanpassen naar `res.render("voelen")`, maar als ik dat ook voor "/" probeerde ging de hele pagina stuk. Dat vond ik eng.

Goed bezig, ga zo door! Ook goed om te zien dat je comments schrijft bij je code! Dit kan altijd van pas komen later als je even de weg kwijt bent. Een kleine tip: Je gebruikt nu onHome en onVoelen ik zou proberen om je code in 1 taal te schrijven (het liefst engels omdat dan meer mensen je code zouden begrijpen mocht dit gedeeld worden met de wereld).
> Op het moment dat ik deze feedback log heb ik het nog niet aangepast :)

**Feedback op werk week 3 + 4**
`(Github sticker gekregen omdat ik goed bezig was.) `  
Oefenen met json file ipv een mongodb database kan omdat het vergelijkbaar is. Gebruik bijvoorbeeld myData[0].title om de songtitel van een lied in te laden in je EJS.
> Dit is gelukt en heeft mij ook meteen wat rust gegeven over hoe het straks gaat met EJS!

2. Als je al verder wil met data pakken en verwerken kan je dat doen met `action="/userPost` en `method="POST"` in je formulier, om in je server.js `app.post("/userPost", handleUserPost)` te gebruiken.
> Dit heb ik alvast in mijn code geplaatst en gebruik ik als 'template' als het zo ver is om daadwerkelijk user input te verzamelen, op te slaan et cetera.
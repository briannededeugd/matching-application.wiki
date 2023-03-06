## Branches
Tijdens deze opdracht werkte ik op één branch, namelijk de 'main' branch. Omdat ik op mijn localhost alles zelf test terwijl ik bouw, weet ik dat alles goed zit voor ik mijn veranderingen push naar Github. Daarnaast werk ik in dit deel nog in mijn eentje en zullen er dus geen conflicten zijn met verschillende versies van meerdere devs.

## Commits
Commits push ik via mijn CLI als volgt:  
```js
git add .
```
```js
git commit -m "Commit message hier"
```
```js
git push
```
Ik commit als ik belangrijke veranderingen heb doorgevoerd (meestal als ik mijn huiswerk van de week af heb) en als ik feedback wil ontvangen. Mijn commit messages houd ik hierbij zo kort en concreet mogelijk en ik houd mij aan de algemene regels: commit messages in de 'gebiedende wijs', bijvoorbeeld `Voeg CSS toe aan de formulieren`, beginnend met een hoofdletter en geen punt aan het eind.

## Command Line
Mijn applicatie run ik uiteraard op mijn localhost. Dit doe ik via mijn terminal met de volgende commands:
```js
pwd
```
```js
ls
```
```js
npm run dev
```
Ik gebruik `npm run dev` omdat ik in mijn package.json heb gezegd dat die gelijk staat aan `nodemon server.js`. Zodra die uitgevoerd wordt runt mijn applicatie op localhost poort 8080, zoals ook te zien is met de volgende confirmatie in het CLI `Running on port 8080`.

## SSH vs Personal Access Token
Om alles goed te synchroniseren en verbinden met Github, heb ik een personal access token verkregen bij de eerste connectie tijdens de eerste les. Deze is 90 dagen geldig en dus lang genoeg om dit vak mee te voltooien.
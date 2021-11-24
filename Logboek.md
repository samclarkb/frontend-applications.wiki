## Dag 1 maandag (22/11/21):
We zijn de dag begonnen met een presentatie over wat React.js is. Hoewel de presentatie wat abstract was, werd ik niet overdonderd door alle informatie. Alle notities die ik gedurende twee weken over React, noteer ik [hier](https://github.com/samclarkb/frontend-applications/wiki/Notities#react). Na de presentatie ben ik gelijk begonnen met maken van een react app. Door het comand ```npx create-react-app``` te gebruiken, maak je een react app klaar die gelijk te gebruiken is. Het aanmaken van de app was niet zo moeilijk, maar om de app werkend te krijgen was een drama.  

Ik kreeg constant deze foet melding te zien in mijn terminal:
![Github Error](https://github.com/samclarkb/frontend-applications/blob/main/images/githubError.png)
Na aardig wat uur gekloot te hebben, is het uiteindelijk gelukt om het probleem op te lossen. Het probleem zat hem erin dat ik in mijn root folder, waar ook mij _frontend-applications_ folder in staat, een _node modules_ map had staan. In de  _node modules_ map stonden dingen die react niet kon ondersteunen.

Ik was redelijk gefrustreerd, omdat dit bijna de hele dag heeft geduurd. Dit resulteerde erin dat ik hierna gelijk naar huis ben gegaan. Ik heb thuis nog wel structuur aan mijn Github repository aangebracht.

Ik heb nog geen goed beeld van wat er de aankomende twee weken van ons veracht wordt en dat vind ik erg jammer.

## Dag 2 maandag (23/11/21):
Vandaag is Angelo de dag begonnen met een presentatie over useState en useEffect. Omdat ik niet gelijk alles begreep, heb ik zelf nog extra onderzoek gedaan naar deze twee bergippen. [Hier](https://github.com/samclarkb/frontend-applications/wiki/Notities#react) vind je de bevindingen die ik heb gedaan. Na de uitleg ben ik gelijk aan de slag gegaan met het fetchen van de data. Ik gebruik weer de zelfde API die ik de afgelopen twee vakken ook heb gebruikt.

Het fetchen van de data verliep in het begin redelijk soepel. Al snel was het me gelukt om binnen de app.js de data van de externe API binnen te halen. Met gebruik van _Fetch_ was het gemakkelijk om de data binnen te halen. Vervolgens wilde ik het fetch gedeelte in een component zetten, zodat mijn code overzichtelijk blijft. Hier had ik iets meer moeite mee.

Door de onderstaande code in de app.js te zetten

```js
const [json, setJson] = useState(null)
	useEffect(() => {
		dataOphalen().then(data => setJson(data))
	})
```

Om eerlijk te zijn begrijp ik nog niet precies wat er gebeurd. Ik vind dat nu nog niet heel erg, maar het doet me wel beseffen dat ik er dieper moet induiken

Nadat het fetchen eindelijk gelukt was ben ik gaan nadenken over een concept voor het gene wat ik moet inleveren aan het einde van dit vak.

## Dag 3 maandag (24/11/21):

## Dag 4 maandag (25/11/21):

## Dag 5 maandag (26/11/21):

## Dag 6 maandag (29/11/21):

## Dag 7 maandag (30/11/21):

## Dag 8 maandag (01/12/21):

## Dag 9 maandag (02/12/21):


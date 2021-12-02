## Dag 1 maandag (22/11/21):
We zijn de dag begonnen met een presentatie over wat React.js is. Hoewel de presentatie wat abstract was, werd ik niet overdonderd door alle informatie. Alle notities die ik gedurende twee weken over React, noteer ik [hier](https://github.com/samclarkb/frontend-applications/wiki/Notities#react). Na de presentatie ben ik gelijk begonnen met maken van een react app. Door het comand ```npx create-react-app``` te gebruiken, maak je een react app klaar die gelijk te gebruiken is. Het aanmaken van de app was niet zo moeilijk, maar om de app werkend te krijgen was een drama.  

Ik kreeg constant deze fout melding te zien in mijn terminal:
![Github Error](https://github.com/samclarkb/frontend-applications/blob/main/images/githubError.png)
Na aardig wat uur gekloot te hebben, is het uiteindelijk gelukt om het probleem op te lossen. Het probleem zat hem erin dat ik in mijn root folder, waar ook mij _frontend-applications_ folder in staat, een _node modules_ map had staan. In de  _node modules_ map stonden dingen die react niet kon ondersteunen.

Ik was redelijk gefrustreerd, omdat dit bijna de hele dag heeft geduurd. Dit resulteerde erin dat ik hierna gelijk naar huis ben gegaan. Ik heb thuis nog wel structuur aan mijn Github repository aangebracht.

Ik heb nog geen goed beeld van wat er de aankomende twee weken van ons veracht wordt en dat vind ik erg jammer.

## Dag 2 dinsdag (23/11/21):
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

## Dag 3 woensdag (24/11/21):
We zijn de dag vandaag begonnen met een gastcollege van twee oud CMD studenten. Deze twee oud studenten hebben samen met een ander persoon een bedrijf opgericht die zich bezig houdt met 3D.js. Ze lieten ons zien wat de mogelijkheden zijn met 3D.js en ze hebben beknopt uitgelegd hoe je dit kan bereiken. Voor nu is het te hoog gegrepen, maar het gastcollege heeft mij zeker geïnspireerd. Het lijkt me erg tof om iets met 3D.js te doen voor bijvoorbeeld mijn afstudeerproject. Vooral de projecten die als het ware een 3D 'dorp' hebben gemaakt vond ik erg tof.

Na het gastcollege ben ik gaan proberen om mijn project van Frontend-data in React om te zetten. Dit was een behoorlijke klus, maar met behulp van Angelo is het uiteindelijk wel gelukt. Uiteindelijk was het makkelijker dan ik had verwacht, maar zonder de hulp van Angelo was het mij nu nog niet gelukt. Ik heb een paar dingen aan de code moeten veranderen. Deze veranderingen licht ik hier even toe: 

Om D3.js aan react toe te voegen, schrijf je de command ``` npm install d3```

Om D3.js werkend te krijgen in React heb ik een aparte file moeten toevoegen. Deze file heb ik useD3 genoemd. Ik snap dat je D3 door middel van de onderstaande code activeert, maar wat de code precies doet snap ik nog niet helemaal.

```js
import React from 'react'
import * as d3 from 'd3'

const useD3 = (renderChartFn, dependencies) => {
	const ref = React.useRef()

	React.useEffect(() => {
		renderChartFn(d3.select(ref.current))
		return () => {}
	}, dependencies)
	return ref
}

export default useD3
```

Eén van de grootste veranderingen binnen de code is het _on change_ event. Dit heb ik niet aangepast, omdat het anders niet in React zou werken. Angelo zei dat ik het erg omstreden had geprogrammeerd, dus hij heeft mij een manier laten zien waarbij je een stuk minder code voor nodig hebt. 

Met de onderstaande code zet ik default op playcount
```js 
const [selectedChart, setselectedChart] = useState('playcount')
```

## Dag 4 donderdag (25/11/21):
Ik ben vandaag begonnen met nadenken over een concept voor het eindproduct. Het lijkt mij tof om naast de barchart een cirkeldiagram toe te voegen. Deze cirkeldiagram zou ik graag willen linken met de radiobuttons, zodat er een extra interactie wordt toegevoegd aan het project. Het is de bedoeling dat de cirkeldiagram alle tien de artiesten weer geeft.
Omdat Javascript en React redelijk nieuw voor mij zijn, wil ik het niet te moeilijk voor mezelf maken. 

Nadat ik het concept bedacht had, ben ik onderzoek gaan doen naar de mogelijk heden.
## Dag 5 vrijdag (26/11/21):
Vandaag ben ik begonnen met het maken van de piechart. Als eerste stap wilde ik een hardcoded piechart maken, zodat ik op een later stadium de data van de externe API er aan toe kan voegen. De hardcoded piechart bleek lastiger dan ik dacht. Ik wilde een simpele console.log() uitvoeren, maar die werkte niet. Nu is het zo dat je in een React component altijd iets moet returnen, maar dit wist ik niet. Dit soort simpele 'fouten' doen me wel beseffen dat ik me wat beter in React moet verdiepen. Ik stel dit helaas vooralsnog uit. Mijn plan is om dat volgende week te doen.

```js
const PieChart = () => {
	const data = [2, 4, 6, 10, 12]

	const ref = useD3(svg => {
		const width = 250,
			height = 500,
			radius = Math.min(width, height) / 3

		const g = svg
			.append('g')
			.attr('transform', 'translate(' + width / 3 + ',' + height / 3 + ')')

		const color = d3.scaleOrdinal(['white', 'black', 'blue', 'red', 'green'])

		const pie = d3.pie()
		const arc = d3.arc().innerRadius(0).outerRadius(radius)
		const arcs = g.selectAll('arc').data(pie(data)).enter().append('g')
		console.log('ARCS', arcs)
		arcs.append('path')
			.attr('fill', function (d, i) {
				return color(i)
			})
			.attr('d', arc)
	}, [])

	return (
		<svg
			ref={ref}
			style={{
				height: 250,
				width: 500,
			}}
		></svg>
	)
}

export default PieChart
```


## Dag 6 maandag (29/11/21):
Ik ben de dag begonnen met het verzamelen van informatie over React. Deze informatie heb ik [hier](https://github.com/samclarkb/frontend-applications/wiki/Notities) genoteerd. 

Hierna ben ik verder gegaan met de pie chart. Mijn plan voor vandaag was om de pie chart van data te voorzien en om de pie chart te verbinden met de radio buttons. Ik heb hiervoor een if else statement voor gebruikt. In de if statement geeft ik een bepaalde state van een radio button mee gegeven. In de onderstaande code wordt het script uitgevoerd wanneer er wordt gedrukt op de radio button met de value 'listeners'.

``` js
// Dit staat dus in een if else. Dit kleine script wordt dus drie keer heerhaalt in de code
if(selectedChart === 'listeners'){ // listeners refereert naar een value van een radio button
arcs.data(pie.value(d => d.listeners)(data)) 
	.enter()
	.append('path')
	.attr('class', 'arc')
	.attr('fill', function (d) {
		return color(d)
	})
	.attr('d', arc)
}
```
Angelo gaf aan dat dit omstreden geschreven is, dus ik ga de aankomende dagen opzoek naar een efficiëntere manier. De volgende stap is de tekst op de pie chart en de hover state.
## Dag 7 dinsdag (30/11/21):
Vandaag stonden een aantal dingen op de planning. Ik wilde graag een hover statement, tekst en een transitie aan de pie chart toevoegen. Helaas is geen van alle mij vandaag gelukt. De leraren gaven gister aan niet op school te zijn vandaag, dus besloot ik vandaag om thuis te werken. Dit zorgt er natuurlijk van dat je geen vragen kan stellen. Deze dag had ik de hulp zeker kunnen gebruiken, maar gelukkig zijn Vincent en Angelo er morgen wel. Morgen een nieuwe dag met nieuwe kansen.

Ik vind het wel jammer om te merken dat ik zo afhankelijk ben van hulp van de docenten. Dit is natuurlijk niet zo gek, omdat ik nog nooit met REACT hebt gewerkt en net om de hoek kom kijken bij programmeren. Maar dit is wel frustrerend, het liefst wil je het natuurlijk zelf oplossen.

## Dag 8 woensdag (01/12/21):
Doordat ik gister niet in staat was om vragen te stellen, ben ik vandaag gelijk de dag begonnen met het stellen van vragen. Dit was een goed besluit, want dit heeft me een stuk verder gebracht.

Het werd vandaag als snel duidelijk dat een transitie, i.v.m. de tijd die ik nog heb, te hoog gegrepen is. De hover state was een erg snel verholpen. ik paste de hover state op het verkeerde element toe. In eerste instantie had ik de hover state op de gehele pie chart gezet. In plaats daarvan heb ik hem nu op elk los stukje van de pie chart toe gepast. dit zorgt ervoor dat de hover state het weer doet.

```js
g.selectAll('.arc') // dit was arcs
	.on('mousemove', onMouseMove) // Mousemove returnt constant de coördinaten van de muis
	.on('mouseout', onMouseOut)
``` 
In de onderstaande code zie je hoe ik her voor elkaar heb gekregen om text toe te voegen aan de pie chart. met de const totalScores tel ik alle nummers van een specifieke property bij elkaar op. Deze const gebruik vervolgens dan weer om het percentage te berekenen. 

```js
arcs.data(pie.value(d => d[selectedChart])(data))
	.enter()
	.append('text')
	.text(function (d) {
		const scores = data.map(d => parseInt(d[selectedChart])) // parseInt zorgt ervoor dat ik van een sring een number maakt
		const totalScores = scores.reduce(
			(previousScore, currentScore) => previousScore + currentScore, // berekent het totaal, zodat ik het percentage kan uitrekenen
		0)
	return Math.round((d.data[selectedChart] / totalScores) * 100) + '%' // berekent het percentage})
	.attr('transform', function (d) {
		return 'translate(' + arc.centroid(d) + ')'
	})
	.attr('fill', 'white')
	.attr('text-anchor', 'middle') // positionering van de tekst
	.style('font-size', 13)

```
Wat je wellicht ook opvalt aan het bovenstaande voorbeeld is dat ik geen if else statement gebruik. door d[selectedChart] is de code meer dynamisch geworden. Ik heb dit principe nu overal toegepast waar ik voorheen een if else statement had. d[selectedChart] refereert naar de state van de radio buttons. 

## Dag 9 donderdag (02/12/21):
Ik ben vandaag begonnen met het verbeteren van mijn tooltip. De tooltip van mijn pie chart gaf precies dezelfde data weer als de tooltip van de bar chart en dat vond ik een beetje overbodig. Ik heb er nu voor gezorgd dat de tooltip op de pie chart alleen de naam van de artiest laat zien. Dit was makkelijker gezegd dan gedaan, na het aanpassen van de tooltip bleef de tooltip de data van de bar chart weergeven. Na lang gekloot te hebben kwam ik erachter dat de tooltip overschreven werd, omdat beide tooltips de zelfde class hadden. Ik heb simpel weg twee classes gemaakt en dit heeft het probleem verholpen. Ik heb ook de positie van de tooltip aangepast. Omdat de pie chart helemaal aan de rechter kant van het scherm staat was de tooltip bij de buitenste waardes niet meer te zien. Door de X as aan te passen heb ik het probleem opgelost.

```js
.style('left', xPosition - 210 + 'px')
```
Hierna heb ik aan Angelo gevraagd of hij me kon helpen met het laten corresponderen van de kleuren. Dit bleek achteraf niet heel lastig. Alle kleuren die gebruik staan nu in een constante genaamd COLORS en deze constant staat in app.js. Deze constant geef ik mee aan de _setJson_ zodat deze wordt meegegeven aan de bar en pie chart.

```js
.map((d, i) => ({ ...d, color: COLORS[i % COLORS.length] })) // mocht de lengte van de artiesten groter zijn dan die van de kleuren repeat hij de kleuren.
```

Hierna heb ik mijn project online gezet via Vercel. Ondanks dit mijn eerste keer was met Vercel ging het erg soepel. Hierna heb ik mijn code nog even goed bestudeerd en wat code comments toegevoegd.

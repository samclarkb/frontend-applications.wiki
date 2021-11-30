# React
React.js is een framework voor Javascript. het is bedacht door Facebook en het is momenteel  het populairste framework voor Javascript.

## Components 
React is erg handig voor als je modulair wilt programmeren dit doe je met behulp van components. Door hier gebruik van te maken wordt je code leesbaarder en veel overzichtelijker. Het is een best practice om de losse componenten in de map _components_ te zetten.

```js 
// Voorbeeld gebruik van components:
import Nav from './components/Nav.js'
import Footer from './components/footer.js'

funtion app() {
  return(
    <div>
    <Nav></Nav>
    <Footer></Footer>
    </div>
)} 

export default app
```

## Reusable Components 
Als je components vaker dan één keer wil gebruiken dan kan dat. Stel je gebruikt meerdere buttons op je website. Al deze buttons hebben de zelfde afmetingen, maar je wilt wel een andere naam en een andere kleur voor iedere button. React heeft hier een goede oplossing voor, je kan namelijk gebruik maken van dynamische styling.

App.js:
```js
import ButtonComponent from './components/ButtonComponent.js'

funtion app() {
  return(
    <div>
    <ButtonComponent color='green' text='hello'></ButtonComponent> // output is een groene button met daarop hello
    <ButtonComponent color='red' text='hoi'></ButtonComponent> // output is een rode button met daarop hoi
    </div>
)} 

export default app
```
ButtonComponent.js:
```js
funtion ButtonComponent({ color, text}) { // Je geeft color en text mee als props
  return(
    <div>
    <Button style={{backgroundColor: color}}>{ text }</Button>
    </div>
)} 

export default ButtonComponent
```

Je kan ook een standaard (default) voor props meegeven. Die geef je mee buiten de return en dat je door middel van de volgende code:

```js
button.defaultProps = {
   color: 'black' // de standaard kleur is nu zwart
}
``` 

## React Conventies
React gebruikt in sommige situaties andere conventies dan Javascript
* className='' i.p.v. class='' 
* De inhoud van een return moet in één parent element staan.
```js 
// dit kan dus niet:
funtion app() {
  return(
    <div> // parent element
    <h1></h1>
    </div>
    <h2></h2> // deze h2 moet binnen de div (parent element) staan 
)} 
```
* De_curly braces_ ({ }) worden altijd gebruikt voor iets dynamisch 

## Style binnen React 
Je hebt verschillende manieren om style binnen een react component toe te passen. Je kan style _inline_ toe passen op deze manier: ```<h1 style={{color: 'red', backgroundColor: 'black'}}></h1>```. Wanneer je style toepast in een react component kan je geen gebruik maken van een dash. I.p.v. een dash gebruik je camelCase. background-color wordt dus backgroundColor. Je kan style ook op deze manier binnen een React component toepassen: 
```js
<div>
<h1> { h1Style } </h1>
</div>

const h1Style ={
color: 'red', 
backgroundColor: 'black'
} 
```
Deze manier vind ik iets wat overzichtelijker dan _inline style_.
Je kan ook gewoon nog steeds een CSS file aanmaken en daar vervolgens je CSS schrijven. Het is dan wel noodzakelijk dat je de CSS file boven aan de React component import. 

## hooks
Hooks zijn functions die altijd beginnen met het woord use. Een hook kan je alleen maar gebruiken bovenaan een _function component_. Je kan de hook niet toepassen op bijvoorbeeld een _class component_. Je kan ook geen _condition state_ meegeven aan een hook. Zo kan je bijvoorbeeld niet een hook in een if else statement zetten. Hooks moeten altijd in chronologische volgorde uitgevoerd worden, dat is ook de reden dat je een hook niet in een if else statement kan zetten.  

## useState
useState is de belangrijkste en meest gebruikte hook van React. Met useState kan je dafault status meegeven. Het gene wat je in de parameters meegeeft is de deafult state. Als je useState(4) als voorbeeld neemt, geef je aan dat 4 de dafault state is. useState returnt altijd een array met twee values. De eerste value in de array is de current state en de tweede value is een function waarmee je de current state kan updaten. 

Iedere keer wanneer de useState wordt ge-update wordt de current value gerenderd. Wanneer je een functie van de current state maakt, zorg je ervoor dat de current state alleen de eerste keer wordt gerenderd.

```js
import React, { useState } from 'react' // importeren useState

funtion app() {
  const [count, setCount] = useState(4) // Ik zet de state op 4

  function decrementCount() {
    setCount(prevCount => prevcount - 1)
}

  function increaseCount() {
    setCount(prevCount => prevcount + 1)
}

  return(
    <div>
    <button onClick={decrementCount}>-</button>
    <span>{count}</spam> // output is 4, omdat 4 de current state is 
    <button onClick={increaseCount}>+</button>
    </div>
)} 

export default app
```
## useEffect
Net zoals useState is useEffect ook een React hook. met useEffect zet je een side effect in gang wanneer er iets anders binnen de code gebeurd. De useEffect wordt iedere keer uitgevoerd wanneer de _app function_ wordt gerenderd. De tweede parameter van de useEffect is een array. In deze array stop je values waar de useState als het ware naar luistert. Wanneer een value binnen de array van de useEffect ergens wordt ge updatet, wordt de useEffect uitgevoerd.


```js
import React, { useState, useEffect } from 'react' // importeren useState en useEffect


export default app
```












## Wat is Functional Programming?
In dit vak gaan we aan de slag met functional programming. Maar wat is functional programming nu precies? Dat leg ik hier kort voor mezelf vast. 

### Focus op resultaten en functies
Met functional programming zorg je ervoor dat zoveel mogelijk, het liefst alle, functies iets returnen. Alle functies zijn als het ware 'getters' die iets teruggeven wanneer deze worden aangeroepen. Er wordt dus meer gefocust op de functies. Je maakt meerdere kleine functies zodat je deze kunt terugroepen. Functies kun je in javascript opslaan in variablen. Als je meerdere keren een specifiek datastuk nodig hebt, is het mogelijk om simpelweg de variable met die functie aan te roepen in plaats van elke keer weer die if/else-statement of for-loop te moeten schrijven.

### Variablen delen is out of the question
Bij functional programming zorg je ervoor dat alle variablen binnen zijn eigen scope worden gebruikt, gewijzigd en aangemaakt. Als je data nodig hebt van een andere scope, zoals de global scope, geef je deze mee met een parameter. Op deze manier kun je die data binnenhalen en bewerken. Ook blijft de oorspronkelijke data in tact en worden deze niet overridden. 

## Functional patterns
Er zijn meerdere functional patterns binnen functional programming. Hier leg ik kort de verschillende patterns uit. Aangezien ik reduce nog steeds erg verwarrend vind, ben ik voornamelijk bezig geweest met higher order functions. 

### Higher order functions

#### Filter
Filter is een methode die zelf, zonder een for-loop of while, door een array heen gaat en deze filtered. De filter maakt dan gebruik van zijn eigen functie, _'callback'_, om een nieuwe array terug te geven die gefiltered is met de parameter die je hebt meegegeven. 

Zonder filter
```javascript
function filterThisArray(arr){
  let filteredArray = []
  for (let c = 0; c < arr.length; c++) {
    if(arr[c] != "a")
      filteredArray.push(arr[i])
  }
  return filteredArray
}
```

Met filter
```javascript
function filterThisArray(arr){
  return arr.filter(item => item != "a")
}
```

#### Map
Een andere higher-order function is map. Map werkt een beetje het zelfde als forEach(), alleen geeft Map net als filter een array terug. Map gebruik je dus alleen als je echt een array terug wil hebben en die weer wilt gebruiken. Als je alleen maar een query hoeft uit te voeren over een bestaande array, kun je beter forEach() gebruiken. 

Zonder map
```javascript
function forEachArrayItem(arr){
  let remappedArray = []
  for (let c = 0; c < arr.length; c++){
    remappedArray[c].replace('a', 'b')
  }
  return remappedArray
}
```

Met map
```javascript
function forEachArrayItem(arr){
  return arr.map(items => items.replace('a', 'b'))
}
```

## Gebruikte bronnen
* [Guru99](https://www.guru99.com/functional-programming-tutorial.html#1)
* [Wikipedia](https://en.wikipedia.org/wiki/Functional_programming)
* [Fun Fun Functions](https://www.youtube.com/watch?v=BMUiFMZr7vk)

## Datavisualisatie enquête
Ik ben eerst bezig geweest om de data op te schonen van de datavisualisatie enquête. Deze was het slordigst. Hierdoor kon ik alvast oefenen met het ophalen van data en het opschonen daarvan. 

### Verkrijgen van de data
Ik begon met simpelweg het verkrijgen van de data in mijn console. Dit ging vrij makkelijk en al snel maakte ik een functie waarbij ik een specifieke kolom kon opvragen:
```javascript
const surveyAnswers = data
const columnName = oogKleur
getAnswerOfQuery(surveyAnswers, columnName)

function getAnswerOfQuery(list, query){
  let results = []
  for(answer of surveyAnswers){
    results.push(answer[query])
  }
  console.log('results are:', results)
```

Al snel vond ik het irritant om elke keer in de code de keyword aan te passen en dus maakte ik een inputveld met een eventlistener waar ik mijn keyword in kon typen om een specifieke kolom op te vragen:
```javascript
// Variables
const userInput = document.querySelector(".userInput")
const userInputButton = document.querySelector(".userInputButton")
const surveyAnswers = data

let columnName
let answersToQuery = []
let listOfAnswers = []

console.log('Alle survey antwoorden:', surveyAnswers)

userInputButton.addEventListener('click', function(e){
  e.preventDefault();
  columnName = userInput.value;
  console.log('userInput is:', columnName)
  answersToQuery = getAnswerOfQuery(surveyAnswers, columnName)
})

function getAnswerOfQuery(list, query){
  let results = []
  for(answer of surveyAnswers){
    results.push(answer[query])
  }
  console.log('results are:', results)
```

### Aanpassen van de data: Hashtack 
Ik ging me focussen op de oogkleur van de studenten. Ik dacht dat dit een uitdagend maar niet te hoog gegrepen kolom was. Toch was het iets lastiger dan gedacht. Veel van de inputs hadden de hex-kleurcode met een hashtack geschreven. Andere hadden die helemaal niet. Sommige hadden simpelweg het woord van de kleur geschreven, andere een rgb-waarde en weer andere hadden een spatie in hun kleurcode zitten. De hashtack was het grootste probleem en dus pakte ik dit als eerste aan. 
Ik maakte een nieuwe functie om de waarden te lezen en waar nodig een hashtack toe te voegen. Als eerste had ik dit:
```javascript
function checkHash(results){
  if(results.length < 1 || undefined){
    console.log('Array must be filled you dummy')
    return
  }
  for(result in results){
    if (result.charAt(0) === '#'){
      console.log('yay')
    }
    else{
      console.log('nay')
      result = '#' + result
    }
  }
  console.log('the NEW results are:', result)
}
```

Dit werkte niet. Blijkbaar kan het object niet zo aangepast worden. Je hebt daadwerkelijk het object en de index nodig om de data te kunnen aanpassen. Ik herschreef mijn function dus met results[result] in plaats van result en paste ook de for-loop in getAnswerOfQuery aan van answer **in** surveyAnswers naar answer **of** surveyAnswers:

```javascript
function checkHash(results){
  if(results.length < 1 || undefined){
    console.log('Array must be filled you dummy')
    return
  }
  for(result in results){
    if (results[result].charAt(0) === '#'){
      console.log('yay')
    }
    else{
      console.log('nay')
      results[result] = '#' + results[result]
    }
  }
  console.log('the NEW results are:', results)
}
```
En dat werkte. Alle waarden hadden nu een hashtack.
[image.png](https://postimg.cc/N54vnhJd)

### Aanpassen van de data: controleren
Daarna ging verder met de geschreven woorden. Hier waren niet heel veel verschillende van. Ik koos daarom ervoor om deze maar te hardcoden. Maar voordat ik dat kon doen, moest ik controleren of het al een HEX-kleurcode was of niet. Hiervoor maakte ik een simpele function:
```javascript 
function checkColorCode(results){
  for(result in results){
    if (typeof results[result] === 'string'){
      console.log('yes string')
    }
    if (results[result].length === 7){
    console.log('yes length 7')
    }
    else{
      console.log('NO! result is', results[result])
    }
  }
}
```
Deze werkte, maar ik vond dit, door de 2 if-statements wat slordig en paste deze aan in dit:
```javascript
function checkHexCode(results){
  for(result in results){
    if (typeof results[result] === 'string' && results[result].length === 7){
      console.log('probably hex')
    }
    else{
      console.log('Not a HEX:', results[result])
    }
  }
}
```

Maar ik wilde ook controleren of er onjuiste letters waren gebruikt. Ik ben hiervoor lang opzoek geweest maar heb niet iets makkelijks kunnen vinden. Ik heb daarom maar heel slordig met de hand de foutieve letters in een if-statement gezet
```javascript
function checkHexCode(results){
  for(result in results){
    if (typeof results[result] === 'string' && results[result].length === 7){
      console.log('probably hex')
      if (results[result].toLocaleUpperCase().includes('G' || 'H' || 'I' || 'J' || 'K' || 'L' || 'M' || 'N' || 'O' || 'P' || 'Q' || 'R' || 'S' || 'T' || 'U' || 'V' || 'W' || 'X' || 'Y' || 'X')){
        console.log('Not a HEX:', results[result])
        toHexCode(results, result)
      }
      else{
        console.log('it must be HEX!')
      }
    }
    else{
      console.log('Not a HEX:', results[result])
    }
  }
}
```
Dit kan waarschijnlijk kleiner en beter, maar heb geen andere manier daarvoor gevonden.

### Aanpassen van de data: Geschreven Woorden
Vervolgens ben ik verder gegaan met het controleren of het geschreven woorden zijn. Deze heb ik dus maar 'gehardcode'. 
```javascript
function toHexCode(results, index){
  if (results[index].toLocaleLowerCase() === '#bruin'){
    results[index] = '#A52A2A'
  }
  else if (results[index].toLocaleLowerCase() === '#lichtblauw'){
    results[index] = '#ADD8E6'
  }
  else if (results[index].toLocaleLowerCase() === '#groen'){
    results[index] = '#008000'
  }
  else if (results[index].toLocaleLowerCase() === '#blauw'){
    results[index] = '0000FF'
  }
  else {
    console.log('geen geschreven kleuren')
  }
}
```
Dit werkte prima zo en ben toen gelijk door gegaan naar het controleren op spaties in de data. Ik ben daarna bezig geweest met het netter ketenen van functions

### Aanpassen van data: Spaties
In dezelfde function ben ik gelijk bezig geweest om eventuele spaties weg te werken
```javascript
function toHexCode(results, index){
  if (results[index].toLocaleLowerCase() === '#bruin'){
    results[index] = '#A52A2A'
  }
  else if (results[index].toLocaleLowerCase() === '#lichtblauw'){
    results[index] = '#ADD8E6'
  }
  else if (results[index].toLocaleLowerCase() === '#groen'){
    results[index] = '#008000'
  }
  else if (results[index].toLocaleLowerCase() === '#blauw'){
    results[index] = '0000FF'
  }
  else if (results[index].indexOf(' ') >= 0){
    let removedSpace = results[index].replace(/\s+/g, '') //BRON: https://css-tricks.com/snippets/javascript/strip-whitespace-from-string/
    results[index] = removedSpace
    console.log('space found and removed:', results[index])
  }
  else {
    console.log('geen geschreven kleuren')
  }
}
```

## Wordt vervolgt.... morgen
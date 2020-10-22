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
Deze week wil ik ook meer leren over map. Ik heb dus de for-loop in getAnswerOfQuery uiteindelijk omgezet naar map. Deze function werd hierdoor veel korter:
```javascript
function getAnswerOfQuery(list, query){
  let results = list.map(answer => answer[query])
  console.log('results are:', results)
}
```

Als laatste heb ik de function aangepast zodat hij de function aanroept om de hashtack te controleren:
```javascript
function getAnswerOfQuery(list, query){
  let results = list.map(answer => answer[query])
  console.log('results are:', results)
  checkHash(results)
  return results
}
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
[![image.png](https://i.postimg.cc/P5GfPTmn/image.png)](https://postimg.cc/N54vnhJd)

Aangezien ik nu wist dat dit werkte, hoefde ik niet meer specifiek te loggen wanneer het een hash had en wanneer niet. Ik verwijderde de else-statement en herschreef de for-loop zo:
```javascript
function checkHash(results){
  if(results.length < 1 || undefined){
    console.log('Array must be filled you dummy')
    return
  }
  for(result in results){
    if (!(results[result].charAt(0) === '#')){
      results[result] = '#' + results[result]
    }
  }
}
```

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
Ik heb uiteindelijk wel de function korter geschreven door maar 1 if statement en 1 else te gebruiken:
```javascript
function checkHexCode(results){
  for(result in results){
    if ((typeof results[result] === 'string' && results[result].length === 7) && (!(results[result].toLocaleUpperCase().includes('G' || 'H' || 'I' || 'J' || 'K' || 'L' || 'M' || 'N' || 'O' || 'P' || 'Q' || 'R' || 'S' || 'T' || 'U' || 'V' || 'W' || 'X' || 'Y' || 'X')))){
      console.log('it must be HEX!')
    }
    else{
      console.log('ERRRRRORRRR Not a HEX:', results[result])
    }
  }
}
```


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

### Herschrijven van functions
Vervolgens ben ik de function gaan splitten. Hierdoor heb ik meerdere kleinere functions die maar 1 specifieke doel hebben. Dit kan ik later dan ook opvragen en gebruiken. Ik begon met de hoofdfunctie die checkt welke onderliggende function uitgevoerd moet worden:
```javascript
function toHexCode(results, index){
  // Check for whitespaces
  if (results[index].indexOf(' ') >= 0){
    removeWhitespaces(results, index)
    return
  }
  // Check written color words
  else if (results[index].toLocaleLowerCase() ==='#bruin'||'#lichtblauw'||'#groen'||'#blauw'){
    wordToHex(results, index)
    return
  }
  else{
    console.log('I do not know what you did, but you broke me')
  }
}
```

De nieuwe functions voor het controleren op hashtack en spaties zagen er zo uit:
```javascript 
function wordToHex(results, index){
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
    console.log('Error: Kleurwoord niet gevonden')
  }
}

function removeWhitespaces(results, index){
    let removedSpace = results[index].replace(/\s+/g, '') //BRON: https://css-tricks.com/snippets/javascript/strip-whitespace-from-string/
    results[index] = removedSpace // This must be asigned like this since replace doesn't change the original key
    console.log('space found and removed:', results[index])
}
```

Dit gaf als resultaat:
[![image.png](https://i.postimg.cc/6Q266kx2/image.png)](https://postimg.cc/WDVcXf3T)
Alleen de rgb-kleurcode moet nog opgeschoond worden nu

### Aanpassen van code: rgb-kleurcode naar HEX
Iemand had een RGB-kleurcode gegeven in plaats van HEX. Deze moet ook omgezet worden. Als eerst zorgde ik ervoor dat ik een algemene function heb
```javascript
function rgbToHex(results, index){
  // remove the rgb text and other character so only the numbers remain
  removeRBGStyling(results, index)
}
```

Daarin zette ik, onder andere, een function die de styling characters weghaalt. 
```javascript
function removeRBGStyling(results, index){
  let rgb = results[index].split("(")
  rgb = rgb[1].split(")")
  rgbString = rgb[0] 
  console.log(rgbString)
}
```

Vervolgens probeerde ik deze functie korter te schrijven door ze achterelkaar te zetten
```javascript
function removeRBGStyling(results, index){
  let rgb = results[index].split("(")[1].split(")")[0] // split 
  console.log(rgb)
}
```

Dit werkte ook en gaf als resultaat dit:
_139.69,19_

Zoals u ziet heeft de persoon, om het extra moeilijk te maken een punt (.) gebruikt en een komma (,) voor het scheiden van de getallen. Dit gaf me wat moeite. Maar uiteindelijk bedacht ik me dat ik natuurlijk ook heel makkelijk met replace de , en of . kan vervangen met replace. Hiervoor het ik dan ook gekozen.
```javascript
function splitRGBNumbers(results, index){
  let rgbValues = results[index].replace('.', ',')
  results[index] = rgbValues.split(",")
}
```

Vervolgens kwamen we bij het omzetten. Ik had geen idee hoe ik dit moest aanpakken en dus heb ik code overgenomen van stack overflow. Ik begrijp de code, maar vooral het omzetten naar base16 string was ikzelf nooit opgekomen.
```javascript
function rgbNumbersToHex(results, index){
    let dinges = results[index].map(function(rgbValue){       //For each array element
      rgbValue = parseInt(rgbValue).toString(16);             //Convert to a base16 string
      return (rgbValue.length==1) ? "0"+rgbValue : rgbValue;  //Add zero if we get only one character BRON: https://stackoverflow.com/questions/13070054/convert-rgb-strings-to-hex-in-javascript/13070198
  })
  console.log(dinges) 
}
```

Als laatste voeg ik in dezelfde function een regel toe die de string met behulp van join samenvoegt met een #
```javascript
function rgbNumbersToHex(results, index){
    let hexArray = results[index].map(function(rgbValue){       //For each array element
      rgbValue = parseInt(rgbValue).toString(16);             //Convert to a base16 string
      return (rgbValue.length==1) ? "0"+rgbValue : rgbValue;  //Add zero if we get only one character BRON: https://stackoverflow.com/questions/13070054/convert-rgb-strings-to-hex-in-javascript/13070198
  })
  console.log('#'+hexArray.join('')) 
  results[index] = '#'+hexArray.join('')
}
```

Uiteindelijk heeft hij nu de data compleet opgeschoond:
[![image.png](https://i.postimg.cc/3RVV3wQV/image.png)](https://postimg.cc/bD03TpJ9)

### Checken van input
Mensen maken fouten en aangezien ik gebruik maak van een input veld wilde ik nog wat meer gaan oefenen met javascript door te controleren of de input geldig is en of deze enigszins om te zetten is naar een leesbare string. Dit doe ik met .replace()

Ik begon met een if-statement in de eventlistener en een nieuwe function die controleerde of de spelling goed is
```javascript
  let inputChecked = checkSpelling(columnName)
  if (inputChecked != null){
    let answersToQuery = getAnswerOfQuery(surveyAnswers, inputChecked)
    console.log('the CLEANED results are:', answersToQuery)
  }
})

////////////////////////////////////////////////////////////////////
function checkSpelling(input){
  if (input === 'oogKleur'){
    console.log('Grammer positive')
    return input
  }
  else{
    return input 
      .replace(/oog/, 'oogKleur')
      .replace(/ogen/, 'oogKleur')
  }
}
```
Dit werkte maar ik moet er rekening mee houden dat er later ook andere inputs gemaakt kunnen worden voor andere kolommen. Ik veranderde de else dus in een else if. Ik gebruikte hierbij includes. Hierdoor kon ik mijn replace rij kort houden. 

```javascript
function checkSpelling(input){
  if (input === 'oogKleur'){
    console.log('Grammer positive')
    return input
  }
  else if (input.toLocaleLowerCase().includes('oog') || input.toLocaleLowerCase().includes('ogen') || input.toLocaleLowerCase().includes('eyes')){
    console.log('Incorrect Grammer! Converting...')
    return input.replace(input, 'oogKleur')
  }
  else{
    console.log('I cannot read that! Please try again')
    return null
  }
}
```
Maar nu werd de else if regel erg lang. Helemaal als ik een stuk of 10 woorden wilde checken. Ik ging dus verder puzzelen om op een andere manier includes te controleren. 

Uiteindelijk kwam ik op het idee om een array te maken met keywoorden en die te doorlopen. Hiervoor maakte ik een aparte functie zodat ik deze voor verschillende inputs makkelijk kan ophalen. Dit scheelt code.
Mijn if-statement zag er nu zo uit
```javascript
function checkSpelling(input){
  let eyeKeywords = ['oog', 'ogen', 'eyes', 'eye']

  if (input === 'oogKleur'){
    console.log('Grammer positive')
    return input
  }
  else if (grammerFixed(eyeKeywords, input)){
    console.log('Incorrect Grammer! Converting...')
    return input.replace(input, 'oogKleur')
  }
  else{
    console.log('I cannot read that! Please try again')
    return null
  }
}
```

De functie die de spelling probeert te verbeteren, grammerFixed(), ziet er zo uit:
```javascript
function grammerFixed(keywordArray, input){
  keywordArray.forEach((item, i) => {
    let hasKeyword
    if (item === input){
      console.log('YESSSSSS')
      hasKeyword++
    }
  });
  return (hasKeyword => 1)
}
```
Wanneer er 1 of meerdere keywoorden gevonden worden (dus het werkt ook bij de input: 'oogeyes'), komt er een getal bij hasKeyword. In return geeft hij dan een boolean om aan te geven of er een keywoord gevonden is. Zo niet, dan komt in de function checkSpelling() false uit en wordt er null gereturnt. De getAnswerOfQuery() function in de eventlistener wordt dan niet uitgevoerd.


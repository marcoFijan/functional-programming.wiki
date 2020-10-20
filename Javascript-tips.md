# Javascript tips
Hier vind u mijn javascript methods, functions of andere nifty dingetjes die ik vaak vergeet, handig zijn of die ik simpelweg niet wist. 

## Array's
### Elementen toevoegen en verwijderen
naast de push() method heb je ook de unshift method die elementen in het begin van de array toevoegd. 

Met pop() en shift() kun je elementen weer verwijderen. Ze hebben geen parameters nodig aangezien ze altijd de eerste of laatste element verwijderen. pop() Verwijderd een element aan het eind. shift() Verwijderd een element aan het begin. 

Met splice() kun je andere elementen verwijderen en daaruit nieuwe array's maken. De eerste parameter geeft de positie aan voor welk element je wilt verwijderen. De tweede parameter geeft aan hoeveel elementen.
De derde parameter geeft aan wat er toegevoegd kan worden op die plek.  

Met slice() hak je de uiteindes van een array eraf. Dus met slice(1, 3) hak je de plekken 2 en 4 af. en hou je alleen de index 2 en index 3 over. 

```Javascript
let myArray = [1, 2, 3];

myArray.unshift('HIER');
// equals ['HIER', 1, 2, 3]
// myArray.shift() to delete 'HIER'

myArray.push('DAAR')
// EQUALS ['HIER', 1, 2, 3, 'DAAR']
// myArray.pop() to delete 'DAAR'

let newArray = myArray.splice(0, 2, 'ene', 'twee');
// myArray equals = ['ene', 'twee', 2, 3, 'DAAR']
// newArray equals = ['HIER', 1]
```

### Array's kopiëren
Met es6 ... kun je een array makkelijk kopiëren. 
```javascript
anArray = [1, 3, 5, 7, 8]
newArray = [...anArray]
// anArray blijft onaangetast en newArray heeft dezelfde waarde
```
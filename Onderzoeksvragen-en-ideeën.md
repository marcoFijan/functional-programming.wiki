## Gekozen onderzoeksvraag:
In Nederland zijn, volgens de cijfers van het CBS, gemiddeld 12% van de inwoners van een stad lichamelijk gehandicapten. Dit vind ik een aardig hoog percentage. Niet alle mensen met een lichamelijke beperking zullen zelf auto kunnen rijden. Maar deze mensen kunnen natuurlijk wel vervoerd of gebracht worden met de auto. Wanneer een parkeergarage in een centrum dan niet toegankelijk is voor lichamelijk gehandicapten, kan dat betekenen dat zij niet leuk even kunnen winkelen of shoppen. Zelfde geld voor simpelweg de boodschappen doen in een supermarkt. 
Aangezien ik in de dataset van RWD best veel nullen zag staan (geen toegang voor lichamelijk gehandicapten), leek het mij interessant om te onderzoeken waar nu precies die parkeerplaatsen staan. 

### Hoofdvraag:
Hoeveel en welke parkeerplaatsen in Nederland zijn toegankelijk voor mensen met een lichamelijke beperking?

### Onderbouwende deelvragen:
* Waar zitten de niet en wel geschikte parkeerplaatsen voor mensen met een lichtamelijk beperking?
* Hoe en welke eigenschappen zijn relevant om te filteren op locatie?
* Welke stad biedt het meest voor mensen met een lichamelijke beperking?
* Zijn er opvallende gebieden in steden die niet toegankelijk zijn voor mensen met een lichamelijke beperking?
* Welke steden bieden het minst voor mensen met een beperking?
* Wat is de verhouding op algehele capaciteit en parkeerplaatsen voor mensen met een beperking per locatie?
* Wat is de percentage van mensen met een lichamelijke beperking per stad?

* Wat is de beschikbare data?
* Hoe compleet is de data wanneer je de datasets gaat linken?
* Welke chart moet er gebruikt worden?
* Hoe gaat de gebruiker zijn informatie vinden?
* Waarom heeft de gebruiker baat bij deze informatie?

### Benodigdheden
Wat ik nodig heb om dit te onderzoeken zijn de volgende dingen:

#### [Dataset: Specificaties parkeergebied](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s/data)
* Capaciteit per parkeerplaats
* Wel of niet toegankelijk voor lichamelijk gehandicapten


#### [Dataset: Parkeeradres](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-PARKEERADRES/ygq4-hh5q/data) of [Dataset: Geo Parkeer Garages](https://opendata.rdw.nl/Parkeren/GEO-Parkeer-Garages/t5pc-eb34/data)
* Stad en/of dorp van parkeerplaats
> NOTE: Geo Parkeer Garages heeft zowel areaID als AreaManagerId in tegenstelling tot Parkeeradres wat het koppelen van de datasets makkelijker zou moeten maken, maar hier dient wel de areaIdDesc opgeschoont te worden voor het verkrijgen van de plaatsnamen

#### [Dataset: Gezondheidsmonitor 2016](https://opendata.cbs.nl/statline/#/CBS/nl/dataset/83674NED/table?ts=1603802188621)
* Percentage mensen met lichamelijke beperking per stad
> NOTE: Deze dataset bevat een stuk minder verschillende steden dan de datasets over de parkeergarages

#### [Dataset: Parkeeradres](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-PARKEERADRES/ygq4-hh5q/data)
* OPTIONEEL: Adresgegevens zoals postcode en huisnummer om parkeerplaatsen in grote steden op te splitsen per gebied

Hieronder vindt u mijn denkproces met invalshoeken en mogelijke hoofdvragen:

***

## Mogelijke invalshoeken
Tijdens het oriënteren waren er een paar interessante invalshoeken die ik eventueel wel visualiseren. Hier vertel ik welke invalshoeken mij interessant leken. Vervolgens ga ik hierover onderzoeksvragen bedenken.

### Invalshoek 1: Locatie
Al snel leek het me leuk om iets met locatie te doen. Ik had dan in mijn hoofd om een locational chart te maken waar de gebruiker in kan zoemen om alle parkeerdata in Nederland op te zoeken. Zo kan de gebruiker, wanneer hij of zij zich ergens bevind, makkelijk parkeerlocaties vinden.
[![image.png](https://i.postimg.cc/XNx52NCc/image.png)](https://postimg.cc/3W4WNT9d)

Vervolgens zou ik eventueel een filter kunnen toevoegen om parkeerlocaties te kunnen sorteren op:
* [Tarief](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TARIEFBEREKENING/nfzq-8g7y/data)
* [Capaciteit](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s/data)
* [Openingstijden](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TIJDVAK/ixf8-gtwq/data)
* [Maximaal aantal uur (gratis) parkeren]()
* [Speciale parkeerplaatsen (handicap, elektrisch opladen)](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s/data)
* [Belangrijke eigenschappen(max gewicht, max hoogte)](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s/data)
* [Gebruiksdoel parkeerplaats](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBRUIKSDOEL/qidm-7mkf/data)

Deze data kan ik combineren door de dataset van Geo Parkeergarages te pakken en hier AreaManagerId en AreaId to combineren. 

### Invalshoek 2: Plaatsen
Naast dat je heel Nederland op een kaart zet, leek het me ook leuk om plaatsen te vergelijken. 

~~Met de dataset PARKEERADRES van RDW kan ik makkelijk het aantal parkeeradressen per stad vergelijken. Het enige probleem is dat er geen capaciteit meegegeven is. ParkingAddressReference is hoogwaarschijnlijk hetzelfde als AreaManagerId en op die manier zou je capaciteit kunnen verkrijgen door de dataset te linken met SPECIFICATIES PARKEERGEBIED.~~

**Nieuwe bevinding:**
De GEO Parkeer Garages dataset heeft een areaDesc waar een beschrijving staat over de locatie. Deze locatie is een beetje messy, maar tussen haakjes ( ) staat de plaatsnaam. Deze is dus op te schonen waardoor je alleen de steden te zien krijgt. In deze dataset zit zowel areaID als AreaManagerId. Deze GEO Parkeer Garages dataset zou je dus kunnen verbinden met de SPECIFICATIES PARKEERGEBIED om de capaciteit te berekenen.

### Invalshoek 3: Gehandicapten
Het lijkt me ook interessant om me op gehandicapten te focussen

Met de dataset [SPECIFICATIES PARKEERGEBIED](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s/data) kan ik opzoeken wat de capaciteit is van de parkeerplaatsen en of deze toegankelijk is voor lichamelijk gehandicapten. Hier kan ik interessant bevindingen doen zoals, waar kunnen gehandicapten parkeren? Kunnen gehandicapten in het centrum parkeren? Hoeveel procent van de parkeerplekken zijn toegankelijk voor lichamelijk gehandicapten? 

Deze data zou ik kunnen combineren met een dataset die het aantal fysieke gehandicapten geeft per locatie (stad, dorp en/of provincie). [Deze dataset van het CBS](https://opendata.cbs.nl/statline/#/CBS/nl/dataset/83674NED/table?ts=1603802261246) geeft deze gegevens weer. Hier kan ik per stad zien wat het percentage mensen is met een lichamelijke beperking. Vrijwel in elke stad ligt dit boven de 10%. Als een parkeerplaats in het centrum of bij een station niet toegankelijk is voor mensen met een lichamelijke beperking, kan dit tot problemen leiden. 

### Invalshoek 4: Capaciteit
Waar zitten de grootste parkeerplekken en wat zijn hier de redenen van? Dat lijkt me ook iets interessants om te onderzoeken. Ik wil dan onderzoeken wat de verhouding is om grote parkeerplaatsen te plaatsen. Welk invloeden hebben de inwoners, de winkels, openbaar vervoer stations...? 

### Invalshoek 5: Tarieven
Als laatste lijkt het me ook nog interessant om te onderzoeken welke factoren meespelen voor de tarieven op parkeerplaatsen. Hier in Tilburg heb je namelijk een parkeerplaats naast het station die 2,50 euro per uur kost, terwijl 500 meter verderop een Albert Heijn XL zit waar je onbeperkt lang gratis kan parkeren zonder gevolgen. Het lijkt me dus interessant om te zien waar de betaalde parkeerplaatsen zitten, hoe groot die zijn en hoeveel die kosten. Vervolgens kan ik die dan gaan vergelijken met de gratis parkeerplaatsen. 

***

## Hoofd en deelvragen
Aan de hand van de verschillende invalshoeken stel ik een paar hoofd- en deelvragen op om deze goed te onderzoeken om een mooie visualisatie te realiseren.

### Vragen invalshoek 1: Locatie op kaart
**Hoofdvraag:** 
> **Hoe kan de gebruiker makkelijk een parkeerplaats vinden en daarbij diverse filters toepassen?**

**Onderbouwende deelvragen:**
* Wat is de beschikbare data?
* Welke filters zijn voor de gebruiker relevant?
* Geef ik dit weer voor een stad, per stad, per provincie of alles voor heel Nederland?
* Welke data is er beschikbaar wanneer je datasets gaat linken?
* Welke chart moet er gebruikt worden?
* Hoe gaat de gebruiker zijn informatie vinden?
* Waarom heeft de gebruiker baat bij deze informatie?

### Vragen invalshoek 2: Plaatsen
**Hoofdvraag:** 
> **Hoe kan de gebruiker het makkelijkst locaties met elkaar vergelijken?**

**Onderbouwende deelvragen:**
* Wat is de beschikbare data?
* Welke locaties zijn voor de gebruiker relevant, allemaal of alleen bepaalde locaties?
* Hoe compleet is de data wanneer je de datasets gaat linken?
* Welke chart moet er gebruikt worden?
* Hoe gaat de gebruiker zijn informatie vinden?
* Waarom heeft de gebruiker baat bij deze informatie?
* Kan de gebruiker filteren per stad, postcode, huisnummer, provincie...?
* Openingstijden noteren?

### Vragen invalshoek 3: Gehandicapten
**Hoofdvraag:** 
> **Hoeveel en welke parkeerplaatsen in Nederland zijn toegankelijk voor mensen met een lichamelijke beperking?**

**Onderbouwende deelvragen:**
* Waar zitten de niet en wel geschikte parkeerplaatsen voor mensen met een lichtamelijk beperking?
* Hoe en welke eigenschappen zijn relevant om te filteren op locatie?
* Welke stad biedt het meest voor mensen met een lichamelijke beperking?
* Zijn er opvallende gebieden in steden die niet toegankelijk zijn voor mensen met een lichamelijke beperking?
* Welke steden bieden het minst voor mensen met een beperking?
* Wat is de verhouding op algehele capaciteit en parkeerplaatsen voor mensen met een beperking per locatie?
* Wat is de percentage van mensen met een lichamelijke beperking per stad?

* Wat is de beschikbare data?
* Hoe compleet is de data wanneer je de datasets gaat linken?
* Welke chart moet er gebruikt worden?
* Hoe gaat de gebruiker zijn informatie vinden?
* Waarom heeft de gebruiker baat bij deze informatie?

### Vragen invalshoek 4: Capaciteit
**Hoofdvraag:** 
> **Waar zitten de grootste parkeerplaatsen en welke factoren beïnvloeden deze capaciteit?**

**Onderbouwende deelvragen:**
* Waar zitten de parkeerplaatsen?
* Welke en hoeveel winkels zitten er in die omgeving?
* Hoeveel huizen zitten er in die omgeving?
* Hoeveel inwoners zijn er in die omgeving?

* Wat is de beschikbare data?
* Hoe compleet is de data wanneer je de datasets gaat linken?
* Welke chart moet er gebruikt worden?
* Hoe gaat de gebruiker zijn informatie vinden?
* Waarom heeft de gebruiker baat bij deze informatie?

### Vragen invalshoek 5: Tarieven
> NOTE: De tariefberekeningen zijn niet te gebruiken. De data is enorm messy en zou met de hand moeten worden herschreven. Daarnaast zijn er voor veel parkeerplaatsen geen of onbruikbare data geplaatst: NULL, Dagkaart 24/7, ""

**Hoofdvraag:** 
> **Welke factoren spelen een rol bij de tariefberekening van parkeerplaatsen?**

**Onderbouwende deelvragen:**
* Waar kan de gebruiker het goedkoopst parkeren in de stad?
* Welke amusement en horecawinkels zitten er in die omgeving?
* Wat is het tarief per parkeerplek?
* Hoeveel inwoners wonen er in die omgeving?
* Wat is de duurste parkeerplek in de stad?

* Wat is de beschikbare data?
* Hoe compleet is de data wanneer je de datasets gaat linken?
* Welke chart moet er gebruikt worden?
* Hoe gaat de gebruiker zijn informatie vinden?
* Waarom heeft de gebruiker baat bij deze informatie?

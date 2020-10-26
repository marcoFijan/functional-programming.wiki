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

### Vragen invalshoek 1: Locatie
**Hoofdvraag:** 
> **Hoe toegankelijk zijn de parkeerplaatsen in Nederland voor mensen met een beperking?**

**Onderbouwende deelvragen:**
* Wat is de beschikbare data?
* Hoe compleet is de data wanneer je de datasets gaat linken?
* Welke chart moet er gebruikt worden?
* Hoe gaat de gebruiker zijn informatie vinden?
* Waarom heeft de gebruiker baat bij deze informatie?
* Kan de gebruiker filteren per stad, postcode, huisnummer, provincie...?
* Welke stad biedt het meest voor mensen met een beperking?
* Welke steden bieden het minst voor mensen met een beperking?
* Wat is de verhouding op capaciteit en parkeerplaatsen voor mensen met een beperking per locatie?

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
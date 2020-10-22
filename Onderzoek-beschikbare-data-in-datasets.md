# Beschikbare parkeerdata uit de datasets

Er zijn verschillende RDW datasets beschikbaar over het parkeren. Dit zijn:
* Open Data Parkeren: GEBIED REGELING 
* Open Data Parkeren: TIJDVAK 
* Open Data Parkeren: PARKEERGEBIED

## Lezen van datums
De datums worden als een serie cijfers genoteerd:
_29991231235959_

Dit kan worden herschreven als:
_2999-12-31-23:59:59_

Wat neerkomt op: 
31-12-2999 
23:59:59

***

## Open Data Parkeren: GEBIED REGELING 
Hier kunnen over verschillende areaManagerId's en areaId's tijden gevonden wanneer wanneer er een regeling ingaat. 
De volgende kolommen zijn beschikbaar:
| Kolom | Beschikbare data |
|----|-------|
|AreaManagerID|De AreaManagerID van deze regeling|
|AreaID|De AreaID van deze regeling|
|StartDataAreaRegelation|Start datum van de regeling|
|RegulationID|De id van de regeling zelf om de regeling op te zoeken|
|EndDataAreaRegulation|Eind datum van de regeling|

***

## Open Data Parkeren: TIJDVAK
Hier staat bijna dezelfde informatie als in de vorige dataset. Hier is de focus op welke regelementen gelden op welke tijden en in welke locaties. Op elk tijdstip is er dus een regelement te vinden. Hier staat vermeld hoe lang iets onder een regelement valt. Zoals bij een overlap van regelementen. Ook wordt hier specifiek benoemd welke dag deze regelementen van toepassing zijn (Zaterdag, Maandag, Dinsdag etc).

De volgende kolommen zijn beschikbaar:
| Kolom | Beschikbare data |
|----|-------|
|AreaManagerID|De AreaManagerID van deze regeling|
|RegulationID|De id van de regeling zelf om de regeling op te zoeken|
|StartDateTimeFrame|Begin van een periode waarop een bepaald tijdvak geldig is|
|DayTimeFrame|Specifieke dagen waar een tijdvak van toepassing is|
|StartTimeTimeFrame|Tijdstip wanneer een tijdvak begint|
|EndTimeTimeFrame|Tijdstip wanneer een tijdvak eindigt|
|ClaimRightPossible|Mogelijkheid om rechten te verwerven [j/n]|
|FareCalculationCode|Verwijzing naar het tarief van dit tijdvak, NULL als er geen tarief geldt|
|MaxDurationRight|Maximale tijd waarvoor in een tijdvak een recht aan verworven kan worden |
|EndDateTimeFrame|Eindtijd waar de specifieke tijdvak geldig is|
|MinParkingInterruption|Minimale tijd in minuten tussen 2 rechten in hetzelfde gebied voor hetzelfde voertuig die geldt in dit tijdframe|

## Open Data Parkeren: GPS-COÖRDINATEN PARKEERLOCATIE
Geeft locaties aan van parkeergarages en verkooppunten

De volgende kolommen zijn beschikbaar:
| Kolom | Beschikbare data |
|----|-------|
|LocationReferenceType|Aanduiding of het een in/uitgang is van parkeerplaats (I-O) of een verkooppunt (VKP)|
|LocationReference|Verwijzing naar de daadwerkelijke in/uitgang en verkooppunt|
|StartDateLocation|Start datum wanneer deze parkeerplaats beschikbaar kwam|
|EndDateLocation|Einddatum wanneer deze parkeerplaats niet meer beschikbaar is|
|Longitude|GPS-waarde 1|
|Latitude| GPS-waarde 2|

### Interessante bevinding
* Locatie zou verbonden kunnen worden met LocationReferenceType en LocationReference
* Geeft inzichtelijk de locatie aan van de parkeerplaatsen met google my maps

## GEO Parkeer Garages
Geeft de locaties van parkeergarages met areaManagerId en AreaId

De volgende kolommen zijn beschikbaar:
| Kolom | Beschikbare data |
|----|-------|
|AreaManagerID|De AreaManagerID van deze regeling|
|AreaID|De AreaID van deze regeling|
|Location|Longitude en Latitude gescheiden met komma (,)|
|StartDateArea|datum wanneer garages van toepassing zijn|
|EndDateArea|datum wanneer garages niet meer van toepassing zijn|
|Usageld|Soort parkeerplaats|

### Interessante bevinding
* Geeft inzichtelijk de locatie van de parkeergarages met Google My Maps: Alleen moeten de longitude en latitude nog gescheiden worden
* AreaManagerID en AreaID zijn te linken met andere datasets



| Kolom | Beschikbare data |
|----|-------|
|LocationReferenceType||
|||
|||
|||
|||
|||
|||
|||


| Kolom | Beschikbare data |
|----|-------|
|LocationReferenceType||
|||
|||
|||
|||
|||
|||
|||








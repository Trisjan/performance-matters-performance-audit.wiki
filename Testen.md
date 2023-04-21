# Netwerk test
Er zijn 114 request gedaan met een load tijd van 1.54 secondes maar een finish tijd van 25.57 secondes.
* Load is het tijdstempel van de laadgebeurtenis: geactiveerd wanneer een resource en de afhankelijke resources zijn geladen. De reactietijd voor een website betekent in het algemeen de Load tijd, omdat dat waarneembaar is voor de gebruiker en op dit punt kan de gebruiker zien dat de browser is voltooid en de pagina klaar is op het scherm.
* Finish is het tijdstempel van de laatste resource, dus het verandert telkens wanneer een nieuw verzoek wordt gedaan. De Finish tijd in Chrome Devtools bevat de asynchroon laden (niet -blokkerende) objecten/-elementen op de pagina die kunnen blijven downloaden na de ONLOAD -gebeurtenis voor de pagina is geladen.

![image](https://user-images.githubusercontent.com/74552944/233575975-457970aa-0687-4677-a5ea-c562d5e6421b.png)

# First Contentful Paint (FCP)
_Eerste weergave met content (FCP) geeft de tijd aan waarbinnen de eerste tekst of afbeelding wordt weergegeven._

![image](https://user-images.githubusercontent.com/74552944/233576054-5daf8ad6-f2cc-4c19-9544-f97f27c415ae.png)

## Aanbeveling
* Verwijder bronnen die de weergave blokkeren
* Eerste reactietijd van server verkorten
## Diagnostische gegevens
* Zorg ervoor dat tekst zichtbaar blijft tijdens het laden van weblettertypen

# Largest Contentful Paint (LCP)
_Grootste weergave met content (LCP) geeft het tijdstip aan waarop de grootste tekst of afbeelding is weergegeven._

![image](https://user-images.githubusercontent.com/74552944/233576092-fdbfbd12-11ea-4853-b820-1c7e3ef07bd4.png)

## Aanbeveling
* Verwijder bronnen die de weergave blokkeren
* Afbeelding voor Grootste weergave met content (LCP) vooraf laden
* Eerste reactietijd van server verkorten
* Beperk niet-gebruikt JavaScript

## Diagnostische gegevens
* Zorg ervoor dat tekst zichtbaar blijft tijdens het laden van weblettertypen
* Vermijd enorme netwerkpayloads

# Total Blocking Time (TBT)
_Som van alle perioden tussen Eerste tekenbewerking met content (FCP) en Tijd tot interactief, als de taaklengte langer duurt dan 50 ms, aangegeven in milliseconden._

![image](https://user-images.githubusercontent.com/74552944/233576171-41d3ff13-c0b5-4ba0-8ace-bcaad4ec4257.png)

## Diagnostische gegevens
* De impact van code van derden beperken
* Primaire threadbewerkingen minimaliseren
* Verkort de JavaScript-uitvoeringstijd

# Cumulative Layout Shift (CLS)
_Cumulatieve indelingsverschuiving (CLS) meet de beweging van zichtbare elementen binnen de viewport._

![image](https://user-images.githubusercontent.com/74552944/233576209-002bf163-60e5-4da4-85f8-ad77798641d8.png)

## Diagnostische gegevens
* Grote indelingsverschuivingen vermijden
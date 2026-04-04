# Sprint 7

## Week 1

### Ma 2 feb
- Hoe link je bestanden vanuit je public map?

**Antwoord:** *Je linkt bestanden vanuit je public map doormiddel van een "/" voor je link te zetten. Je doet doet dus alsof public niet bestaat bij het verwijzen naar een link. Voorbeeld: /style/styles.css*

- Wanneer moet je je server herstarten?

**Antwoord:** *Wanneer je aanpassingen maakt in het server.js bestand.*

- Wat moet je doen om je server te herstarten?

**Antwoord:** *In de terminal (shortcut = ctr + `) en dan vervolgens ctr + c in te toetsen om de server te stoppen. Om het weer op te starten toets je in de terminal npm start in.*

- Heb je syntax highlighting voor liquid code aan staan?

**Antwoord:** *Ja, ik heb Shopify Liquid.*

- Hoe open je de terminal met je keyboard?

**Antwoord:** *Door ctr + ` in te toetsen.*

- Wat staat er in de node_modules map?

**Antwoord:** *In de node_modules map staan packages gemaakt door open source developers die je gratis mag gebruiken.*

- Welke liquid filters heb je al gebruikt?

**Antwoord:** *{{ person.name }} & {{ person.age }} om mijn naam en leeftijd uit de database te halen.*

### Wo 4 feb
- Hoe zou je Liquid beschrijven?

**Antwoord:** *Liquid zou je kunnen beschrijven als programmeertaal waarmee je dynamische data op kunt halen uit een database.*

- Wat kun je met Liquid filters doen?

**Antwoord:** *Met Liquid filters kun je data ophalen uit een database.*

- Kun je Liquid code in de browser zien als je de HTML broncode bekijkt?

**Antwoord:** *Nee, dit kun je niet zien. De Liquid code verandert dan in een string.*

- Waar wordt Liquid code uitgevoerd?

**Antwoord:** *Liquid code wordt op de server uitgevoerd.*

Waar wordt HTML uitgevoerd?

**Antwoord:** *HTML wordt in de browser uitgevoerd.*

- Wat is een route?

**Antwoord:** *Een route is het stukje dat achter de URL staat. Voorbeeld:*

- Wat hebben routes met bestandsnamen te maken?

**Antwoord:** *De naam van de route en bestandsnaam kun je aan elkaar koppelen. Wanneer een gebruiker op een route link klikt dan wordt de file daarvan gerenderd.*

- Kun je in je browser zien welke bestandsnamen je voor views hebt gebruikt? Kon dat vorig semester wel?

**Antwoord:** *Ja, dit kan bij Network onder inspector mode. Vorig semester kon dat niet, want toen deden we niks op de server (boring).*

- Wat doet JSON.parse()?
Zorgt dat een string aan text gelezen kan worden in JS als JSON.
**Antwoord:** *JSON.parse() zorgt ervoor dat een parameter gelezen kan worden in in JS als JSON object.*

## Week 2

### Wo 11 feb
- Wat is een query parameter?

**Antwoord:** *Een query parameter kun je zien als het stukje informatie achter een URL. Voorbeeld:*

- Op wat voor soort data kun je for loops gebruiken?

**Antwoord:** *Op data die je herhaalt, dus een lijst met gegevens [array].*

- Welke Liquid tags ken je inmiddels?

**Antwoord:** *{% if %}, {%  endif %}, {% for %}, {% endfor %}, {% else %} en {% elsif %}*

- Wat versta jij onder URL design, en nette URLs?

**Antwoord:** *Zo kort mogelijke URL die duidelijkheid geeft over de pagina die gerenderd gaat worden.*

## Week 3
Er waren geen checkouts in week 3.

***

# Sprint 8

## Week 1
Er waren geen checkouts in week 1.

## Week 2

### Ma 9 mrt
- Waar leg jij de grens qua nette URLs ontwerpen?

**Antwoord:** *Ik vind het belangrijk dat URLs zo kort mogelijk zijn, maar tegelijkertijd ook voldoende informatie geven over de pagina waarop je als gebruiker zit. Dit kan best lastig zijn, dus daarom vind ik het ook belangrijk om er met een docent en/of student erover te praten van wat zij ervan vinden (testen).*

- Wat heeft het driestappenplan te maken met server-side rendering en callbacks?

**Antwoord:** *`Async` & `await`.*

- Welke van de drie manieren van routes aanmaken heb je al gebruikt?

**Antwoord:** *Statische routes en dynamische routes met parameters.*Wat zou je in jouw project nog anders dan HTML als response kunnen sturen?

- Wat moet een goede 404 pagina volgens jou bevatten?

**Antwoord:** *Een duidelijke foutmelding en navigatie terug naar de site.*

- Welke bron ga je raadplegen om meer over regular expressions te leren?

**Antwoord:** *MDN Web Docs.*

### Wo 11 mrt
- Welke notatie gebruik jij in je project om data op te halen uit Directus?

**Antwoord:** *Ik gebruik de {{ story.id }} notatie bijvoorbeeld.*

- Hoeveel experimenten met de query parameter in Directus heb je kunnen maken?

**Antwoord:** *Ik heb een aantal basisparameters zoals fields, filter en sort uitgeprobeerd.*

- Hoeveel van de 51 Liquid filters heb je al uitgeprobeerd?

**Antwoord:** *Uit m'n hoofd heb ik er 3 gebruikt; `for loop`, `if/else` & `truncate`.*

***

# Sprint 9

## Week 2

### Ma 23 mrt
- Welke enhancement strategieën zijn er, en welke heb je al toegepast in de deeltaak?

**Antwoord:** *[Enhancement strategieën](https://github.com/fdnd-task/progressive-enhancement/blob/main/docs/INSTRUCTIONS.md#strategie%C3%ABn-en-voorbeelden-voor-verschillende-enhancements). Ik heb `cascade`, `@media`, `feature detection in JS` & `in HTML zelf`. toegepast in mijn eigen project.*

## Week 3

### Ma 30 mrt
- Welke User preference media features ga jij toepassen in jouw project?

**Antwoord:** *`@media (prefers-color-scheme)` & `@media (prefers-reduced-motion)`.*
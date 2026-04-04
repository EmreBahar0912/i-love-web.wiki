### Gastspreker: Susan Lau (Campspace)

Tijdens deze sessie gaf Susan Lau, werkzaam bij _**Campspace**_, inzicht in verschillende praktische aspecten van webdevelopment. De nadruk lag op hoe technische keuzes en samenwerking tussen disciplines bijdragen aan een goed functionerende website.

**Databases en zoekfunctionaliteit**

Een belangrijk onderdeel binnen moderne webapplicaties is het efficiënt omgaan met data. Hierbij werd het gebruik van _**Elasticsearch **_ genoemd als oplossing voor database- en zoekfunctionaliteit.

**Elasticsearch maakt het mogelijk om:**

- Grote hoeveelheden data snel te doorzoeken
- Relevante zoekresultaten te tonen
- Schaalbare zoekoplossingen te implementeren

Dit is vooral relevant voor platforms waar gebruikers afhankelijk zijn van zoekfuncties om content te vinden.

**Paginering (Pagination)**

Daarnaast kwam het concept _**pagination**_ aan bod. Dit gaat over de manier waarop content over meerdere pagina’s wordt verdeeld.

Belangrijke vragen hierbij zijn:

- Hoe navigeert een gebruiker naar de volgende pagina?
- Hoe blijft de gebruikerservaring overzichtelijk bij veel data?

Een goede implementatie van paginering draagt bij aan:

- Betere performance
- Meer overzicht voor de gebruiker
- Efficiënter datagebruik

**Samenwerking tussen frontend en backend**

Een essentieel onderdeel van development is de samenwerking tussen frontend- en backendontwikkelaars. Tijdens de sessie werd benadrukt dat het belangrijk is om duidelijke afspraken te maken over waar data wordt verwerkt en geladen.

In sommige gevallen kan het efficiënter zijn om:

- Data al in de backend te verwerken
- Logica niet onnodig naar de frontend te verplaatsen

Goede communicatie tussen beide disciplines voorkomt misverstanden en zorgt voor een efficiënter ontwikkelproces.

**Belang van programmeertalen en syntax**

Er werd ook stilgestaan bij het belang van het beheersen van de juiste syntax van programmeertalen. Specifiek werd _**Liquid**_ genoemd, een templatingtaal die vaak wordt gebruikt binnen webomgevingen.

Het goed begrijpen van syntax:

- Voorkomt fouten in de code
- Zorgt voor efficiënter werken
- Maakt samenwerking met andere developers eenvoudiger

**Werken met realistische content**

Een belangrijk advies was om tijdens het ontwikkelen van een website zo dicht mogelijk bij de uiteindelijke productieomgeving te blijven. Dit betekent onder andere dat je werkt met echte of realistische content in plaats van tijdelijke “dummytekst”.

Voordelen hiervan zijn:

- Betere inschatting van design en layout
- Minder verrassingen in de eindfase
- Realistischere gebruikerservaring tijdens ontwikkeling

**Gebruik van AI binnen development**

Tot slot werd het gebruik van AI besproken. De boodschap hierbij was duidelijk: maak er gebruik van wanneer het nodig is, maar zorg er ook voor dat je begrijpt hoe je ermee omgaat.

AI kan ondersteunen bij:

- Sneller oplossen van problemen
- Genereren van codevoorstellen
- Leren van nieuwe technieken

Het is echter belangrijk om kritisch te blijven en AI te zien als hulpmiddel, niet als vervanging van eigen kennis en inzicht.

***

### Gastspreker: Robin (Q42)

Tijdens de sessie gaf Robin, werkzaam bij _**Q42**_, een inkijk in hoe toegankelijkheid (accessibility) in de praktijk wordt toegepast binnen digitale producten. Q42 staat bekend om projecten zoals de interactieve puzzelomgeving van _**NRC**_, waaronder de NRC Puzzelhub.

Een belangrijk inzicht dat werd gedeeld, is dat toegankelijkheid vaak wordt onderschat of als “saai” wordt gezien. Toch wordt het steeds relevanter, mede door nieuwe Europese wetgeving rondom digitale toegankelijkheid (zoals de European Accessibility Act). Organisaties moeten hierdoor voldoen aan richtlijnen zoals de _**WCAG**_.

**Toegankelijkheid in de praktijk**

Binnen projecten begint toegankelijkheid niet pas aan het einde, maar al vanaf het begin:

- Het wordt meegenomen in _**tickets, taken en projectboards**_
- Het is onderdeel van het gehele ontwikkelproces

Een concreet voorbeeld is het omgaan met animaties. Ontwikkelaars kunnen gebruikmaken van instellingen zoals _**prefers-reduced-motion**_. Dit zorgt ervoor dat animaties worden verminderd of uitgeschakeld voor gebruikers die daar gevoelig voor zijn. Echter, een belangrijk vraagstuk hierbij is: wat als gebruikers niet weten dat deze optie bestaat?

Daarom worden aanvullende oplossingen toegepast, zoals:

- Crossfade-effecten in plaats van harde animaties
- Pauzeknoppen voor bewegende content
- Hintknoppen die ondersteuning bieden
- Ondersteuning voor screenreaders

**Grenzen van toegankelijkheid**

Een interessante discussie ging over spellen zoals sudoku. Hierbij werd gesteld dat een sudoku in de basis nooit volledig toegankelijk kan zijn voor iedereen, bijvoorbeeld voor mensen die blind zijn. Dit laat zien dat toegankelijkheid niet altijd betekent dat alles voor iedereen identiek bruikbaar moet zijn, maar dat er gezocht wordt naar alternatieve oplossingen en benaderingen.

Daarnaast werd benadrukt dat toegankelijkheid niet alleen bedoeld is voor mensen met een beperking. Het biedt ook voordelen voor gebruikers zonder beperkingen. Toegankelijkheid moet daarom worden gezien als een _**enhancement**_: iets dat de algehele gebruikerservaring voor iedereen verbetert en extra waarde toevoegt.

**Technologie: Svelte**

Er werd ook kort ingegaan op _**Svelte**_. Dit is een framework voor het bouwen van dynamische websites en webapplicaties. Svelte onderscheidt zich doordat het anders omgaat met JavaScript: in plaats van veel runtime-logica in de browser, compileert het code vooraf naar efficiënte JavaScript.

Dit kan bijdragen aan:

- Snellere prestaties
- Minder complexe code
- Betere controle over interacties (wat ook relevant is voor toegankelijkheid)

***

### Gastspreker: Bram Duvigneau

Bram Duvigneau deelde zijn persoonlijke ervaringen binnen softwareontwikkeling. Hij begon oorspronkelijk als backend developer, maar ontwikkelde gaandeweg een interesse in toegankelijkheid en het bouwen van producten met maatschappelijke impact.

**Visie op development en toegankelijkheid**

Bram gebruikte een sterke metafoor om ontwikkeling en toegankelijkheid uit te leggen: de vergelijking tussen een blindenstok en een geleidehond.

- _**Blindenstok**_: hiermee detecteer je obstakels door ze direct aan te raken. Dit staat symbool voor development waarbij je reactief werkt: je loopt tegen problemen aan en lost ze op.
- _**Geleidehond**_: deze helpt je vooruit te kijken en begeleidt je naar een doel. Dit staat symbool voor proactieve development, waarbij je nadenkt over de gebruikerservaring en de route die een gebruiker aflegt.

De kern van zijn verhaal was dat tools ontwikkelaars moeten ondersteunen zodat zij zich kunnen richten op het grotere geheel: waar gaat de gebruiker naartoe en hoe komt die daar het beste?

**Technologie en beperkingen**

Er werd ook stilgestaan bij technologische innovaties zoals:

- Robotische geleidehonden
- Zelfrijdende auto’s zoals die van _**Waymo**_

Hoewel deze technologieën veel potentie hebben, missen ze volgens Bram nog belangrijke aspecten, zoals intuïtie en flexibiliteit. Een echte hond kan situaties inschatten op een manier die moeilijk volledig te automatiseren is.

**Testen en bewustwording**

Tot slot werd het belang van testen benadrukt, bijvoorbeeld met screenreaders. Dit helpt ontwikkelaars om beter te begrijpen hoe gebruikers met een visuele beperking een website of applicatie ervaren.
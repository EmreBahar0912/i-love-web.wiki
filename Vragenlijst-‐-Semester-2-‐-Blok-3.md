## Vragenlijst Sprint 7
**Ik kan uitleggen wat NodeJS, Express en Liquid zijn, hoe die samenwerken, en hoe ik daarmee lokaal een server kan maken**

- Liquid is een dynamische taal dat ervoor zorgt dat het in simpele HTML wordt gezet. **(1p)**

**Ik weet wat het doel van package.json is, heb met npm packages geïnstalleerd en weet hoe ik die gebruik in mijn server code**

- Ik weet alleen dat package.json een open source code is. **(1p)**

**Ik kan met commando’s in de terminal een NodeJS project starten en stoppen, en kan uitleggen wanneer herstarten nodig is**

- Opstarten met npm start en stoppen met crtl + c en dan y. Je herstart wanneer je aanpassingen hebt aangemaakt in server.js. **(3p)**

**Ik heb een strategie voor debuggen in NodeJS, en weet hoe ik console.log() in kan zetten en uit kan lezen op de server**

- Nee, dit heb ik niet. **(0p)**

**Ik weet wat URLs zijn, en kan de verschillende onderdelen van een URL benoemen en gebruiken**

- Ik weet dit deels, bijvoorbeeld `.../student`. **(1p)**

**Ik weet wat in Express routes en route parameters zijn, en ik kan zelf een nieuwe route aanmaken volgens mijn eigen URL ontwerp**

- Ja, dit weet en kan ik. Je routes zijn de URL's waarmee je nieuwe paramaters uitvoert. Ik kan ook een eigen route aanmaken met mn eigen URL ontwerp. **(3p)**

https://github.com/EmreBahar0912/connect-your-tribe-squad-page/blob/1ef3dcc5133e84ab1ccd4bc4a9f0d60202f61387/server.js#L86-L102

**Ik weet wat de request en response argumenten zijn binnen een route callback functie in Express, en welke ik waarvoor kan gebruiken**

- Request is wat je opvraagt uit de database en response is dat je de opgevraagde data laat renderen in de browser. **(2p)**

**Ik weet wat een query parameter is, hoe ik die kan gebruiken in server-side code, en hoe ik die via links en formulieren kan veranderen**

- Een query parameter is de parameter waarmee je data ophaalt doormiddel van filter, sort en fields bijvoorbeeld. **(2p)**

https://github.com/EmreBahar0912/connect-your-tribe-squad-page/blob/1ef3dcc5133e84ab1ccd4bc4a9f0d60202f61387/server.js#L86-L92

**Ik snap wat HTTP is, kan het verschil tussen GET en POST methods uitleggen, en snap dat mijn NodeJS code zowel server als client is**

- Ik snap nog niet zo goed wat HTTP is. GET is data ophalen uit database en POST date sturen naar de database. NodeJS is server door data ophalen en opsturen en client om het te renderen in de browser. **(2p)**

**Ik weet wat een REST API is, wat valide JSON data is en kan JSON data fetchen van verschillende API endpoints**

- REST API is de URL waarmee je bijvoorbeeld filters meegeeft. Valide JSON data is volgens goeie syntax. Ik kan JSON data fetchen via verschillende API endpoints. **(2p)**

https://github.com/EmreBahar0912/connect-your-tribe-squad-page/blob/1ef3dcc5133e84ab1ccd4bc4a9f0d60202f61387/server.js#L94-L98

**Ik kan data uit een REST API filteren, sorteren of doorzoeken door query parameters aan te passen**

- Ja, dit kan ik. **(3p)**

https://github.com/EmreBahar0912/connect-your-tribe-squad-page/blob/1ef3dcc5133e84ab1ccd4bc4a9f0d60202f61387/server.js#L106-L112

**Ik kan uitleggen wat Liquid doet, wat een view is, wat server-side rendering inhoudt en hoe ik data aan een view meegeef om dynamische HTML te renderen**

- Liquid zorgt ervoor dat dynamische data in simpele HTML wordt omgezet. View is de folder waar de Liquid bestanden worden gezet en partials file. Server-side rendering is data ophalen posten renderen in browser. Dynamische data bijvoorbeeld door {{ person.age }}. **(3p)**

https://github.com/EmreBahar0912/connect-your-tribe-squad-page/blob/1ef3dcc5133e84ab1ccd4bc4a9f0d60202f61387/views/index.liquid#L14-L19

**Ik weet hoe ik in Liquid partials kan maken en gebruiken, en data mee kan geven aan partials**

- Ja, dit weet ik. Door in de folder partials Liquid bestanden toe te voegen en die kun je dan gebruiken voor dingen die vaker herhaald moeten worden. **(3p)**

https://github.com/EmreBahar0912/connect-your-tribe-squad-page/blob/main/views/partials/head.liquid#L1-L9

**Ik weet hoe ik verschillende Liquid filters toe kan passen en waar ik kan vinden hoe ze werken**

- Ik weet alleen de loop. **(1p)**

https://github.com/EmreBahar0912/connect-your-tribe-squad-page/blob/1ef3dcc5133e84ab1ccd4bc4a9f0d60202f61387/views/index.liquid#L14-L19

**Ik heb een strategie voor het debuggen van dynamische data in Liquid views met het json filter**

- Hier voldoe ik nog niet aan. **(0p)**

**Ik weet wat control flow in Liquid is, en hoe ik if en for loops kan gebruiken in een Liquid view**

- Ik weet alleen de for loops. **(1p)**

https://github.com/EmreBahar0912/connect-your-tribe-squad-page/blob/1ef3dcc5133e84ab1ccd4bc4a9f0d60202f61387/views/index.liquid#L14-L19

**Ik weet wat variabelen, objects, functions, keywords, arrays, strings, statements en expressions zijn in JavaScript**

- Nee, nog niet zo goed. **(0p)**

**Ik snap wat de async en await keywords doen in JavaScript code, en wat die te maken hebben met promises**

- Nee, dit weet ik nog niet. **(0p)**

**Ik begrijp het verschil tussen client-side JS en server-side JS en kan uitleggen waarom JS in browsers onbetrouwbaarder is dan NodeJS**

- Client-side JS is de JavaScript waarmee je bijvoorbeeld een button interactief mee wil maken. Server-side JS is alles in server.js bestand. Dat laatste weet ik nog niet. **(2p)**

**Ik kan gebruikers via een formulier data met een POST naar mijn server laten sturen, dit bewaren in een variabele en gebruiken in views**

- Ja, dit kan ik. **(2p)**

https://github.com/EmreBahar0912/connect-your-tribe-squad-page/blob/1ef3dcc5133e84ab1ccd4bc4a9f0d60202f61387/server.js#L168-L218

**Ik kan naar de server gePOSTe formulier data bewaren in een REST API en weet die weer terug te vinden via een filter**

- Ja, dit kan ik. **(3p)**

**Ik weet hoe ik Content First en mock data in kan zetten om snel een HTML prototype te maken met server-side code**

- Nee, ik ken dat principe nog niet zo goed en heb het niet toegepast. **(0p)**

**Ik weet hoe ik verschillende UI states uit de UI stack kan verwerken in mijn views, en hoe ik daarin feedforward en feedback mix**

- Nee, nog niet. **(0p)**

**Ik weet dat ik niet weet hoeveel verschillende devices, operating systems, browsers, versies en varianten daarvan er in gebruik zijn en wat dat betekent voor testen**

- Dat klopt ik weet dat niet. Ik weet nog niet zo goed wat dat betekent voor het testen. **(2p)**

**Ik weet wat Progressive Enhancement betekent, en ken minimaal vijf strategieën om dat toe te passen in mijn HTML, CSS en JS, waaronder feature detection**

- Nee, dit weet ik nog niet. **(0p)**

**- Totaal aantal punten: 37p**

<hr>

## Vragenlijst Sprint 9
**Ik kan uitleggen wat NodeJS, Express en Liquid zijn, hoe die samenwerken, en hoe ik daarmee lokaal een server kan maken**

- Node.js is een runtime waarmee je JavaScript buiten de browser kunt draaien. Express is een framework dat het makkelijk maakt om daar een webserver mee te bouwen. Liquid is een template-taal waarmee je dynamische HTML-pagina's genereert en samen laat je Express op verzoeken reageren door Liquid-templates te vullen met data en als HTML terug te sturen. **(3p)**

**Ik weet wat het doel van package.json is, heb met npm packages geïnstalleerd en weet hoe ik die gebruik in mijn server code**

- Package.json is het configuratiebestand van je project waarin staat welke npm-packages je nodig hebt en met npm install download je die packages. **(2p)**

**Ik kan met commando’s in de terminal een NodeJS project starten en stoppen, en kan uitleggen wanneer herstarten nodig is**

- Met de commando npm start in de terminal kun je een NodeJS project starten en met de commando crtl + c kun je het stoppen. Herstarten is nodig wanneer je wijzigingen hebt gedaan in server.js. **(3p)**

**Ik heb een strategie voor debuggen in NodeJS, en weet hoe ik console.log() in kan zetten en uit kan lezen op de server**

- Ja, ik weet waar en wanneer ik console.log() moet gebruiken en hoe ik dit kan lezen in de terminal met bijvoorbeeld de statuscodes die worden teruggegeven. **(2p)**

https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality/blob/6a25f6c681b1c8a944a130dcb28de33a9df86757/server.js#L49-L50
https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality/blob/6a25f6c681b1c8a944a130dcb28de33a9df86757/server.js#L54-L57

**Ik weet wat URLs zijn, en kan de verschillende onderdelen van een URL benoemen en gebruiken**

- Ik weet wat URLs zijn. Ik kan routes aanmaken in de server.js bestand. Ik heb error en success states gebruikt en deze toegepast in de URL. **(2p)**

**Ik weet wat in Express routes en route parameters zijn, en ik kan zelf een nieuwe route aanmaken volgens mijn eigen URL ontwerp**

- Ja, ik weet wat het is. Ik heb veel Express routes aangemaakt met daarbij de bijbehorende paramaters zoals filter, fields & sort met daarbij de data die ervoor nodig zijn. Ik kan heb hiervoor ook een eigen URL ontwerp voor gemaakt in Figma. **(3p)**

https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality/blob/6a25f6c681b1c8a944a130dcb28de33a9df86757/server.js#L61-L76

**Ik weet wat de request en response argumenten zijn binnen een route callback functie in Express, en welke ik waarvoor kan gebruiken**

- Ja dit weet ik. Je gebruikt request om data op te vragen uit de database en response om de opgevraagde/opgehaalde data te renderen in de browser. **(3p)**

**Ik weet wat een query parameter is, hoe ik die kan gebruiken in server-side code, en hoe ik die via links en formulieren kan veranderen**

- Ik weet wat een query parameter is, dit is het stukje die na `params = {` komt te staan om bijvoorbeeld te kunnen filteren. **(2p)**

https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality/blob/6a25f6c681b1c8a944a130dcb28de33a9df86757/server.js#L81-L84

**Ik snap wat HTTP is, kan het verschil tussen GET en POST methods uitleggen, en snap dat mijn NodeJS code zowel server als client is**

- HTTP (HyperText Transfer Protocol) is het fundamentele protocol dat de regels bepaalt voor communicatie tussen webbrowsers (clients) en webservers op het internet. GET method houdt in dat je data ophaalt uit de database. POST method is dat je iets data naar de database opstuurt en in de browser rendered. Maar POST kan ook een DELETE zijn, omdat je een POST uitvoert om gegevens uit de database te verwijderen. **(3p)**

**Ik weet wat een REST API is, wat valide JSON data is en kan JSON data fetchen van verschillende API endpoints**

- REST API is een set regels waarmee softwareprogramma's via het internet met elkaar communiceren. JSON data is een tekst gestructureerd volgens strikte regels (JavaScript Object Notation). **(3p)**

https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality/blob/6a25f6c681b1c8a944a130dcb28de33a9df86757/server.js#L48
https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality/blob/6a25f6c681b1c8a944a130dcb28de33a9df86757/server.js#L52-L53

**Ik kan data uit een REST API filteren, sorteren of doorzoeken door query parameters aan te passen**

- Ja, dit kan ik. **(3p)**

https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality/blob/6a25f6c681b1c8a944a130dcb28de33a9df86757/server.js#L149-L153
https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality/blob/6a25f6c681b1c8a944a130dcb28de33a9df86757/server.js#L112-L127

**Ik kan uitleggen wat Liquid doet, wat een view is, wat server-side rendering inhoudt en hoe ik data aan een view meegeef om dynamische HTML te renderen**

- Liquid zorgt ervoor dat dynamische data omgezet wordt naar begrijpelijke/leesbare HTML om het zo simpel te zeggen. View is het folder waar al je Liquid bestanden in zitten. In je view heb je dan weer partials waar je ook Liquid bestanden in zitten die je vaker gebruikt, zodat je jezelf niet vaak hoeft te herhalen (DRY). Server-side-rendering houdt in dat je data ophaalt uit de database in de server door middel van een GET method. Vervolgens zet je het Liquid om in dynamische code die het vervolgens omzet in leesbare HTML. Je rendered dit in de browser door bijvoorbeeld in Liquid {{ story.id }} te zetten. Dit wordt dan vervolgens omgezet in leesbare HTML in de browser. **(3p)**

**Ik weet hoe ik in Liquid partials kan maken en gebruiken, en data mee kan geven aan partials**

- Ja, dit weet ik. **(3p)**

https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality

**Ik weet hoe ik verschillende Liquid filters toe kan passen en waar ik kan vinden hoe ze werken**

- Ja, dit weet ik. Je kunt ze vinden bij de website van Liquid Shopify. **(3p)**

https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality/blob/6a25f6c681b1c8a944a130dcb28de33a9df86757/views/collectie.liquid#L5-L10
https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality/blob/6a25f6c681b1c8a944a130dcb28de33a9df86757/views/partials/story.liquid#L2

**Ik heb een strategie voor het debuggen van dynamische data in Liquid views met het json filter**

- Dit moet door middel van {{ story.id | json }} te zetten, maar ik heb het zelf (nog) niet toegepast in mijn project. **(1p)**

**Ik weet wat control flow in Liquid is, en hoe ik if en for loops kan gebruiken in een Liquid view**

- Ja dit weet ik (bijvoorbeeld `if` & `else`.) Ik weet ook hoe ik loops kan gebruiken in een Liquid view. **(3p)**

https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality/blob/6a25f6c681b1c8a944a130dcb28de33a9df86757/views/collectie.liquid#L5-L10
https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality/blob/6a25f6c681b1c8a944a130dcb28de33a9df86757/views/partials/story.liquid#L2

**Ik weet wat variabelen, objects, functions, keywords, arrays, strings, statements en expressions zijn in JavaScript**

- Variabelen bewaren data, functions zijn herbruikbare stukken code, keywords zijn woorden zoals bijvoorbeeld `if` en `const`, een array is een lijst, een string is eene tekst. **(2p)**

**Ik snap wat de async en await keywords doen in JavaScript code, en wat die te maken hebben met promises**

- Nee, dit snap ik nog niet. **(0p)**

**Ik begrijp het verschil tussen client-side JS en server-side JS en kan uitleggen waarom JS in browsers onbetrouwbaarder is dan NodeJS**

- Client-side JS is JavaScript dat je gebruikt om bijvoorbeeld micro-animaties te maken en server-side JS is wat in de server.js file staat. Hier komen alle server gerelateerde code te staan om gegevens op te halen in de database bijvoorbeeld. JS in browsers is onbetrouwbaarder dan NodeJS, want developers hebben geen controle over JS in browsers. Dit ligt aan de browser versie die gebruikers gebruiken, of bepaalde dingen worden ondersteund of niet. **(3p)**

**Ik kan gebruikers via een formulier data met een POST naar mijn server laten sturen, dit bewaren in een variabele en gebruiken in views**

- Ja, dit kan ik. **(3p)**

https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality/blob/6a25f6c681b1c8a944a130dcb28de33a9df86757/server.js#L203-L237
https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality/blob/6a25f6c681b1c8a944a130dcb28de33a9df86757/server.js#L239-L261

**Ik kan naar de server gePOSTe formulier data bewaren in een REST API en weet die weer terug te vinden via een filter**

- Ja, dit kan ik. **(3p)**

**Ik weet hoe ik Content First en mock data in kan zetten om snel een HTML prototype te maken met server-side code**

- Ja, dit weet ik. **(3p)**

https://github.com/EmreBahar0912/server-side-rendering-server-side-website/commit/74636a010a310a7cf3ec89af261779198ba0ea71

**Ik weet hoe ik verschillende UI states uit de UI stack kan verwerken in mijn views, en hoe ik daarin feedforward en feedback mix**

- Ja, dit weet ik. **(3p)**

https://github.com/EmreBahar0912/the-web-is-for-everyone-interactive-functionality/blob/6a25f6c681b1c8a944a130dcb28de33a9df86757/views/collectie.liquid#L5-L20

**Ik weet dat ik niet weet hoeveel verschillende devices, operating systems, browsers, versies en varianten daarvan er in gebruik zijn en wat dat betekent voor testen**

- Klopt, dat weet ik niet. Voor testen betekent dit dat nooit iets 100% toegankelijk kan zijn en dat we dus de meeste toegankelijke technieken moeten gebruiken voor gebruikers. **(3p)**

**Ik weet wat Progressive Enhancement betekent, en ken minimaal vijf strategieën om dat toe te passen in mijn HTML, CSS en JS, waaronder feature detection**

- Progressive Enhancement betekent eerst puur simpele HTML gebruiken, vervolgens met CSS styling geven en als laatste stap geleidelijk Enhancement toepassen om nieuwe technieken toe te passen. Als die nieuwe technieken niet werken heb je dan een fallback die het wel doet. **(3p)**

https://github.com/fdnd-task/progressive-enhancement/blob/main/docs/INSTRUCTIONS.md#strategie%C3%ABn-en-voorbeelden-voor-verschillende-enhancements

**- Totaal aantal punten: 65p**
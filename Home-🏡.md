# Leertaak: Interactive Functionality🔩

## Inhoudsopgave
* [Opdracht criteria ✅](#Opdrachtcriteria)
* [Analyseren 🔍](#Analyseren)
* [Ontwerpen ✏️](#Ontwerpen)
* [Bouwen 🔨](#Bouwen)
* [Integreren ♾](#Integreren)
* [Testen 🩺](#Testen)

# 

### Opdracht criteria ✅

De **focus** van deze sprint: Progressive Enhancement, toegankelijkheid en testresultaten gebruiken voor het verbeteren van een ontwerp<br>
Het **doel** van deze opdracht: leren hoe je een, voor iedereen toegankelijke, interactieve functionaliteit kan ontwerpen en maken met behulp van Progressive Enhancement.

**Voor deze leertaak gelden de gedragscriteria:**
<br>
<br>
_M: Je houdt in beginnende mate rekening met de belangen van de eindgebruiker bij het realiseren van een oplossing voor een opdrachtgever_<br>
_S: Je draagt verantwoording voor eigen resultaten, verwerkt ontvangen feedback en wijst teamleden op hun verantwoording_<br>
_C: Je kan ontwerpkeuzes, eigen ideeën en producten begrijpelijk overbrengen aan belanghebbenden_<br>
_P: Je analyseert een vraag, signaleert knelpunten en volgt de aangeboden oplossingsrichting_<br>
_P: Je schetst om gedachten en processen te verkennen en abstracte begrippen over te brengen_

**Deze opdracht is ✅ als:**

_...Je hebt een interactieve functionaliteit ontworpen en gemaakt met Node, Express en EJS en een REST API en client-side JS, CSS en HTML_<br>
_...Jouw gebruikers kunnen iets achterlaten op jouw website (user generated content)_<br>
_✅Je website is online gepubliceerd_<br>
_✅Je hebt gewerkt volgens de verschillende fases van de development-lifecycle en je hebt je proces bijgehouden in de wiki_<br>
_...Je hebt je werk getest in verschillende browsers en devices en de test gedocumenteerd in je wiki_<br>
_✅Je hebt comments in je Node-code waarmee de server-side code is uitgelegd_<br>
_...Je hebt in de Readme bij 'Kenmerken' uitgelegd wat Progressive Enhancement is en hoe je dit hebt toegepast_<br>

# 

### Analyseren 🔍

Kies een user story + onderzoek hoe posten van data werkt met de REST-API.

* ✔ ~~User story: https://github.com/fdnd-agency (eentje uit sprint 9 kiezen)~~ 
* ✔~~REST-API: Bekijk in de documentatie van de API of er voor de user story een POST endpoint is en hoe die werkt. (tip: [Insomnia](https://insomnia.rest/) om bestaande endpoints te onderzoeken.)~~

20-03-'23:<br>
✔Instructies leertaak doorgelezen, bekeken wat ik per fase van DLC moet doen, planning van sprint 9 bekeken<br>
✔Dit viel op: meer verschillende mappen/routes. Ik verwacht dat ik hier even met extra aandacht naar zal moeten kijken en evt. hulp bij vragen<br>
✔Leertaak geforked/gecloned + wiki opgezet<br> 
✔User story gekozen ➜ Als buurtbewoner wil ik een stekje kunnen toevoegen met behulp van een formulier<br>
✔Leervraag S8: meer leren over JS client vs serverside: opzetten nodeomgeving/routes/mappenstructuur/koppelling server-browser (zo min mogelijk copy/paste)<br> 
✔Insomnia.rest account aangemaakt + programma gedownload en geinstalleerd<br> 
✔Bronnen bekeken analysefase:<br>
➜ Progressive enhancement: the basic layout = not a broken layout. + less effort, less code<br>
➜ REST = Representational State Transfer. API = Application Program Interface.<br>
➜ REST API = "datakabel" die communicatie tussen systemen mogelijk maakt/koppelt<br>
➜ REST API = voor webservices (API = voor apps/platforms)<br>
➜ Binnen REST API zijn 4 levels:
1. Level 0 - The swamp of POX: single HTTP-methode (POST) voor aanmaken resources. Communicatie o.b.v. XML.
2. Level 1 - Resources:(collective van) resources is kerndata waarmee applicatie werkt. Je bouwt zelf de link tussen resources/collecties om de juiste data op te halen.
3. Level 2 - HTTP Verbs: HTTP-actie die je kunt uitvoeren op een collectie/resource (GET: Haal resource op, POST: Maakresource aan, PUT: Update resource, DELETE: Verwijder resource, OPTIONS: Haal mogelijke Methods voor resource op, HEAD: Haal header-gegevens op).
4. Level 3 - Hypermedia Controls: het maken van een link (o.b.v. HTTP) tussen resources. 

#

### Ontwerpen ✏️

Bedenken + schetsen wat ik wil maken. In 3 lagen opbouwen: progressive enhancement.

* ✔ ~~Stap 1. Core functionality: serverside posten van data (HTML, formulieren, NodeJS, volgorde/hiërarchie)~~
* Stap 2. Wireflow: core functionaliteiten van user story in wireflow tekenen. (inclusief alle verschillende states van formulier, versturen van data, succes state + evt. errors) 
* Stap 3. Breakdown: HTML formulier-elementen + pseudo-code voor wat er in NodeJS gebeurt. 

Stap 1. Core functionaliteiten (week 1):<br>
✔ Site map gemaakt om een idee te krijgen hoe de structuur eruit gaat zien (core functionality).
<br>
<img width="300" alt="sitemap" src="https://user-images.githubusercontent.com/112861180/227524750-3568252d-a3b0-4aa0-9ffb-1d3cf4139b39.jpeg">
<br>
✔ Een schets gemaakt van hoe het formulier er ongeveer uit moet komen te zien met wat hints/dingen op op te letten(core functionality).
<br>
<img width="600" alt="ontwerpschets formulier plant toevoegen" src="https://user-images.githubusercontent.com/112861180/227525456-beb716d6-40cb-4838-9e6c-8e5dd0115a31.jpeg">

#

### Bouwen 🔨

Inrichten ontwikkelomgeving: server-side website bouwen met Node/Express/EJS gebaseerd op een REST API met JSON

- ✔ ~~Installeer de Node ontwikkelomgeving~~
- ✔ ~~Installeer de packages~~
- ✔ ~~Maak de files en folders aan (npm init + npm install express ejs dotenv of kopieer project sprint 8 + npm install)~~

Progressive enhancement: coding stategy om te zorgen dat je website het “altijd” doet. 
1. Laag 1 content layer: Core functionality bouwen (HTML, formulieren, NodeJS)
2. Laag 2: presentation layer: CSS (feedback voor de gebruiker + huisstijl)
3. Laag 3 client-side scripting: Client-side JavaScript (verbetering User Experience )

22-03-23:<br>
✔ Mijn werk van sprint 8 naar de werkmap van sprint 9 gehaald<br>
✔ De voorbeeldcode gekopieerd, geplakt en mee gepuzzeld (aan/uitzetten etc)<br>
✔ HTML en CSS langsgelopen en waar nodig aangepast<br>
✔ nieuwe pagina's en bijbehorende routes aangemaakt

23-03-23:<br>
✔ Het voorbeeld formulier aangepast<br>
✔ GET method gebruikt om een overzicht van alle stekjes (uit de API) in te laden<br>
✔ POST method gebruikt om, middels een formulier, een nieuw stekje toe te kunnen voegen<br>

24-03-23:<br>
✔ code & design review: mijn werk gepresenteerd en issues ingeschoten bij klasgenoten<br>
✔ in wiki gedocumenteerd

#

### Integreren ♾

* ✔~~pagina publiceren (cyclic.sh)~~
* ✔~~Git commits~~

24-03-32:
<br>
✔ De pagina staat nu live op cyclic. Op een gratis account is maar ruimte voor 3 live projecten. Ik heb daarom sprint 8 offline gehaald, het werk uit die sprint komt in deze sprint terug.<br>
✔ Twee (cyclic) foutmeldingen opgelost. 
<br>
➜ De eerste ging over de instellingen van node/nodemon.
<br>
<img width="600" alt="foutmelding van cyclic omdat node/nodemon niet goed ingesteld stonden" src="https://user-images.githubusercontent.com/112861180/227522458-a4b48f58-d80c-46a4-a049-418554070730.png">
<br>
➜ Vervolgens moest ik de API link nog even toevoegen op cyclic zodat de data uit de API opgehaald kon worden.
<br>
<img width="400" alt="error melding omdat de api link ontbrak in cyclic" src="https://user-images.githubusercontent.com/112861180/227522833-056bbe92-7c24-45bd-8606-e26d326dd67e.png">

#

### Testen 🩺

Geen controle over welke verschillende devices + browsers mensen gebruiken. Testen = belangrijk!

- testen in verschillende browsers/devices. ([caniuse.com](https://caniuse.com/), [html5test.com](https://html5test.com/), [css3test.com](http://css3test.com/) en [kangax.github.io/compat-table/es6/](https://kangax.github.io/compat-table/es6/) )
* code/design reviews 

24-03-23:<br>
✔ Code & design review gedaan. Mijn werk van afgelopen week heb ik laten zien aan een groepje medestudenten. Ik heb een aantal issues ingeschoten bij klasgenoten. Op mijn werk heb ik (nog) geen issues ontvangen.<br>
<img width="400" alt="Tessa presenteert haar werk op een groot scherm" src="https://user-images.githubusercontent.com/112861180/227528456-e29070dd-efbf-4211-b78c-b6fcea8d0275.png">

* ✔ ~~	 ~~ ➜


<br>
<img width="" alt="" src="">
<img width="" alt="" src="">
<img width="" alt="" src="">
<img width="" alt="" src="">
<img width="" alt="" src="">
<img width="" alt="" src="">
<img width="" alt="" src="">
<img width="" alt="" src="">


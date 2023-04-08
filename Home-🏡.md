# Leertaak: Interactive Functionality🔩

## Inhoudsopgave
* [Opdracht criteria ✅](https://github.com/TessaViergever/the-web-is-for-everyone-interactive-functionality-sprint-9/wiki/Home-%F0%9F%8F%A1#opdracht-criteria-)
* [Analyseren 🔍](https://github.com/TessaViergever/the-web-is-for-everyone-interactive-functionality-sprint-9/wiki/Home-%F0%9F%8F%A1#analyseren-)
* [Ontwerpen ✏️](https://github.com/TessaViergever/the-web-is-for-everyone-interactive-functionality-sprint-9/wiki/Home-%F0%9F%8F%A1#ontwerpen-%EF%B8%8F)
* [Bouwen 🔨](https://github.com/TessaViergever/the-web-is-for-everyone-interactive-functionality-sprint-9/wiki/Home-%F0%9F%8F%A1#bouwen-)
* [Integreren ♾](https://github.com/TessaViergever/the-web-is-for-everyone-interactive-functionality-sprint-9/wiki/Home-%F0%9F%8F%A1#integreren-)
* [Testen 🩺](https://github.com/TessaViergever/the-web-is-for-everyone-interactive-functionality-sprint-9/wiki/Home-%F0%9F%8F%A1#testen-)
* [Control Flow 🌊](https://github.com/TessaViergever/the-web-is-for-everyone-interactive-functionality-sprint-9/wiki/Home-%F0%9F%8F%A1#deeltaak-control-flow-)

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

_✅Je hebt een interactieve functionaliteit ontworpen en gemaakt met Node, Express en EJS en een REST API en client-side JS, CSS en HTML_<br>
_✅Jouw gebruikers kunnen iets achterlaten op jouw website (user generated content)_<br>
_✅Je website is online gepubliceerd_<br>
_✅Je hebt gewerkt volgens de verschillende fases van de development-lifecycle en je hebt je proces bijgehouden in de wiki_<br>
_✅Je hebt je werk getest in verschillende browsers en devices en de test gedocumenteerd in je wiki_<br>
_✅Je hebt comments in je Node-code waarmee de server-side code is uitgelegd_<br>
_✅Je hebt in de Readme bij 'Kenmerken' uitgelegd wat Progressive Enhancement is en hoe je dit hebt toegepast_<br>

# 

### Analyseren 🔍

Kies een user story + onderzoek hoe posten van data werkt met de REST-API.

* ✔ ~~User story: https://github.com/fdnd-agency (eentje uit sprint 9 kiezen)~~ 
* ✔~~REST-API: Bekijk in de documentatie van de API of er voor de user story een POST endpoint is en hoe die werkt. (tip: [Insomnia](https://insomnia.rest/) om bestaande endpoints te onderzoeken.)~~

20-03-'23:<br>
Vandaag heb ik de instructies van de leertaak doorgelezen, bekeken wat ik per fase van DLC moet doen en de planning van sprint 9 bekeken.<br>
Het viel me op dat er meer verschillende mappen/routes zijn dan in sprint 8. Ik verwacht dat ik hier met wat extra aandacht naar zal moeten kijken en hulp vragen waar nodig. Dit sluit mooi aan op mijn leervraag vanuit sprint 8: meer leren over JS client versus serverside (opzetten node omgeving, routes, mappenstructuur, koppeling server-browser ➜ zo min mogelijk copy/paste gebruiken).
<br>
<br>
De leertaak heb ik geforked en gecloned en vervolgens heb ik de wiki opgezet. Ook heb ik een user story gekozen (➜ Als buurtbewoner wil ik een stekje kunnen toevoegen met behulp van een formulier).
<br>
<br>
Hierna heb ik de bronnen van de analysefase bekeken. Dit heeft me de volgende kennis opgeleverd:<br>
➜ Progressive enhancement: the basic layout = not a broken layout. + less effort, less code<br>
➜ REST = Representational State Transfer. API = Application Program Interface.<br>
➜ REST API = "datakabel" die communicatie tussen systemen mogelijk maakt/koppelt<br>
➜ REST API = voor webservices (API = voor apps/platforms)<br>
➜ Binnen REST API zijn 4 levels:
1. Level 0 - The swamp of POX: single HTTP-methode (POST) voor aanmaken resources. Communicatie o.b.v. XML.
2. Level 1 - Resources:(collective van) resources is kerndata waarmee applicatie werkt. Je bouwt zelf de link tussen resources/collecties om de juiste data op te halen.
3. Level 2 - HTTP Verbs: HTTP-actie die je kunt uitvoeren op een collectie/resource (GET: Haal resource op, POST: Maakresource aan, PUT: Update resource, DELETE: Verwijder resource, OPTIONS: Haal mogelijke Methods voor resource op, HEAD: Haal header-gegevens op).
4. Level 3 - Hypermedia Controls: het maken van een link (o.b.v. HTTP) tussen resources. 

Tot slot heb ik het programma Insomnia geïnstalleerd. Dit is een handige tool om API endpoint onderzoek te kunnen doen.

#

### Ontwerpen ✏️

Bedenken + schetsen wat ik wil maken. In 3 lagen opbouwen: progressive enhancement.

* ✔ ~~Stap 1. Core functionality: serverside posten van data (HTML, formulieren, NodeJS, volgorde/hiërarchie)~~
* ✔ ~~Stap 2. Wireflow: core functionaliteiten van user story in wireflow tekenen. (inclusief alle verschillende states van formulier, versturen van data, succes state + evt. errors)~~
* Stap 3. Breakdown: HTML formulier-elementen + pseudo-code voor wat er in NodeJS gebeurt. 

Stap 1. Core functionaliteiten (week 1):
<br>
Deze week heb ik een site map gemaakt om een idee te krijgen hoe de structuur eruit gaat zien (core functionality).
<br>
<img width="300" alt="sitemap" src="https://user-images.githubusercontent.com/112861180/227524750-3568252d-a3b0-4aa0-9ffb-1d3cf4139b39.jpeg">
<br>
Daarnaast heb ik een schets gemaakt van hoe het formulier er ongeveer uit moet komen te zien. Op deze schets heb ik een aantal hints en dingen op op te letten geschreven (core functionality).
<br>
<img width="400" alt="ontwerpschets formulier plant toevoegen" src="https://user-images.githubusercontent.com/112861180/227525456-beb716d6-40cb-4838-9e6c-8e5dd0115a31.jpeg">

Stap 2. De core functionaliteiten van user story in wireflow tekenen
<br>
<img width="400" alt="deel 1 wireflow core functionaliteiten" src="https://user-images.githubusercontent.com/112861180/230373517-2fed0319-3a15-4fed-b366-37b5d6c45212.jpeg">
<br>
<br>
<img width="400" alt="deel 2 wireflow core functionaliteiten" src="https://user-images.githubusercontent.com/112861180/230373578-788007c2-d202-4b80-a2ec-db81468fe642.jpeg">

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
Vandaag heb ik mijn werk van sprint 8 naar de werkmap van sprint 9 gehaald. Ik heb de de voorbeeldcode gekopieerd, geplakt en ben hier mee gaan puzzelen (dingen aan/uit zetten en kijken wat het doet). De HTML en CSS ben ik langsgelopen en hier en daar wat dingen aangepast/toegevoegd. Ook heb ik vandaag nieuwe pagina's (.ejs) en de bijbehorende routes (.js) aangemaakt.

23-03-23:<br>
Het doel van vandaag was om de POST method te gebruiken om, middels een formulier, een nieuw stekje toe te kunnen voegen. Dit is gelukt. Mijn eerst stap was het aanpassen van het voorbeeld formulier. Daarna heb ik de GET method gebruikt om een overzicht van alle stekjes (uit de API) in te laden. De POST method maakt het vervolgens mogelijk voor een gebruiker om het formulier in te vullen en op te sturen. Deze data wordt geplaatst op de plantenlijst pagina = een nieuw stekje toegevoegd.

Het concept GET/POST binnen API-server-browser vond ik eerst erg onduidelijk. Om dit te verduidelijken voor mezelf heb ik een schets gemaakt.
<img width="400" alt="mijn schets die de post en get methode binnen API, server en browser duidelijk maakt" src="https://user-images.githubusercontent.com/112861180/230357742-4d317e8f-2f42-4622-8320-b7eba3594f27.jpeg">

#

### Integreren ♾

* ✔~~pagina publiceren (cyclic.sh)~~
* ✔~~Git commits~~

24-03-32:
<br>
De pagina staat nu live op cyclic. Op een gratis account is maar ruimte voor 3 live projecten. Ik heb daarom sprint 8 offline gehaald, het werk uit die sprint komt in deze sprint terug. Ook heb ik twee (cyclic) foutmeldingen opgelost. De eerste ging over de instellingen van node/nodemon (afbeelding 1). Vervolgens moest ik de API link nog even toevoegen op cyclic zodat de data uit de API opgehaald kon worden (afbeelding 2).
<br>
<br>
Afbeelding 1.
<br>
<img width="600" alt="foutmelding van cyclic omdat node/nodemon niet goed ingesteld stonden" src="https://user-images.githubusercontent.com/112861180/227522458-a4b48f58-d80c-46a4-a049-418554070730.png">
<br>
<br>
Afbeelding 2.
<br>
<img width="400" alt="error melding omdat de api link ontbrak in cyclic" src="https://user-images.githubusercontent.com/112861180/227522833-056bbe92-7c24-45bd-8606-e26d326dd67e.png">



#

### Testen 🩺

Geen controle over welke verschillende devices + browsers mensen gebruiken. Testen = belangrijk!

* ~~testen in verschillende browsers/devices.~~
* ~~code/design reviews~~

24-03-23:<br>
We hebben vandaag een code & design review gedaan. Ik heb mijn werk gepresenteerd en issues ingeschoten bij klasgenoten. Zelf heb ik (nog) geen issues ontvangen. Ook ben ik bezig geweest met documenteren en het uitwerken van mijn wiki. 
<br>
<img width="400" alt="Tessa presenteert haar werk op een groot scherm" src="https://user-images.githubusercontent.com/112861180/227528456-e29070dd-efbf-4211-b78c-b6fcea8d0275.png">

31-03-23:<br>
Vandaag stond in het teken van testen op verschillende (oude) devices/browsers. Met mijn Plant Swap groepje hebben we onze pagina's getest. Per squad heeft uit elk project iemand zijn of haar bevindingen gepresenteerd. Voor Plant Swap heb ik de presentatie gedaan.

Op welk apparaat, welke browser + browserversie ik mijn pagina heb getest:
1. iPhone 5 | Safari: pagina kon niet geladen worden/internet problemen
2. MacBook Air 2013 | Safari: 14 / Chrome: 102
3. IPhone 5S | Safari 12
4. Huawei P40 Light | Huawei Browser 99
5. IPod Touch | Safari 6.0.1

Dit waren mijn bevindingen:
1. Geen – internet deed het niet.
2. Ziet er prima uit, zowel in safari als Chrome. (vergelijkbaar met mijn HP laptop op Google Chrome 111)
3.* Emoji’s worden blokjes (plantje in H1 op index pagina)
   * 2 de 2e en 3e afbeeldingen in de carrousel op index pagina laden niet. 
   * Op de planten overzichtspagina zijn de planten afbeeldingen super smal/langgerekt
4. * Emoji -> blokje met kruisje erin (H1 index & in buttons in formulieren)
    * Emoji in tekst in footer doet het wel
    * ziet er verder netjes uit en lijkt prima te werken 
5. * de CSS lijkt niet (helemaal) te werken. Can I Use gebruikt: custom properties worden niet ondersteund in Safari 6. Als fallback bijv. overal weer de kleuren los bijzetten defeats the purpose van custom properties. Tip die ik kreeg tijdens het presenteren van mijn bevindingen: een aantal belangrijke <elementen> in kleur van huisstijl bijv. Als je vooraf weet dat de doelgroep op oudere devices zitten, dan toch de moeite nemen om fallback overal op te zetten. Zelf de afweging maken.  
     * core functionaliteiten lijken te werken, het ziet er alleen niet uit (menu in footer werkt)
     * emoji’s laden niet in buttons
      * menu in header kun je wel aanklikken + opent, laat vervolgens geen menu items zien (CSS?)
<br>
<br>
Can I use laat zien dat custom properties niet ondersteund worden in safari versie 6
<br>
<img width="500" alt="can i use laat zien dat custom properties niet ondersteund worden in safari versie 6" src="https://user-images.githubusercontent.com/112861180/230711971-1a7118ea-d2d7-41ef-9095-c0ebeb9618de.png">
<br>
<br>
De oude Ipod touch waarop mijn plantswap pagina te zien is. Omdat custom properties in Safari 6 niet ondersteund worden zie je geen CSS styling.
<img width="300" alt="oude iPod waarop mijn plantswap pagina te zien is" src="https://user-images.githubusercontent.com/112861180/229519240-9095acb0-7860-4ded-ba87-408d37fd7bf5.jpeg">

<img width="300" alt="iPod Touch waarop mijn plantswap pagina te zien is maar zonder stijling" src="https://user-images.githubusercontent.com/112861180/229519560-30bbee9c-0a62-4944-a600-d06ce6e949ab.jpeg">


# Deeltaak: Control Flow 🌊

## Opdracht criteria ✅

**Deze deeltaak hoort bij het gedragscriterium:**

_P: Je schetst om gedachten en processen te verkennen en abstracte begrippen over te brengen_


**Deze opdracht is ✅ als:**
<br>
<br>
_✅Er is een Control Flow uitgewerkt met logica / structuur van je Node-code_<br>
_✅De Control Flow toont pseudo-code die nodig is voor het laden van data, het posten van data en renderen van HTML_<br>
_✅De Control Flow is gedocumenteerd in de Wiki van de leertaak_

## Ontwerpen ✏️

Een Control Flow geeft inzicht in de logica/structuur van je code. Door de methodes en functies visueel te maken, krijg je een duidelijk overzicht van hoe de code werkt en in welke volgorde.

De schets hieronder is specifiek voor de user story "als buurtbewoner wil ik een stekje kunnen toevoegen met behulp van een formulier". 

<img width="600" alt="sitemap en control flow toevoegen stekje" src="https://user-images.githubusercontent.com/112861180/230068181-396501d9-7a50-424a-bdac-4e94ba450397.jpeg">
<br>
De sitemap (links) laat alleen de pagina's zien die door gebruikers bezocht kunnen worden. In de control flow schets (rechts) zie je de Node-code van de verschillende routes en welke data er wordt geladen en doorgegeven. 



<br>
<img width="" alt="" src="">
<img width="" alt="" src="">
<img width="" alt="" src="">
<img width="" alt="" src="">
<img width="" alt="" src="">
<img width="" alt="" src="">
<img width="" alt="" src="">
<img width="" alt="" src="">


Ik begrijp het verschil tussen client-side JavaScript en server-side JavaScript en wanneer ik welke het handigst in kan zetten
- client side javascript gebeurt in de browser van de gebruiker, dit kan gebruikt worden voor gedrag op je website zoals een button klik. of de default gedracht van de browser te blokeren en in plaats daarvan iets anders te doen.
- server side javascript wordt gebruikt om de server op te zetten. zoals routes maken voor elke web pagina, data ophalen uit de database, en data meegeven aan een route/webpagina

Ik heb een strategie voor server-side JavaScript debuggen, voor client-side JavaScript debuggen, en voor Liquid code debuggen
- client side debuggen, hiervoor gebruik ik altijd console.log op vershillende plekken om te zien wat er gebeurt.
- voor server side gebruik ik eerst {{ data | json }} om te kijken als de data op de webpagina terecht komt.
daarna gebruik ik in server.js console.log, op de website trigger ik deze console.log door op buttons of links te klikken. en daarna kijken wat de console.log terug geeft in de terminal

Ik kan GET en POST routes aanmaken en request parameters gebruiken 
- ik kan GET en POST routes maken en ik kan data van de via een link of een form door sturen naar de server. en met met request.params de data ophalen en gebruiken voor bijvoorbeeld een POST

Ik kan server-side JSON data fetchen uit een REST API
- ik kan dit doen, ik heb dit gedaan om de default gedrag van de browser te blokeren en een loading animatie laten zien. terwijl de data  naar de server gestuurd werd, de nieuwe dom gemaakt wordt, en daarna de nieuwe dom weergeven

Ik kan data uit een REST API filteren of sorteren
- ik kan dit doen met fetch urls
 
Ik snap wat het async keyword doet in JavaScript code
- async betekent dan je await kan gebruiken om te wachten totdat bijvoorbeeld een fetch helemaal klaar is en daarna verder gaan met de volgende regel code

Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON
- try/catch wordt gebruikt om code uit te voeren, en ingeval dat iets mis gaat geef je bijvoorbeeld de error code terug om te kijken waar iets mis ging in je code

Ik kan met een client-side fetch een werkend formulier verrijken
- 

Ik kan multi-page en single-page view transitions inzetten en aanpassen
- ik heb de mutlipage view transition toegepast en ook directus gebruikt om unieke ID's te genereren.
- single page view transition heb ik nog niet toegepast

Ik kan verschillende manieren van responsive images uitleggen en toepassen
- responsive images met height en width in html
- met de picture element
- met height, width en format aan directus vragen
 
Ik weet hoe ik de resultaten van een performance audit moet interpreteren en hoe ik performance problemen kan oplossen
- 

Ik weet hoe ik met client-side JS de UX kan verbeteren, rekening houdend met progressive enhancement
- ik weet dat ik hier eerst goede html moet schrijven zodat de functie kan werken zonder css en JS. en daarna het mooier maken met CSS en enhancements toepassen met JS

Ik weet hoe ik binnen HTML, CSS en client-side JS nieuwe technieken toe kan passen, rekening houdend met oudere browsers
- ik zoek eerst op hoeveel browsers het ondersteunen. voor HTML als de browser het niet support wordt het overgeslagen, daar hoef ik zelf niks extra te doen. voor CSS is de @support tag, als de browser het niet support dan wordt dat stukje code overgeslagen. en if statements gebruiken in JS, als de browser het niet support dan wordt dat overgeslagen.

Ik weet wat objecten, arrays, strings, loops, variabelen, functies en parameters zijn, en kan die in JavaScript inzetten
- objecten:
- arrays: een array is een lijst, in javascript wordt is alles tussen de rechte haakjes "[]" een array
- strings: een string is een variable dat alleen tekst bevat
- loops: is een manier om door lijsten heen te gaan. javascript heeft verschillende manieren om te loopen, ik gebruik forEach of for loop het meest. er zijn ook while loops, deze blijven door gaan totdat je zelf aangeeft dat de loop moet stoppen.
- variabelen: een variable is iets waarin je data kan opslaan. de data kan een getal, string of array zijn. als je de data nodig hebt hoef je dan alleen de naam van de variable aan te roepen
- functies: functies is een manier op code makkelijk herbruiken. je kan bijvoorbeeld een functie wat er moet gebeuren als 2 variableen meegegeven worden, een berekening uit voeren en de resultaat terug geven. als je de functie ergens anders weer nodig hebt dan hoef je alleen de naam van de functie aan te roepen en 2 variabelen meegeven.
- parameters: 

Ik weet wat geavanceerdere concepten in JavaScript zijn, zoals closures, promises, callbacks, scope en de event loop
ik weet wat promises zijn, dat gebruik ik in server.js met de async
 
Ik kan via GitHub met feature branches werken, pull requests aanmaken, reviewen en mergen
dit kan ik nog niet, ik ben nog niet bezig geweest hiermee

Ik weet hoe ik formulieren pro-actief kan valideren met client-side code


Ik weet de eerste regel van ARIA, en wat dat betekent voor hoe ik HTML schrijf
de eerste regel is, als je het niet nodig hebt gebruik het niet. dat betekent gebruik goede html waarmee je geen of zo min mogelijk aria lebels nodig hebt

Ik weet wat layout shifts zijn, door wat ze veroorzaakt worden, hoe ik ze kan meten en hoe ik ze kan oplossen
layout shift is iets dat gebeurt wanneer je html eerst inlaad en je afbeelding wat later, waardoor de layout ploseling veranderd.
de oorzaak is dat de afbeelding geen vaste height en width hebben in html dus de browser weet niet hoeveel ruimte hij moet houden voor de afbeelding

Ik weet wat de Core Web Vitals zijn, hoe ik die kan meten, en hoe ik de cijfers moet interpreteren
- core web vitals is iets dat google heeft bedascht om performance van websites te meten.
- om snel een beeld te krijgen van jou website performance kan je een lighthouse test doen. als je meer details wilt weten kan je een webpage test doen, en als je data wilt van hoe de website voor meerdere gebruikers werkt kan je een pagespeed test doen
 
Ik weet hoe perceived performance invloed heeft op de beleving van een gebruiker, en ik heb de ontwerp- en code vaardigheden om die toe te passen
- perceived performance kan je website sneller laten voelen dan het is, door bijvoorbeeld een loader te laten zien als iets bezeig is.

Ik kan UI states in meerdere lagen van progressive enhancement inzetten om de UX te verbeteren


Ik kan een UI leuker en prettiger maken, zonder de core functionaliteit uit het oog te verliezen

Ik kan scroll-driven animations inzetten om de UI beter te maken
- ik heb een scroll-driven animation gemaakt voor de header. bij een scroll naar beneden gaat de header weg van scherm, en bij een scroll naar boven komt het terug. hierdoor is er meer plaats op het scherm voor de content, als je de header weer nodig hebt, dan komthet makkelijk terug. voor  obile is dit heel handing omdat het scherm klein is, en als de gebruiker ver onderaan is dan hoeft hij niet helemaal naar boven scrollen om de header terug te vinden

Ik weet hoe ik verschillende vormen van feature detection in kan zetten in HTML, in CSS en in client-side JS
- in html hoef ik niks extras te doen omdat de browser de code overslaat als hij het niet herkent
- in CSS kan je gebruik maken van @support, de code hierbinnen werkt dan alleen als de browser het herkent
- in javascript kan je if statements gebruiken om te controleren als de browser het herkent, dit wordt ook overgeslagen als de browser het niet herkent
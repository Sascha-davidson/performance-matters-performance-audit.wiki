# hema.nl testen

Ik heb gekozen om de hema landingpagina te testen. Ik heb eerder al een toegankelijkheids test gedaan op deze website en hier deden ze het niet goed, zo ik ben benieuwd hoe goed hun website perfomance is. Ik heb de home pagina in PageSpeed insights gezet om te kijken wat de resultaat is. Deze resultaat kan je hier zien: https://pagespeed.web.dev/analysis/https-www-hema-nl/bignym18bb?form_factor=mobile.

Evaluatie van Site-vitaliteit: geslaagd, maar er zijn wel nog wat verbeter punten.

Ik doe een analyse over de volgende Metrics (telefoon):

<img width="100%" alt="Largest Contentful Paint (LCP) 21,2s slecht, Cumulative Layout Shift (CLS) 0.006 goed, First Contentful Paint (FCP) 1,5s is goed, Speed Index (SI) 21,4s slecht & Total Blocking Time (TBT) 1.860ms slecht" src="https://user-images.githubusercontent.com/112861160/233364413-25bfa2d2-e2cf-4658-beaf-63ed6ebad783.png">

Ik doe een analyse over de volgende Metrics (desktop):

<img width="100%" alt="Largest Contentful Paint (LCP) 3,4s slecht, Cumulative Layout Shift (CLS) 0.004 goed, First Contentful Paint (FCP) 0,4 s is goed, Speed Index (SI) 3,7s slecht & Total Blocking Time (TBT) 480ms slecht" src="https://user-images.githubusercontent.com/112861160/233369328-244eed8c-76d9-445a-b970-b4c243ecd06d.png">

zoals je in de foto kan zien scoren ze niet goed. Op mobile als op desktop scoren ze slecht op drie dingen.
1. Largest Contentful Paint
2. Speed Index
3. Total Blocking Time

# wat kan er beter?
## Aanbeveling
### Geef afbeeldingen het juiste formaat
Lever afbeeldingen met het juiste formaat om mobiele data te besparen en de laadtijd te verbeteren.

Veel foto's op de landings pagina zijn te groot. je kan zien hoe groot de foto's zijn en hoe groot ze zouden kunnen wezen. Zoals ik het zie is het verschil niet veel. van 1.665,7 KiB naar 1.616,6 KiB. 

Hoe Lighthouse extra grote afbeeldingen berekent.<br>
Voor elke afbeelding op de pagina vergelijkt Lighthouse de grootte van de gerenderde afbeelding met de grootte van de daadwerkelijke afbeelding. De gerenderde grootte is ook verantwoordelijk voor de pixelverhouding van het apparaat. Als de gerenderde grootte minstens 4KiB kleiner is dan de werkelijke grootte, voldoet de afbeelding niet aan de audit.

Het is belangrijk om er voor te zorgen dat afbeeldingen de juiste formaat hebben zodat ze zo snel mogelijk geladen kunnen worden.

### Laad afbeeldingen die niet in beeld zijn nog niet
zoals ik hier boven heb geschreven hebben ze veel foto's op hun website. Deze foto's worden meteen ingeladen, dit hoeft niet. Alleen de eerste foto's moeten worden ingeladen (de foto's die je als eerste ziet) & daarna de rest van de foto's.  

In het gedeelte Mogelijkheden van uw Lighthouse-rapport worden alle offscreen- of verborgen afbeeldingen op uw pagina vermeld, samen met de potentiële besparingen in kibibytes (KiB). Overweeg om deze afbeeldingen lui te laden (lazy-loading) nadat alle kritieke bronnen zijn geladen om de tijd tot interactief te verlagen.

Hier kan je lezen hoe je afbeldingen laat lezy-loading: https://web.dev/codelab-use-lazysizes-to-lazyload-images/

### Beperk niet-gebruikt JavaScript
Beperk niet-gebruikt JavaScript en stel het laden van scripts uit totdat ze nodig zijn zodat er minder bytes worden verbruikt door netwerkactiviteit.

Ongebruikt JavaScript kan de laadsnelheid van uw pagina vertragen:

* Als JavaScript het weergeven blokkeert, moet de browser het script downloaden, parseren, compileren en evalueren voordat het verder kan gaan met al het andere werk dat nodig is voor het weergeven van de pagina.
* Zelfs als JavaScript asynchroon is (geen weergaveblokkering), concurreert de code tijdens het downloaden om bandbreedte met andere bronnen, wat aanzienlijke gevolgen heeft voor de prestaties. Het verzenden van ongebruikte code via het netwerk is ook verspilling voor mobiele gebruikers die geen onbeperkt data-abonnement hebben.

Lighthouse flags every JavaScript file with more than 20 kibibytes of unused code:

Bekijk de volgende [Tooling.Report-tests](https://bundlers.tooling.report/) om erachter te komen of uw bundelfuncties ondersteunt die het gemakkelijker maken om ongebruikte code te vermijden of te verwijderen:

[Code splitsen](https://bundlers.tooling.report/code-splitting/)
[Eliminatie van ongebruikte codes](https://bundlers.tooling.report/transformations/dead-code/)
[Ongebruikte geïmporteerde code](https://bundlers.tooling.report/transformations/dead-code-dynamic/)

## Diagnostische gegevens
### Vermijd enorme netwerkpayloads - Totale grootte was 8.991 KiB
### Zorg ervoor dat tekst zichtbaar blijft tijdens het laden van weblettertypen
### Gebruikt geen passieve listeners om scrollprestaties te verbeteren
### Afbeeldingselementen hebben geen expliciete width en height
### Lever statische items met een efficiënt cachebeleid - 109 bronnen gevonden
### Vermijd een overmatig grote DOM - 2.541 elementen
### Primaire threadbewerkingen minimaliseren - 3,2 s
### Verkort de JavaScript-uitvoeringstijd - 1,7 s

Ik doe een analyse over de volgende Metrics (telefoon):

<img width="100%" alt="Largest Contentful Paint (LCP) 21,2s slecht, Cumulative Layout Shift (CLS) 0.006 goed, First Contentful Paint (FCP) 1,5s is goed, Speed Index (SI) 21,4s slecht & Total Blocking Time (TBT) 1.860ms slecht" src="https://user-images.githubusercontent.com/112861160/233364413-25bfa2d2-e2cf-4658-beaf-63ed6ebad783.png">

Ik doe een analyse over de volgende Metrics (desktop):

<img width="100%" alt="Largest Contentful Paint (LCP) 3,4s slecht, Cumulative Layout Shift (CLS) 0.004 goed, First Contentful Paint (FCP) 0,4 s is goed, Speed Index (SI) 3,7s slecht & Total Blocking Time (TBT) 480ms slecht" src="https://user-images.githubusercontent.com/112861160/233369328-244eed8c-76d9-445a-b970-b4c243ecd06d.png">

zoals je in de foto kan zien scoren ze niet goed. Op mobile als op desktop scoren ze slecht op drie dingen.
1. Largest Contentful Paint
2. Speed Index
3. Total Blocking Time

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
Grote netwerkpayloads kosten gebruikers effectief geld en hebben vaak lange laadtijden.

Grote netwerkladingen zijn sterk gecorreleerd met lange laadtijden. Ze kosten gebruikers ook geld; gebruikers moeten bijvoorbeeld mogelijk betalen voor meer mobiele data. Het verkleinen van de totale grootte van de netwerkverzoeken van uw pagina is dus goed voor de ervaring van uw gebruikers op uw site en voor hun portemonnee.

Lighthouse toont de totale grootte in kibibytes (KiB) van alle bronnen die door uw pagina worden opgevraagd. De grootste verzoeken worden eerst gepresenteerd: Op basis van HTTP-archiefgegevens ligt de mediane netwerkpayload tussen 1.700 en 1.900 KiB. Om de hoogste payloads naar boven te halen, markeert Lighthouse pagina's met een totaal aantal netwerkverzoeken van meer dan 5.000 KiB.

**How to reduce payload size**<br>
Probeer uw totale bytegrootte onder de 1.600 KiB te houden. Dit doel is gebaseerd op de hoeveelheid data die theoretisch kan worden gedownload op een 3G-verbinding terwijl toch een Time to Interactive van 10 seconden of minder wordt bereikt.

Hier volgen enkele manieren om de payload klein te houden:

* Stel verzoeken uit totdat ze nodig zijn. Zie het [PRPL-Pattern](https://web.dev/apply-instant-loading-with-prpl/) voor een mogelijke aanpak.
* Optimaliseer verzoeken om zo klein mogelijk te zijn. Mogelijke technieken zijn:
   * [Minify and compress network payloads.](https://web.dev/reduce-network-payloads-using-text-compression/).
   * [Use WebP instead of JPEG or PNG for your images.](https://web.dev/serve-images-webp/).
   * [Set the compression level of JPEG images to 85.](https://web.dev/use-imagemin-to-compress-images/).
* Cacheverzoeken zodat de pagina de bronnen niet opnieuw downloadt bij herhaalde bezoeken. (Zie de [Network reliability landing page](https://web.dev/reliable/) om te leren hoe caching werkt en hoe u dit kunt implementeren.)

### Zorg ervoor dat tekst zichtbaar blijft tijdens het laden van weblettertypen
Gebruik de css-functie font-display om ervoor te zorgen dat tekst zichtbaar is voor gebruikers terwijl weblettertypen worden geladen.

Fonts zijn vaak grote bestanden met langzame laadtijden. Sommige browsers verbergen tekst totdat het lettertype wordt geladen, waardoor een [flits van onzichtbare tekst (FOIT)](https://web.dev/avoid-invisible-text/) ontstaat.

Lighthouse flags any font URLs that may flash invisible text:

**Hoe te voorkomen dat onzichtbare tekst wordt weergegeven**<br>
De eenvoudigste manier om te voorkomen dat er onzichtbare tekst wordt weergegeven terwijl aangepaste lettertypen worden geladen, is door tijdelijk een systeemlettertype weer te geven. Door `font-display: swap` in uw `@font-face-stijl` op te nemen, kunt u FOIT in de meeste moderne browsers vermijden:

```js
@font-face {
  font-family: 'Pacifico';
  font-style: normal;
  font-weight: 400;
  src: local('Pacifico Regular'), local('Pacifico-Regular'),
    url(https://fonts.gstatic.com/s/pacifico/v12/FwZY7-Qmy14u9lezJ-6H6MmBp0u-.woff2)
      format('woff2');
  font-display: swap;
}
```

De [font-display API](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/font-display) specificeert hoe een font wordt weergegeven. swap vertelt de browser dat tekst die het lettertype gebruikt, onmiddellijk moet worden weergegeven met een systeemlettertype. Zodra het aangepaste lettertype klaar is, vervangt het het systeemlettertype. (Zie de post [Onzichtbare tekst vermijden tijdens laden](https://web.dev/avoid-invisible-text/) voor meer informatie.)

**Weblettertypen vooraf laden**<br>
Gebruik `<link rel="preload" as="font">` om uw lettertypebestanden eerder op te halen. Kom meer te weten:

[Preload web fonts to improve loading speed (codelab)](https://web.dev/codelab-preload-web-fonts/)
[Prevent layout shifting and flashes of invisibile text (FOIT) by preloading optional fonts](https://web.dev/preload-optional-fonts/)

**Google-lettertypen**<br>
Voeg de [parameter](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Web_mechanics/What_is_a_URL#basics_anatomy_of_a_url) `&display=swap` toe aan het einde van uw Google Fonts-URL:

```js
<link
  href="https://fonts.googleapis.com/css?family=Roboto:400,700&display=swap"
  rel="stylesheet"
/>
```
**Browser-ondersteuning**<br>
Het is vermeldenswaard dat niet alle grote browsers `font-display: swap` ondersteunen, dus misschien moet je wat meer werk verzetten om het probleem met de onzichtbare tekst op te lossen.

### Gebruikt geen passieve listeners om scrollprestaties te verbeteren
Overweeg je touch- en event-listeners te markeren als passive om de scrollprestaties van je pagina te verbeteren.

Luisteraars met aanraak- en wielgebeurtenissen zijn handig voor het volgen van gebruikersinteracties en het creëren van aangepaste scrolervaringen, maar ze kunnen ook het scrollen door pagina's vertragen. Op dit moment kunnen browsers niet weten of een gebeurtenislistener scrollen verhindert, dus wachten ze altijd tot de listener klaar is met uitvoeren voordat ze door de pagina scrollen. Passieve gebeurtenislisteners lossen dit probleem op door u te laten aangeven dat een gebeurtenislistener scrollen nooit zal voorkomen.

**Browser-compatibiliteit**<br>
De meeste browsers ondersteunen passieve gebeurtenislisteners. Zie [Browser compatibility] https://developer.mozilla.org/docs/Web/API/EventTarget/addEventListener#Browser_compatibility)

**How the Lighthouse passive event listener audit fails**<br>
Lighthouse markeert gebeurtenislisteners die het bladeren door pagina's kunnen vertragen:

Lighthouse gebruikt het volgende proces om gebeurtenislisteners te identificeren die de scrolprestaties kunnen beïnvloeden:

1. Verzamel alle gebeurtenislisteners op de pagina.
2. Filter niet-aanraak- en niet-wielluisteraars uit.
3. Filter luisteraars uit die preventDefault() aanroepen.
4. Filter luisteraars uit die van een andere host zijn dan de pagina.

Lighthouse filtert luisteraars van verschillende hosts omdat u waarschijnlijk geen controle heeft over deze scripts. Er kunnen scripts van derden zijn die de scrolprestaties van uw pagina schaden, maar deze worden niet vermeld in uw Lighthouse-rapport.

**Hoe gebeurtenislisteners passief te maken om de scrolprestaties te verbeteren**<br>
Voeg een passieve vlag toe aan elke gebeurtenislistener die Lighthouse heeft geïdentificeerd.

Als u alleen browsers ondersteunt die passieve gebeurtenislistener ondersteunen, voegt u gewoon de vlag toe. Bijvoorbeeld:
```js
document.addEventListener('touchstart', onTouchStart, {passive: true});
```

Als u [oudere browsers ondersteunt die geen passieve gebeurtenislisteners ondersteunen](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener#browser_compatibility), moet u [Feature Detection](https://github.com/WICG/EventListenerOptions/blob/gh-pages/explainer.md#feature-detection) of een polyfill gebruiken. Zie het gedeelte Functiedetectie van het uitlegdocument WICG Passive event listeners voor meer informatie.

### Afbeeldingselementen hebben geen expliciete width en height
Stel een expliciete breedte en hoogte in voor afbeeldingselementen om opmaakverschuivingen te verminderen en CLS te verbeteren.

Samenvatting: voeg altijd `width` & `height` toe aan uw afbeeldingen en video-elementen. U kunt ook de vereiste ruimte reserveren met vakken voor CSS-beeldverhoudingen. Deze aanpak zorgt ervoor dat de browser de juiste hoeveelheid ruimte in het document kan toewijzen terwijl de afbeelding wordt geladen.

Moderne browsers stellen nu de standaard beeldverhouding van afbeeldingen in op basis van de width en height van een afbeelding, dus het is waardevol om deze in te stellen om lay-outverschuivingen te voorkomen. Dankzij de CSS-werkgroep hoeven ontwikkelaars alleen de breedte en hoogte in te stellen zoals normaal: 
```js
<!-- set a 640:360 i.e a 16:9 - aspect ratio -->
<img src="puppy.jpg" width="640" height="360" alt="Puppy with balloons" />
```

Voor meer informatie kan je deze bron bekijken: https://web.dev/optimize-cls/?utm_source=lighthouse&utm_medium=lr#images-without-dimensions


## niet aan toe gekomen
### Lever statische items met een efficiënt cachebeleid - 109 bronnen gevonden
### Vermijd een overmatig grote DOM - 2.541 elementen
### Primaire threadbewerkingen minimaliseren - 3,2 s
### Verkort de JavaScript-uitvoeringstijd - 1,7 s
### Doorlinken van kritieke verzoeken voorkomen - 1 keten gevonden
### Markeringen en metingen voor gebruikerstiming - 1 gebruikerstiming
### Houd het aantal verzoeken laag en de overdrachtsgrootte klein - 134 verzoeken • 8.991 KiB
### LCP-element (grootste weergave met content) - 1 element gevonden
### Grote indelingsverschuivingen vermijden 5 elementen gevonden
### Lange taken in de primaire thread vermijden 12 lange taken gevonden
### Niet-samengestelde animaties vermijden 120 animatie-elementen gevonden

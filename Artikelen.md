# Vanilla JavaScript vs frameworks
Tegenwoordig zie je overal frameworks, er zijn een aantal populaire zoals React en Next.js, maar het lijkt wel alsof ieder bedrijf weer net iets anders gebruikt. Mijn vraag is waarom is dit nodig, kan het dan echt niet zonder vanilla JavaScript, of is dit gewoon om met de stroom mee te gaan, of juist omdat vanilla JavaScript niet meer standaard wordt aangeleerd. Wat de rede ook is, ik ga in dit artikel kijken wat de voor- en nadelen zijn van beide kanten. 

### Over vanilla JavaScript
Met vanilla JavaScript wordt kortgezegd bedoeld dat je je JavaScript schrijft zonder daarvoor een framework te gebruiken. Het mooie van het kennen van vanilla JavaScript is dat je elk web framework kunt leren, bijvoorbeeld React, Angular, Vue enzovoort. Verder zal het gebruik van vanilla JavaScript voor je app zal je geruststellen in het JavaScript ecosysteem wat telkens weer verandert en vernieuwd. Dat gezegd hebbende, is er ook een groot nadeel op te noemen wat vaak doorslaggevend is voor bedrijven om vanilla JavaScript niet te gebruiken. Het kost namelijk aanzienlijk meer tijd om al je code from scratch te schrijven. Het heeft natuurlijk geen nut om voor al je code het wiel opnieuw uit te vinden. En dat kan vaak wel het geval zijn met vanilla JavaScript.

### Over frameworks
Een JavaScript framework is een verzameling libraries die een web developer voorziet van vooraf geschreven code voor routinematige programmeertaken. Er zijn tegenwoordig ontzettend veel frameworks om uit te kiezen, maar laat ik eerst beginnen met waarom je überhaupt met een framework aan de slag zou willen gaan. Het mooie voordeel van het kiezen van een raamwerk is dat je veel tijd kan besparen met het coderen, waardoor je je tijd meer kan richten op specifiekere taken in tegenstelling tot te veel tijd zijn aan generieke taken. Ook is het zo dat frameworks veel mooie vooraf gedefinieerde, vaak ook complexe functies heeft, die de developer kan gebruiken. Dat betekent dat het niveau van de developer niet zodanig hoog hoeft te zijn dat de developer deze functies zelf moet kunnen schrijven. Dit grote voordeel is tegelijkertijd ook de keerzijde van frameworks. Frameworks kennen zonder dat je de diepgaande kennis van vanilla JavaScript hebt, zal ervoor zorgen dat sommige dingen als magie voor je zullen werken, omdat je eigenlijk geen idee hebt wat er daadwerkelijk gebeurt. Dit kan er ook voor zorgen, dat als je overstapt naar een ander framework, dat de developer als het ware weer op een nulpunt moet beginnen met het leren van de framework, wat ook weer veel tijd en verwarring zal kosten.

### Conclusie
De conclusie die uit deze probleemvraag kan worden gehaald is een mooie, het is namelijk precies de werkwijze waarin CMD'ers worden opgeleid. Namelijk, als je net begint als developer, is het aan te raden om te beginnen met het leren van vanilla JavaScript. Op het moment dat je daar goed en vertrouwd mee bent, kan je een framework oppakken om die met gemak te leren. Dit omdat frameworks op zichzelf vele voordelen bieden die bijna cruciaal zijn in het bedrijfsleven.

### Bronnen
1. Anderson, J. (2021, 5 oktober). What is a JavaScript framework? General Assembly Blog. Geraadpleegd op 5 juli 2022, van https://generalassemb.ly/blog/what-is-a-javascript-framework/
2. Ajibola, A. R. (2020, 19 april). Vanilla JS or Framework? DEV Community. Geraadpleegd op 5 juli 2022, van https://dev.to/ajibolarilwan14/vanilla-js-or-framework-22k4

---
# Helderheid over CSS units
De rede dat dit in mijn ogen een interessant onderwerp is om te bespreken, is omdat ik om me heen nog steeds veel verwarring hoor over de verschillende CSS units die er zijn. Waar mensen het vaak over eens zijn, is het feit dat het goed is om consistent te zijn met het gebruik van units, maar waar de verschillende units dan eigenlijk goed voor zijn is vaak nog een groot mysterie.

Om te kiezen welke units je graag zou willen gebruiken, is het goed om eerst te weten wat de verschillen zijn. Er is namelijk niet één unit die je voor altijd zou willen gebruiken, het ligt er namelijk compleet aan waar je ze voor nodig hebt. Je hebt twee soorten units; absolute units en relative units. 

### Absolute Units
Absolute units hebben dezelfde grootte, ongeacht het parent element of de venstergrootte. Dat betekent dat een eigenschap die is ingesteld met een waarde die een absolute unit heeft, die grootte zal hebben wanneer deze wordt bekeken op een telefoon of op een grotere monitor en alles daartussenin. Het is alleen zo dat er tegenwoordig juist aan responsiveness moet worden gedacht. Daarom zijn deze units vaak niet relevant voor schermen. Ze worden nuttiger wanneer ze worden gebruikt voor print.

**```cm```:** Centimeter; 1cm = 37.8px. 
```css
p {
   font-size: 0.6cm;
}
```

**```mm```:** Millimeter; 1mm = 1/10 van 1cm.
```css
p {
   font-size: 4mm;
}
```

**```q```:** Kwartmillimeter; 1Q = 1/40 van 1cm.
```css
p {
   font-size: 10q;
}
```

**```in```:** Inches; 1in = 2.54cm = 96px.
```css
p {
   font-size: .3in;
}
```

**```pc```:** Picas; 1pc = 1/6 van 1in.
```css
p {
   font-size: 1.2pc;
}
```

**```pt```:** Points; 1pt = 1/72 van 1in.
```css
p {
   font-size: 12pt;
}
```

**```px```:** Pixels; 1px = 1/96 van 1in.
```css
p {
   font-size: 12px;
}
```

### Relative Units
Relative units zijn handig voor het stylen van responsieve websites omdat ze relatief zijn ten opzichte van iets anders, kan zijn de grootte van het font, van de parent of de grootte van de viewport. Ze kunnen wel wat moeilijker zijn dan absolute units om te bepalen welke je wilt gebruiken, dus ik zal wederom de verschillen uitleggen. De lijst met relative units is redelijk groot, dus ik heb ervoor gekozen om in mijn ogen de belangrijkste en meest effectieve op te noemen.

**```%```:** Procent; ten opzichte van de waarde van het parent element.
```css
div > div {
   width: 20%;
}
```

**```em```:** Font size van de parent, in het geval van typografische properties zoals ```font-size```. In het geval van ```width``` en soortgelijke properties, is dit het font size van het element zelf.
```css
div > div {
   font-size: .5em;
   width: 20em;
}
```

**```rem```:** Root em; grootte van het font size van de root element.
```css
div {
   font-size: 2rem;
}
```

**```ch```:** Character; 1 ch is gelijk aan de width van de huidige font’s 0.
```css
div {
   width: 10ch;
}
```

**```vh```:** View height; relatief aan de hoogte van de viewport, 1vh = 1/100 van de hoogte van de viewport.
```css
div {
   height: 100vh;
}
```

**```vw```:** View width; relatief aan de breedte van de viewport, 1vw = 1/100 van de breedte van de viewport.
```css
div {
   width: 50vw;
}
```

**```vmin```:** View minimum; relatief aan de huidige kleinste afmeting van de viewport, 1vmin = 1/100 van de huidige kleinste afmeting van de viewport.
```css
div {
   width: 50vmin;
}
```

**```vmax```:** View maximum; relatief aan de huidige grootste afmeting van de viewport, 1vmax = 1/100 van de huidige grootste afmeting van de viewport.
```css
div {
   width: 50vmax;
}
```

**```ex```:** Relatief aan de hoogte van het font size's huidige "x".
```css
p {
   line-height: 1ex;
}
```

### Conclusie
We kunnen concluderen dat er vele soorten units zijn met vele verschillende functies. Ik ben erachter gekomen dat het helemaal geen kwestie is van alleen maar consistentie in het gebruik van units, maar dat je het op de manieren moet gebruiken waar ze goed voor zijn. 

### Bronnen
1. CSS values and units - Learn web development | MDN. (2022, 15 juni). MDN. Geraadpleegd op 5 juli 2022, van https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Values_and_units
2. Mitchell, J. (2020, 3 september). CSS Units Explained. DigitalOcean Community. Geraadpleegd op 5 juli 2022, van https://www.digitalocean.com/community/tutorials/css-css-units-explained
3. Are you using the right CSS units? (2021, 12 februari). [Video]. YouTube. https://www.youtube.com/watch?v=N5wpD9Ov_To&list=WL&index=6
4. CSS Units: vh, vw, vmin, vmax #css #responsive #design. (2017, 18 februari). [Video]. YouTube. https://www.youtube.com/watch?v=IWFqGsXxJ1E

---
# Fluid typography met CSS clamp
Dit is een interessant onderwerp om te bespreken, het is namelijk denk ik voor iedereen wel bekent dat een website tegenwoordig responsive moet zijn. Er zijn tegenwoordig natuurlijk zo veel verschillende devices, dat je rekening moet houden met al die schermformaten. Hoe we dit als developers gewoonlijk aanpakken, is dat we de waarden van de typografie laten veranderen op specifieke breakpoints. De typografische elementen zullen er zo misschien doorsnee goed uitzien, maar is dat vaak niet zo bij elementen die heel dicht bij die breakpoint zitten. Dan zou een logische oplossing kunnen zijn om meer van die breakpoints te gebruiken om zo het risico te verkleinen dat een device die breakpoint net niet heeft. Het probleem daarvan is dat dit ontzettend veel complexiteit zal opleveren wat de code compleet onoverzichtelijk zal maken. Wat hier wel de beste oplossing voor is, is het niet alleen responsive, maar ook fluid te maken. Bij fluid typography schaalt het font size soepel tussen de minimum- en maximumwaarde, afhankelijk van de breedte van de viewport.

### Oude tactiek fluid typography
De eerste echte CSS implementatie van fluid typography kwam met de introductie van ```calc()``` en viewport units zoals ```vw``` en ```vh```. Je zou kunnen denken, waarom kan je niet alleen de viewport units gebruiken, dat zou het toch ook fluid maken? Dat is ook wel zo, maar de schommelingen in grootte zijn dan zo extreem dat het niet mooi uit komt. Zoals ik al zei, kon dit gedeeltelijk opgelost worden met ```calc()```. In het onderstaande voorbeeld wil ik dat het font size tussen 16px op een 320px-scherm en 22px op een 1000px-scherm gaat. 
```css
html {
  font-size: 16px;
}
@media screen and (min-width: 320px) {
  html {
    font-size: calc(16px + 6 * ((100vw - 320px) / 680));
  }
}
@media screen and (min-width: 1000px) {
  html {
    font-size: 22px;
  }
} 
```
Met dit soort berekeningen wordt de complexiteit dus wel aardig groot als je deze tactiek ook echt voor meerdere elementen wil gaan gebruiken. Ik moet eerlijk bekennen dat dit voor mij in ieder geval wel te complex zou gaan worden.

Een tijdje later kwam er een betere oplossing met de introductie van ```min()``` en ```max()```. In het onderstaande voorbeeld kan je twee waarden opgeven; de één met een absolute unit en de ander met een relative unit. Met het gebruik van ```min()``` zal altijd de kleinste van de twee waarden aan worden gehouden. Zo zet je als het ware een maximum in de vorm van die absolute unit.
```css
html {
  font-size: min(4vw, 22px);
}
```

Hetzelfde kan je doen met ```max()```. Alleen zal in dit geval altijd de grootste van de twee waarden aan worden gehouden. Zo zet je een minimum in de vorm van die absolute unit. In het onderstaande geval zal het font size dus altijd 10vw zijn, maar niet als deze vw kleiner is dan 30px, dan zal de size bij 30px blijven hangen.
```css
html {
  font-size: max(10vw, 30px);
}
```

### Moderne fluid typography
<img width="500" alt="Schermafbeelding 2022-03-08 144013" src="https://user-images.githubusercontent.com/74137185/177539918-d4aaa7a2-5808-485e-9bd3-021ef36753db.png">

Zoals je in de bovenstaande afbeelding kan bekijken, was de reactie op de introductie van CSS ```clamp()``` erg enthousiast. Deze functie heeft drie waarden, een minimumgrens, een voorkeurswaarde en een maximumgrens, en het klemt als het ware de huidige waarde tussen die grenzen. Het is dus een soort combinatie van ```min()``` en ```max()```, met hele duidelijke gebruikskenmerken. In het onderstaande voorbeeld kan je zien hoe ```clamp()``` kan worden gebruikt.
```css
html {
  font-size: clamp(2em, 4vw, 6em);
}
```

Het is ook mogelijk om het font size juist te vergroten in plaats van te verkleinen, op het moment dat de venstergrootte kleiner wordt, in het onderstaande voorbeeld laat ik zien hoe dat kan.
```css
html {
  font-size: clamp(3em, -4vw + 6em, 8.5em);
}
```

### Conclusie
Fluid typography is iets wat een website heel smooth kan laten maken en er is eigenlijk geen excuus om het op dit moment niet te gebruiken. De complexiteit die er eerst nodig was in de vorm van media queries met daarin ingewikkelde berekeningen, is nu niet meer nodig. Door ```clamp()``` te gebruiken kan je met één regel code precies bereiken wat je wil. Ik ga deze functie dan ook actief gebruiken in toekomstige projecten. Ik heb het in dit artikel over fluid typography gehad, maar dat is niet waarbij het stopt met de ```clamp()``` functie. Je kan dit namelijk voor letterlijk elk element gebruiken en na uitgebreid onderzoek gedaan te hebben, is dit naar mijn mening de beste tool om elementen fluid te maken.

### Bronnen
1. Coyier, C. (2020, 19 mei). Simplified Fluid Typography. CSS-Tricks. Geraadpleegd op 6 juli 2022, van https://css-tricks.com/simplified-fluid-typography/
2. min(), max(), and clamp() are CSS magic! (2020, 21 april). [Video]. YouTube. https://www.youtube.com/watch?v=U9VF-4euyRo
3. Modern Fluid Typography Using CSS Clamp. (2022, 17 januari). Smashing Magazine. Geraadpleegd op 6 juli 2022, van https://www.smashingmagazine.com/2022/01/modern-fluid-typography-css-clamp/
4. Yuschick, D. (2021, 21 maart). Fluid Typography with CSS Clamp() is My New Favorite Thing. DEV Community. Geraadpleegd op 6 juli 2022, van https://dev.to/danielyuschick/fluid-typography-with-css-clamp-is-my-new-favorite-thing-4lg3
5. Gill, N. S. (2021, 1 oktober). Undestanding Fluid Typography Best Practices and Benefits. XenonStack. Geraadpleegd op 6 juli 2022, van https://www.xenonstack.com/blog/fluid-typography-css-clamp


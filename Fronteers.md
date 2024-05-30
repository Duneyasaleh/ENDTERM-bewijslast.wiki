Fronteers is opgericht in 2007 en begon aanvankelijk met eenvoudige onderwerpen, maar heeft zich geleidelijk aan ontwikkeld naar meer geavanceerde onderwerpen, bijna zelfs naar backend. Fronteers BE werd in 2010 opgericht.
![image](https://github.com/Duneyasaleh/ENDTERM-bewijslast/assets/54691201/a8bcf1a0-f8e3-4cb9-ba66-02c0a80cf191)


Aankomend evenement: op 12 september zal er een Fronteers NL meetup plaatsvinden in Utrecht. Ze zijn nog op zoek naar sprekers en hosts, zoals fdnd. Alle informatie is te vinden op Fronteers.nl. Cyd Stumpel en Jad Joubran zullen daar ook spreken.

Justus heeft wat uitleg gegeven over fdnd, waarbij benadrukt werd dat het de enige hbo-opleiding Frontend Development in Nederland is, met een tweede opleiding in ontwikkeling. Hij legde ook uit dat studenten bij fdnd werken voor bedrijven. Op 3 juli vindt de expo plaats, dus kom gerust een kijkje nemen. Justus gaf ook verdere uitleg over de activiteiten van fdnd, zoals projecten met andere bedrijven, de betrokkenheid van co-docenten en de inhoud van het programma.

![image](https://github.com/Duneyasaleh/ENDTERM-bewijslast/assets/54691201/5c4bb4d5-69d0-4c3c-865e-0a4e5434fe2d)


Cyd studeerde in 2018 af aan de HVA met de opleiding CMD. Tijdens haar studie liep ze stage bij (Maties?) tegenover Artis, waar ze dagelijks van het uitzicht op de dieren genoot. In 2020 begon ze als freelancer te werken en heeft ze ook vijf maanden bij Lamalama gewerkt. Daarna kreeg ze veel freelance-opdrachten aangeboden. Cyd heeft deelgenomen aan Awwwards en is nu jurylid. In september gaat ze naar Valencia voor dit evenement. Momenteel geeft ze les bij de fdnd-opleiding, samen met voormalige CMD-docenten. Cyd toonde enkele voorbeelden van haar werk en benadrukte dat er veel saaie animaties zijn die verbeterd kunnen worden. Ze besprak ook de Disney-designprincipes en het belang van een styleguide en stelde drie vragen voor tijdens het maken van animaties.

De quote die Cyd heeft gedeeld, vind ik zeer bruikbaar en inspirerend: "Ongeveer 10 (?) miniaturen worden standaard geopend bij het laden van de pagina bovenop de tekst. Bij het klikken op de miniaturen openen ze in een pop-up, waardoor de originele afbeelding verdwijnt. Voeg een knop toe om alle werk te verbergen met één klik om de tekst leesbaarder te maken. Voeg een knop toe om het werk willekeurig te herschikken met één klik."

Deze aanpak biedt een interessante benadering om de presentatie van projecten op een website te verbeteren. Het stelt voor om te beginnen met een kort inleidende tekst zonder afbeeldingen erboven. Vervolgens worden na het laden van de pagina een aantal projecten als gestapelde kaarten op het scherm geworpen, altijd in een willekeurige volgorde. Tijdens het scrollen worden de afbeeldingen vergroot en bij het klikken worden aanvullende afbeeldingen van het project getoond.

Dit voorstel introduceert dynamiek en interactiviteit in de presentatie van de projecten, waardoor bezoekers worden aangemoedigd om verder te verkennen en betrokken te raken bij de inhoud. Het toevoegen van deze functies kan de gebruikerservaring aanzienlijk verbeteren en zorgen voor een memorabele en boeiende interactie met de website.

Door deze suggesties te implementeren, kan de website niet alleen visueel aantrekkelijker worden, maar ook functioneler en gebruiksvriendelijker. Het biedt bezoekers de mogelijkheid om op een intuïtieve en boeiende manier door de projecten te bladeren, waardoor ze een dieper inzicht krijgen in het werk van de maker.

Al met al is dit een innovatieve benadering die de presentatie van projecten naar een hoger niveau kan tillen en een blijvende indruk kan maken op de bezoekers van de website.


Jad zal iets vertellen over de View Transitions API en zijn ervaringen met Web Performance Consulting. Hij werkt veel met JavaScript, TypeScript, HTML en CSS. Hij deelde een interessante ervaring met een AI-bot van een hotel waar hij verbleef. Jad demonstreerde ook het gebruik van de View Transitions API voor het maken van animaties op een website. Hij liet zien hoe je elementen kunt animeren en verschillende scenario's kunt toepassen.

De code die Jad heeft gepresenteerd was bijzonder interessant en biedt een kijkje in geavanceerde technieken voor het verbeteren van webervaringen. Een voorbeeld van zo'n codefragment is:
```js
onLinkNavigate(async (f toPath }) → {
  const transition = document.startViewTransition(() → {
    document.body.innerHTML = content;
  });
  transition.ready.then(() → {
    document.documentElement.animate([
      { clipPath: `circle(0 at ${x}px ${y}px)` },
      { clipPath: `circle(${endRadius}px at ${x}px ${y}px)` }
    ], {
      duration: 350,
      easing: "ease-in",
      pseudoElement: "::view-transition-new(root)"
    });
  });
} 
```

Deze code laat zien hoe je een soepele overgang kunt creëren bij het navigeren tussen pagina's op een website. Wanneer een link wordt aangeklikt, begint de transitie naar de nieuwe pagina. De oude inhoud wordt vervangen door de nieuwe inhoud (content), terwijl een overgangselement (transition) wordt geactiveerd. Zodra de overgang gereed is (ready), wordt een animatie toegepast op het hoofdelement van de documentstructuur (document.documentElement). Deze animatie verandert geleidelijk de clipPath eigenschap van het element, waardoor een visuele overgangseffect ontstaat van een kleine cirkel naar een grotere cirkel op het scherm.

Door het gebruik van geavanceerde JavaScript-animatietechnieken en CSS-clipPath eigenschappen, kan deze code bijdragen aan het verbeteren van de gebruikerservaring op een website. Het biedt een vloeiende en elegante manier om van de ene pagina naar de andere te navigeren, wat de algehele bruikbaarheid en aantrekkelijkheid van de website ten goede komt.

Het begrijpen en toepassen van dergelijke codefragmenten stelt ontwikkelaars in staat om interactieve en boeiende webervaringen te creëren die de verwachtingen van gebruikers overtreffen. Het is een illustratie van de voortdurende evolutie en innovatie binnen de webontwikkelingsgemeenschap.

Al met al waren het informatieve en boeiende presentaties die veel inzicht gaven in verschillende aspecten van webontwikkeling.

![image](https://github.com/Duneyasaleh/ENDTERM-bewijslast/assets/54691201/9622468e-b09f-43f0-b7da-62812be1d961)

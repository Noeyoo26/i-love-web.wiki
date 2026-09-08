## Voor de workshop CSS grid heb ik het volgende geleerd! 

* Grid Container & Items: Je maakt van een HTML-element een grid door display: grid; toe te passen. Alle directe kinderen van dat element worden automatisch 'grid items'.

* Rasters bouwen: Met eigenschappen zoals grid-template-columns en grid-template-rows definieer je de structuur (bijvoorbeeld 3 gelijke kolommen en 2 rijen). 

* Elementen positioneren: Je kunt losse elementen precies toewijzen aan specifieke vakken, ze over meerdere kolommen/rijen laten strekken (span), of de volgorde veranderen zonder de HTML aan te passen.

* Flexibele maten: CSS Grid introduceert de fr-eenheid (fractional unit), waarmee je de beschikbare ruimte eenvoudig verdeelt (bijvoorbeeld 1fr 2fr voor een 1:2 verhouding).

**grid-area: row-start / column-start / row-end / column-end;**
Wat doet grid-area: 2 / 3 / 5 / 6; precies

**1. De Basis (Container & Items)**

.container {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr; /* Kolommen instellen */
  grid-template-rows: 100px auto;    /* Rijen instellen */
  gap: 10px;                         /* Ruimte tussen de vakken */
}

**2. Kolommen en Rijen Maken (grid-template)**

/* Maakt 3 gelijke kolommen */
grid-template-columns: repeat(3, 1fr);

/* Eerste kolom 50px, middelste neemt alle overige ruimte, laatste 50px */
grid-template-columns: 50px 1fr 50px;

**3. Snelkoppeling: Rijen en Kolommen in één keer (grid-template)**
/* Maakt 2 rijen (60% en de rest) en 2 kolommen (200px en de rest) */
grid-template: 60% 1fr / 200px 1fr;

**4. Elementen Positioneren (Lijnen & Span)**
/* Begint op kolomlijn 2 en eindigt op lijn 6 */
grid-column: 2 / 6;

/* Begint op lijn 2 en spant over 4 kolommen */
grid-column: 2 / span 4;

Ik heb deze website gebruikt om meer te leren en de grits te begrijpen. 
https://cssgridgarden.com

CSS challenge Grid
https://github.com/fdnd-task/css-challenges/blob/main/docs/challenge_grid.md



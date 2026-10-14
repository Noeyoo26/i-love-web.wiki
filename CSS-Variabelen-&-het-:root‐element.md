**CSS-variabelen (ook wel custom properties genoemd) zijn een krachtige manier om herbruikbare waarden (zoals kleuren, fonts of afmetingen) op één centrale plek vast te leggen.**

* Wat is het `:root-element`?
Het :root pseudo-class element verwijst naar het allerhoogste niveau van je HTML-document (het `<html>`-element). Alles op je pagina zit hier binnen. Dit is de ideale plek om globale instellingen te bewaren.

**Hoe pas je het toe?**
1. Definiëren: Je maakt variabelen aan binnen `:root`. De naam begint altijd met twee streepjes `(--)`.

```css
:root {
    --color-primary: #a38c75;
    --color-background-card: #ffffff;
    --color-text-dark: #5c4033;
}
```
2. Gebruiken: Op de plekken in je CSS waar je de kleur nodig hebt, roep je de variabele aan met de functie `var()`.

```css
.tab.active {
    background-color: var(--color-primary);
    color: var(--color-background-card);
}
```

***

**De grote voordelen:**
* Centrale aanpassing (Maintenance): Als je na een tijdje besluit om je hoofdkleur te veranderen, hoef je dit niet op 20 verschillende plekken in je code te zoeken en te vervangen. Je past het één keer aan bij :root en de hele website werkt direct bij.
* Leesbaarheid: Het is voor jou (en medestudenten) veel duidelijker om --color-primary te lezen dan te moeten raden waar een vage hex-code zoals #a38c75 voor staat.
* Toekomstbestendig: Het vormt de basis voor geavanceerde technieken, zoals het makkelijk wisselen tussen een Light Mode en een Dark Mode.
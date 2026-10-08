## Leermoment: Flexbox & HTML-nesting in een navigatiebalk
Wat was het probleem?

De CSS-regel `flex-direction: column;` werkte niet om de iconen boven de tekst te zetten. De iconen en tekst bleven koppig naast elkaar staan.

* Wat deed ik fout? (De oorzaak)

In je HTML stond de `<span class="nav-text">` per ongeluk binnen de sluiting van de `<span class="nav-icon">`.

* Foutieve structuur: HTML

`<span class="nav-icon">`
    `<img src="...">`
    `<span>Tekst</span> <!-- Zat er ín! -->`
`</span>`

Waarom dit misgaat: `flex-direction: column` werkt alleen op de directe kinderen van een flex-container (in dit geval de `.nav-item`). Omdat de tekst verstopt zat ín de nav-icon container, zag de browser het icoon en de tekst niet als twee losse elementen onder elkaar, maar werd de hele handel door elkaar geduwd.

* Wat is de juiste aanpak?

Zorg dat elementen die je onder elkaar wilt zetten (een icoon-container en een tekst-container) broertjes van elkaar zijn, dus allebei een direct kind van de hoofdlink (`.nav-item`):

* Goede structuur: HTML

<`a class="nav-item">`
    `<span class="nav-icon"><img src="..."></span> <!-- Kind 1 -->`
    `<span class="nav-text">Tekst</span>           <!-- Kind 2 -->`
`</a>`

Wil je dat Flexbox elementen netjes rangschikt? Controleer dan altijd als eerste je HTML-nesting: staan de elementen die je wilt verplaatsen wel op hetzelfde niveau (als directe kinderen van de flex-container)?

BRON: https://github.com/fdnd-task/css-challenges/blob/main/docs/challenge_flexbox.md
      https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/flex
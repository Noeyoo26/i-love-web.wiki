**Bij het bouwen van een website is het belangrijk om niet zomaar losse doosjes te gebruiken, maar te kiezen voor semantische HTML (elementen die betekenis vertellen aan de browser en schermlezers).**

De `<div class="...">` (Division):
* **Wat het is**: Een neutraal blok-element zonder enige inhoudelijke betekenis.
* **Wanneer gebruiken**: Als je een visuele container nodig hebt puur voor layout-doeleinden (zoals het groeperen van elementen om ze te     positioneren met CSS Flexbox of Grid).
* **Metafoor**: Een lege verhuisdoos. Je stopt er spullen in zodat je ze makkelijk kunt optillen en verplaatsen, maar op de doos zelf staat geen etiket dat vertelt wat erin zit. Te veel `<div>-tjes` gebruiken wordt ook wel div-soup genoemd; dit maakt code minder toegankelijk voor bijvoorbeeld blinde gebruikers met een schermlezer.

De `<ul>` (Unordered List) en `<li>` (List Item):
* **Wat het is:** Een gestructureerde opsomming. De `<ul> `is de container van de lijst en de `<li> `is elk individueel item daarbinnen.
**Wanneer gebruiken:** Altijd wanneer items logischerwijs bij elkaar horen als een lijstje. Denk aan een menu met navigatielinks, een rij tabs, of een lijstje met productkenmerken.
**Metafoor:** Een boodschappenbriefje. De `<ul>` is het hele briefje en elke `<li>` is één los regelke met een product.
* **Waarom het beter is:** Browsers en hulpmiddelen (zoals screenreaders) herkennen direct dat dit een lijst is en kunnen vertellen: "Lijst met 4 opties". Ook kun je dit in CSS heel mooi stylen (bijv. de standaard puntjes weghalen met `list-style:` none;).
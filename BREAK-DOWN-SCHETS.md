# Vandaag hebben we een breakdown schets gemaakt van de HvA website
dit heb ik geleerd daaruit :) 

### ## Inhoudelijke blokken (Nesting & Grid):
<nav> voor de hoofdmenubalk.
<section> of <article> voor de verschillende themablokken (zoals 'Kies je opleiding', nieuwsberichten of evenementen).
<form> met <input>-elementen voor de zoekfunctie.
<ul> en <li> voor de lijstjes met links.

### ## Structurele containers:
<header> voor de bovennavigatie, zoekbalk en het HvA-logo.
<main> als grote wrapper voor alle unieke inhoud van de pagina.
<footer> voor de contactgegevens, handige links en de secundaire navigatie onderaan.

## 1. Het nut
Direct overzicht: Je zet de visuele lay-out meteen om naar een logische HTML-structuur (zoals <header>, <main>, <section> en <footer>).
Slimmer coderen: Je ziet vooraf welke elementen wrappers/containers nodig hebben en hoe de hiërarchie (parent-child) in elkaar zit.
Minder herstelwerk: Je voorkomt dat je tijdens het bouwen vastloopt in de CSS-lay-out (zoals Flexbox of Grid).

## 2. Waar je op let
Blokstructuur: Teken strakke kaders rondom contentblokken om HTML-elementen (divs, artikelen, knoppen) te markeren.
HTML-labels: Noteer de beoogde HTML-tags direct bij de vakken (bijv. <nav>, <aside>, <img>).
Hiërarchie: Laat duidelijk zien welke elementen binnen andere elementen vallen (nesting).
Grid & Flexbox logica: Geef aan welke rij- of kolominrichting een container krijgt.

BRON> https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements


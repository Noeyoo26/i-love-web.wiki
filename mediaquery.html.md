# Media Queries

Met CSS kun je regels schrijven waarmee de browser de website anders toont op verschillende formaten. Dit kan zowel in de breedte als de hoogte zijn, of bijv. portrait en landscape mode. Dit doen we met “Media Queries"

body {
    background: pink;

    @media (min-width: 30em) {
        background: yellow;
    }
}


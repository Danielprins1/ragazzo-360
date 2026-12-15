# Ragazzo 360°

Interactieve mock-up van een pizzadoos met afneembaar deksel. Sleep om te draaien, kies een aanzicht of bekijk een stapel van vijf dozen.

## Lokaal bekijken

Voer `python3 -m http.server 8000` uit in de projectmap en open http://localhost:8000. Er zijn geen externe afhankelijkheden.

## Ontwerp

- `deksel.webp` bevat de bovenkant. Gebruik **Deksel** om deze te tonen of te verbergen.
- **Mono packaging** vervangt de QR-code door een voorbeeldetiket. De ingrediënten zijn fictief en moeten vóór productie worden vervangen.

- `naam.webp` bevat de voor- en achterkant.
- `tafel.webp` bevat de zijkanten.
- `pizza.webp` bevat de illustratie op de binnenbodem.
- `index.html` bevat de bediening en de 3D-weergave. De QR-code op de buitenbodem verwijst naar https://holymoly.pizza en is vastgelegd in de matrix `qrRows`.

De verhoudingen zijn gebaseerd op de aangeleverde ontwerpen.

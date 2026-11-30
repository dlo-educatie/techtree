# Tech Tree — Leertrajecten

Een interactieve tech tree voor in de browser waarmee studenten zien hoe leertrajecten, leeruitkomsten en producten (bewijzen) samenhangen.

## Gebruiken

Open `index.html` in een browser (dubbelklikken is genoeg). Er zijn geen installatie of dependencies nodig.

- **Klik op een element**: het licht op, alle direct verbonden elementen openen zich en rechts verschijnt een informatiepaneel met beschrijving en klikbare links naar verbonden elementen.
- **Toon alles / Herstel**: de hele boom tonen of terug naar de beginstand.
- **Zoomen en bewegen**: scrollen om te zoomen, slepen om te pannen, dubbelklik op lege ruimte om de zoom te resetten.

## Betekenis van de knooppunten

| Type | Uiterlijk | Betekenis |
|---|---|---|
| Leertraject | paars | Het traject waar een student aan werkt |
| Leeruitkomst | blauw | De leeruitkomst (LU) waar producten naartoe werken |
| Ondersteunend product | klein, gestippeld | Niet verplicht; staat tussen de leeruitkomst en de verplichte bewijzen en draagt bij aan de ontwikkeling richting een verplicht product |
| Verplicht bewijs | goud, groot | Verplicht product/bewijs |

De boom leest van links naar rechts: leertraject → leeruitkomst → ondersteunende producten → verplichte bewijzen.

## Aanpassen

Alle inhoud staat bovenin het `<script>`-blok van `index.html` in de lijst `NODES`. Per element:

```js
{
  id: "uniek-id",
  type: "traject" | "lu" | "bewijs" | "ondersteunend",
  verplicht: true,          // alleen voor bewijzen
  parents: ["id-van-bovenliggend-element"],
  label: "Titel",
  icon: "📋",
  desc: "Beschrijving die in het informatiepaneel verschijnt",
}
```

Een element toevoegen is een nieuw object in de lijst; verbindingen maak je met `parents`. Een element met meerdere `parents` (zoals de Pitch) verschijnt op één plek in de boom maar is met beide verbonden. De kolom wordt bepaald door de `parents`: een knooppunt komt altijd één kolom rechts van zijn diepstliggende parent.

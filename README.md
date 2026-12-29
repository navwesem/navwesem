# Studio JIKI

Open `index.html` in je browser. Er is geen installatie nodig. De styling staat in `styles.css`.

## Beeld

Het logo staat in `images/IMG_0589.PNG`.

## Projecten en carrousel

De projectlijst in `index.html` bevat dertien projecten. Het eerste project gebruikt `images/lingerie_moodboard.jpg` en `images/IMG_0455.jpg` (de web-vriendelijke versie van `IMG_0455.PNG`). Elk project heeft een `title`, `category`, `image`, `alt` en een lijst met `slides`. Een slide bevat een `image`, `kicker`, `title` en `text`.

Voeg een project toe door een object in deze lijst te kopiëren en je eigen beelden en teksten in te vullen. De chaotische posities en beweging worden automatisch willekeurig bepaald. Je kunt optioneel een eigen `layout`-object toevoegen.

## Gedrag

- De collage heeft een witte achtergrond en losse close-ups.
- Scrollen verandert de posities, schalen, transparantie en diepte van de beelden.
- Elk beeld heeft een eigen willekeurige basis en beweging.
- Het moodboard gebruikt `object-fit: contain` en blijft dus volledig zichtbaar.
- De collage wordt tijdens het scrollen oneindig verlengd.
- Tik of klik op een project voor de grote focusweergave en carrousel.

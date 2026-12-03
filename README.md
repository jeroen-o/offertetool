# Offertetool eBlinqx

Offertegenerator in Blinqx-huisstijl voor eBlinqx-voorstellen. Eén standalone HTML-bestand (`index.html`), zonder build-step en zonder externe API's.

- Invoer: kantoor, datum, looptijd, medewerkers (naam, functie, gebruikerstype, groep), pakket en tarieven, add-ons, actie, staffelkorting en modules uit de productbrochure 2026.
- Medewerkers plakken vanuit Excel: naam ⇥ functie ⇥ gebruikerstype ⇥ groep.
- Uitvoer: live voorbeeld, afdrukken/PDF (via `window.open`), download als los HTML-bestand, opslaan/openen als `.json`.
- Bedragen zonder prijs verschijnen als "op aanvraag". Alle bedragen excl. btw.
- Home-scherm: nieuwe offerte, offerte openen, kantoorgegevens laden (.json), brochures uploaden, voorbeeld.
- Kantoorgegevens (kantoor, contactpersonen, medewerkers) apart opslaan als `.json` voor hergebruik.
- Brochures: links en geüploade PDF's/afbeeldingen als downloadbare bijlage in de offerte; standaard de link naar de productbrochure 2026.
- Print: eigen A4-opmaak met volle coverpagina.
- Geen localStorage: gegevens blijven alleen in de pagina tot je ze opslaat als `.json`.

Online: https://jeroen-o.github.io/offertetool/

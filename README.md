# Offertetool eBlinqx

Offertegenerator in Blinqx-huisstijl voor eBlinqx-voorstellen. Eén standalone HTML-bestand (`index.html`), zonder build-step en zonder externe API's.

- Invoer: kantoor, datum, looptijd, medewerkers (naam, functie, gebruikerstype, groep), pakket en tarieven, add-ons, actie, staffelkorting en modules uit de productbrochure 2026.
- Medewerkers plakken vanuit Excel: naam ⇥ functie ⇥ gebruikerstype ⇥ groep.
- Uitvoer: live voorbeeld, afdrukken/PDF (via `window.open`), download als los HTML-bestand, opslaan/openen als `.json`.
- Bedragen zonder prijs verschijnen als "op aanvraag". Alle bedragen excl. btw.
- Geen localStorage: gegevens blijven alleen in de pagina tot je ze opslaat als `.json`.

Online: https://jeroen-o.github.io/offertetool/

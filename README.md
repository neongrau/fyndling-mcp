# fyndling-mcp

[![neongrau/fyndling-mcp MCP server](https://glama.ai/mcp/servers/neongrau/fyndling-mcp/badges/score.svg)](https://glama.ai/mcp/servers/neongrau/fyndling-mcp) [![mcptry](https://mcptry.com/badge/io.github.neongrau/fyndling-mcp)](https://mcptry.com/servers/io.github.neongrau/fyndling-mcp)

Built for **medieval market fans, reenactors, and living-history enthusiasts** — and the AI assistants that help them plan. Fyndling MCP gives AI clients direct access to two niche European datasets:

- **Medieval events** — query 8,900+ markets, concerts, castle experiences, living-history events, and renaissance faires across 27 countries in Europe and North America, by **location + radius + date range** (updated weekly)
- **Permanent POIs** — 1,900+ meaderies, mead producers, castles, and medieval restaurants, also searchable by geo-radius
- **Historical recipes** — 13,400+ recipes from **one hundred and twelve sources** (cookbooks, cellar books, bee-keeping treatises, two pharmacopoeias, a travel account, a herbal, a dietetics handbook, a natural history of insects, an economic and a commercial dictionary) spanning c. 1300–1742, with modern German adaptations, structured ingredient lists, original manuscript transcripts, and a controlled tag vocabulary for dish-type, diet, and social-class filtering

→ **[fyndling.de](https://fyndling.de)** — the web app behind this data

**Endpoint:** `https://fyndling.de/mcp`  
**Transport:** Streamable HTTP (MCP spec 2025-03-26)  
**Auth:** none  
**Rate limit:** 60 requests / minute  

---

## Quickstart

Add to your MCP client config (e.g. Claude Desktop `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "fyndling": {
      "url": "https://fyndling.de/mcp"
    }
  }
}
```

---

## Tools

### Events & Locations

All list tools (`find_events_near`, `list_events`, `find_pois_near`, `search_recipes`) return the same envelope: `total` (all matches), `count`, `offset`, `sort`, `has_more`, `next_offset`, plus the array (`events`, `pois`, `recipes`). Page with `offset`. Orders always tie-break on `id`, so pages never skip or repeat. Errors (unknown id, invalid input) are real MCP errors (`isError`), never normal results.

**Event schema** (fixed; same fields for every source): `id`, `name`, `date_from`, `date_to` (null = single day), `ort`, `plz`, `country`, `lat`, `lon`, `geo_precision`, `venue`, `category`, `categories[]`, `flags[]`, `cancelled`, `source_url`, `fyndling_url`, `description` (excerpt in lists), `extra{}` (source-specific raw fields); optional `band`, `organizers[]`, `duplicate_ids[]`. Searches around a point add `distance_km` and `distance_approximate`.

- `category` is the stored category (`market`, `concert`, `burg_event`, `renfaire`); `categories[]` adds flag-based memberships such as `living_history`. Filters (`category`, `types`) test `categories[]`, so response and filter never disagree.
- `flags[]` includes `living_history`, `beerenweine`, `free_admission`, `sold_out` and the derived `party` (dance and party nights such as "Bal Renaissance", classified as `market`).
- `geo_precision` is **derived, not verified**: `venue`, `address`, `plz` or `city`. Coordinates shared by many venues (e.g. one point per city) count as `city`. Imprecise events are shown and marked (`distance_approximate`) but sorted as if up to 5 km (`plz`) or 10 km (`city`) farther away, so they never crowd out precise results.
- Placeholder texts from scraping are returned as `null`.

#### `find_events_near`

Find medieval events near a geographic coordinate, sorted by effective distance, then date, then id.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `lat` | number | ✓ | Latitude, -90 to 90 |
| `lon` | number | ✓ | Longitude, -180 to 180 |
| `radius_km` | number | — | Search radius in km (default 50, max 500) |
| `date_from` | string | — | `YYYY-MM-DD`, a real calendar date. **Default: today (Europe/Berlin)** |
| `date_to` | string | — | `YYYY-MM-DD`, not before `date_from` |
| `types` | array | — | `market`, `concert`, `burg_event`, `renfaire`, `living_history` |
| `limit` / `offset` | integer | — | Page size (default 20, max 100) / skip |
| `include_cancelled` | boolean | — | Default `false`. Cancelled = DB flag or "abgesagt" in name/description |
| `dedupe` | boolean | — | Default `true`: hide display duplicates (same category, normalised name, date and place); the kept entry lists `duplicate_ids`. IDs and scraper keys are untouched |

The date filter tests **overlap**: a multi-day event that started before `date_from` and still runs is found. Recurring markets are one entry showing the next date. The response echoes `effective_date_from` and `effective_date_to`. Invalid input (lat 95, `"morgen"`, reversed range) is a validation error.

**Example — markets within 80 km of Vienna this summer:**
```json
{
  "lat": 48.2082, "lon": 16.3738,
  "radius_km": 80,
  "date_from": "2026-06-01", "date_to": "2026-08-31",
  "types": ["market"]
}
```

---

#### `list_events`

List events filtered by category, country, and/or date range, ordered by start date, then id.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `category` | string | — | `market`, `concert`, `burg_event`, `renfaire`, `living_history` |
| `country` | string | — | ISO 3166-1 alpha-2 code (e.g. `DE`, `AT`, `FR`, `PL`) |
| `date_from` / `date_to` | string | — | `YYYY-MM-DD`; `date_from` defaults to today (Europe/Berlin) |
| `limit` / `offset` | integer | — | Page size (default 20, max 100) / skip |
| `include_cancelled`, `dedupe` | boolean | — | As in `find_events_near` |

---

#### `get_event`

Full details for one event (also accepts POI ids): complete description, `organizers`, `other_dates` (same series nearby), `nearby_events` and `nearby_pois` (up to 5 each within 25 km, upcoming only). An unknown or deleted id is an MCP error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | ✓ | Event ID (16-char hex, e.g. `a1b2c3d4e5f6a7b8`) |

---

#### `find_pois_near`

Find permanent medieval-themed locations, sorted by effective distance, then id.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `lat` / `lon` | number | ✓ | Coordinates (validated like above) |
| `radius_km` | number | — | Default 100, max 1000 |
| `poi_type` | string | — | `meadery` (mead producer; `metkellerei` and `metkellereien` are accepted aliases), `burg` (castle), `ma_gastronomie` (medieval restaurant; the country is a separate field). Output `poi_type` is always canonical and equals the filter value |
| `limit` / `offset` | integer | — | Page size (default 20, max 100) / skip |

**POI schema:** `id`, `name`, `poi_type`, `ort`, `plz`, `country`, `state`, `address`, `lat`, `lon`, `geo_precision`, `website`, `website_ok` (`true`/`false` = last link check, `null` = unknown), `collected_at`, `distance_km`, `distance_approximate`, `fyndling_url`, `extra{}` (e.g. `zustand`/`slug` for castles). No event fields.

---

### Historical Recipes

#### `list_recipe_sources`

List all available cookbooks with metadata (year, language, region, recipe count) and the full course taxonomy (atomic values + aliases).

No parameters.

**Sources** (112 active sources, ordered by date):

| Key | Title | Year | Language | Recipes |
|---|---|---|---|---|
| `harpestreng` | Kogebog (Harpestreng-Handschrift NKS 66) | ~1300 | Old Danish | 25 |
| `viandier` | Le Viandier de Taillevent | ~1300 | Old French | 55 |
| `buch-guter-speise` | Das Buch von guter Speise | ~1350 | Middle High German | 101 |
| `uab_tractatus` | Miscellany with the Tractatus de Magnete (Birmingham, Alabama, UAB Reynolds-Finley Historical Library, fol. 20r: mead and mede eglyn) | ~1350 | Middle English (England) | 2 |
| `corema_n2` | Nürnberg, Germanisches Nationalmuseum, Hs 3227a | ~1389 | Middle High German (East Central German) | 15 |
| `anonimo_toscano` | Anonimo Toscano (Libro della cocina) | ~1390 | Tuscan Volgare | 40 |
| `form-of-cury` | The Forme of Cury | ~1390 | Middle English | 192 |
| `menagier` | Ménagier de Paris | 1393 | Old French | 378 |
| `corema_sb1` | Salzburger Arztbuch (Salzburg, University Library, M I 89) | ~1400 | Early New High German (Bavarian) | 7 |
| `wellcome_ms550` | Wellcome Collection MS.550, fol. 104r–107v (de potibus: drinks) | ~1410 | Medieval Latin (England) | 14 |
| `corema_ste1` | Sterzinger Miszellaneen-Handschrift (Sterzing, Stadtarchiv, Bl. 46v) | ~1410 | Early New High German (Bavarian) | 2 |
| `corema_b5` | Arzneibuch des Johannes Offenbach (Berlin, Staatsbibliothek, Ms. germ. oct. 477, fol. 46v–47v) | 1424–1427 | Early New High German (Rhine-Franconian) | 6 |
| `corema_sb2` | Salzburger Kochbuch (Salzburg, University Library, M I 128) | ~1430 | Early New High German (Bavarian) | 67 |
| `corema_sb3` | Salzburger Speisenlehre nach Anthimus (Salzburg, St. Peter Abbey Library, Cod. a VI 10) | ~1430 | Early New High German (Bavarian) | 64 |
| `corema_wo2` | Elsässisches Hausbuch (Wolfenbüttel, Herzog August Library, Cod. Guelf. 16.17 Aug. 4°) | ~1430 | Early New High German (Alemannic, Alsatian) | 80 |
| `bockenheim` | Registrum Coquine (Johannes von Bockenheim) | ~1433 | Medieval Latin | 70 |
| `muenchner_cgm811` | Münchner Handschrift Cgm 811 | ~1440 | Early New High German (Swabian–Bavarian) | 4 |
| `corema_br1` | Brixner Kochrezepte (Brixen/Bressanone, Seminary Library, Cod. I 5) | ~1440 | Early New High German (Bavarian) | 43 |
| `corema_er1` | Heilsbronner Kochrezepte (Erlangen, University Library, MS 457) | 1439–1443 | Early New High German (Franconia, Heilsbronn) | 54 |
| `corema_ka2` | Haus- und Arzneibuch (Karlsruhe, Cod. Donaueschingen 793) | ~1445 | Early New High German (Bavarian, lower Inn valley) | 56 |
| `rheinfraenkisches_kochbuch` | Rheinfränkisches Kochbuch | ~1445 | Rhine-Franconian (Middle High German) | 76 |
| `corema_ka1` | Reichenauer Kochbuch (Karlsruhe, Cod. Aug. pap. 125) | 15th c. | Early New High German (Alemannic) | 104 |
| `hausbuch-donaueschingen-792` | Haus- und Arzneibuch im Codex Donaueschingen 792 | ~1450 | Early New High German (Alemannic, Lake Constance region) | 2 |
| `corema_b4` | Berlin, Staatsbibliothek, Ms. germ. qu. 1187 | ~1450 | Early New High German (Bavarian) | 269 |
| `corema_w1` | Vienna, Austrian National Library, Cod. 2897 | ~1450 | Early New High German (Bavarian-Austrian) | 269 |
| `corema_er2` | Erlanger Kochbuch (Erlangen, University Library, MS.B 37) | 15th c. | Early New High German (Bavarian, probably Nuremberg) | 178 |
| `corema_mi1` | Michaelbeurer Kochbuch (Michaelbeuern, Stiftsbibliothek, Man. cart. 81) | ~1450 | Early New High German (Bavarian, Salzburg/Bavaria?) | 12 |
| `corema_m8` | München, Bayerische Staatsbibliothek, Cgm 4206 | ~1450 | Early New High German (Upper Saxon, Dresden) | 3 |
| `meister_eberhard` | Kochbuch Meister Eberhards | ~1450 | Early New High German (Bavarian) | 23 |
| `wellcome_msl136` | Wellcome Collection MS.MSL.136, ff. 21v–22v and 89v (honey drinks: mede eglyn, claret or pyment, ydromell) | ~1450 | Middle English (England) | 4 |
| `crecelius_kraeuterbier` | Middle Low German herb-beer recipes (ed. Crecelius, Jahrbuch des Vereins für niederdeutsche Sprachforschung 4) | ~1450 | Middle Low German | 13 |
| `tegernsee` | Tegernseer Speisenbuch | 1453–1534 | Early New High German (Bavarian) | 51 |
| `meister_hans` | Kochbuch des Meisters Hans (UB Basel, A.N.V. 12) | ~1460 | Early New High German (Alemannic–Swabian) | 289 |
| `muenchner_clm15632` | Klosterkochbuch Rott am Inn (Clm 15632) | 1458/1464 | Early New High German (Bavarian) | 55 |
| `sbm33` | Salzburg, UB, Cod. M III 3 („Speyerer Kompendium“): Lautertränke und Bierbrauen | ~1460 | Early New High German (Rhine-Franconian, Speyer) | 13 |
| `martino` | Libro de Arte Coquinaria | ~1465 | Early Italian | 268 |
| `koenigsberger_kochbuch` | Königsberger Kochbuch (Deutschordensarchiv) | 15th c. | Early New High German (Bavarian / East-Central) | 34 |
| `corema_h2` | Heidelberger Kochbuch (Heidelberg, University Library, Cod. Pal. germ. 551) | ~1450–1470 | Early New High German (Bavarian with Central German features) | 103 |
| `muenchner_cgm384` | Münchner Handschrift Cgm 384 | ~1470 | Early New High German (Alemannic) | 83 |
| `corema_k1` | Kölner Küchenmeisterei (Historisches Archiv der Stadt Köln, Best. 7004, 27) | 15th–16th c. (disputed) | Early New High German (Ripuarian/West-Central German) | 182 |
| `edelike_spijse` | Von guten und edlen Speisen (Wel ende edelike spijse) | ~1475 | Middle Dutch | 62 |
| `corema_hi1` | Hildesheimer Arzneibuch (Hildesheim, Cathedral Library, Hs. 750, fol. 124v–125r) | last third of the 15th c. | Middle Low German | 9 |
| `muenchner_cgm467` | Hausbuch aus Dietramszell (Cgm 467) | ~1477 | Early New High German (Bavarian) | 3 |
| `mondseer_kochbuch` | Mondseer Kochbuch (Graz, UB Ms. 1609) | ~1480 | Early New High German (Bavarian–Austrian) | 268 |
| `muenchner_cgm725` | Münchner Handschrift Cgm 725 | late 15th c. | Early New High German (Bavarian) | 22 |
| `corema_so1` | Solothurner Küchenmeisterei (Zentralbibliothek Solothurn, Cod. S 490) | ~1487 | Early New High German (Alemannic) | 152 |
| `corema_ka3` | Günterstaler Notizenbuch (Karlsruhe, Generallandesarchiv, 65 Nr. 247, ff. 11r–14v) | 1464–1487 | Early New High German (Alemannic) | 30 |
| `corema_n1` | Alemannisches Büchlein von guter Speise | 1492–1494 | Early New High German (Swabian) | 26 |
| `aschaneus` | Swedish mead and travel notes (Aschaneus manuscript, Stockholm KB F b 3; Uppsala C 213) | ~1500 | Late Old Swedish | 9 |
| `weinbuch-donaueschingen` | Weinbuch im Codex Donaueschingen | ~1500 | Early New High German (South Rhine-Franconian) | 28 |
| `muenchner_cgm349` | Münchner Handschrift Cgm 349 | 16th c. (addendum) | Early New High German (Bavarian) | 4 |
| `muenchner_cgm5919` | Regensburger Kochbuch (Cgm 5919) | ~1505 | Early New High German (Bavarian) | 104 |
| `severin` | Kuchařství (Böhmisches Kochbuch) | 1535 | Early Czech | 147 |
| `concordie_barcinonensium` | Concordie pharmacopolarum Barcinonensium, fol. XLVIIv: two honey waters after Pseudo-Mesue | 1535 | Apothecaries' Latin (Barcelona) | 2 |
| `corema_wo10` | Wolfenbüttel, Herzog-August-Bibliothek, Cod. Guelf. 42.3-5. Aug. 4° | 1543 | Early New High German | 116 |
| `philippine_welser` | Das Kochbuch der Philippine Welser | 1543 | Early New High German (East Swabian/Augsburg, Tyrolean-Bavarian additions) | 242 |
| `staindl` | Ein künstlichs vnd nutzlichs Kochbuch (Balthasar Staindl) | 1545 | Early New High German (Swabian/Augsburg) | 294 |
| `cpg293` | Cookery Book, Nuremberg (?) (Heidelberg UB, Cod. Pal. germ. 293) | ~1550 | Early New High German (East Franconian) | 372 |
| `sabina_welserin` | Das Kochbuch der Sabina Welserin | 1553 | Early New High German (East Swabian/Augsburg) | 206 |
| `stenglerin` | Kochbuch der Maria Stenglerin | 1554 | Early New High German (Swabian/Augsburg) | 145 |
| `olaus` | Historia de gentibus septentrionalibus, Book XIII: bread, mead, beer (Olaus Magnus) | 1555 | Humanist Latin (Rome; subject Scandinavia, Poland, Lithuania) | 13 |
| `churer_kochbuch` | Churer Kochbuch (Chur, Staatsarchiv Graubünden, NH.2) | 1559–17th c. | Early New High German (Bavarian-Tyrolean core, later Alemannic hands in Chur) | 523 |
| `ryff` | Confect oder Latwergen büchlin (Walther Hermann Ryff) | 1562 | Early New High German (Strasbourg) | 50 |
| `cpg555` | Kochbuch aus Schwaben (Heidelberg UB, Cod. Pal. germ. 555) | 1565 | Early New High German (Swabian) | 795 |
| `wirsung` | Artzney Buch (Christoph Wirsung), mead and honey drinks | 1568 | Early New High German (Heidelberg) | 5 |
| `muenchner_cgm4128` | Meißnisches Küchenbuch (Munich, BSB Cgm 4128) | 1571 | Early New High German (Upper Saxon, Meissen) | 134 |
| `koch_kellermeisterei` | Koch und Kellermeisterei | 1574 | Early New High German | 110 |
| `rasch` | Weinbuch (Johann Rasch) | ~1580 | Early New High German (Bavarian-Austrian, Vienna/Munich) | 147 |
| `rumpolt` | Ein new Kochbuch (Marx Rumpolt) | 1581 | Early New High German (Frankfurt/Mainz) | 2028 |
| `cogan` | The Haven of Health: hippocras, mead, metheglin, braggot, buttered beer, aqua vitae and other distilled waters, plus herb ales, almond milk, sauces and preserves (Thomas Cogan) | 1584 | Early Modern English (London) | 45 |
| `dresden_b204` | Dresden Cookbook (Dresden, SLUB Mscr.Dresd.B.204) | late 16th c. | Early New High German (Upper Saxon, Dresden court kitchen) | 329 |
| `plat` | The Jewell House of Art and Nature, Part 1: braggot, honey drinks, beer and cellar work (Hugh Plat) | 1594 | Early Modern English (London) | 9 |
| `penot` | Tractatus varii, De Hydromelite: base mead, hop-juice mead and mead vinegar (Bernard G. Penot) | 1594 | Humanist Latin (Frankfurt am Main printing) | 3 |
| `clutius` | Van de Byen, Book 3: Vanden Honich (Theodorus Clutius) | 1597 | Early Modern Dutch (Leiden) | 44 |
| `wecker` | Ein köstlich new Kochbuch (Anna Wecker) | 1598 | Early New High German (Upper German, Amberg/Upper Palatinate) | 483 |
| `rontzier` | Kunstbuch von mancherley Essen (Frantz de Rontzier) | 1598 | Early New High German (Brunswick printing language, Wolfenbüttel) | 2636 |
| `plat_delightes` | Delightes for Ladies: distilled waters and spirits (spirit of wine, aqua composita, rosa solis, usquebath, cinnamon water, spirit of honey), bottle ale, beer and wormwood wine (Hugh Plat) | 1602 | Early Modern English (London) | 14 |
| `serres` | Le Théâtre d’agriculture et mesnage des champs, artificial drinks: cider, perry, fruit wines, beer, hydromel, hypocras, artificial malmsey (Olivier de Serres) | 1605 | Early Modern French (Paris) | 13 |
| `du_chesne` | Pharmacopoea dogmaticorum restituta, Book I ch. XI: mead, apothecaries' honey water, cherry honey water and the spiced mead of the Elector Palatine (Joseph Du Chesne / Quercetanus) | 1607 | Apothecaries' Latin (Frankfurt am Main printing) | 4 |
| `folger_longe` | Receipt book of Sarah Longe (Folger MS V.a.425) | 17th c. | Early Modern English (household manuscript, later hands to the 18th c.) | 141 |
| `syreniusz` | Zielnik herbarzem (Szymon Syreński / Syreniusz), barley, rye and starch chapters, mead and herb wines | 1613 | Middle Polish (Kraków) | 42 |
| `catchmay` | A booke of medicens (Frances Catchmay, Wellcome MS.184a), p. 51: herbal metheglin | ~1625 | Early Modern English (England, household manuscript) | 1 |
| `folger_baumfylde` | Receipt book of Mary Baumfylde (Folger MS V.a.456), mead | 1626 (additions to 1758) | Early Modern English (England, household manuscript, several hands) | 1 |
| `mleczko` | Household convolute of Mikołaj Mleczko (Chołopienicze): mead, brandy and beer | ~1630 | Middle Polish (Grand Duchy of Lithuania), two entries in Latin | 14 |
| `butler` | The Feminine Monarchie, ch. 10 (Charles Butler) | 1623 | Early Modern English (London) | 18 |
| `moufet` | Insectorum theatrum, bee chapter: honey waters, meads and honey wines (Thomas Moufet) | 1634 | Neo-Latin (printed in London) | 10 |
| `sala` | Saccharologia, chs. VI-IX and XII: sugar wine, mead and fermented medicinal drinks (Angelus Sala) | 1637 | Early New High German with Latin pharmacy terms (printed in Rostock) | 16 |
| `olearius` | Newe Orientalische Reise: raspberry mead and Leschmeeth, hangover dish and caviar from Moscow (Adam Olearius) | 1647 | Early New High German (printed in Schleswig) | 3 |
| `royer` | Garden produce in the kitchen (Johann Royer, Hessem garden) | 1648 | Early New High German (Halberstadt) | 20 |
| `domostroi` | Domostroi, household rules: mead, kvass and beer | ~1650 | Early Russian (Muscovy, 17th-c. manuscript) | 10 |
| `wellcome_ms144` | Wellcome Collection MS.144, Book of receites (six mead recipes) | ~1650 | Early Modern English (household manuscript, three hands to 1731) | 6 |
| `folger_cromwell` | Receipt book of L. (Leticia?) Cromwell, Folger MS V.a.8 (five mead recipes) | ~1650 | Early Modern English (England, household manuscript) | 5 |
| `bourgeois` | Recueil des secrets, hydromel recipes (Louise Bourgeois, midwife to the Queen) | 1653 | Early Modern French (Paris) | 3 |
| `hartlib` | The Reformed Common-Wealth of Bees, mead letters from the Hartlib circle (Samuel Hartlib, ed.) | 1655 | Early Modern English (London) | 3 |
| `compleat_cook` | The Compleat Cook, drinks and possets (W. M., companion to The Queens Closet Opened) | 1658 | Early Modern English (London) | 8 |
| `glauber` | Reicher Schatz- und Sammelkasten, 2nd Centuria (Johann Rudolph Glauber) | 1660 | Early New High German (printed in Amsterdam) | 6 |
| `folger_castleton` | Receipt book of Lady Grace Castleton (Folger MS V.a.600), mead | ~1660 | Early Modern English (England, household manuscript) | 2 |
| `folger_granville` | Receipt book of the Granville family (Folger MS V.a.430), mead | ~1665 | Early Modern English (England, household manuscript, c. 1640–1750, several hands) | 2 |
| `digby` | The Closet of Sir Kenelme Digbie Opened | 1669 | Early Modern English (London) | 105 |
| `woolley` | The Queen-like Closet, drinks only (Hannah Woolley) | 1670 | Early Modern English (London) | 17 |
| `worlidge` | Vinetum Britannicum (John Worlidge) | 1676 | Early Modern English (London) | 33 |
| `wellcome_ms8903` | Wellcome Collection MS.8903, Receipt book of Grace Carteret, Countess Granville (three honey drinks) | ~1680 | Early Modern English (England, household manuscript, two hands) | 3 |
| `hohberg` | Georgica Curiosa, ch. „Vom Meth-sieden“ (Wolf Helmhard von Hohberg) | 1682 | Early New High German (Bavarian-Austrian, printed in Nuremberg) | 5 |
| `elsholtz` | Diaeteticon, ch. „Vom Meht“ (Johann Sigismund Elsholtz) | 1682 | Late 17th-c. German (Berlin/Cölln an der Spree) | 7 |
| `wellcome_ms4683` | Wellcome Collection MS.4683, Receipt book of Frances Springatt (three mead recipes) | ~1690 | Early Modern English (household manuscript, from 1686, two hands) | 3 |
| `tryon` | A New Art of Brewing: unboiled hop beer and fruit wines (Thomas Tryon) | 1691 | Early Modern English (London) | 3 |
| `hermann` | Lieffländischer Landman, ch. „Vom Mäht-Brauen“ (Johann Hermann von Neidenburg) | 1695 | Late 17th-c. German (Baltic German, Riga) | 2 |
| `weigel` | Weigel: Die Haupt-Stände (Met der Lebküchner) | 1698 | Early New High German (Nuremberg, printed in Regensburg) | 1 |
| `wellcome_ms4054` | Wellcome Collection MS.4054, Receipt book (four honey drinks: mead, metheglin, braggot) | ~1700 | Early Modern English (household manuscript, c. 1690–1710) | 4 |
| `kellermeister` | Der Curiose Keller-Meister, part four “Vom Meth-Sieden” (mead section) | 1705 | Early 18th-c. German (Franconian, Nuremberg) | 11 |
| `zincke` | Allgemeines Oeconomisches Lexicon, art. „Meet“ (Georg Heinrich Zincke) | 1731 | Early 18th-c. German (East Central German, Leipzig) | 4 |
| `savary` | Dictionnaire universel de commerce, art. „Hidromel“ (Jacques Savary des Brûlons) | 1742 | 18th-c. French (Paris dictionary, Geneva reprint) | 3 |

The **Recipes** column above is the number of recipes *currently available* from each source. `list_recipe_sources` returns two figures per source: `recipe_count` (imported and searchable now) and `recipe_count_original` (recipes in the manuscript or edition, `null` if unknown). Descriptions may quote the original figure, so the two legitimately differ for sources still being ingested. The corpus is reviewed and published source-by-source, so all counts grow over time.

---

#### `list_recipe_tags`

List the controlled tag vocabulary, grouped by category (`dish_type`, `diet`, `social_class`), with labels, descriptions and current recipe counts. Use these tag IDs as values for the `tags` parameter in `search_recipes` and `compose_menu`.

No parameters.

**Tag groups:**

| Group | Tags |
|---|---|
| `dish_type` | `pasta`, `reis`, `brei`, `beilage`, `huelsenfruechte`, `brot` |
| `diet` | `vegetarisch`, `vegan`, `fastenspeise` |
| `social_class` | `hofkueche`, `buergerlich`, `bauernkueche` |
| `beverage` | `met`, `methiglyn`, `bochet`, `melomel`, `hippocras` |
| `occasion` | `festtag`, `schauspeise` |

The response also lists `uncontrolled_tags`: free-form editorial/internal tags that exist on recipes but are not valid `tags` filter values.

Tag IDs are German (kebab-style). Pass them verbatim to `search_recipes(tags=[...])`. Multiple tags combine with AND logic — `tags=["hofkueche", "vegetarisch"]` returns only vegetarian dishes that are also tagged as courtly cuisine. Social-class tags can co-occur on a single recipe when a source explicitly addresses multiple classes (classic Bockenheim pattern: *"et erit bonum pro ciuibus Rusticis et nobilibus"* → both `bauernkueche` and `hofkueche`).

**Diet tags and optional ingredients:** the BASE version of a recipe (without optional ingredients) decides the tag. If optional ingredients would break it (e.g. optional meat and eggs in a vegan recipe, optional lard in a vegetarian one), the recipe keeps its tag and carries `dietary_note` ("Basisfassung vegan (ohne optionale Zutaten); optional erweiterbar mit: Eier, Fleisch, Ziegenmilch"), shown automatically when `dietary` or a diet tag is filtered and available via `fields`. "Menge nach Belieben" is an amount, not an optional ingredient.

The `dietary` filter in `search_recipes` is a convenience alias: `dietary="vegetarian"` is equivalent to `tags=["vegetarisch"]`, and `dietary="vegan"` to `tags=["vegan"]`. Note that vegan recipes also carry the `vegetarisch` tag, so `dietary="vegetarian"` returns both groups.

---

#### `search_recipes`

Search historical recipes with filtering and ingredient matching.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `course` | string | — | See course types below |
| `difficulty_max` | integer 1–3 | — | 1=easy, 2=medium, 3=advanced |
| `lagerkueche` | boolean | — | Only recipes suitable for outdoor/camp cooking |
| `source_key` | string | — | Filter by cookbook key. Call `list_recipe_sources` for the full list (112 active sources). |
| `dietary` | string | — | `vegetarian` (no meat/fish, eggs/dairy allowed) or `vegan` (no animal products; almond milk and honey accepted by convention). Vegan recipes are also tagged vegetarian, so `vegetarian` includes the vegan ones. Equivalent to `tags=["vegetarisch"]` / `tags=["vegan"]`. |
| `tags` | string[] | — | Controlled-vocabulary tag filter (AND logic, max 6). Vocabulary: `pasta`, `reis`, `brei`, `beilage`, `huelsenfruechte`, `brot` (dish type); `vegetarisch`, `vegan`, `fastenspeise` (diet); `hofkueche`, `buergerlich`, `bauernkueche` (social class). Call `list_recipe_tags` for descriptions. |
| `epoch_from` | integer | — | Earliest source year (e.g. `1300`) |
| `epoch_to` | integer | — | Latest source year (e.g. `1500`) |
| `ingredients` | string[] | — | Include filter: all listed must be present (AND). Case-, umlaut- and ß-folded (`Apfel` finds `Äpfel`); bracketed notes such as `Öl (zum Braten der Äpfel)` are ignored, and so are negations (`fleischlose Brühe`, `ohne Fleisch`, `kein Fleisch` do not match `Fleisch` in `word`/`token` mode); see `ingredient_match`. |
| `ingredient_qids` | string[] | — | Exact filter by Wikidata QID, e.g. `["Q89"]` = apple (AND). Independent of spelling, language and plural. Loses hits for ingredients without a QID (see `qid_coverage`). |
| `ingredient_match` | `word` \| `token` \| `substring` | — | `word` (default): term must start a word of the ingredient name (`Apfel` finds `Äpfel`, `Apfelessig`, not `Granatäpfel`). `token`: term must be a whole word (not `Apfelessig`). `substring`: anywhere (also `Granatäpfel`, `Jakober-Äpfel`). Plain plural stem on the term (`Birnen` = `Birne`). |
| `query` | string | — | Free-text search (min. 3 chars; special characters such as `%`, `_`, `\` are plain punctuation, never wildcards, and a query without any letter or digit matches nothing; terms AND-ed, umlaut-folded). Terms ≤ 4 chars must start a word; longer terms match anywhere (`Torte` finds `Quittentorte`, not `Törtchen`). |
| `query_in` | array | — | Where `query` looks: `title`, `text`, `ingredients`, `transcript`. Default `["title","text","ingredients"]`. Scoring per term and field, word start beats inside-a-compound: title 100/60, ingredients 30/15, text 10/5, transcript 3/1; ties by `quality_score`, then `id`. |
| `sort` | `relevance` \| `quality_score` \| `id` | — | Default `relevance` with `query`, else `id`. Relevance: (1) recipes with a title hit first, word-start before inside-a-compound; (2) among recipes without a title hit: ingredient hits before text hits; (3) `quality_score` descending; (4) `id`. Among title hits the order is therefore purely `quality_score`. Every order tie-breaks on `id`, so paging is stable. |
| `exclude_courses` | string[] | — | Exclude these course types |
| `exclude_ingredients` | string[] | — | Exclude recipes containing any of these ingredients (same matching as `ingredients`) |
| `related_to` | string | — | Recipe id: only recipes related to it (see `get_related`); combines with every other filter. Each hit then carries `relation`, `reason`, `confidence`, `quelle`; default order: strongest relation, then `quality_score`. |
| `include_low_confidence` | boolean | — | With `related_to`: also auto-derived relations with `confidence: low` (hidden by default; `similar` is hidden unless asked via `relation`) |
| `relation` | string[] | — | With `related_to`: restrict to `twin`, `variant`, `alternative_role`, `parallel_other_language`, `similar`, `depends_on` (OR). |
| `dish_role` | string[] | — | Role a recipe plays, independent of `course` (OR): `tortenboden`, `pastetenteig`, `teig_basis`, `fuellung`, `garnitur`, `sauce_basis`, `bruehe_basis`, `gelee_basis`. Values and counts: `list_recipe_tags` → `dish_roles`. |
| `limit` | integer | — | Page size, default 20, max 100 |
| `offset` | integer | — | Skip this many matches; pass `next_offset` from the previous response |
| `detail` | `slim` \| `standard` | — | Default `slim`: id, source_key, source_ref, title_modern, course, lagerküche, difficulty, prep_time_min, `tags` (always an array, `[]` if none), fyndling_url. `standard` = full list entry (text, ingredients, annotations, FAQ). |
| `fields` | string[] | — | Whitelisted fields ADDED to the default (e.g. `quality_score`, `tags`, `score`, `matched_ingredients`, `dish_role`, `relations` = slim `[{id, relation}]`); missing values come back as `null`/`[]`, unknown names are rejected. |
| `fields_mode` | `add` \| `only` | — | `add` (default) extends the default; `only` returns just `fields` (+ `id`, `fyndling_url`). |

**Response:** `total` (all matches), `count` (this page), `offset`, `sort`, `has_more`, `next_offset`, `recipes`. With an ingredient filter each hit carries `matched_ingredients`; with `ingredient_qids` the response adds `qid_coverage` (only ~75% of ingredient lines have a QID — recipes without one are not found by that filter). Results are ordered by id (title hits first with `query`), so check `has_more` on broad searches.

**Course types:**

| Value | Description |
|---|---|
| `starter` | Starters / appetisers |
| `main_beef` | Beef mains |
| `main_pork` | Pork mains |
| `main_poultry` | Poultry mains (chicken, goose, …) |
| `main_game` | Game mains (venison, hare, …) |
| `main_fish` | Fish mains |
| `main_other` | Other mains |
| `main_vegetarian` | Vegetarian mains |
| `main_side` | Side-dish mains |
| `main_meat` | Meat mains whose animal is unspecified (mutton, lamb, offal, mixed) — **and** the alias for all meat mains, see below |
| `main` | **Alias** — every main course (beef, pork, poultry, game, meat, fish, vegetarian, side, other) |
| `side` | Side dishes |
| `dessert` | Desserts / sweet dishes |
| `drink` / `beverage` | Beverages (`beverage` is an alias for `drink`; `cellar` craft is not a drink) |
| `condiment` | Sauces, spice pastes |
| `other` | Miscellaneous |

`main_meat` is deliberately both a stored value and an alias: unspecified meat is meat, so `course=main_meat` returns every meat main (beef, pork, poultry, game and the unspecified ones) — never vegetarian or fish. `beverage` does not include `cellar`.

**Example — desserts with cinnamon and ginger:**
```json
{
  "course": "dessert",
  "ingredients": ["Zimt", "Ingwer"],
  "limit": 5
}
```

**Example — easy camp-cooking poultry dishes from before 1450:**
```json
{
  "course": "main_poultry",
  "difficulty_max": 1,
  "lagerkueche": true,
  "epoch_to": 1450
}
```

**Example — all recipes from the oldest source (13th-century Denmark):**
```json
{
  "source_key": "harpestreng",
  "limit": 25
}
```

**Example — Flemish court cuisine from the late 15th century:**
```json
{
  "source_key": "edelike_spijse",
  "course": "main_poultry",
  "limit": 10
}
```

**Example — the Regensburg manuscript (Cgm 5919, ~1500):**
```json
{
  "source_key": "muenchner_cgm5919",
  "limit": 20
}
```

**Example — vegan desserts (lent-friendly sweets, no animal products):**
```json
{
  "course": "dessert",
  "dietary": "vegan",
  "limit": 10
}
```

**Example — courtly bread-based dishes (banquet-grade Backwerk):**
```json
{
  "tags": ["hofkueche", "brot"],
  "limit": 10
}
```

**Example — peasant-class lent food (rural fast-day dishes):**
```json
{
  "tags": ["bauernkueche", "fastenspeise"],
  "limit": 20
}
```

**Recipe list fields** (full details stripped for list performance; v2 also drops `applied_delta_ids`, `quality_score_details`, `review_dates` from list results — `get_recipe` still returns everything): `id`, `source_key`, `title_modern`, `course`, `difficulty`, `serves`, `prep_time_min`, `ingredients`, `lagerküche`, `published_at`, `fyndling_url` (canonical link to the recipe page on fyndling.de)

---

#### `get_recipe`

Get the full details of a single recipe.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | ✓ | Recipe ID (e.g. `hkb-001`, `bgs-001`, `foc-015`, `men-042`, `m384-001`, `m5919-010`) |

**Full response includes:**
- `text_modern` — modern German adaptation of the recipe
- `ingredients` — structured list with `amount`, `unit`, `name`, `original_text`, `original` (medieval source text)
- `transcript` — original medieval text with language and source
- `annotations` — glossary of archaic terms
- `faq` — common questions answered
- `interpretive_choices` — editorial decisions on ambiguous passages
- `scan` — link to manuscript scan image
- `fyndling_url` — canonical link to the recipe page on fyndling.de (e.g. `https://fyndling.de/rezepte/mar-005/`)

**Ingredient units:** `g`, `kg`, `ml`, `l`, `TL` (Teelöffel/teaspoon), `EL` (Esslöffel/tablespoon), `tsp`, `tbsp`, `pinch`, `piece`, `slice`, `clove`, `bunch`, `sprig`, `leaf`, `cm`. Use `original_text` for display; `amount` + `unit` are for scaling only.

**Example ingredient object:**
```json
{
  "original": "ein phunt mandels",
  "amount": 500,
  "unit": "g",
  "name": "Mandeln",
  "original_text": "500 g Mandeln"
}
```

---

#### `get_related`

The recipes related to one recipe, with **how** they are related. The recommended way to explore twins, variants and alternatives; `get_recipe` keeps `related_recipes` (plain id list) for compatibility and adds `related` (id, title, relation).

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | ✓ | Recipe id, e.g. `wo10-042` |
| `relation` | string[] | — | Only these types (OR). **Default: all except `similar`** (ask with `relation: ["similar"]`) |
| `include_low_confidence` | boolean | — | Default `false`: auto-derived relations with `confidence: low` are hidden (mostly text-formula matches); curated relations always show |
| `detail` | `slim` \| `standard` | — | Default `slim`: no `reason`, no `fyndling_url` (page of any id: `https://fyndling.de/rezepte/<id>/`), ~70 tokens per entry. `standard` adds `fyndling_url`, `source_ref` and the full `reason` |
| `limit` / `offset` | integer | — | Page size (default 20, max 100) / skip |

**Relation types:** `twin` (same recipe, other transmission), `variant` (same technique, different quantities or ingredients), `alternative_role` (fulfils the same function with another approach, e.g. a different tart base), `parallel_other_language` (same recipe in another language), `similar` (automatic, untyped, from the curated related lists), `depends_on` (directed: "as written above"; entries carry `direction`: `outgoing` = this recipe depends on the listed one, `incoming` = the listed one depends on this recipe). All but `depends_on` are symmetric.

**Entry (slim):** `id`, `title_modern`, `source_key`, `course`, `difficulty`, `prep_time_min`, `relation`, `confidence`, `quelle`, `direction` (only `depends_on`); `standard` adds `fyndling_url`, `source_ref` and `reason` (one sentence, taken from the recipe notes where they describe the difference). Details on `confidence` (`high`/`medium`/`low`), `quelle` (`curated` = individually checked against the recipe texts, `auto` = derived in bulk from text references, concordances and related lists; neither is a final human verdict). Order: relation strength, then `quality_score`, then `id`. A recipe appears once per relation type; a pair carries two relations only if both are curated and say different things (e.g. `wo10-044` is a `variant` of `wo10-042` and `depends_on` it). `total` counts exactly the entries you can page through. Same envelope as `search_recipes`. An unknown id is an MCP error.

---

#### `compose_menu`

Compose a multi-course menu from historical recipes, one recipe per course. Per course the pick is: least ingredient overlap with the courses chosen so far, then a cookbook not yet used in the menu (menus mix sources when quality allows), then highest `quality_score`. Candidates are the 200 best-reviewed matches per course.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `courses` | string[] | ✓ | Ordered course list, 1–6 entries (use course type values from above) |
| `persons` | integer | — | Number of persons. **Echo only** — amounts are not scaled. |
| `detail` | `slim` \| `standard` | — | Default `slim` (id, title, course, source, difficulty, prep time, quality_score, URL; ~400 tokens for 3 courses). `standard` returns the full entries (~8k tokens per course). |
| `max_difficulty` | integer 1–3 | — | Maximum difficulty for any course |
| `lagerkueche` | boolean | — | Only camp-cooking-suitable recipes |
| `dietary` | string | — | `vegetarian` or `vegan` — applied to every course (vegan recipes are also tagged vegetarian) |
| `tags` | string[] | — | Controlled-vocabulary tags applied to every course (AND logic, max 6). Useful for thematic menus, e.g. `["hofkueche"]` for a courtly banquet or `["bauernkueche"]` for a peasant-class meal. See `list_recipe_tags` for the vocabulary. |
| `epoch_from` | integer | — | Earliest source year |
| `epoch_to` | integer | — | Latest source year |

**Example — 4-course dinner for 8, 14th-century only:**
```json
{
  "courses": ["starter", "main_fish", "main_poultry", "dessert"],
  "persons": 8,
  "epoch_from": 1300,
  "epoch_to": 1400
}
```

**Example — vegetarian 3-course menu for 6:**
```json
{
  "courses": ["starter", "main_vegetarian", "dessert"],
  "persons": 6,
  "dietary": "vegetarian"
}
```

**Example — courtly banquet (5-course Hofküche dinner for 12):**
```json
{
  "courses": ["starter", "main_fish", "main_poultry", "main_game", "dessert"],
  "persons": 12,
  "tags": ["hofkueche"]
}
```

---

## Coverage

**Events:** Germany, Austria, Switzerland, France, Poland, Czech Republic, Italy, Spain, Portugal, UK, Ireland, Belgium, Netherlands, Luxembourg, Denmark, Sweden, Norway, Finland, Estonia, Lithuania, and more — plus renaissance faires in the United States, Canada, Mexico, and beyond.

**Recipes:** One hundred and twelve sources spanning Old Danish, Old French, Middle High German, Middle English, Tuscan Volgare, Medieval Latin, Humanist Latin, Apothecaries' Latin, Middle Dutch, Middle Low German, Early New High German (Bavarian, Alemannic–Swabian, Rhine-Franconian, Ripuarian, Upper Saxon), Early Italian, Early Czech, Early Modern Dutch, Early Modern English, Early Modern French, Middle Polish, Late Old Swedish and Early Russian — from Copenhagen, Stockholm, Paris, London, Würzburg, Florence, the papal court at Rome, Ghent, Cologne, Solothurn, Chur, Speyer, the Middle Rhine near Bacharach, the Upper Rhine, northern Italy, Prague, Frankfurt-am-Main, Meissen (Munich, BSB Cgm 4128), the Dresden court kitchen (SLUB Mscr.Dresd.B.204), and a dense cluster of South-German manuscripts: Michaelbeuern (Salzburg), Munich (BSB Cgm 384, 467, 725, 811, 5919, Cgm 349, Clm 15632), Tegernsee, Rott am Inn, Dietramszell, Regensburg, the Cistercian abbey of Heilsbronn in Franconia (Erlangen, MS 457), probably Nuremberg (Erlangen, MS.B 37), the Reichenau/Lake Constance region (Karlsruhe, Cod. Aug. pap. 125), the lower Inn valley (Karlsruhe, Cod. Donaueschingen 793), and the Teutonic-Order Königsberg fragment; later printed cookbooks, cellar and bee books from Vienna, Strasbourg, Heidelberg, Wolfenbüttel, Leiden, London, Kraków, Halberstadt, Amsterdam, Nuremberg, Rostock, Berlin, Riga and Leipzig, and an estate household book from the Grand Duchy of Lithuania, the pharmacopoeias of the Barcelona apothecaries and of Joseph Du Chesne, Thomas Moufet's natural history of insects (printed in London), Adam Olearius's account of Moscow (printed in Schleswig), and the Muscovite household manual Domostroi. Covering c. 1300 to 1742.

Notable sources: The Harpestreng manuscript (NKS 66, ~1300) is the earliest surviving cookbook from northern Europe. Le Viandier de Taillevent (~1300) is one of the most influential French court cookbooks of the Middle Ages. The Registrum Coquine of Johannes von Bockenheim (~1433, BnF Ms. Latin 7054) is a Latin compilation from the papal court of Martin V that explicitly labels recipes by social class — "pro magnatibus", "pro communibus", "pro rusticis". The Ghent manuscript (BHSL.HS.1035, ~1475) is the only fully preserved Middle Dutch recipe collection of its era. The Tegernseer Speisenbuch (BSB Cgm 8137, 1453–1534) documents Benedictine monastery cuisine from Bavaria and contains the oldest known written record of the name *Rutschart* (today's *Ritschert*). The South-German manuscript cluster (Munich/Regensburg/Tegernsee) makes Fyndling one of the largest structured digital corpora of 15th–16th-century German cookbook recipes.

---

## License & Attribution

Event data is aggregated from public sources; accuracy is not guaranteed — always verify with the organiser.

Recipe texts and modern adaptations: © [Fyndling](https://fyndling.de), CC BY-SA 4.0. Original medieval texts are in the public domain.
</content>
</invoke>

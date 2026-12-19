<div align="center">

<img src="images/hero.svg" alt="Awesome Salerno" width="100%">

<br><br>

<!-- lint ignore awesome-badge -->
<a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
<a href="https://github.com/autcir/awesome-salerno/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg" alt="License: CC0-1.0"></a>
<a href="https://autcir.github.io/awesome-salerno/"><img src="https://img.shields.io/badge/POIs-5530-blue.svg" alt="POIs: 5530"></a>
<a href="https://github.com/autcir/awesome-salerno/tree/main/mcp"><img src="https://img.shields.io/badge/MCP-Ready-purple.svg" alt="MCP Ready"></a>
<a href="https://github.com/autcir/awesome-salerno/actions/workflows/ci.yml"><img src="https://github.com/autcir/awesome-salerno/actions/workflows/ci.yml/badge.svg" alt="CI Status"></a>

# Awesome Salerno

> [!WARNING]
> **Deprecato.** Questo repository è archiviato e non è più usato da SalernOS. I dati e gli script sono conservati solo come archivio storico e non vengono più aggiornati. Il progetto attivo è [SalernOS](https://salernos.it).
>
> **Deprecated.** This repository is archived and no longer used by SalernOS. Data and scripts are kept as a historical archive only and are no longer updated. The active project is [SalernOS](https://salernos.it).

<sub>The curated list of tourism data for Salerno, Amalfi Coast and Cilento.</sub>

<sub>English list below &middot; <a href="#in-italiano">Leggi in italiano</a> &middot; the map UI has an EN/IT switch.</sub>

</div>

## Contents

- [In italiano](#in-italiano)
- [Stats](#stats)
- [Sentieri](#sentieri)
- [Monumenti](#monumenti)
- [Spiagge](#spiagge)
- [Panorami](#panorami)
- [Parchi](#parchi)
- [Eventi](#eventi)
- [Luci d'Artista](#luci-dartista)
- [Map](#map)
- [Autonomous Ingestion Pipeline](#autonomous-ingestion-pipeline)
- [API](#api)
- [Ask Salerno](#ask-salerno)
- [Monthly digest](#monthly-digest)
- [Data quality](#data-quality)
- [RAG dataset](#rag-dataset)
- [MCP server](#mcp-server)
- [Architecture & Data Pipeline](#architecture--data-pipeline)
- [Quickstart](#quickstart)
- [Citation](#citation)

## In italiano

> Guida aperta, verificabile e mantenuta ai luoghi e agli eventi di Salerno,
> Costiera Amalfitana e Cilento.

5530 POI (sentieri, monumenti, spiagge, panorami, parchi, eventi) con coordinate
GPS, fonte e data di verifica. Dati in JSON, GeoJSON, KML/KMZ, RSS e dataset RAG.

Licenze: non sono uniformi. Le voci `source: osm` contengono dati ©
OpenStreetMap contributors, sotto ODbL 1.0 (attribuzione obbligatoria); Wikipedia,
Wikidata e le fonti degli eventi hanno condizioni proprie. Il dettaglio per fonte
e' in [DATA-LICENSES.md](DATA-LICENSES.md); la licenza del dataset composto la
conferma il titolare.

| Documento                                | Contenuto                                                 |
| ---------------------------------------- | --------------------------------------------------------- |
| [docs/criteria.md](docs/criteria.md)     | Criteri editoriali: cosa entra e cosa no                  |
| [CONTRIBUTING.md](CONTRIBUTING.md)       | Come proporre una voce o una correzione                   |
| `DATA-LICENSES.md`                       | Licenza di ogni fonte dei dati (link nel paragrafo sopra) |
| [docs/CONTRACT.md](docs/CONTRACT.md)     | Chi legge i dati e cosa non si deve rompere               |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Codice di condotta                                        |

La mappa interattiva (sezione Map) ha un selettore IT/EN. Le voci della lista qui
sotto sono in inglese; dati e documentazione per i contributor sono in italiano.

## Stats

| Metric                                             | Value        |
| -------------------------------------------------- | ------------ |
| Total POI                                          | 5530         |
| In declared scope (Salerno, Amalfi Coast, Cilento) | 3786         |
| Outside declared scope, flagged not removed        | 1744         |
| Cities mapped                                      | 102          |
| Salerno districts (quartieri)                      | 14           |
| Unique descriptions                                | 5411 (97.9%) |
| Luci d'Artista                                     | 36           |

**On scope, honestly.** Every POI now carries `provincia`, `sigla_provincia`,
`regione` (from the official ISTAT comuni list) and `in_ambito`. The collection
grew past its declared area: 1744 POI sit outside it — 1557 in provincia di
Napoli (Pompei, Sorrento, Castellammare, the Vesuvio side), 95 Cosenza, 70
Avellino, 47 Latina, 4 Potenza. Their coordinates are correct; they are simply
not Salerno, the Amalfi Coast or Cilento. Two exceptions are kept in scope on
purpose, because the territory does not follow provincial borders: **Agerola**
(NA, Amalfi Coast) and **Maratea** (PZ, southern end of the Cilento coast).

Nothing was deleted — it is flagged, and you can filter:

```bash
curl "http://localhost:8080/api/all?ambito=1"        # declared scope only
curl "http://localhost:8080/api/all?provincia=SA"    # by province
```

## Sentieri

> 1658 hiking trails with GPS coordinates, difficulty and elevation.

- [Sentiero degli Dei](https://www.caimontilattari.it/sentiero/327/) - The most famous trail on the Amalfi Coast. 7.8 km, medium difficulty.
- [Path of the Lemons](https://it.wikipedia.org/wiki/Minori_(Italia)) - Panoramic trail between Maiori and Minori through lemon terraces.
- [Valle dei Mulini](https://www.caimontilattari.it/sentiero/325/) - Historic trail through ancient paper mills in Amalfi.
- [Sentiero della Primula](https://www.sentieridelcilento.it/sentierodellaprimula/) - Coastal trail around Capo Palinuro in the Cilento National Park.
- [Costa degli Infreschi](https://it.wikipedia.org/wiki/Golfo_di_Policastro) - Coastal trail in the Cilento National Park with hidden beaches.
- [Alta Via Monti Lattari](https://www.altaviadeimontilattari.it/) - Long-distance trail from Salerno to Sorrento. 75.6 km, 11 stages.
- [Cammino di San Nilo](https://www.italiadeicammini.it/) - Slow tourism route through the Cilento. 111 km, 8 stages.

## Monumenti

> 3479 churches, castles, museums, archaeological sites and light installations.

### Salerno

- [Duomo di Salerno](https://it.wikipedia.org/wiki/Duomo_di_Salerno) - Norman cathedral built in 1076 with crypt of San Matteo.
- [Castello di Arechi](https://it.wikipedia.org/wiki/Castello_di_Arechi) - Lombard fortress from the 7th century with panoramic views.
- [Scuola Medica Salernitana](https://it.wikipedia.org/wiki/Scuola_medica_salernitana) - First medical university in the world (9th century).
- [Cripta di San Matteo](https://it.wikipedia.org/wiki/Salerno_longobarda) - Byzantine mosaics and Roman sarcophagi.
- [San Pietro a Corte](https://it.wikipedia.org/wiki/Complesso_archeologico_di_San_Pietro_a_Corte) - Paleochurch from the 7th century with Lombard frescoes.

### Amalfi Coast

- [Duomo di Amalfi](https://it.wikipedia.org/wiki/Cattedrale_di_Sant%27Andrea) - Arab-Norman cathedral with Chiostro del Paradiso.
- [Villa Rufolo](https://www.villarufolo.it) - 12th-century villa with gardens that inspired Wagner.
- [Villa Cimbrone](https://www.villacimbrone.com) - Historic villa with Terrazza dell'Infinito.
- [Museo della Carta](https://museodellacarta.com) - Museum in an ancient paper mill with live demonstrations.

### Cilento

- [Tempio di Hera](https://it.wikipedia.org/wiki/Basilica_di_Paestum_(tempio_greco)) - Oldest Greek temple of Magna Graecia (550 BC).
- [Tempio di Nettuno](https://it.wikipedia.org/wiki/Paestum#Tempio_di_Nettuno) - Best-preserved Greek temple (4th century BC).
- [Tomba del Tuffatore](https://it.wikipedia.org/wiki/Tomba_del_Tuffatore) - Unique painted tomb from the 5th century BC.
- [Castello di Agropoli](https://it.wikipedia.org/wiki/Agropoli#Castello) - 13th-century Angevin castle with panoramic views.
- [Grotta di Castelcivita](https://it.wikipedia.org/wiki/Grotte_di_Castelcivita) - Cave with prehistoric paintings, 1.3 km visitable.

## Spiagge

> 78 beaches on the Amalfi Coast and Cilento.

- [Spiaggia Grande](https://www.openstreetmap.org/note/4261135) - Main beach of Positano.
- [Fiordo di Furore](https://www.openstreetmap.org/note/3856708) - Fjord with bridge and hidden beach.
- [Spiaggia di Maiori](https://www.openstreetmap.org/note/1926018) - Longest beach on the Amalfi Coast.
- [Spiaggia di Paestum](https://it.wikipedia.org/wiki/Capaccio_Paestum) - Beach near the Greek temples.
- [Spiaggia di Palinuro](https://it.wikipedia.org/wiki/Palinuro) - Blue Flag beach in the Cilento.
- [Trentova](https://www.openstreetmap.org/way/146986814) - Wild beach near Agropoli.
- [Cala degli Infreschi](https://www.comune.tortora.cs.it/) - Hidden cove in the marine protected area.

## Panorami

> 201 viewpoints, peaks and panoramas.

- [Monte Centaurino](https://www.openstreetmap.org/?mlat=40.1667&mlon=15.3833#map=16/40.1667/15.3833) - 1433m peak in the Cilento National Park.
- [Monte Cervati](https://it.wikipedia.org/wiki/Monte_Cervati) - 1898m peak with panoramic views across Campania.
- [Monte Finestra](https://it.wikipedia.org/wiki/Monte_Finestra) - 1138m peak overlooking the Amalfi Coast and Cava de' Tirreni.

## Parchi

> 12 natural parks and reserves.

- [Parco Nazionale del Cilento](https://en.wikipedia.org/wiki/Cilento_and_Vallo_di_Diano_National_Park) - UNESCO World Heritage Site. 180,000 hectares.
- [Parco delle Ferriere](https://it.wikipedia.org/wiki/Valle_delle_Ferriere) - Natural park with 60m waterfalls.
- [Riserva Naturale Costiera Amalfitana](https://it.wikipedia.org/wiki/Costiera_Amalfitana) - Marine and terrestrial reserve.
- [Area Marina degli Infreschi](https://it.wikipedia.org/wiki/Area_marina_protetta_Costa_degli_Infreschi_e_della_Masseta) - Marine protected area with crystal-clear waters.

## Eventi

> 50 annual festivals, feste patronali, sagre and cultural events with dates and recurrence.

### Salerno

- [Luci d'Artista](https://cultura.comune.salerno.it/lucidartista/) - Christmas light festival, 2026-2027 edition switches on Saturday November 7 2026 (weather permitting). Free entry.
- [Festa di San Matteo](https://it.wikipedia.org/wiki/Cattedrale_di_Salerno) - Patron saint feast with procession through the historical center. September 21-23.
- [Madonna che viene dal Mare](https://cultura.comune.salerno.it/eventi/festa-della-madonna-che-viene-dal-mare-2026/) - Historical icon arrives by sea with maritime procession. August 2.
- [Festa di Sant'Anna](https://it.wikipedia.org/wiki/Chiesa_di_Sant%27Anna_al_Porto) - Canalone and port quartiere traditional patron feast. July 26.
- [Estate Salernitana](https://cultura.comune.salerno.it) - Summer cultural events across city squares and theaters. June-September.
- [Salerno Sounds](https://cultura.comune.salerno.it/eventi/salerno-sounds-2026/) - Summer music and jazz concerts along the waterfront. July 21-25.
- [Festival delle Colline Mediterranee](https://www.festivalcollinemediterranee.it/) - Open-air literature, theater and music. June-July.

### Costiera Amalfitana

- [Festa di Sant'Andrea](https://www.comune.amalfi.it) - Amalfi patron saint celebration. June 27-30.
- [Festa dei Santi Pietro e Paolo](https://www.prolococetara.it/festivita/) - Cetara patron saints with sea procession. June 29-30.
- [Festa di San Vito](https://www.comune.positano.it) - Positano patron saint celebration. June 15.
- [Festa di San Pantaleone](https://it.wikipedia.org/wiki/Duomo_di_Ravello) - Ravello patron saint feast in the Duomo. July 27.
- [Ravello Festival](https://www.ravellofestival.it) - Classical music festival in Villa Rufolo. July-September.
- [Madonna dell'Assunta](https://it.wikipedia.org/wiki/Collegiata_di_Santa_Maria_Assunta_(Positano)) - Positano Assumption feast with fireworks over the bay. August 14-16.
- [Madonna Costantinopoli](https://visitmaiori.it/festa-dellassunta/) - Maiori summer patron feast. August 15.
- [Madonna della Neve](https://www.comune.tramonti.sa.it/) - Tramonti mountain sanctuary pilgrimage. August 5.
- [Festa di Santa Trofimena](https://it.wikipedia.org/wiki/Basilica_di_Santa_Trofimena) - Minori patron saint celebration. November 13.
- [Sagra del Pesce](https://www.sagradelpescecetara.it) - Cetara traditional fish festival. August 15-18.
- [Festa della Ceramica](https://www.festadellaceramica.it) - Vietri sul Mare historic ceramics festival. September 1-8.
- [Sagra del Limone](https://www.sagradellimone.it) - Amalfi lemon festival celebrating Sfusato Amalfitano. September 10-12.

### Cilento

- [Paestum Festival](https://www.paestumfestival.it) - Music and performing arts among Greek temples. July-August.
- [Festa di San Costabile](https://www.comune.castellabate.sa.it/novita/notizie/novita_428.html) - Castellabate patron saint feast. April 16-17.
- [Madonna Costantinopoli di Agropoli](https://it.wikipedia.org/wiki/Agropoli) - Traditional sea procession from the port. July 24.
- [San Marco Evangelista](https://it.wikipedia.org/wiki/San_Marco_di_Castellabate) - Agropoli and Castellabate patron celebrations. April 25.
- [San Giovanni Battista](https://it.wikipedia.org/wiki/Battistero_di_San_Giovanni_in_Fonte) - Midsummer celebration with bonfires. June 24.
- [Beata Vergine del Carmelo](http://www.comune.piaggine.sa.it/Vivere-il-Comune/Eventi/Madonna-del-Carmelo) - Widespread coastal and mountain patron feasts. July 16.
- [Sant'Antonio da Padova](https://www.comune.roccadaspide.sa.it/vivere_il_comune/eventi/evento_3.html) - Traditional celebrations across 35+ Cilento villages. June 13.
- [Madonna dell'Assunta](https://www.comune.castellabate.sa.it/vivere_il_comune/luoghi/luogo_5.html) - Midsummer processions throughout the Cilento. August 15.
- [San Rocco](https://www.san-rocco.it/) - Historic patron celebrations in rural Cilento. August 16.
- [Festa di Santa Maria degli Angeli](https://it.wikipedia.org/wiki/San_Severino_(Centola)) - San Severino di Centola medieval village feast. August 2.
- [Festa di Sant'Apollonio](https://it.wikipedia.org/wiki/Centola) - Centola patron saint feast. May 22.
- [Festa di San Vito](https://www.comune.sangiannoaapiro.it) - Palinuro patron saint celebration. June 15.
- [Madonna del Carmelo di Palinuro](https://it.wikipedia.org/wiki/Capo_Palinuro) - Palinuro fishermen celebration. July 16.
- [Festa di San Rocco di Palinuro](https://www.openstreetmap.org/?mlat=40.03&mlon=15.28#map=16/40.03/15.28) - Coastal procession in Palinuro. August 16.
- [Sant'Antonio al Porto](https://www.openstreetmap.org/?mlat=40.0298&mlon=15.2863#map=16/40.0298/15.2863) - Palinuro port blessing. September 25.
- [Festa di Santa Lucia](https://comune.polla.sa.it/) - Polla historic winter festival. December 13.
- [Cilento Golfo Film Festival](https://www.cilentogolfofilmfestival.it) - Cinema and culture festival in Palinuro. August 20-25.
- [Musica & Parole](https://www.paestum.museum) - Acoustic concerts at Paestum and Velia archaeological parks. August 1-23.

### Sagre (Cilento)

- [Festa della Cipolla di Vatolla](https://www.cipolladivatolla.it/la-festa/) - Sweet onion gastronomic festival. August 1-2.
- [Sagra del Cavatiello](https://comune.maglianovetere.sa.it/Vivere-il-comune/Eventi/Sagra-del-Cavatiello-Maglianese) - Magliano Vetere handmade pasta festival. July 31 - August 6.
- [Sagra della Mozzarella ind'a Murtedda](https://it.wikipedia.org/wiki/Novi_Velia) - Novi Velia cheese wrapped in myrtle branches. August 8-13.
- [Festa dei Ceci di Cicerale](https://www.comune.cicerale.sa.it/vivere_il_comune/eventi/evento_1.html) - Slow Food Presidium chickpea festival. August 11-14.
- [Sagra del Fusillo Felittese](https://www.prolocofelitto.it/sagra-del-fusillo-felittese/) - Slow Food handmade long fusillo festival in Felitto. August 13-23.
- [Festa del Vino](https://comune.castelsanlorenzo.sa.it/) - Castel San Lorenzo DOC wine celebration. August 13-18.
- [Sagra dei Ciccimmaretati](https://comune.stio.sa.it/vivere-il-comune/eventi/sagra-dei-piatti-poveri-ciccimaritati/) - Stio ancient legume soup celebration. August 17-23.
- [Festa del Maiale Paesano](https://www.comune.roccadaspide.sa.it/) - Gastronomic festival in Roccadaspide. August 18-20.
- [Festa del Fico Bianco del Cilento](https://it.wikipedia.org/wiki/Fico_bianco_del_Cilento) - DOP white fig celebration in Giungano. August 20-24.

## Luci d'Artista

> 2026-2027 edition: switch-on announced for Saturday November 7 2026, in the afternoon, weather permitting. Free entry.

The most important Christmas event in Southern Italy. Since 2006, Salerno transforms into an open-air light museum with works by contemporary artists.

### 2026-2027 edition

What is confirmed (checked 2026-11-06):

- [SalernoToday, 5 November 2026](https://www.salernotoday.it/cronaca/luci-artista-data-accensione-de-luca-7-novembre-2026.html) - The mayor announced the switch-on for Saturday November 7 2026, in the afternoon, weather permitting. First-evening route: a new terracotta warriors installation behind the Teatro Pasolini, then the Villa Comunale (installations for children), the historical center, Portanova and the Rotonda, ending in Pastena. Trenitalia adds 19 weekend trains (Salerno - Arechi, Salerno - Napoli Campi Flegrei, Salerno - Caserta) from November 7 2026 to January 6 2027.
- [Mobility during Luci d'Artista](https://cultura.comune.salerno.it/lucidartista/mobilita/) - Official Comune di Salerno page on how to reach the city, parking, shuttles and trains.

Not published yet, so not listed here: the list of 2026-2027 installations, the 2026-2027 map, opening hours and the official end date. On 2026-11-06 the Comune's [Opere page](https://cultura.comune.salerno.it/lucidartista/opere/) says the map and details of the new installations will be available in the coming days. January 6 2027 is the end date of the Trenitalia extra trains, not an official end date of the lights.

The former address `salernolucidartista.eu` does not resolve (DNS) as of 2026-11-06 and is no longer linked.

### Installations of the 2025-2026 edition (archive)

Edition of November 14 2025 - February 1 2026 ([Comune archive](https://cultura.comune.salerno.it/lucidartista/archivio-luci-dartista/)). Not the 2026-2027 list, which is not yet published.

| #   | Name                           | Location                     | Artist                  |
| --- | ------------------------------ | ---------------------------- | ----------------------- |
| 1   | Giardino Preistorico           | Villa Comunale               | Luca Pannoli / Ondesign |
| 2   | Percorso Fiorito               | Centro Storico               | —                       |
| 3   | Noi siamo Natura               | Via Mercanti                 | Luca Pannoli            |
| 4   | La danza delle meduse          | Piazza Sedile del Campo      | Luca Pannoli / Ondesign |
| 5   | …e le stelle stanno a guardare | Piazza Flavio Gioia          | Luca Pannoli / Ondesign |
| 6   | Albero di Natale               | Piazza Portanova             | —                       |
| 7   | Angeli                         | Via Duomo                    | —                       |
| 8   | Colorare Salerno               | Piazza Sant'Agostino         | Luca Pannoli            |
| 9   | Il mare d'inverno              | Corso Vittorio Emanuele      | Luca Pannoli            |
| 10  | Locomotiva dei fiori           | Piazza Vittorio Veneto       | —                       |
| 11  | Giochi di biglie               | Piazza Caduti di Brescia     | —                       |
| 12  | Paesaggio Polare               | Piazza Gian Camillo Gloriosi | —                       |
| 13  | Albero natalizio con sfere     | Piazza Monsignor Grasso      | —                       |
| 14  | Palme Dorate                   | Arenile Santa Teresa         | —                       |
| 15  | I Fiori del Mare               | Piazza della Libertà         | Luca Pannoli / Ondesign |
| 16  | Partitura d'aMARE              | Sottopiazza della Libertà    | Luca Pannoli / Ondesign |
| 17  | Alberi Magici                  | Piazza San Francesco         | —                       |
| 18  | La fata delle farfalle         | Largo Dogana Regia           | —                       |
| 19  | Madonna con Bambino            | Complesso di Santa Sofia     | Eduardo Giannattasio    |
| 20  | Rami Dorati                    | Via del Carmine              | —                       |
| 21  | Foglie d'Argento               | Via Trento                   | —                       |
| 22  | Alberi Innevati                | Corso Garibaldi              | —                       |
| 23  | Metamorphosis                  | Via Volpe                    | Eliana Petrizzi         |
| 24  | Il Mito                        | Via Nizza                    | Nello Ferrigno          |
| 25  | Sfere-Mondi                    | Via Ventimiglia              | —                       |
| 26  | Giochi d'Acqua                 | Via Santa Margherita         | —                       |
| 27  | Vele                           | Via Cocchia                  | —                       |
| 28  | Onde e Vele                    | Via Diaz                     | —                       |
| 29  | Circus                         | Via Memoli                   | Luca Pannoli            |
| 30  | Accendi il tuo futuro          | Via Arce                     | Cooperativa Fili d'Erba |
| 31  | Sei Tu il Regalo Più Bello     | Piazza Dante                 | Luca Pannoli            |
| 32  | Le Parole dei Bambini          | Via Settimio Mobilio         | Roberto Castaldo        |
| 33  | Natività                       | Chiesa SS. Crocifisso        | Eduardo Giannattasio    |
| 34  | Moonlight                      | Piazza Dante                 | Luca Pannoli            |
| 35  | Don Chisciotte                 | Piazza Vittorio Veneto       | Eduardo Giannattasio    |
| 36  | Annunciazione                  | Chiesa del Sacro Cuore       | Eduardo Giannattasio    |

### Related Events During Luci d'Artista

Related events include MeraviglioSA Christmas city in the Mirabile complex (December 5 - January 6), Fiabe d'artista theater for children at Teatro Augusteo, and gospel and jazz street concerts throughout the period.

## Map

Interactive map with filters for zona, tipo, and search: [Open Map](https://autcir.github.io/awesome-salerno/)

- [Event calendar](https://autcir.github.io/awesome-salerno/calendar.html) - 50 events by date with zone filters.
- [Statistics dashboard](https://autcir.github.io/awesome-salerno/stats.html) - Charts by zone, type and top cities.

## Autonomous Ingestion Pipeline

Events are ingested every morning by a systemd timer on the project's own server (`scripts/soliso_ingest.sh`), which runs the headless browser, writes the events, and pushes them to the `dati/eventi-automatici` branch for review.

> Autonomous Ingestion Pipeline: Events are refreshed daily by a dedicated systemd timer on the project's infrastructure (`scripts/soliso_ingest.sh`) using obscura stealth fetch. Scraped records are strictly quarantined in `data/eventi_scraped.json` with full source provenance, keeping curated datasets immutably verified.

## API

JSON API with fuzzy search, filters, and GeoJSON export.

```bash
python3 api/server.py
```

| Endpoint                    | Description                                           |
| --------------------------- | ----------------------------------------------------- |
| `GET /api/sentieri`         | All trails (1658)                                     |
| `GET /api/monumenti`        | All monuments (3479)                                  |
| `GET /api/spiagge`          | All beaches (78)                                      |
| `GET /api/panorami`         | All viewpoints (253)                                  |
| `GET /api/parchi`           | All parks (12)                                        |
| `GET /api/eventi`           | All events (50)                                       |
| `GET /api/all`              | All data (5530)                                       |
| `GET /api/geojson`          | GeoJSON format for GIS                                |
| `GET /api/cities`           | List of all 103 cities                                |
| `GET /api/search?q=<query>` | Fuzzy search                                          |
| `GET /api/oggi?giorni=<n>`  | What's on now — curated + scraped, counted separately |
| `GET /api/sources`          | The source registry, with measured status and licence |
| `GET /api/health`           | Status, event counts, last ingest timestamp           |

**Live events (`/api/oggi`).** Events are refreshed daily by
[`scripts/ingest_events.py`](scripts/ingest_events.py), which reads the source
registry in [`data/sources.json`](data/sources.json) and collects only from
sources measured as reachable. Every scraped record carries `curated: false`,
its `source`, `license`, `retrieved_at` and `provenance` — and is kept in
`data/eventi_scraped.json`, never mixed into the curated `data/eventi.json`.
If an ingest returns nothing, the previous file is kept: an empty result is
never published as success.

```bash
curl "http://localhost:8080/api/oggi?giorni=14&citta=Salerno"
python3 scripts/ingest_events.py --self-check   # verifies the parsers, no network
```

**Filter by zone:**

```bash
curl "http://localhost:8080/api/sentieri?zona=costiera"
curl "http://localhost:8080/api/monumenti?zona=cilento"
```

**Filter by type:**

```bash
curl "http://localhost:8080/api/monumenti?tipo=chiesa"
curl "http://localhost:8080/api/monumenti?tipo=castello"
```

**Filter by city:**

```bash
curl "http://localhost:8080/api/all?citta=Salerno"
curl "http://localhost:8080/api/all?citta=Amalfi&tipo=chiesa"
```

**Filter by quartiere (Salerno only):**

```bash
curl "http://localhost:8080/api/all?citta=Salerno&quartiere=Centro Storico"
```

**Search (fuzzy matching):**

```bash
curl "http://localhost:8080/api/search?q=paestum"
curl "http://localhost:8080/api/search?q=ravello"
curl "http://localhost:8080/api/search?q=chiesa+salerno"
```

**GeoJSON export:**

```bash
curl "http://localhost:8080/api/geojson" > awesome-salerno.geojson
```

**KML/KMZ download:**

- [KML export](https://autcir.github.io/awesome-salerno/data/awesome-salerno.kml) - All 5530 POI for Google Earth.
- [KMZ export](https://autcir.github.io/awesome-salerno/data/awesome-salerno.kmz) - Compressed KML for mobile apps.

**Voice assistant:**

- [Voice skill](https://autcir.github.io/awesome-salerno/data/voice-assistant.json) - FindPOI, NextEvent and POIDetails intents in `data/voice-assistant.json`.

**RSS feed for events:**

```xml
https://autcir.github.io/awesome-salerno/data/events.xml
```

## Ask Salerno

Ask a question in Italian and get answers that cite the dataset:
[Ask Salerno](https://autcir.github.io/awesome-salerno/ask.html)

Retrieval (BM25 with a crude Italian stemmer) runs in the browser over
`chunks.jsonl` - no API key, no server, nothing generated. Every answer is a
real list entry with its source and verification date. For LLM-written answers,
point an MCP client at `mcp/server.py` or index the chunks in Qdrant.

`node scripts/test_ask.js` runs the page's own retrieval under node against the
real data.

## Monthly digest

Upcoming events, dataset changes and link health, one page per month:
[digest](https://autcir.github.io/awesome-salerno/digest/index.md)

```bash
python3 scripts/build_digest.py            # current month
python3 scripts/build_digest.py 2026-01    # a specific one
```

`.github/workflows/digest.yml` builds it on the 1st of each month. The
"what changed" section is read from Git history, so it cannot drift from the
repo.

## Data quality

Every POI carries a `last_verified` date (`YYYY-MM-DD`).

`.github/workflows/link-check.yml` runs every Monday and does three things:
`verify_links.py --fix` checks every external link, stamps the reachable ones
and swaps a dead one for the OpenStreetMap link built from the POI coordinates
(the original stays in `link_rotto`); `relink_wikipedia.py --apply` then puts a
Wikipedia article back wherever one exists whose own coordinates land near the
POI; whatever is left is reported in `data/broken_links.json` and in an issue
labelled `needs-verification`. OpenStreetMap links are generated from the
coordinates, so they are not requested and not stamped: they carry
`link_type: osm_generated`. `last_verified` moves only when a real request to an
external link succeeded; `last_checked` and `last_status` record every attempt.
The map shows a "to be verified" badge for anything older than 180 days.

An official source beats both fallbacks, so the issue is worth reading: the
automation keeps entries usable, it does not make them good.

```bash
python3 scripts/verify_links.py --stale-days 30
```

Inclusion and exclusion rules: see `docs/criteria.md`.

## RAG dataset

One chunk per POI, ready to embed - `data/rag/chunks.jsonl`, 5530 lines. It derives from the dataset, so the per-source
licences in `DATA-LICENSES.md` apply (OpenStreetMap data is ODbL).

```bash
python3 scripts/build_rag.py            # rebuild the JSONL
python3 scripts/build_rag.py --qdrant   # embed + upsert into Qdrant
```

Each line carries the searchable `text` plus `id`, `categoria`, `tipo`, `zona`,
`citta`, `quartiere`, `lat`, `lng`, `link` and `last_verified` as payload, so a
retriever can filter before it ranks. The Qdrant upload needs
`pip install "qdrant-client[fastembed]"`, embeds locally with
`paraphrase-multilingual-MiniLM-L12-v2` (384 dims, cosine - the POI text is
Italian) and creates keyword indexes on `categoria`, `tipo`, `zona`, `citta` and
`quartiere`. Reads `QDRANT_URL`, `QDRANT_API_KEY`, `QDRANT_COLLECTION` and
`QDRANT_MODEL`. Point ids are a stable hash of the POI id, so re-running
overwrites instead of duplicating.

Hosted copy: `https://autcir.github.io/awesome-salerno/data/rag/chunks.jsonl`

## MCP server

Query the dataset from any MCP client (Claude Code, Claude Desktop). Stdlib
only, no dependencies.

```json
{
  "mcpServers": {
    "awesome-salerno": {
      "command": "python3",
      "args": ["/path/to/awesome-salerno/mcp/server.py"]
    }
  }
}
```

| Tool                 | Description                                                     |
| -------------------- | --------------------------------------------------------------- |
| `search_poi`         | Fuzzy search with `categoria`, `zona`, `tipo`, `citta` filters  |
| `get_poi`            | Full record by `id`                                             |
| `nearby_poi`         | POI within a radius in km of a GPS point, nearest first         |
| `list_events`        | Events in a date window, optionally by city (curated + scraped) |
| `search_rag`         | Semantic / keyword search over the 5530 RAG dataset chunks      |
| `get_sources_status` | Live status, coverage and licenses of monitored sources         |


## Architecture & Data Pipeline

The project connects open source geospatial data, automated ingestion, and AI consumer surfaces:

```text
  [OpenStreetMap / Overpass] ──┐
  [PA Comuni / Istituzionali]  ──┼──> [scripts/ingest_events.py] ──> [data/*.json] ──┬──> [Interactive Web Map]
  [SalernoToday & Testate]    ──┤     (obscura stealth fetch)       (5530 POI)      ├──> [REST API server.py]
  [Luci d'Artista Ufficiale]  ──┘                                                   ├──> [MCP Server stdlib]
                                                                                    └──> [SalernOS Civic Core]
```

**Ingest & Freshness**: Daily headless fetch runs on a dedicated systemd timer via obscura, strictly isolating scraped records (`curated: false`) from curated records.
<br />
**Quality & Contracts**: Every update enforces JSON Schema validation and bit-exact parity with the SalernOS sovereign catalog.
<br />
**Distribution**: Data is served via static GeoJSON/KML on GitHub Pages, JSON REST endpoints, and stdlib Model Context Protocol (MCP).

## Quickstart

### Python & Data Science (Pandas / GeoPandas)

```python
import json
import pandas as pd

# Load monuments
with open("data/monumenti.json") as f:
    df = pd.DataFrame(json.load(f))

# Filter in-scope Salerno points
salerno_df = df[(df["citta"] == "Salerno") & (df["in_ambito"] == True)]
print(f"Loaded {len(salerno_df)} verified monuments in Salerno")
```

### QGIS / GIS Visualization

Import `data/awesome-salerno.geojson` directly into QGIS as a vector layer or open `data/awesome-salerno.kml` in Google Earth.

### Run Local API & MCP Server

```bash
# Start JSON API
python3 api/server.py

# Run MCP Demo / Test Suite
npm test
```

## Citation

If you use this dataset, API, or tooling in research, publications, or public services, please cite:

```bibtex
@software{awesome_salerno_2026,
  author = {Autuori, Ciro and contributors},
  title = {Awesome Salerno: The Curated Open Tourism Dataset for Salerno, Amalfi Coast and Cilento},
  year = {2026},
  url = {https://github.com/autcir/awesome-salerno},
  version = {1.0.0}
}
```

See `CITATION.cff` for the machine-readable citation metadata conforming to CFF 1.2.0.

## Contributing

Contributions are welcome! Please read `CONTRIBUTING.md` and `docs/criteria.md` before submitting a Pull Request.

**Rules:**
1. Only verifiable data from public sources (no invented data, no spam)
2. Accurate GPS coordinates required (`lat` 39–42, `lng` 14–16)
3. Links to official sources, OpenStreetMap or Wikipedia
4. Consistent JSON format matching `schema/` definitions
5. Every contribution must pass `npm test` (`awesome-lint`, ask tests, MCP demo, er0s contract)

<!-- lint ignore awesome-license -->


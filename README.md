<p align="center"><img src="assets/banner.svg" width="100%" alt="Australia: 42,982 API endpoints for AI agents. agentpopulation.com."></p>

# Australia API endpoints

**42,982 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 332 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Australia_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 42,982.

Selection rule: rows where `country` is `AU` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Australia_API_Endpoints_AgentPopulation_part01.csv.gz` | 42,982 |
| `data/Australia_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Australia_API_Services_AgentPopulation.csv` | 332 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| auspass.edu.au | auspass.edu.au | 4,571 |
| QSpatial Live (ArcGIS Online) | services1.arcgis.com | 3,180 |
| data.sa.gov.au | data.sa.gov.au | 2,428 |
| services.slip.wa.gov.au | services.slip.wa.gov.au | 1,773 |
| public-services.slip.wa.gov.au | public-services.slip.wa.gov.au | 1,734 |
| Adelaide City Council (ArcGIS Online) | services.arcgis.com | 1,656 |
| The University of Melbourne (ArcGIS Online) | services6.arcgis.com | 1,582 |
| www.data.act.gov.au | www.data.act.gov.au | 1,509 |
| Flinders University (ArcGIS Online) | services1.arcgis.com | 1,440 |
| data.api.abs.gov.au | data.api.abs.gov.au | 1,228 |

## Examples

- [DBCA Long Trails (DBCA-027)](https://catalogue.data.wa.gov.au/api/3/action/datastore_search?resource_id=553e646a-0bff-406f-8c45-85c733642f0f&limit=5) · catalogue.data.wa.gov.au · 2026-12-16
- [SLIP\_Public\_Services/Environment\_WFS / Swan Coastal Plain and Perth-Peel Native](https://public-services.slip.wa.gov.au/public/rest/services/SLIP_Public_Services/Environment_WFS/MapServer/131/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · public-services.slip.wa.gov.au · 2026-12-16
- [Columns level 2](https://services1.arcgis.com/DSJq1MrJ8wkZdxYE/arcgis/rest/services/Earth_Sciences_Building__Level_2____Portfolio_v1_WFL1/FeatureServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Flinders University (ArcGIS Online) · 2026-12-17
- [Postcodes of Australia (2016)](https://services.arcgis.com/82C0E4OYu0hT3hkh/arcgis/rest/services/2016_TRUST_Research/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · CSIRO (ArcGIS Online) · 2026-12-19
- [Near Me Community Centres A](https://services1.arcgis.com/o2uOINLfbzW2zEYE/arcgis/rest/services/Near_Me_Community_Centres_A/FeatureServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · City of Port Adelaide Enfield (ArcGIS Online) · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 34,652, csv 4,936, xml 2,996, geojson 398.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).

<p align="center"><img src="assets/banner.svg" width="100%" alt="Wetlands: 13,258 API endpoints for AI agents. agentpopulation.com."></p>

# Wetlands API endpoints

**13,258 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2,721 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Wetlands_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 13,258.

Selection rule: rows whose title contains one of these words: `wetland, wetlands, marsh`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Wetlands_API_Endpoints_AgentPopulation_part01.csv.gz` | 13,258 |
| `data/Wetlands_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Wetlands_API_Services_AgentPopulation.csv` | 2,721 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| arcserver2.mccormicktaylor.com | arcserver2.mccormicktaylor.com | 807 |
| cmtmaps.cmtengr.com | cmtmaps.cmtengr.com | 420 |
| ArcGIS organization 6Miy5NqQWjMYTGFY | services2.arcgis.com | 216 |
| The Nature Conservancy (ArcGIS Online) | services.arcgis.com | 161 |
| enterprise.gisdata.mn.gov | enterprise.gisdata.mn.gov | 137 |
| dnrmaps.wi.gov | dnrmaps.wi.gov | 121 |
| ArcGIS organization FKurys6L1rsymCO4 | services7.arcgis.com | 98 |
| ArcGIS organization Ndi1QSsLBM7IsTBy | services5.arcgis.com | 89 |
| opendata.maryland.gov | opendata.maryland.gov | 77 |
| Biohabitats (ArcGIS Online) | services5.arcgis.com | 74 |

## Examples

- [Wetlands](https://data.everettwa.gov/resource/gpp6-z4zg.json?$limit=5) · data.everettwa.gov · 2026-12-16
- [Emergent Herbaceous Wetlands](https://services1.arcgis.com/PsDtSYIjNsyfjwcX/arcgis/rest/services/Cross_Acceptance_Landcover_Changes_2001_2021_WFL1/FeatureServer/7/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Monmouth County NJ GIS (ArcGIS Online) · 2026-12-19
- [Existing Wetland Field Delineated](https://services7.arcgis.com/FKurys6L1rsymCO4/arcgis/rest/services/Gray_s_Branch__LLC_WFL1/FeatureServer/61/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization FKurys6L1rsymCO4 · 2026-12-19
- [DHI Salt Marsh 2080 SE](https://services1.arcgis.com/JnKVfSMICZPyPK8l/arcgis/rest/services/DHI_Salt_Marsh_2080_SE/FeatureServer/8/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization JnKVfSMICZPyPK8l · 2026-12-20
- [Hosted/hocobaco\_Wetlands / hocobaco\_Wetlands](https://portal1-geo.sabu.mtu.edu/server/rest/services/Hosted/hocobaco_Wetlands/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · portal1-geo.sabu.mtu.edu · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 12,703, geojson 472, xml 49, csv 34.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).

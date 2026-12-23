# Japan IT Portfolio — 2027
Nine practical web applications for Japan plus the separately published [ShiftFlow](https://github.com/shubarnoshaharior-cloud/shiftflow) scheduling project. They share a responsive shell and local SQLite service, so recruiters can launch the entire suite with one command. No subscription, API key, external database hosting, or paid inference is necessary.

[日本語 README](README.ja.md)

## Quick start
Requires Node.js 22.13+ with the built-in SQLite module.

```bash
npm start
# Open http://127.0.0.1:8788
npm test
```

Use the sidebar to switch among independent modules. The server binds to loopback only; a local SQLite file persists your records. Do not expose this local demo to the public Internet without production authentication, record ownership checks, rate limiting and deployment review. Delete the local database only if you intentionally want to remove your records. The demo begins empty and does not invent live data.

## Projects

| Project | Route | What works |
|---|---|---|
| SmartSpend Japan | `/#spend` | Japanese/English browser OCR, editable receipt fields, categorized expense records, category totals, CSV |
| Shukatsu Manager | `/#jobs` | Company applications, interview stages, deadlines, search, editable records, CSV |
| StockPilot | `/#stock` | Unique SKU validation, stock levels/adjustments, reorder indicators, inventory value, optional native barcode detection |
| LeadzBridge CRM | `/#crm` | Leads, sales pipeline, dates and estimated deal values, CSV |
| FoodLens Japan | `/#food` | Open Food Facts barcode lookup, product/ingredient/allergen data, save/search records; native scan where supported |
| GomiNavi | `/#gomi` | Hiroshima City category search, official links, user-confirmed dates and personal collection calendar |
| Japan Safety Companion | `/#safety` | Open-Meteo local forecast for five Japanese cities, preparedness checklist, official hazard/alert links |
| BusTrack Japan | `/#bus` | Hiroshima Electric Railway GTFS-JP ZIP import or download, stop search, service-calendar-filtered planned departures; GTFS-Realtime vehicle GPS |
| FlipLens AI | `/#flip` | Local Ollama image analysis, editable product name, eBay sold-listings link, user-entered comparable resale estimate, JPY/USD profit calculator |
| ShiftFlow | [separate repository](https://github.com/shubarnoshaharior-cloud/shiftflow) | Employee scheduling and attendance, tested local SQLite version |

## Architecture
```mermaid
flowchart LR
 UI[Nine browser applications] --> API[Node HTTP API]
 API --> DB[(Local SQLite)]
 API --> FOOD[Open Food Facts]
 API --> WEATHER[Open-Meteo]
 API --> GTFS[Hiroshima GTFS]
 API --> AI[Local Ollama]
 UI --> OCR[Tesseract browser OCR]
```

All apps share the API/storage layer, but have dedicated frontend modules and validation fields. Local CSV export is included. The server validates record schemas and checks unique stock SKUs. The browser does not need access tokens.

## Free integration setup
- **SmartSpend OCR:** first use fetches the pinned Tesseract.js library and Japanese/English OCR model assets. Receipt recognition runs in your browser; review results before saving.
- **FoodLens:** direct Open Food Facts v2 endpoint, app user-agent and manual lookup. Data may be absent/incomplete. Always inspect actual labels for allergies. No automatic ingredient translation beyond available Japanese/English metadata.
- **BusTrack:** the provider's published Hiroden feeds are used. If download fails, download the current GTFS ZIP yourself from the official association site and import it. GPS vehicle reports use a 30-second cache to avoid excessive requests. Timetables are planned departures, not actual arrival predictions. After-midnight prior-service-day departures and GTFS-Realtime TripUpdate predictions are not implemented. Imported schedules are in memory; favorite stops persist.
- **FlipLens:** install Ollama from its official site and run `ollama pull gemma3:4b`, then keep the local service running. The optional environment variable OLLAMA_VISION_MODEL selects a locally installed vision model. Image analysis sends the image only to localhost. Model results can be wrong and do not authenticate products. Prices are manually verified using external marketplace searches. No live sold-price API is integrated; no currency conversion is implied.
- **Safety Companion:** weather data is a forecast, not official emergency alerts. Use official hazard maps and JMA guidance. The free Open-Meteo hosted endpoint is for noncommercial usage and rate limited.
- **GomiNavi:** categories reflect Hiroshima City guidance. Collection days vary by actual address; input confirmed dates from municipal sources. This is not a municipal calendar feed.

## Research and attribution
- Hiroshima Bus Association [GTFS open data, CC0](https://www.bus-kyo.or.jp/gtfs-open-data).
- [GTFS Realtime vehicle positions](https://gtfs.org/documentation/realtime/feed-entities/vehicle-positions/).
- [Hiroshima City English guide](https://www.city.hiroshima.lg.jp/english/everyday/1029824/1009842.html).
- [Open-Meteo documentation](https://open-meteo.com/en/docs), [terms and free limits](https://open-meteo.com/en/pricing).
- [Open Food Facts product lookup](https://openfoodfacts.github.io/documentation/docs/Product-Opener/v2/products/get-product-by-code/).
- [Tesseract.js](https://tesseract.projectnaptha.com/), [examples](https://github.com/naptha/tesseract.js/blob/master/docs/examples.md).
- [Ollama local API](https://docs.ollama.com/api/generate).

## Validation and limitations
Run `npm test` for eight automated tests covering all nine storage namespaces, duplicate SKUs, CSV, GTFS service exceptions, real-time protobuf decoding, OCR extraction logic, resale math, and malformed external requests. The test fixtures are test-only, not shown as real data. The public network endpoints, full OCR inference, local vision model and browser camera had not been end-to-end tested in the restricted development environment. Each has an explicit error state and manual workflow. No real employee, receipt, contact, or customer data is included. This is a runnable portfolio project, not a hardened multi-user production SaaS.

## Interview explanation
Describe which problem the module addresses, why the design uses SQLite and public data, how input is validated, how offline/provider failures are handled, and the distinction between planned/live data and local inference.

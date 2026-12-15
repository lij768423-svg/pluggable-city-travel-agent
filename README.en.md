# Xingji · A city travel planner for Web and MCP

[Official site](https://melancholy.live/) · [简体中文](README.md) · [Quick start](#quick-start) · [Example itinerary](#example-itinerary) · [Add a city](#add-a-city)

Plan 1–5 days in a city through a web form or an MCP client, then explore each day on a map. **A model or rules pick the stops. OR-Tools orders them. The planner checks timing, walking distance and cost.**

## Demo

Ten cities share one planner. Each brings its own configuration and data. [Try Hangzhou without a key →](#quick-start)

![Planning two days in Hangzhou, from the questionnaire to the schedule and map](docs/assets/hangzhou.gif)

**Hangzhou · 2 days · 6 visits · 4 meals · estimated ¥368 per person.** Browser capture with pauses trimmed. Rules selected the stops and travel estimates informed the schedule. The map replays eight walking and driving routes returned by AMap, four per day.

## Quick start

**No account or API keys required.** Install Git, Python 3.12+, uv, Node.js 22 and npm. Run these commands in order in one macOS or Linux shell. Dependencies, the dataset and map tiles require network access. The UI is in Chinese.

**1. Clone the repository and install backend dependencies**

```bash
git clone https://github.com/lij768423-svg/pluggable-city-travel-agent.git
cd pluggable-city-travel-agent/backend
cp .env.example .env
uv sync --frozen
```

**2. Fetch the Hangzhou tables and build the web app**

```bash
uv run python scripts/fetch_data.py --city hangzhou
cd ../frontend
npm ci
npm run build
cd ../backend
```

**3. Start the local server**

```bash
TTA_OFFLINE=1 uv run uvicorn app.api:app --host 127.0.0.1 --port 18600
```

**4. Open [Xingji](http://127.0.0.1:18600/) and try the same preferences**

- Choose **杭州** (Hangzhou) → **自己选** (questionnaire). Pick 博物馆展览 (museums) and 人文历史 (history). Select 慢慢逛 (relaxed), 打车 (taxi) and 早点休息 (early finish).
- Click 继续 (continue), enter `1000` per person and pick 当地特色 (local food). Continue, choose 2 天 (two days) and 朋友 (friends). Pick a date and leave the starting point open.
- **Leave 补充说明 (extra notes) blank.** At the bottom, choose **规划设置** (settings) → **纯规则打分选点** (rule scoring) → **保存选择** (save) → **生成行程** (generate).

> **The keyless demo shows markers and estimates.** To load road directions, configure `AMAP_WEB_KEY` and disable offline mode.
>
> Model selection is the default. Chat and free-text notes also use a model. With `TTA_OFFLINE=1`, model requests fail on a cache miss. If a missing SOCKS dependency blocks setup and an HTTP proxy is available, run `unset ALL_PROXY all_proxy` in this shell and retry the download and launch.

## How the planner makes decisions

- **Quick suggestions.** Select 一键推荐 in chat to fill an editable trip ticket with defaults. This step uses no model. Confirming the trip uses model-based selection and requires a configured provider.
- **Time windows.** The planner retrieves places from the city catalog, groups them by area and schedules visits around opening hours and travel time. It can try up to three repair rounds and flags gaps for review.
- **Site boundaries.** Stops inside one attraction can share a visit. For linear sights such as Su Causeway, the next leg can start at the opposite end from the entrance.
- **Editable days.** Preview costs and walking distance before swapping a restaurant or attraction or changing the pace of a day. Confirm or undo changes. Multi-day trips with no fixed origin can compare travel times from lodging areas.

## Example itinerary

![Day one timeline, mapped stops and cost breakdown](docs/assets/itinerary.webp)

The demo uses April 10–11, 2027. Selected stops are shown in local time.

| Day | Time | Stop |
| --- | --- | --- |
| 1 | 09:30–10:15 | Su Dongpo Memorial Hall |
| 1 | 10:33–13:03 | Hangzhou Museum |
| 1 | 14:14–16:44 | Hu Qing Yu Tang Chinese Medicine Museum |
| 2 | 13:33–16:03 | Hangzhou Confucius Temple |

Admission ¥50 + meals ¥313 + estimated transport ¥5. Lodging and travel to Hangzhou are excluded. An open origin also excludes travel to the first and from the last stop. Loading directions did not recalculate the schedule or costs. The dataset is a snapshot. Verify hours, reservations, fares and dietary needs.

[Questionnaire](docs/assets/preferences.webp) · [Planning progress](docs/assets/planning.webp)

## Architecture

```mermaid
flowchart TD
  W["Vue 3 · Web"] --> U["FastAPI · form or natural language"]
  U --> R["Retrieve candidates"]
  R --> P["Model, rules or Jev"]
  M["MCP · prepare_trip"] --> C["Client chooses candidate IDs"]
  C --> G["generate_trip"]
  D["City registry and catalog"] --> R
  D --> M
  P --> S["Group by area · OR-Tools time windows"]
  G --> S
  S --> F["Meals and evening activities"]
  F --> V["Validate"]
  V -->|conflict| B["Bounded repair"]
  B -->|changed| S
  B -->|unchanged| E["Optional refinement and result"]
  V -->|done or limit reached| E
```

The [LangGraph workflow](backend/app/graph.py) streams progress to the web app through FastAPI. With MCP, the client selects stops. The server enters the same graph at [scheduling](backend/app/nodes/schedule.py), then runs [validation](backend/app/nodes/validate.py) and [repair](backend/app/nodes/repair.py).

## Configuration

The quick start works with blank keys in [backend/.env.example](backend/.env.example). A minimal Hangzhou-only `backend/.env` looks like this.

```dotenv
TTA_CITIES=hangzhou
LLM_API_KEY=
AMAP_WEB_KEY=
AMAP_JS_KEY=
AMAP_JS_SECURITY=
```

| Use case | Settings |
| --- | --- |
| Chat or model selection | Set `LLM_API_KEY`, `LLM_BASE_URL` and `LLM_MODEL` for an OpenAI-compatible provider. Leave `LLM_THINKING` blank if unsupported. Restart without the `TTA_OFFLINE=1` prefix. |
| Live routes and place lookups | Set `AMAP_WEB_KEY` and disable offline mode. The web planner can use estimates without this key. |
| AMap JS map | Set `AMAP_JS_KEY` and `AMAP_JS_SECURITY`. The demo uses Leaflet with AMap tiles. |
| Experimental Jev scoring | Set `TYPESAFE_API_KEY`. Failures can fall back to the model. |
| Storage | Export `TTA_DATA_DIR` in the shell before downloading and serving. Both use the repository’s `data/` by default. |

Online services may incur charges. Restrict the browser-visible JS key to your domains. Keep secrets, account databases and history private. For public deployments configure HTTPS, `TTA_PUBLIC_HOSTS`, authentication and rate limits. Some edit sessions and counters live in one process.

### MCP

The [dual-port server](backend/app/mcp_server.py) requires an existing site account in `TTA_MCP_USERNAME`, a random `TTA_MCP_TOKEN` of at least 24 characters and the matching web URL in `TTA_MCP_SITE_URL`. Web defaults to port 18600 and MCP to `http://127.0.0.1:18602/mcp` (Streamable HTTP). Keep MCP on a trusted network.

Use `connect_account` → `prepare_trip` → choose candidate IDs → `generate_trip` → `get_job` → `get_trip`. The server skips model calls but requires route evidence. Only `ready` is final. Review `draft` and treat `data_unavailable` as insufficient evidence. Call `preview_meal_change` before `confirm_meal_change` and confirm only with consent. Use `cancel_job` or `disconnect_account` as needed.

Stop the standalone web server, configure the above values in `backend/.env` with `http://127.0.0.1:18600` as the site URL, then start both listeners from `backend/`.

```bash
uv run python -m app.mcp_server --web-port 18600 --mcp-port 18602
```

## Add a city

The [city registry](backend/app/assets/cities.json) defines boundaries, origins and lodging areas. [City assets](backend/app/assets/cities/) supply stay estimates, area labels and reviews. [Runtime tables](data/README.md) are stored per city. Each plan pins a city and catalog version. Candidate IDs are local to that catalog.

Configurations cover Beijing, Shanghai, Guangzhou, Shenzhen, Chengdu, Chongqing, Wuhan, Hangzhou, Nanjing and Suzhou. For an existing city, download its tables, set e.g. `TTA_CITIES=hangzhou,suzhou` and restart. Preview the onboarding pipeline from `backend/`.

```bash
uv run python scripts/onboard_city.py --name 武汉 --dry-run
```

The [onboarding script](backend/scripts/onboard_city.py) covers configuration, data, tags, travel calibration, areas, review and evaluation. Removing `--dry-run` writes files and may incur model and AMap charges. Cities outside the dataset require `--key` and matching tables.

## Development and contributing

From `backend/`, prepare the other nine cities for the full suite as in [CI](.github/workflows/ci.yml). Some tests skip when optional tags or calibration files are missing.

```bash
for city in beijing shanghai guangzhou shenzhen chengdu chongqing wuhan nanjing suzhou; do
  uv run python scripts/fetch_data.py --city "$city" || break
done
NO_PROXY=127.0.0.1,localhost no_proxy=127.0.0.1,localhost uv run pytest -q
cd ../frontend
npm run build
```

Follow the [contribution guide](CONTRIBUTING.md). Include sanitized inputs, steps and expected behavior. [PUBLIC_RELEASE.json](PUBLIC_RELEASE.json) records export-time hashes. See Git for subsequent changes.

## License

Original code and documentation use the [MIT license](LICENSE). ChinaTravel Sandbox data is CC BY 4.0. The 11 adapted Wikivoyage samples are CC BY-SA 4.0. Map tiles © AMap. See [third-party notices](THIRD_PARTY_NOTICES.md) for photos and other materials.

Community · [LINUX DO](https://linux.do)

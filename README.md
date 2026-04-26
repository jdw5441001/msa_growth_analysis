# 🗺️ Multi-MSA Growth Opportunity Analysis

ZIP5-level demand segmentation for a multi-location services rollup. Reads invoice-level transaction data from Unity Catalog, clusters demand geographically inside each metro, scores each segment on a weighted opportunity index, and generates an executive narrative per MSA via a foundation model — all rendered into an interactive Leaflet dashboard.

## 🎯 What it does

For each target metro (MSA), the notebook:

1. Pulls invoice line items from a Unity Catalog table
2. Aggregates to ZIP5 R12-vs-prior-year metrics (customers, invoices, spend, AOV, YoY customer growth)
3. Runs K-Means (k=4) inside each MSA on those features
4. Assigns each cluster one of four labels by ranking on a weighted opportunity score:
   - **High Opportunity** — strongest combined growth + spend + AOV
   - **Growth Momentum** — high YoY growth, smaller current footprint
   - **Stable / Mature** — established, flat
   - **Underperforming** — low everything
5. Sends the structured segmentation to **Llama 4 Maverick** via Databricks Model Serving and gets back a Pydantic-validated executive report — metro headline, key finding, risk, recommendation, plus per-segment analysis with prescriptive actions
6. Renders the whole thing as a tabbed HTML dashboard with a Voronoi choropleth (one cell per ZIP5), hover tooltips, and a metric switcher (segment / spend / customers / AOV / growth / opportunity)

## 🧱 Stack

- **Databricks Serverless Notebook Compute**
- **PySpark** for the ETL + filter pass
- **scikit-learn** (`KMeans`, `MinMaxScaler`) for clustering
- **OpenAI client** pointed at Databricks Foundation Model API (no external API calls)
- **Pydantic** for LLM output validation
- **Leaflet** + **CartoDB Positron** tiles for the base map
- **scipy.spatial.Voronoi** for the per-ZIP5 cell geometry

## 📋 Input Schema

The notebook reads from two Unity Catalog tables. The fictional rollup namespace `acme_holdings.<schema>.<table>` is used as a placeholder — swap to your own catalog when adapting.

### `acme_holdings.commercial.invoice_line_items`

One row per line item on an invoice.

| column | type | notes |
|---|---|---|
| `invoice_no` | string | invoice identifier |
| `invoice_date` | date | |
| `invoice_year` | int | denormalized year for partition pruning |
| `customer_id` | string | |
| `customer_zip` | string | 5-digit US ZIP, zero-padded |
| `total_amount` | decimal | line-item amount in USD |
| `order_status` | string | e.g. `Completed: GL` |

### `acme_holdings.reference.us_zip_geo`

Public US ZIP geo reference (modeled on simplemaps `us_zips`).

| column | type | notes |
|---|---|---|
| `zip` | string | 5-digit ZIP |
| `lat` | double | population-weighted centroid latitude |
| `lng` | double | population-weighted centroid longitude |
| `city` | string | |
| `state_id` | string | 2-letter state code |
| `population` | bigint | ZIP5 population (used for centroid weighting) |

## 🚀 Quick Start

1. Clone the repo into a Databricks Workspace folder (Repos → Add Repo).
2. Open `msa_growth_analysis.ipynb`.
3. Edit the **Cell 1 — Config** block:
   - Point `SOURCE_TABLE` and `ZIP_GEO_TABLE` at your own catalog
   - Adjust `MSAS` to your geography (ZIP3 prefixes, center coordinates, radius in miles)
   - Set `R12_YEAR` and `PRIOR_YEAR`
   - Set `ORDER_STATUS_FILTER` to whatever "completed and recognized" looks like in your data
4. Attach to **Serverless** or any cluster with the Foundation Model API enabled.
5. Run all cells. The dashboard renders inline at the end.

To swap the model, change `LLAMA_ENDPOINT` in Cell 6 to any Databricks-hosted endpoint:

- `databricks-llama-4-maverick` — default, latest
- `databricks-meta-llama-3.1-405b-instruct` — strongest
- `databricks-meta-llama-3-3-70b-instruct` — cost-efficient

## 🎛️ Configuration knobs

| knob | default | what it does |
|---|---|---|
| `MSAS` | 5 illustrative metros | List of `MSA(name, short_name, zip3s, center_lat, center_lng, radius_mi)` |
| `WEIGHTS` | growth=0.30, spend=0.25, aov=0.25, customers=0.20 | Opportunity score recipe. Must sum to 1.0. |
| `radius_mi` | 55–75 mi per MSA | ZIPs beyond this distance from the center are dropped |
| `CLUSTER_THRESHOLD_MI` | 35 mi | Single-linkage distance for collapsing multi-city MSAs to their dominant cluster |
| `per_point_radius_mi` | 8 mi | Max extent of any single Voronoi cell |

## 🧠 Why this exists

A PE-backed rollup with locations across many metros has to answer one question over and over: *where should the next dollar go?* The naive answers — top-line revenue per market, gut feel from the operator who knows the territory, the metro with the loudest customer-service complaints — all collapse the geography too aggressively. ZIP3 hides intra-metro variation. ZIP5 surfaces it. K-Means clusters surface where the demand actually lives, and an LLM compresses 200 ZIPs of segmentation into something a CEO can read in two minutes.

## ⚠️ Honest limits

- **Clustering is descriptive, not causal.** "High Opportunity" labels where customers spend, not why. The actions in the LLM output are starting points, not conclusions.
- **K=4 is a choice.** It's a deliberately small alphabet for executive readability. Set k=6 if your geography is more complex.
- **Opportunity score weights are editorial.** The default weights reflect one operating philosophy (growth + AOV outrank raw customer counts). Tune them.
- **The LLM hallucinates if the input is sparse.** If a segment has fewer than ~5 ZIPs, the per-segment narrative thins out fast. The Pydantic schema catches structure problems, not factual ones.

## 📁 Repo layout

```
msa_growth_analysis/
├── README.md
└── msa_growth_analysis.ipynb
```

## 📜 License

MIT.

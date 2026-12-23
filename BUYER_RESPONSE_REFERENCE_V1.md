# JP-Trade-Oracle Buyer Response Reference v1

This document describes response structure only. Values in examples are masked
and are not complete paid API responses.

Base URL:

```text
https://jp-trade-oracle-api-3lnrlxdkia-an.a.run.app
```

Real Skyfire charge, x402 settlement, and fund transfer are not verified.

## 1. MIA Service Signal

Request:

```http
POST /analyze
Content-Type: application/json
```

```json
{"sector":"it_infra","target_name":"it_service"}
```

The same request shape applies to `advertising` and `labor_dispatch`.

### Response root

```json
{
  "oracle_timestamp_utc": "<masked timestamp>",
  "item_name": "Information Services",
  "sector": "it_infra",
  "data_type": "svc",
  "raw_value": 0.0,
  "base_yoy": 0.0,
  "delta": 0.0,
  "usdjpy_yoy": 0.0,
  "fx_adjusted_delta": 0.0,
  "alert_level": "FAIR",
  "is_anomaly": false,
  "report_jp": "<masked report>",
  "anomaly_core": null,
  "notice": null,
  "referral_context": {
    "matched_capability": "<masked>",
    "evidence": [],
    "freshness_utc": "<masked timestamp>",
    "limitations": [],
    "documentation_url": "<masked documentation URL>"
  },
  "research_metadata": {
    "contract_version": "mia_service_research_v1",
    "target": "it_service",
    "source": {},
    "coverage": {},
    "inputs": {},
    "release_status": "PRELIMINARY",
    "calculation_definition": {},
    "limitations": [],
    "sales_status": "PRODUCT_READY_RESEARCH / CONDITIONAL"
  },
  "gasoline_v2": null
}
```

Field meanings:

| Field | Meaning |
| --- | --- |
| `oracle_timestamp_utc` | Response generation timestamp |
| `item_name` | Target display name |
| `sector` | Existing MIA sector identifier |
| `data_type` | Existing signal type |
| `raw_value` | Stored target value when present; nullable |
| `base_yoy` | CPI/base comparison field |
| `delta` | Target YoY minus CPI YoY, percentage points |
| `usdjpy_yoy` | USD/JPY reference YoY, percent |
| `fx_adjusted_delta` | `delta - usdjpy_yoy`, percentage points |
| `alert_level` | Existing alert classification |
| `is_anomaly` | Existing anomaly flag |
| `report_jp` | Existing Japanese explanation |
| `anomaly_core` | Optional SJScore detail; null when unavailable or masked |
| `notice` | Optional product notice |
| `referral_context` | Existing capability/referral context |
| `research_metadata` | Research source, period, input state, attribution, and limitations |
| `gasoline_v2` | Optional gasoline block; null for non-gasoline targets |

MIA signals are not service prices, direct costs, causal effects, price
pass-through rates, elasticities, or profits. The three targets are separate:
`it_service`, `advertising`, and `labor_dispatch` includes the employment
placement and worker dispatch classification.

## 2. Product B Envelope

Request:

```http
POST /analyze
Content-Type: application/json
```

```json
{"product_id":"PRODUCT_B_WORKER_DISPATCH"}
```

The same envelope response is used for:

- `PRODUCT_B_ADVERTISING`
- `PRODUCT_B_INFORMATION_SERVICES`
- `PRODUCT_B_TELECOMMUNICATION`
- `PRODUCT_B_WORKER_DISPATCH`

```json
{
  "product_id": "PRODUCT_B_WORKER_DISPATCH",
  "category": "PRODUCT_B",
  "version": "phase26-v1",
  "data": {
    "product": "Product B Economic Research Intelligence",
    "product_version": "phase26-v1",
    "purchase_unit": "1 target",
    "target": "worker_dispatch",
    "target_name": "Worker Dispatch",
    "purchased_features": [
      {
        "feature_id": "<masked-feature-id>",
        "feature_type": "<masked-feature-type>",
        "scope": "<masked scope>",
        "latest_value": 0.0,
        "latest_change": null,
        "latest_yoy": null,
        "frequency": "<masked frequency>",
        "coverage": "<masked coverage>",
        "observations": 0,
        "source": "<masked source>",
        "evidence": "<masked evidence>",
        "economic_meaning": "<masked meaning>",
        "limitations": [],
        "rejected_scope": [],
        "open_research": [],
        "next_action": "<masked next action>"
      }
    ],
    "research_state": "RESEARCH_ONLY / FROZEN",
    "bundle": "NOT_SUPPORTED"
  }
}
```

`data` is product-specific. It is not converted into `FinalReport`.

Product-specific limitations remain part of `data`. Worker Dispatch LSI v1 is
not a causal effect, elasticity, cost pass-through, or price pass-through
measure. LSI v2 and Table 6/7 comparison are not computed.

## 3. Product A Crude Import Origin

Request:

```http
POST /product-a/crude-import-origin
Content-Type: application/json
```

```json
{"country":"United States"}
```

Optional fields are `start_month` and `end_month` in `YYYY-MM` format.

Masked response structure:

```json
{
  "product": "Japan Crude Import Fact - Origin Monthly",
  "product_version": "<masked>",
  "purchase_unit": "1 country/origin",
  "snapshot_type": "CURRENT_SNAPSHOT",
  "target": {"country":"United States"},
  "coverage": {"start_month":"<masked>","end_month":"<masked>","frequency":"monthly"},
  "records": [
    {
      "observation_month":"<masked>",
      "country":"United States",
      "quantity_kl":0.0,
      "quantity_kg":null,
      "import_value_jpy":0.0,
      "unit_price_jpy_kl":0.0,
      "share_pct":null,
      "vintage_stage":"CURRENT_SNAPSHOT",
      "source":"<masked source>",
      "source_id":"<masked source id>",
      "source_file":"<masked>",
      "source_hash":"<masked>",
      "retrieved_at":"<masked timestamp>",
      "historical_vintage_available":false,
      "fact_only":true,
      "reason_code":null
    }
  ]
}
```

The purchase unit is one country/origin. Historical Vintage is unavailable and
`share_pct` may be null. This product is a current import fact snapshot, not a
crude-oil price model or settlement confirmation.

## 4. Payment Required

Unpaid x402 requests return `402 Payment Required` and a
`PAYMENT-REQUIRED` header. The header contains the Payment Requirements object
encoded for the current x402 implementation.

Current common requirements:

```text
amount: 300000 USDC base units
asset: USDC
network: eip155:8453
equivalent: USD 0.30
```

The client reads the requirements, creates a payment payload with an x402
compatible client, and retries the same Resource with `PAYMENT-SIGNATURE`.
This document does not contain a real token, signature, private key, or Buyer
credential. A 402 response is not proof of a completed payment or settlement.

## 5. Errors

The API exposes validation and route errors according to its current OpenAPI
and FastAPI implementation. Examples include:

- `402`: payment or authentication required
- `404`: product or route data not found
- `422`: request validation error
- `500` / `503`: data or service failure

Exact error fields can vary by route and failure condition. Clients should not
interpret a 402 as a successful purchase, and should not retry indefinitely on
500/503 responses.

## 6. MIA Field Reference

The following fields are emitted by the paid MIA `FinalReport`. KYA-only
preview masks the numeric fields with `null`; that is a response condition, not
the paid contract shape.

| JSON Path | Declared Type | Required | Always Emitted | Nullable | Unit | Meaning |
| --- | --- | --- | --- | --- | --- | --- |
| `oracle_timestamp_utc` | string | yes | yes | no | ISO-8601 UTC | Response generation time |
| `item_name` | string | yes | yes | no | N/A | Requested target name |
| `sector` | string | yes | yes | no | N/A | Existing sector selector |
| `data_type` | string | yes | yes | no | N/A | `svc` for service series or `cpi` for CPI item |
| `raw_value` | number/null | yes | yes | yes | percent for service YoY | Stored target analysis value; masked in KYA preview |
| `base_yoy` | number/null | yes | yes | yes | percent | Base/CPI comparison value from the stored analysis |
| `delta` | number/null | yes | yes | yes | percentage points | Target YoY minus base YoY |
| `usdjpy_yoy` | number/null | yes | yes | yes | percent | Stored USD/JPY YoY input |
| `fx_adjusted_delta` | number/null | yes | yes | yes | percentage points | `delta - usdjpy_yoy` |
| `alert_level` | string | yes | yes | no | N/A | Threshold classification: FAIR/WATCH/WARNING/EXTREME |
| `is_anomaly` | boolean | yes | yes | no | N/A | True when the warning threshold is exceeded |
| `report_jp` | string | yes | yes | no | N/A | Generated Japanese explanation |
| `anomaly_core` | object/null | no | yes | yes | N/A | Optional paid SJScore detail; null when disabled/unavailable |
| `notice` | string/null | no | yes | yes | N/A | Preview or product notice |
| `referral_context` | object | yes | yes | no | N/A | Capability, evidence, freshness, limitations, documentation URL |
| `research_metadata` | object/null | no | yes | yes | N/A | Research source, period, inputs, attribution, limitations, status |
| `gasoline_v2` | object/null | no | yes | yes | N/A | Paid-only additive gasoline block; null for other targets |

`raw_value` and `base_yoy` are stored analysis values. The exact source unit
and transformation are described by each product's `research_metadata`; they
must not be interpreted as a direct service price or direct business cost.

### `anomaly_core`

When present, the object contains `target_month`, `actual_price`,
`expected_price`, `sj_score`, `signal_strength`, `signals`, `confidence`,
`reason_codes`, `summary_jp`, `drivers`, and `model_meta`. The `signals` object
contains `cpi_signal`, `cost_signal`, and `combined`; `model_meta` contains
`sample_months`, `cif_lag`, `dom_lag`, `r2`, and `rmse`. These are analytical
diagnostics, not causal effects or investment advice.

### `referral_context`

The object contains `matched_capability`, `evidence` (array of strings),
`freshness_utc`, `limitations` (array of strings), and `documentation_url`.

### `research_metadata`

The current Research v0.1 metadata contains the contract version, product
version, target, display name, sector, frequency, units, source, coverage,
input states, release status, calculation definition, attribution,
limitations, and sales status. Fields may be absent for older non-MIA
responses; clients should treat the object as optional.

## 7. Product B Feature Reference

The envelope is `product_id`, `category`, `version`, and `data`. Inside Product
B `data`, `purchased_features` is an array of `ProductBFeature` objects.

Each feature object has the following fields:

| JSON Path | Type | Required | Nullable | Meaning |
| --- | --- | --- | --- | --- |
| `data.product` | string | yes | no | Product family name |
| `data.product_version` | string | yes | no | Product data version |
| `data.purchase_unit` | string | yes | no | Purchase unit |
| `data.target` | string | yes | no | Target identifier |
| `data.target_name` | string | yes | no | Buyer-facing target name |
| `data.purchased_features` | array | yes | no | Product-specific features |
| `data.research_state` | string | yes | no | Research/conditional state |
| `data.bundle` | string | yes | no | Bundle support state |
| `data.purchased_features[].feature_id` | string | yes | no | Feature identifier |
| `data.purchased_features[].feature_type` | string | yes | no | Feature type |
| `data.purchased_features[].scope` | string | yes | no | Measurement scope |
| `data.purchased_features[].latest_value` | number | yes | no | Latest feature value |
| `data.purchased_features[].latest_change` | number/null | yes | yes | Published change when available |
| `data.purchased_features[].latest_yoy` | number/null | yes | yes | Published YoY when available |
| `data.purchased_features[].frequency` | string | yes | no | Observation frequency |
| `data.purchased_features[].coverage` | string | yes | no | Coverage description |
| `data.purchased_features[].observations` | integer | yes | no | Observation count |
| `data.purchased_features[].source` | string | yes | no | Source description |
| `data.purchased_features[].evidence` | string | yes | no | Evidence state |
| `data.purchased_features[].economic_meaning` | string | yes | no | Intended interpretation |
| `data.purchased_features[].limitations` | array | yes | no | Limitations |
| `data.purchased_features[].rejected_scope` | array | yes | no | Interpretations not supported |
| `data.purchased_features[].open_research` | array | yes | no | Open research items |
| `data.purchased_features[].next_action` | string | yes | no | Next research action |

Telecommunication contains separate Broad Wage and Structural IO features.
They are not combined into a monthly telecom cost or price signal. Worker
Dispatch is LSI v1 and remains `RESEARCH_ONLY / FROZEN`.

## 8. Product A Record Reference

Each Product A `records[]` item contains:

| JSON Path | Type | Required | Nullable | Meaning |
| --- | --- | --- | --- | --- |
| `records[].observation_month` | string | yes | no | `YYYY-MM` observation month |
| `records[].country` | string | yes | no | Origin country |
| `records[].quantity_kl` | number/null | yes | yes | Quantity in kL |
| `records[].quantity_kg` | number/null | yes | yes | Quantity in kg when available |
| `records[].import_value_jpy` | number/null | yes | yes | Import value in JPY as stored by the product |
| `records[].unit_price_jpy_kl` | number/null | yes | yes | JPY per kL, calculated when quantity/value are available |
| `records[].share_pct` | number/null | yes | yes | Share field; null in the current snapshot contract |
| `records[].vintage_stage` | string | yes | no | Current snapshot stage |
| `records[].source` | string | yes | no | Source label |
| `records[].source_id` | string | yes | no | Source dataset identifier |
| `records[].source_file` | string | yes | no | Provenance file label |
| `records[].source_hash` | string | yes | no | Provenance hash |
| `records[].retrieved_at` | string | yes | no | Retrieval timestamp |
| `records[].historical_vintage_available` | boolean | yes | no | Historical vintage availability |
| `records[].fact_only` | boolean | yes | no | Fact-only boundary |
| `records[].reason_code` | string/null | no | yes | Missing-value reason when applicable |

The current implementation checks `unit_price_jpy_kl` against
`import_value_jpy / quantity_kl` when both are present. A null quantity
requires a non-null `reason_code`. The current product is a Current Snapshot;
Historical Vintage is unavailable.

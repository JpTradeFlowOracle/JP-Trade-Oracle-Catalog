# JP-Trade-Oracle Buyer Integration Guide v1

Base URL:

```text
https://jp-trade-oracle-api-3lnrlxdkia-an.a.run.app
```

The API returns Research and Beta products with their stated limitations. Real
payment and settlement have not been independently verified.

## Common Requests

### MIA Service Signals

`POST /analyze` or `POST /x402/analyze`

```json
{"sector":"it_infra","target_name":"it_service"}
```

Available targets:

```text
it_service
advertising
labor_dispatch
```

### Product B Envelope Products

`POST /analyze` or `POST /x402/analyze`

```json
{"product_id":"PRODUCT_B_WORKER_DISPATCH"}
```

Available product IDs:

```text
PRODUCT_B_ADVERTISING
PRODUCT_B_INFORMATION_SERVICES
PRODUCT_B_TELECOMMUNICATION
PRODUCT_B_WORKER_DISPATCH
```

### Product A

`POST /product-a/crude-import-origin` or
`POST /x402/product-a/crude-import-origin`

```json
{"country":"United States"}
```

The purchase unit is one country/origin. Supported origins and optional month
filters are documented in the Buyer Catalog.

## x402 Flow

1. Send the request without payment information.
2. The server returns `402 Payment Required`.
3. Read the `PAYMENT-REQUIRED` response header.
4. An x402-compatible client interprets the Payment Requirements.
5. The client creates the payment payload and retries the same Resource with
   `PAYMENT-SIGNATURE`.
6. The server validates the payment and returns the product response.

The current common payment requirement is:

```text
Amount: 300000 USDC base units
Asset:  USDC
Network: eip155:8453 (Base)
Equivalent: USD 0.30
```

This describes the payment requirement returned by the service. It is not a
claim that real payment or settlement has been verified in this project.

## Response and Limitations

For field-level JSON structures, data types, nullability, units, and
product-specific Response examples, see [Buyer Response Reference v1](BUYER_RESPONSE_REFERENCE_V1.md).

- MIA responses contain the MIA Service Signal and `research_metadata`.
- MIA signals compare industry sales-revenue YoY with total CPI YoY and apply
  the USD/JPY YoY adjustment. They are not service prices, direct costs,
  causal effects, pass-through rates, elasticities, or profits.
- Product B responses preserve product-specific payloads and limitations.
- Worker Dispatch is `RESEARCH_ONLY / FROZEN`; LSI v2 and Table 6/7 comparison
  are not computed.
- Product A is a current snapshot. Historical Vintage is unavailable and
  settlement is not verified.
- 2026-10 MIA values are preliminary and subject to official revision.

Research status and Production status are separate. `Production BLOCKED` does
not by itself mean that a Research product is unavailable.

## Security and Settlement

Do not send API keys, private keys, Buyer Tokens, or payment signatures in
documentation or ordinary logs. Real Skyfire Charge, x402 settlement, and
fund transfers have not been executed or independently verified.

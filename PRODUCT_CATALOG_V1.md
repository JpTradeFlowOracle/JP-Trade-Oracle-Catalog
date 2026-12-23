# JP-Trade-Oracle Buyer Catalog v1

Integration instructions: [Buyer Integration Guide v1](BUYER_INTEGRATION_GUIDE_V1.md)
Response details: [Buyer Response Reference v1](BUYER_RESPONSE_REFERENCE_V1.md)

価格は既存の共通設定 `CHARGE_AMOUNT` / `X402_PRICE` に従います。実決済・Settlementの検証は未実施です。

## MIA Service Signals

共通API：`POST /analyze`、`POST /x402/analyze`

Request例：

```json
{"sector":"it_infra","target_name":"it_service"}
```

対象は産業別月次売上（収入）金額の前年比をCPI総合前年比と比較し、USD/JPY前年比を調整したResearch指標です。価格そのもの、直接コスト、因果効果、価格転嫁率、弾力性、利益率ではありません。

| Target | Source | Snapshot | Status |
| --- | --- | --- | --- |
| `it_service` | e-Stat 0004024060 / 02030 | 2026-10 | PRELIMINARY / Research v0.1 |
| `advertising` | e-Stat 0004024060 / 05030 | 2026-10 | PRELIMINARY / Research v0.1 |
| `labor_dispatch` | e-Stat 0004024060 / 10040 | 2026-10 | PRELIMINARY / Research v0.1 |

`labor_dispatch`は職業紹介・労働者派遣業の分類であり、労働者派遣業だけの指標ではありません。

## Product B Research

共通API：`POST /analyze`、`POST /x402/analyze`

Request例：

```json
{"product_id":"PRODUCT_B_WORKER_DISPATCH"}
```

| Product | Status | Unit |
| --- | --- | --- |
| `PRODUCT_B_ADVERTISING` | Research v0.1 / Conditional | 1 target |
| `PRODUCT_B_INFORMATION_SERVICES` | Research v0.1 / Conditional | 1 target |
| `PRODUCT_B_TELECOMMUNICATION` | Research v0.1 / Conditional | 1 target |
| `PRODUCT_B_WORKER_DISPATCH` | Research-only / Frozen | 1 target |

Worker Dispatch LSI v1は因果効果、弾力性、コスト転嫁率、価格転嫁率ではありません。LSI v2とTable 6/7比較は未計算です。

## Product A

商品：`Japan Crude Import Fact - Origin Monthly`

```text
POST /product-a/crude-import-origin
POST /x402/product-a/crude-import-origin
```

購入単位は1 country/originです。Saudi Arabia、United Arab Emirates、United Statesを対象とします。Current Snapshot、Historical Vintage未整備、Settlement未検証の制約があります。

## Distinct Products

MIA AdvertisingとProduct B Advertising Activity、MIA Information ServicesとProduct B Information Services Activity、MIA labor_dispatchとProduct B Worker Dispatchは別商品です。

## Payment and Status

- Research販売とProduction昇格は別判定です。
- `Production BLOCKED`はResearch販売不可を意味しません。
- PRELIMINARY、Conditional、Research-only/Frozenの制約を保持して提供します。
- 未認証・未払いでは商品payloadを返しません。
- 実課金・x402実決済・Settlementは未検証です。

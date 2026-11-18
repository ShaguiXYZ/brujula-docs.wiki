# Market and assistant

[Home](Home) · **English** · [Español](Mercado-y-asistente)

## Understand the figure before interpreting it

| Figure | What it describes |
| --- | --- |
| Recorded cost | Acquisition information supported by your records and selected cost conventions. |
| Market value | A valuation using available quotes, their currency and coverage. |
| Realized result | The result supported by recorded disposals and their known costs. |
| Estimated wealth | Cash plus supported valuation components, subject to the displayed limitations. |

A missing quote is not a zero price. Unknown cost does not become an invented gain. Read nearby source, date, partial-coverage and default-currency explanations.

## Find and link market data

1. In the unified desktop/mobile app, get a [free personal Alpha Vantage key](https://www.alphavantage.co/support/#api-key).
2. Open **Market**, save the key and keep it private. Brújula stores it only in that browser; it is not synchronized through Drive.
3. Search for the appropriate listing, then verify its ticker/exchange and currency.
4. Add/select the assets you actually want to track and link compatible positions when appropriate.

The normal free key allows 25 requests per day. Brújula makes requests only for your Search or Refresh action, caches results for 24 hours and never schedules background calls. Each uncached symbol can use one daily-history request. Search can return a limited set; refine the name, ticker or exchange if the expected listing is missing.

Quotes may be delayed, unavailable or unsupported. Brújula sends only the entered search or selected symbol and your API key to Alpha Vantage, never portfolio transactions. No external market connection is needed merely to read this guide. Yahoo is not offered through the PWA because its unofficial endpoints block browser CORS and its terms restrict automated collection without prior permission.

Choose the comparison period in **Market** to update the chart. In the dashboard's detailed market analysis, **Loaded period** instead analyses only already-loaded data; its actual observation dates and exclusions are shown nearby.

## Use the assistant responsibly

The assistant provides explanations based on available records and your selected portfolio. Its preferences are in **Preferences → Assistant**; profile ownership controls still apply.

Model availability depends on your installation and device. An enabled local model may require a download and device resources. The assistant does not execute trades or replace professional advice; check important figures against the records and calculation explanations.

**Related:** [Personal finances](Personal-finances) · [Help](Help)

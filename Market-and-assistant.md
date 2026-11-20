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
2. Open **Settings → Market**, save the key and keep it private. Brújula stores it only in that browser; it is not synchronized through Drive.
3. Search for the appropriate listing, then verify its ticker/exchange and currency.
4. Add/select the assets you actually want to track and link compatible positions when appropriate.

The normal free key allows 25 requests per day. Brújula makes requests for your Search or Refresh action and caches results for 24 hours. Opening a portfolio also starts one automatic closing-price refresh when a provider is configured and compatible linked open positions lack usable saved quotes or EUR/USD rates. It reuses complete saved quotes, even if old, and does not schedule periodic refreshes or retry failed requests automatically during the same opening. Each uncached symbol can use one daily-history request, including this initial refresh. Search can return a limited set; refine the name, ticker or exchange if the expected listing is missing.

Saving a different nonempty key or proxy address in **Settings → Market** also refreshes compatible linked open positions, respecting the same caches and quotas. Typing, saving an unchanged value or removing a provider does not request quotes. Settings shows loading and any refresh error; previously loaded closes are retained, and saving a configuration does not guarantee the provider is reachable or that quotes are more recent.
Each proxy address has a separate search/history cache; switching addresses does not reuse another proxy's cached responses.

Quotes may be delayed, unavailable or unsupported. Brújula sends only the entered search or selected symbol and your API key to Alpha Vantage, never portfolio transactions. No external market connection is needed merely to read this guide. EUR/USD rates come from the ECB through Frankfurter, with no key or Alpha Vantage quota. When Alpha Vantage's daily limit is reached, or a provider is unreachable, Brújula shows the last saved history instead of failing. Yahoo is not offered directly through the PWA because its unofficial endpoints block browser CORS and its terms restrict automated collection without prior permission. The repository includes a ready-to-deploy free Cloudflare Worker (`workers/market-proxy`) that provides Yahoo search and history, including European ISINs; deploy it with your own free account and enter its https address in **Settings → Market**. The proxy it receives the search text and saved symbols, never transactions or amounts.

When refreshing comparison or closing prices in the PWA, USD closes from Yahoo or Alpha Vantage are valued in EUR using historical exchange rates so compatible linked positions can contribute to the portfolio total. The saved quotes retain their source currency; conversion is applied when calculating portfolio values or displaying charts. Check the coverage count: missing quotes are still excluded, not treated as zero.

Choose the comparison period in **Market** to update the chart. In the dashboard's detailed market analysis, **Loaded period** instead analyses only already-loaded data; its actual observation dates and exclusions are shown nearby.

**Year to date** (from 1 January) is the default for market comparisons, portfolio history and loaded-period analysis unless a saved choice is restored. You can choose other periods, including 2 or 5 years. Other market intervals are rolling: the dashboard analysis counts back from its latest loaded observation, while the Market request counts back from today. Market shows only loaded closes within the selected period; refresh to request more recent data. **All history** is not offered because provider history may be limited. Selecting an interval does not guarantee enough prices; check the displayed dates and coverage. From 1–15 January, an optional shortcut offers the last 12 months. Choosing it in Market follows the normal provider request behavior.

## When market appears in Summary

The Summary shows its Market tab when the active portfolio has an open position or market movements such as purchases, sales or free receipts. Dividends alone do not add market sections. The main **Market** page remains available from navigation.

When all positions are closed, the Summary keeps a historical Market view and a link to Transactions, but hides current composition and performance. Historical evolution and comparison appear only when their data is already loaded; the Summary does not fetch or update quotes just to fill this view.

### Compare your portfolio with the market

1. In **Market**, link the listings for your open positions, select the reference assets and refresh the comparison.
2. Open **Summary → Market → View loaded market comparison**. Your portfolio line appears automatically alongside the selected references; it does not need a separate checkbox.
3. Read the included-position count and the percentage changes from each series' first loaded observation. The Summary uses the same period, display currency and comparison calculation as Market, without requesting more data.

The portfolio line applies **today's quantities to historical closes**. It excludes cash and does not reconstruct past trades, deposits or withdrawals: it compares the current investment mix with references, not your actual historical return. Positions without compatible links are excluded and partial coverage is stated. Historical comparison requires at least two shared closing dates within the chosen period for every compatible linked position, with the necessary exchange rates. If those data are missing, the portfolio line is not drawn and the Summary explains what is needed. Live portfolio comparison retains its EUR-linked-position limitation.

### Follow invested cost and market value over time

Open **Summary → Market → View historical evolution · investments only**. This separate chart reconstructs the quantities and remaining acquisition cost you held **on each date**, using recorded purchases, sales and confirmed position balances. Market value uses those dated quantities and compatible daily closes, including historical currency conversion. Positions that are now closed can contribute while they were held if their market links and quotes remain available.

Choose the historical period to examine already-loaded data. If there are not at least two usable dates, select **Load historical closes** in this section; this is a manual provider request. Refreshing comparison or closing prices also makes those quotes available to the historical chart. Saved quotes remain in this browser after reload, up to the latest 2,000 observations per series; legacy installations that saved only one close need a manual refresh first.

Read the coverage count: unlinked or unsupported positions and those without usable history are excluded. Dates missing a required close for an included active position are omitted, not valued at zero. Unknown cost remains unknown; confirmed position balances may limit how far back holdings can be reconstructed. The difference between the lines is unrealized value versus remaining cost, **not lifetime contributions or total return**: realized gains, dividends and cash are not added to it.

In **Gains and losses by position**, use **Sort by** to show the highest monetary result first (the default), the highest return, or positions A–Z. Bars keep a shared monetary scale. When sorting by return, unavailable percentages follow available ones; positions without enough data remain visible and are not treated as a zero result.

### Classify every open position

1. In **Summary → Market**, expand **Detailed analysis → Configure sector, region and currency exposure**.
2. Choose **Suggest classifications** to open the editable list of every open position. Values already saved in this browser are loaded into their rows; enter or revise sector, region and currency exposure as needed.
3. For a supported linked stock—including supported US listings linked through the Yahoo proxy—choose **Suggest** on that row to fill only blank sector and issuer-country fields. This uses the personal Alpha Vantage key saved in **Settings → Market**. Review the suggestions, then choose **Save all classifications**.

Suggestions are optional and requested one row at a time; opening the list never sends a request for every holding. Each uncached lookup uses one request from the same personal daily quota as market data, and successful results are cached in this browser for 24 hours. If a refresh fails but an older cached suggestion is available, the app identifies it as older than 24 hours so you can review it before saving. Coverage depends on the listing. The issuer country does not show where a business earns its revenue. Fund and ETF breakdowns and underlying currency exposure are not inferred; classify those fields manually.

## Use the assistant responsibly

The assistant provides explanations based on available records and your selected portfolio. Its preferences are in **Preferences → Assistant**; profile ownership controls still apply.

Model availability depends on your installation and device. An enabled local model may require a download and device resources. The assistant does not execute trades or replace professional advice; check important figures against the records and calculation explanations.

**Related:** [Personal finances](Personal-finances) · [Help](Help)

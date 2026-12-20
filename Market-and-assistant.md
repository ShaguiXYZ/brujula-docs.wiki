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

Current holdings in Summary, Portfolio, Market and the mobile portfolio use the
device's local calendar date: future purchases, sales and position adjustments
do not change today's holdings. Historical charts use their own observation dates.

## Find and link market data

1. In the browser/PWA app, get a [free personal Alpha Vantage key](https://www.alphavantage.co/support/#api-key).
2. Open **Settings → Market**, save the key and keep it private. Brújula stores it only in that browser; it is not synchronized through Drive.
3. In **Market → Manage market assets → Find and add assets**, search for the appropriate listing, then verify its ticker/exchange and currency.
4. In **Link position**, type a position name or ISIN and select a suggestion. **Watchlist only** always appears first; the remaining suggestions are alphabetical and include available historical positions. Already-linked positions are excluded. Clear the field for **Watchlist only**. Use the arrow keys and Enter to choose, or Escape to restore the previous selection.
5. Add the assets you want to track. Under **Period and references → Choose comparison references**, select those to compare; the list is alphabetical by name.

Open **Choose comparison references** to search your saved list by name, symbol or exchange.
Results stay alphabetical and are shown in pages of 10, with the current range
and page beside **Previous/Next**. Searching returns to page one; use the clear
button in the search field to restore the full list. Selections remain active
even when hidden by a search or another page. Changing page preserves the scroll position when all
results are already visible. This search is local and does not request market data.

### Confirm an ISIN for a saved listing

Keep an independent backup and avoid editing the same data simultaneously on
multiple devices.

1. In **Market → Manage market assets → Manage saved assets**, choose **ISIN** beside the saved listing
   (or **ISIN · Undetermined** when applicability needs checking).
2. Check the listing and its ISIN against an issuer/fund document or a reliable
   identifier registry. Enter the
   ISIN, confirm that you checked it and save. Leave it empty to remove it.
3. The listing shows the identifier, manual source and confirmation date. The
   check digit verifies the format, not that the identifier belongs to the
   listing; Brújula does not obtain or verify it automatically.

The action depends on the saved provider and instrument type:

- **ISIN** remains available for recognized securities, including shares,
  ETFs and funds. This does not mean their identifier has been found.
- **ISIN · Not applicable** replaces editing for recognized spot currency-pair
  quotes. Focus or hover over it for the explanation; currency derivatives
  and listed products are not excluded by their name.
- **ISIN · Undetermined** keeps manual verification available when the type or
  provider is missing or unrecognized, and for crypto assets and indices.
  A missing ISIN is not proof that none exists. ANNA assigns
  ISINs to crypto assets, including XT identifiers;
  do not substitute the identifier of an ETF/ETP or fund tracking the asset.

Existing saved or linked-position identifiers remain reviewable even if the
provider classifies the quote differently. Classification is local, makes no
additional market or AI requests, and never assigns or removes identifiers.

The identifier belongs to this portfolio's market listing. It does not change
transactions or their position keys. It is included in local database and Drive
backups and in JSON exports; a JSON backup containing it requires a compatible
app version. When importing into an existing portfolio, conflicting identifiers
are not overwritten and incomplete imports are reported.

While an action is processing, its button shows a discreet spinner in place of
its content without adding a column or moving neighbouring controls. Search,
comparison refresh, historical loading, valuation refresh and the assistant's
Send button follow the same treatment. The control is temporarily unavailable;
screen readers receive the progress message. The assistant still shows its
current stage inside the conversation.

The information icon beside **Currency** is available as soon as the results appear. Hover, focus or tap it to see whether the currency came from the provider, a manual selection or a default. For currencies other than EUR/USD, displaying the results checks Frankfurter's public catalogue and makes its general date range available in the tooltip; this does not guarantee a valid EUR exchange rate on each date. Rates are verified when closing prices are loaded. If the catalogue is unavailable, you can still select a currency and the tooltip explains the limitation. The request downloads the complete catalogue without sending the selected currency, symbols, holdings or amounts; it is cached for 24 hours.

The normal free key allows 25 requests per day. Brújula caches results for 24 hours. When a provider is configured, it checks linked open positions on opening or returning to the app and periodically while visible; it requests assets whose cache has expired or whose closes are missing. It does not run in the background when the app is closed. Each requested symbol can use one daily-history request; verifying non-EUR/USD currencies with Alpha Vantage may also require a search request. Search can return a limited set; refine the name, ticker or exchange if the expected listing is missing.

The notice next to the Market title identifies the configured provider, the latest close among loaded assets and any live stream. Other assets may have earlier closes; that date does not guarantee every asset is current.

If an update fails for some assets or exchange rates, Brújula keeps valid new closes and previously saved ones. Check their dates and coverage before interpreting charts or returns: the warning does not mean older data is current. On the market-value card, the icon beside **Closes pending** opens details of the affected symbols or currencies. **Retry pending** requests only the pending assets or rates; an exhausted quota may require waiting. While the app is visible, Brújula also retries pending items automatically, with at least six hours between automatic attempts for the portfolio. Comparison and historical updates have their own warnings and retry actions.

**Refresh closing prices** on the value card requests compatible linked open positions again from the provider, bypassing the browser's price cache. An updated proxy is needed to bypass its own cache too; the provider may limit, delay or not update its data. Exchange rates keep their own cache except when pending rates are retried. To include sold investments as well, use **Load historical closes** in the evolution section and select the desired period. The provider may not have enough data for that period; check the effective dates and coverage warnings.

In the mobile app and PWA, **Search source** identifies the configured provider; after a search, **Results source** identifies the provider that answered, even when there are no matches. If the Yahoo proxy fails and an Alpha Vantage key is available, the app identifies Alpha Vantage as the fallback. Historical data may come from different providers depending on the asset.

Saving a different nonempty key or proxy address in **Settings → Market** also refreshes compatible linked open positions, respecting the same caches and quotas. Typing, saving an unchanged value or removing a provider does not request quotes. Settings shows loading and any refresh error; previously loaded closes are retained, and saving a configuration does not guarantee the provider is reachable or that quotes are more recent.
Each proxy address has a separate search/history cache; switching addresses does not reuse another proxy's cached responses.
Proxy history is also isolated by currency and is used only after the provider's currency is verified. Older proxies may need an additional search; for single-letter symbols, the asset name is searched instead and the symbol, exchange and currency are still checked. That search sends the name to the proxy and provider. If a single matching listing cannot be verified, update the Worker or check the link. An updated Worker admits the same day's close when Yahoo reports that the exchange's regular session has ended; it does not guarantee that the provider has published a final close. Without that evidence the conservative cutoff remains, so a recent close may appear later. Installed proxies do not update automatically.

### Show asset logos

1. Open **Settings → Market**.
2. Enable **Allow Logo.dev image requests** to let the browser request those images.

The request goes directly to Logo.dev and uses the linked position's ISIN, a manually confirmed listing ISIN when the position has none, or the saved market ticker when neither is available. The provider receives that identifier and your browser's IP address, not your transactions or amounts. Logos can appear for positions, movements associated with linked positions, search results, comparison assets, portfolio-composition breakdowns and per-position analysis. The choice is stored only on this device; disable it to prevent Logo.dev requests, although a configured market provider may still supply its own logos. If no matching image is available, Brújula keeps the monogram. For funds, an ISIN lookup can return the issuer's logo rather than a fund-specific mark.

This option is available only when the installation maintainer configures a Logo.dev publishable key. Its free Community CDN includes 500,000 image requests per month; the hard cap stops logos from loading until the next month, with no automatic paid upgrade or charge. Review Logo.dev's attribution terms before commercial use.

Quotes may be delayed, unavailable or unsupported. Brújula sends only the entered search or selected symbol and your API key to Alpha Vantage, never portfolio transactions. EUR/USD rates come from the ECB through Frankfurter, with no key or Alpha Vantage quota. When a provider is unreachable, Brújula shows the last saved history where available.

Yahoo's [terms](https://legal.yahoo.com/us/en/yahoo/terms/otos/index.html) restrict automated collection without express prior permission. Personal use alone does not grant permission. The optional Yahoo proxy is unofficial; use it only if you have the appropriate authorization. It receives search text and saved symbols, never transactions or amounts. Coverage, availability and future terms are not guaranteed.

The Yahoo proxy provider and endpoint are saved with your private preferences. Assistant source URLs are also saved locally, and exposure/cash-flow classifications are scoped to the user and portfolio. These settings are included in the encrypted Google Drive copy. API keys are not included in remote copies. Avoid putting passwords or access tokens in source URLs.

Closes in other currencies, such as DKK, HKD, GBP or GBX, can also be valued in EUR when the provider verifies the quote currency and usable historical rates exist. GBX means pence: 100 GBX equal 1 GBP. Refresh closes after linking the correct listing; older prices without verified currency are not used for these new conversions. An older Yahoo proxy may need an additional search to verify the currency or, if that fails, a Worker update.

For these currencies Brújula queries Frankfurter: it prefers ECB rates and may use rates blended from other official sources when ECB coverage is insufficient and the alternative covers more dates. If a blend is pegged and its providers are marked excluded, it may instead query an individual official source, identified in the app; that rate is not presented as a blend. The free service needs no key, states no daily or monthly quota and can rate-limit requests; availability is not guaranteed. Requests send currency codes and a date range, not symbols, holdings or amounts. The interface identifies the source of loaded rates. The latest prior or same-date rate is used, at most seven days old; for blended rates the oldest contributing source date is also checked. Future or missing rates are not invented.

When rates are missing for only some dates, compatible closes remain usable and the app warns that the history is incomplete. Whole-portfolio returns remain unavailable until coverage is complete; check the date of the latest valued close.

These are **reference estimates**, not necessarily simultaneous with the close or equal to the broker's executed exchange rate. Coverage depends on dates and available sources; not every currency is guaranteed. Saved closes keep their original currency. Nominal cash is preserved by account/currency alongside EUR transaction bookkeeping. The portfolio currency remains EUR or USD, and live portfolio comparison remains limited to EUR positions. Check the coverage count: holdings without compatible data are excluded, not valued at zero.

In **Summary → Market**, choose **Historical analysis period** in the header. It controls investment evolution, detailed historical performance and comparisons using the same requested dates. Changing it only recalculates loaded closes; it makes no provider request. **Load historical closes** explicitly requests that period for linked investments, including sold holdings. Current values, composition, target allocation and recorded investment results remain snapshots and are not period totals. Effective valuation dates can be shorter because of coverage; check the dates and warnings in each historical section.

While the historical period is recalculated, affected sections show an updating notice instead of the previous result. The current snapshot and unrelated controls remain available. If recalculation fails, the previous period is restored and you can retry. Market history and comparison sections also show an updating notice while closing prices are requested; review any partial-coverage or failure notice when the request finishes.

**Year to date** (from 1 January) is the default unless a saved choice is restored. You can choose other periods, including 2 or 5 years. The shared Summary period and main Market period count rolling intervals back from today, not from an old loaded close. They share the selected period, but only the main Market control follows the provider request behavior. In other contexts, **Loaded period** remains an independent loaded-data analysis control anchored to its latest observation. **All history** is not offered because provider history may be limited. Selecting an interval does not guarantee enough prices; check the displayed dates and coverage. Each Summary chart shows the requested period and its effective interval: evolution requires loaded position closes, portfolio return requires reliable valuations and cash reconciliation, and comparison requires common dates across its series. A longer request may leave a chart unchanged when its effective coverage is unchanged; the chart is still recalculated. From 1–15 January, an optional shortcut offers the last 12 months; in Summary it only recalculates loaded data. Historical controls in Summary are paused during live mode.

## When market appears in Summary

The Summary shows its Market tab when the active portfolio has an open position or market movements such as purchases, sales or free receipts. Dividends alone do not add market sections. The main **Market** page remains available from navigation.

When all positions are closed, the Summary keeps a historical Market view and a link to Transactions, but hides current composition and performance. Historical evolution and comparison appear only when their data is already loaded; the Summary does not fetch or update quotes just to fill this view.

With open positions, the tab first presents the snapshot, composition and results by position. **History and analysis** then groups historical close loading, detailed portfolio analysis and market comparison. Investment charts exclude cash; whole-portfolio performance includes reconciled cash or cash calculated from an [opening you confirmed](Portfolios#confirm-history-since-opening). This declaration is not a statement and does not replace the required price coverage.

In Overview, **Purchase activity** shows the six calendar months through today, including the current month and months without purchases. The average divides the total by those six months; purchases are not gains or investment returns.

### Explore portfolio composition

In **Summary → Overview**, the **Market value** composition widget offers **Compare with cash**. The default view still shows investments only. With comparison enabled, open **Configure** to choose the source in a panel inside the widget. Its header offers privacy options and a close button; you can also close it with Escape.

1. Choose **Current portfolio cash** to compare valued positions with the portfolio's calculated cash. Its source icon explains any estimated opening balances.
2. Alternatively, choose **Label savings**, select an existing label, and enter an **Opening balance** and **Opening balance date** in the portfolio currency. Select **Compare**. The reference folds away after applying it; expand it to revise the inputs.
3. Review **Valued investments**, the selected cash amount and **Compared total**. Cash has its own neutral ring segment and list row; each percentage uses valued investments plus the selected cash. **Investments only** returns to the original view.

Label savings use the opening amount plus labelled cash inflows minus outflows **after** the opening date through today; movements on the opening date are excluded. Each movement follows its account's gross/net cash convention and converts at its date when currencies differ. Enter zero only when labelled history is complete since that date. A label does not verify available bank funds. The source tooltip explains the reference and movement count. The opening amount keeps its recorded currency and is valued on the comparison date; investments retain their valuation-date rates.

The two sources are alternatives, never added together. Unpriced positions remain excluded and closing dates can differ; the calculation icon explains the percentage denominator. Missing cash, labels, necessary exchange rates or ambiguous movements leave the comparison unavailable rather than zero. Negative balances are shown but are not plotted as investable cash; zero cash has no ring segment. Without compatible market values, cost is not mixed with cash. This comparison neither buys investments nor changes records, cash or returns.

The comparison view, source and selected label are saved privately for each portfolio. Opening amounts, their currency and dates are saved when you select **Compare**, not while editing a draft. Reloading or returning restores the choice and recalculates from current records and prices; calculated cash and totals are never saved. A missing required exchange rate or a removed label is explained rather than replaced.

The legend shows each holding's name, symbol, closing date, percentage and amount. Its information icon reveals the ISIN and market; a manually confirmed or missing ISIN is indicated alongside the holding.

These preferences are included in your optional **encrypted Google Drive copy**. Restoring that copy on another device restores the choice alongside the portfolio. This does not activate Drive, create a hosted account or provide real-time collaboration; it follows the existing copy/synchronization settings and conflict safeguards. Without Drive, the choice remains on this browser/device. If saving fails, the widget reports it explicitly and keeps the current selection in the session so you can retry.

Move the pointer over a position in a composition list to emphasize its ring segment: the segment gently thickens, the remaining segments soften and the matching row gains a colour accent. Moving over a ring segment highlights its position in return and smoothly brings the row into view inside the list, without moving the page.

The centre temporarily shows that position's percentage and amount. When both the pointer and keyboard focus leave the chart, the total returns. Use **Tab** to inspect segments and positions without a mouse; scrolling beneath a stationary pointer does not override keyboard selection.

These highlights do not change holdings or valuations. If your device requests reduced motion, emphasis and list scrolling happen without animation.

### Compare your portfolio with the market

1. In **Market → Manage market assets**, find and link your positions' listings. In the shared controls, choose up to eight references, select the period and refresh the comparisons.
2. For **estimated historical performance**, open **Summary → Market → View historical portfolio return** or the equivalent section in Market. To compare the current composition as a fixed basket, open **View loaded market comparison · current composition**.
3. Read the included-position count, the common interval and the percentage changes. The Summary uses the same period, display currency and comparison calculation as Market, without requesting more data.

In Market, **Period and references** comes before the charts and controls the page's historical charts by default. Your investment story follows it with **Follow Market period**; **My story** is an optional trade-based interval for that card only. References affect comparisons only. Expand **Choose comparison references** to select or deselect them; this does not change your portfolio holdings, though common dates may change. Live mode hides historical performance until stopped; the investment story remains available using loaded historical closes.

Comparison charts show a compact tooltip beside the nearest point, with its date, series, value and available context. Click or tap the chart to keep the detail open; select **Compare** to read every series at that date. Click outside or press **Escape** to dismiss it. With keyboard focus in the chart, use **Left/Right** to change date, **Up/Down** to change series and **Enter** to toggle the full comparison. Chart tooltips use an opaque background so text stays legible over underlying labels.

If a detail is taller than the available space, scroll inside it. Keyboard users can focus the scrollable detail and use the usual scrolling keys.

When browsing dates or switching between curves with the mouse, the card moves smoothly to its usual position; the inspected point and values update immediately. It keeps following during continuous browsing; staying on the same point does not restart its movement. If the card must change sides, it moves immediately rather than travelling across the inspected point. Pressing or focusing its controls stops the movement. Clicking to pin, touch and keyboard inspection, scrolling and resizing position the detail immediately. Reduced-motion preferences disable the movement effect. The curves and recorded values are not animated or interpolated.

When curves are visually close at the inspected date, the tooltip automatically shows just those series in compact rows with their names, colors, values and available context. The selector indicates how many nearby series are included. Proximity is measured on screen and adapts to chart size; unplotted values are not grouped. A wider separation is needed to dissolve an existing group, avoiding flicker near its boundary. This does not change any financial calculation.

Choose a series directly from the selector to inspect it alone without aiming at a thin line. Your choice takes priority while moving the pointer across dates, clicking another date or using the chart's arrow keys. Choosing a series does not pin the date: only clicking or tapping the chart does. An already pinned point remains pinned. Choose **Automatic selection** or close the detail to restore automatic selection. **Compare** always shows every series; **Back** restores the individual or nearby-series detail. The quieter text action, unboxed selector and aligned comparison values leave more attention on the data. The tooltip considers nearby curves and available chart space when choosing its side and horizontal alignment. It favors stability over small position changes, but may move when necessary to stay readable. The colored accent and emphasized point identify the selected series. Dense charts can still require some overlap.

### Explore your investment story

In **Market → Every purchase has a story**, use the single **Investment** field to search by name, symbol, exchange or ISIN, then choose a suggestion. The autocomplete works like labels: combine words in any order, with or without accents; use the arrow keys and **Enter** to choose, or **Escape** to dismiss suggestions. Suggestions include available identifiers to distinguish equal names. Typing alone does not change the chart; an unmatched search keeps the current investment and explains that there are no matches.

Filter by open positions or **No open position**, or use the previous and next buttons to explore one story at a time, including investments you have sold. From an open position in **Portfolio**, select **Investment story** beside its name to open that investment directly in Market.

Under **Chart period**, choose:

- **Follow Market period** (default): use the current period selected in **Period and references**. Changing the shared period updates this chart too.
- **My story**: use an own interval from your first recorded purchase or sale, with a small context margin. Open positions extend through today; other stories end after the last trade plus context, never in the future. The card clearly shows its own bounds; changing the shared period does not change this interval or the other charts' settings. Return to **Follow Market period** to use the latest shared selection.

The chart period filters displayed closes and trade markers, not the complete trade history or the realized result of all recorded sales.
The card distinguishes trades outside the selected period from unavailable compatible closing history; a closed investment can still show later market prices without trade markers.

The context margin is 5% of the time between the first and last recorded trades, rounded up to whole days, with a minimum of 7 and maximum of 30 days. The information button beside the interval explains this rule. The chart axes show the first and last compatible closes actually available within that interval, not necessarily its full requested bounds.

The line shows daily closes; circles with a plus mark purchases and circles with a minus mark sales. These are recorded execution prices, which may differ from the close. Hover over or focus a marker for its details and the estimated realized result of a sale, if available. Expand **Trade history** for dates, quantities, prices per unit, recorded fees and each sale's realized result, including trades outside the chart interval. The history shows ten trades per page, with the current page and visible range; changing page does not change the chart or remove its markers.

Select a marker with a mouse, touch or keyboard to open the corresponding history page and highlight and focus its trade. If markers overlap, review each trade directly in that list.

Move over the chart to inspect the **historical market close** at the nearest loaded observation. A subtle vertical guide and dot show the inspected date; the tooltip is not a live quote or your execution price. No prices are interpolated between observations. Click the chart to pin the detail, click outside or press **Escape** to dismiss it, or focus the chart and use **Left/Right** to inspect its closes.

Pause over overlapping trades to open a small **fan** toward available space. Touching chains of overlapping markers form one consistent group, even when the pointer moves between them. Its vector purchase/sale buttons are connected by fine arrows to their original positions; neither the curve nor recorded coordinates move. The fan stays open while you move between its buttons, and contracts when you leave. Clicking its connecting area pins it; use its close button or **Escape** to dismiss it. Select a separated button to open the trade in the history. With keyboard focus on an overlapping marker, press **Enter** or **Space** to open the group and focus its first button.

On narrow charts, near constrained edges, or for more than seven nearby trades, a scrollable **compact list** replaces the fan. On a touch screen, tap an overlapping marker to open the group and then choose a trade. Keyboard and touch opening place the buttons immediately; reduced-motion preferences also disable fan movement. Tooltips prioritize free space around the original trade points, separated buttons and group heading, and can move outside the curve area; very constrained layouts may still require some overlap. On very short screens, the close detail can scroll; when it does, keyboard users can focus and scroll its content.

The chart uses already loaded closes and the portfolio currency. Opening the card or choosing a story makes no data request. If the available interval does not cover all trades, the notice keeps the limitation explicit and **View all trades** opens the complete paginated history. While following the Market period, **View my story** switches to the trade-based interval; it cannot recover prices that have not been loaded. Missing execution prices or compatible exchange rates are explained separately.

On narrow screens, scroll the chart horizontally. If an investment is not linked, link it in **Manage market assets**; for sold investments use **Load historical closes** in the historical evolution. At least two compatible closes are required and the provider may limit the available interval. Trades without a price or compatible exchange rate are not plotted; a dash indicates an unavailable value.

For closed positions, **My story** ends shortly after the last recorded trade. Recently loaded closes may fall outside that old interval. In the historical evolution, choose a period that includes those trades and use **Load historical closes**; changing the story selector does not download prices. **All** in the position filter includes open and closed investments, not every historical market price.

Lines connect observations without filling missing closes. Execution prices exclude fees and are not adjusted for corporate actions; provider closes may be adjusted, which limits comparability. Conversions use available historical rates. The chart provides context, not performance or trading advice.

The **realized result** sums all recorded sales of the investment, not just those in the chart interval. It estimates average acquisition cost per account and net sale proceeds, applying recorded charges according to the account's gross or net convention; gross is assumed if unconfirmed. It may include currency effects and excludes dividends and unrealized gains. It is not a tax calculation. If any sale lacks known cost, sufficient holdings or a compatible rate, or cash settings cannot be loaded, the total is unavailable; review individual results in the history.

At the end, expand **Manage market assets** to find and add assets or manage saved assets and their identifiers. Search opens automatically for an empty list or an active search. Removing a linked asset also unlinks its position after confirmation, but does not delete transactions. Expand **How historical return is estimated** or **How to read this comparison** to read the method alongside its chart and notices.

The historical return curve reconstructs holdings at each date, including positions since sold, and adds reconciled cash. It adjusts classified external deposits and withdrawals and chains **Modified Dietz** estimates between available valuations. Deposits are assumed at the start of the day and withdrawals at the end; flows between valuations are time-weighted. This is an approximation, not an exact time-weighted or annualized return. Reference indices show price changes and may exclude dividends, costs and cash, so they provide context rather than an equivalent total return.

Confirm dated cash balances and classify ambiguous movements in **Transactions → Organise your classifications → Review incoming and outgoing cash**. Load closes for sold positions from **View historical evolution · investments only** as well. If quotes are missing, partial coverage is shown and the associated operations are also removed from cash; missing balances, classifications, exchange rates or compatible dates are explained instead of inventing results. The curve uses chained Dietz in the display currency; the detailed figure uses one estimate for its own period in EUR. Their dates may also differ, so the results need not match. The portfolio index is not a monetary amount.

If a cash close differs from recorded movements, the chart may show a **partial period** starting at the first available valuation on or after the last close with an unexplained difference. The notice and interval make clear that it does not represent the entire selected period; the difference is not treated as a gain or contribution. At least two reliable valuations and the other required data are still needed. Detailed analysis retains its check for the full period.

If the chart requests classifications, choose **Review pending for this chart** to open its pending group in Transactions. The review remains available even when the detailed analysis is blocked by a cash difference in its own period. Classifying the relevant movements can unlock the chart's reliable interval without validating the full period. Correcting today's balance alone does not explain earlier cash differences: use **Review portfolio health** to review dated closes and position adjustments.

When comparing multiple historical series, the interval starts and ends on the first and last closing dates shared by all of them within the selected period. Each percentage uses the close on that same starting date and the observed close: `(close / starting close − 1) × 100`, after conversion to the display currency. The interval can be shorter than selected; missing intermediate closes are not filled. If fewer than two dates are shared, the comparison is not shown: refresh the data or change the selection or period. A single series retains its own available interval. Live comparison still uses received ticks without this historical restriction.

The comparison uses fine continuous lines, a clearly marked zero baseline and a colour-matched legend with each latest percentage within the displayed interval. Only the latest observation stays marked, so dense histories remain readable; available intermediate observations are retained.

Move the pointer across the plot to compare one date: a vertical guide snaps to the nearest observed date and a shared card shows each series' colour, name, close in the display currency and normalized percentage change. A missing close is labelled **No observation**; it is not interpolated or replaced with another date's close. Focus the chart or a point and use **Left/Right** to move between observations, **Home/End** for the first/last date and **Escape** to dismiss the details. On narrow screens the plot scrolls horizontally to keep axes readable; keyboard inspection also brings the selected date into view.

The card glides to the opposite side to leave the selected date clear, without oscillating near the centre. Values update immediately; if your device requests reduced motion, the card changes sides without animation.

The portfolio line applies **today's quantities to historical closes**. It excludes cash and does not reconstruct past trades, deposits or withdrawals: it compares the current investment mix with references, not your actual historical return. Positions excluded by your historical selection or without compatible links are omitted and partial coverage is stated. Historical comparison requires at least two shared closing dates within the chosen period for every compatible linked position, with the necessary exchange rates. If those data are missing, the portfolio line is not drawn and the Summary explains what is needed. Live portfolio comparison does not apply the historical selection and retains its EUR-linked-position limitation.

### Follow invested cost and market value over time

Open **Summary → Market → View historical evolution · investments only**. This separate chart reconstructs the quantities and remaining acquisition cost you held **on each date**, using recorded purchases, sales and confirmed position balances. Market value uses those dated quantities and compatible daily closes, including historical currency conversion. Positions that are now closed can contribute while they were held if their market links and quotes remain available.

The historical summary identifies its last valuation date. It can differ from the current market-value card: the chart uses the positions held on that historical date and requires compatible closes for the included active holdings on that date, while the card uses today's positions and the latest available close for each one. The card identifies mixed close dates, and historical exclusions can make the coverage different even when the dates match. Acquisition cost is reconstructed in the portfolio currency using transaction-date conversion, rather than revaluing old costs at the chart date's exchange rate. Missing acquisition rates remain unavailable.

Choose the historical period to examine already-loaded data. If there are not at least two usable dates, select **Load historical closes** in this section; this is a manual provider request. Refreshing comparison or closing prices also makes those quotes available to the historical chart. Saved quotes remain in this browser after reload, up to the latest 2,000 observations per series; legacy installations that saved only one close need a manual refresh first.

Read the coverage count: positions excluded by your selection, unlinked or unsupported positions, and those without usable history are excluded. Dates missing a required close for an included active position are omitted, not valued at zero. Unknown cost remains unknown; confirmed position balances may limit how far back holdings can be reconstructed. The difference between the lines is unrealized value versus remaining cost, **not lifetime contributions or total return**: realized gains, dividends and cash are not added to it.

This chart uses the same vertical guide and shared comparison card, showing remaining net cost, market value and estimated difference for the selected observation. The cost line remains dashed and the market-value fill is subtle. Unknown costs and differences remain **Unknown**, with no zero-cost marker or line connecting missing costs. Pointer and keyboard controls work as described above.

In **Gains and losses by position**, expand **View results by position** and use **Sort by** to show the highest monetary result first (the default), the highest return, or positions A–Z. The breakdown stays alongside the summary and coverage notes. Bars keep a shared monetary scale. Value and acquisition cost are calculated in the portfolio currency before profit/loss and its percentage: quotes use closing dates and cost uses acquisition dates. This can include currency effects; it is not flow-adjusted historical return. When sorting by return, unavailable percentages follow available ones; positions without enough data remain visible and are not treated as a zero result.

### Analyse cash flows and whole-portfolio performance

1. Open **Summary → Market → Detailed analysis → Analyse cash flows and whole-portfolio performance** and choose a **Loaded period**. This view uses data already in the browser; it does not request prices from a provider.
2. Confirm a dated cash balance for every account and make sure each investment has compatible EUR closing prices. The active portfolio includes linked sources once; external wealth assets and debts are excluded.
3. Use **Review cash classifications in Transactions** to open the single review workspace. Use **External contribution/withdrawal** only for money entering or leaving this active portfolio, **Investment income** for interest or similar returns, and **Portfolio expense / fee** for costs that reduce its performance. Choose **Transfer inside this portfolio** only when both accounts and both sides of the transfer are included here. A salary is not investment income; personal spending leaving an investment-only portfolio is a withdrawal, not an investment fee.
4. Read the displayed observation dates and coverage before interpreting the result. A missing cash balance or flow classification still blocks the whole-portfolio return. If investment history is incomplete but the remaining data supports a calculation, Brújula labels the partial result and explains which investments are omitted. An old latest valuation is flagged; calendar age does not account for market holidays.

The history coverage card shows how many investments are included and whether a result is actually available. Investments without compatible history are omitted with their purchases, sales, dividends and free-share receipts; they are never valued as zero or replaced with another price. For a partial portfolio result, confirmed cash balances are adjusted to reverse those same operations even when the balance was recorded after them, so do not interpret this figure as the return of the complete portfolio.

#### Review many cash movements efficiently

The cash-flow review is independent of every chart period and works without market history or reconciled cash, although unavailable amounts must be resolved before saving a treatment. One saved classification applies to every period of the active portfolio. Labels and financial treatment are different: having a label does not mean a movement is ready for return calculations.

> **Next version:** manage the review in **Transactions → Organise your classifications**; Market links to this same workspace instead of showing a second editor. Prepare matching proposals across all pages of the current filters in one step. The counter shows how many proposals have been prepared; checking and saving show their current stage instead of an estimated percentage. Saved treatments and existing drafts are not replaced; review and confirm before saving.

> **Next version:** a supported treatment is marked **Suggested**. If your choice differs, the row explains the available context; the final confirmation counts such choices, including hidden drafts. Other compatible treatments remain available. Selecting an internal transfer also reminds you to verify both accounts and sides of the transfer.

**From the chart:** **Review pending for this chart (n)** opens only the movements blocking that calculation, including every affected page. The group uses the actual usable valuation interval, which can be shorter than the selected period. It is fixed when you open the link: reopen it after changing the period or historical data. A visible notice distinguishes this group from pending movements across the full history. **View entire history** removes the group and shows all movements; **View all pending** removes it and shows only pending movements. Opening the chart link or either history action clears the previous selection and filters, but keeps all drafts.

1. Filter by description or date, **Account**, **Label**, **Direction** and **Show**. Start with **Pending**; use **Saved** to correct an earlier decision or **Unsaved changes** to review your draft.
2. Select individual rows or **Select all matching**. The latter includes every matching page within the current group, not just the 25 visible rows. Selection and draft edits survive ordinary filters, page changes and panel rerenders in the same running session; they are not saved backups and do not survive an application reload.

   **Next patch:** **Previous** and **Next** use the same navigation as other paginated lists: focus moves to the new results and, when they are not fully visible, their first rows appear below the header. Results already fully visible stay in place.

3. Choose a compatible bulk treatment and **Prepare selected**, or edit individual rows. Mixed incoming/outgoing selections cannot all become investment income or portfolio expenses. Clear the selection before preparing a different group.
4. Choose **With proposals** to use the economic classes already assigned in **Preferences → Labels**, personal-finance exceptions and consistent saved examples. Each row explains its class, any exception and the proposal's source. Select the rows and choose **Use proposals for selected pending items**. Proposals do not replace saved or manually prepared treatments. Nothing is guessed from label names, no AI is used, and no data leaves the device to generate proposals.
5. Choose **Review and save classifications**. One confirmation summarises all draft changes, including hidden pages. Saving changes only private performance preferences, not labels, transactions, cash balances or source portfolios. Existing private-preference backup and conflict protections still apply.
6. Use **View all pending** to clear filters and continue. To undo a saved treatment, find it under **Saved**, choose **Pending review** (or bulk **Return to pending review**) and save. This may block performance again until it is classified.

#### How the classifications connect

The movement type determines incoming/outgoing direction. Label classes describe economic purpose across your portfolios; personal-finance exceptions take precedence, including inherited source exceptions in linked portfolios. The performance treatment remains an explicit decision for this active portfolio, not a new class on the label.

| Economic purpose | Proposal for review |
| --- | --- |
| Income or personal consumption | External contribution for incoming cash; external withdrawal for outgoing cash. This includes refunds and returned income, not investment fees. |
| Investment income | Investment income for incoming cash. Outgoing cash needs context. |
| Investment or own transfer | No conversion from class alone: check the portfolio boundary. An own transfer may be external in a source portfolio and internal in a linked portfolio only when both accounts and both sides are included. |

Consistent saved examples can help with contextual cases only when ledger, provider, source account, direction, complete label set and any exception's class/direction match. In linked portfolios the source portfolio must also be known and match; ambiguous source references do not generate example-based proposals. An unresolved label conflict, disagreeing examples, disagreement with economic purpose or an exception using the opposite cash direction stops a proposal, not your ability to review manually. **Needs context** gathers these rows, including saved decisions that differ from their current economic classification. A personal-finance exception can resolve a label conflict; explicitly unclassified exceptions do not generate proposals.

> **Coming in the next version:** when saved examples disagree, open **Why?** to see the treatments and the number of saved movements for each. Choose **View movements** to review one treatment's examples, then **Back to movement** to restore your filters, page, selection and drafts. Counts exclude drafts, and differences are not necessarily errors.

Class or exception changes never rewrite saved performance treatments, labels or transactions. If required classes or private exceptions are unavailable, proposals pause with an explanation. The progress bar counts saved classifications, not the completeness of financial history. Real cash discrepancies and other calculation checks remain in force. Saving rereads label classes and checks the available movement, exception and saved-treatment context; a changed context rejects the stale draft. If saving fails, the draft remains available for retry; discard stale changes to reload current data before reviewing again. See [Labels](Labels) and [Personal finances](Personal-finances).

Expand **Review investments without usable history** or **Review investments omitted** to identify each affected investment and distinguish your own exclusions from a link, currency, incompatible dates or missing free-share-date close. An ISIN or market link identifies the position but does not download its closes: history must be loaded for that portfolio and provider. Coverage includes positions sold before the selected period. When fewer than two common valuations exist, Brújula selects an anchor series with at least two closes, favouring the most recent and then the most observations; this deterministic subset is not necessarily the largest possible. In **Market**, verify the listing, exchange and currency, then open **Summary → Market → View historical evolution · investments only** and use **Load historical closes** to request history for sold positions too. Providers may not offer the required listing, exchange rate or history.

#### Temporarily exclude an investment from history

If reliable history cannot be found, first check its listing and closes. In the local or mobile app you can then:

1. Open **Portfolio → Portfolio details → Portfolio health → Review historical selection**, or **Summary → Market → Detailed analysis → Analyse cash flows and whole-portfolio performance → Manage historical exclusions**.
2. Tick investments to omit and choose **Save historical selection**. Sold investments are also listed; the same investment is excluded across all accounts of the active portfolio. A linked portfolio keeps its own selection without changing its sources.
3. To include them again, untick them and save. They can still be excluded automatically if compatible history is unavailable; review the coverage explanation.

The selection affects historical returns, investment cost/value evolution and the historical comparison of current composition. The result is **partial**: those investments' operations are omitted and historical cash is adjusted, but records, holdings, net worth, current valuation and live comparison do not change. Missing cash, unclassified flows, exchange rates or insufficient valuations may still prevent a calculation.

The preference is private to the user and portfolio. It is included in encrypted Drive copies and market-classification exports; update Brújula on all devices and close older tabs before saving or syncing. New classification files require a compatible version.

If cash balances are not confirmed, an available **Covered investments only** estimate appears separately, without cash, cash interest and fees, or portfolio-level flows. Purchases and priced free-share receipts are investment inflows; sales and dividends are outflows. It assumes gross trade amounts where no cash convention is confirmed and is **not** whole-portfolio performance. If cash data failed to load, the estimate is withheld because the fee convention may be unavailable. Confirm dated balances that permit at least two valuations; cash-flow classifications may then also be needed.

The portfolio estimate uses **Modified Dietz**: it combines covered investments and reconciled cash, then weights classified external contributions and withdrawals by how long they were invested. Included purchases, sales, dividends, recorded income and fees remain part of performance rather than external contributions. A free-share receipt within the measured period requires a usable EUR close on its transaction date; a receipt before the period does not require that close to reconstruct the opening quantity. Classifications are private to the user and portfolio, persist in Brújula, and are included in the market-classification export.

Flows entering are assumed at the start of their date and flows leaving at the end. Under that daily convention, a contribution on the final day receives one day's weight, not the weight of the entire period. The same timing applies to the separate covered-investments estimate and to the intervals used for observed drawdown.

Hover over or keyboard-focus a point in the monetary chart to compare its date-specific net external flows and portfolio result in the display currency. Each valuation and flow is converted at its own date before calculating the result; missing historical rates hide the chart with an explanation. The detailed return and maximum drawdown are calculated in EUR over their own period. If private classifications are unavailable or conflicting, calculation is blocked until the issue is resolved.

This is an estimate, not exact time-weighted return, annualized performance, tax profit or investment advice. It covers the active portfolio only, not the external assets or debts in **Net worth**. The reference index is price-only and excludes dividends, costs and portfolio cash, so it is context rather than a like-for-like comparison.

### Classify every open position

1. In **Summary → Market**, expand **Detailed analysis → Configure sector, region and currency exposure**.
2. Choose **Edit classifications** to open a card for every open position. Saved values, completion and unsaved changes are shown per position; enter or revise sector, region and currency exposure as needed. Linked listings show the symbol, exchange and quote currency. When transactions omit an ISIN, a manually confirmed ISIN from the linked listing is shown with that provenance instead; if neither exists, the absence is explicit without removing the market link.
3. Use **Find a position** to search by name, ISIN or symbol, and **Show** to filter incomplete positions, AI suggestions or unsaved changes. Filters do not discard edits or selections. **Save all classifications** saves all positions, including those hidden by a filter.
4. Optionally authorize AI in **Preferences → Assistant** and prepare Gemini Nano or configure your personal Gemini API key. For one position, use its **Suggest with AI** action; for several, select positions, open **Suggest classifications with AI** and choose **Suggest with AI**. The selection count and bulk selection controls include filtered positions. Read the privacy notice and review the fields and their sources before saving.

Opening the list does not start requests. Requesting a suggestion searches Wikipedia per selected position with an empty field, without a further confirmation. In Spanish, if no article title exactly matches the position name, Brújula also searches English Wikipedia. Wikipedia receives the position name and your IP address, not the ISIN, symbol, amounts or transactions. The selected engine analyzes the retrieved excerpts with the name, ISIN and linked symbol: Gemini Nano does this locally, while Gemini API sends them to Google with your personal key. Only values literally present in an excerpt whose article title matches the position name or whose title or excerpt contains its ISIN are filled. A match still does not prove that the article identifies the investment or supports the exposure, and a different article title can leave fields empty. Each suggested field shows its source, last edit date and excerpt, which remain with the saved value and its export file. Editing the value removes its previous provenance. A search or analysis may take several minutes; cancel it if needed. If interrupted, earlier suggestions remain in the form.

Suggestions can be wrong, outdated or absent; they are not independently verified. Existing fields are never overwritten and nothing is saved automatically. Wikipedia may not identify a fund or provide actual geographic or underlying currency exposure; empty fields remain manual. A linked quote supplies only symbol, exchange and quote currency; it does not establish sector, geographic allocation or underlying currency exposure, so those fields remain intentionally editable. Check reliable sources before saving.

Older Brújula versions may not read classifications saved with source details. Export your classifications under **Settings → Data & backups → Portable backups of private data** before changing versions and use the newer version to restore them if needed. The file also includes cash-flow classifications and is tied to the same user and portfolio.

Each chart assigns the entire value of each covered position to one category per dimension; it is not a fund holdings breakdown. If filters or figures change after opening a contextual question, open it again to use the current summary.

## Use the assistant responsibly

Responses follow the language selected in Brújula (English or Spanish), not automatic detection of the language you type. Change the application's language to choose the response language.

The assistant can use Gemini Nano on your device or Gemini API with your personal key. It helps interpret available portfolio data, but it does not execute trades or replace professional advice. Ask for strengths, points to review and practical follow-up checks: suggestions must be grounded in available metrics and limitations, not predictions or target allocations. Gemini API is subject to Google's terms and limits, which can change; do not enable billing if you want to keep costs at zero. Open **Preferences → Assistant** to review the engine, privacy level and shared data. The permission describes the data each feature can use; enabling it does not start a query. Revoking stops active requests and clears the conversation. Chat is hidden without authorization even for direct calculations that do not use AI; Overview and Transactions remain available. Profile ownership controls still apply. If Gemini Nano is unavailable and no personal key is configured, Assistant preferences are absent and the rest of Brújula remains available. A previously saved Assistant view opens General preferences instead. Compatibility is checked without downloading or starting a model.

When reviewing positions, the assistant distinguishes invested cost, covered market value, and realized or unrealized results. Quotes include the date of the latest historical close; they are not real-time data, so check coverage and age before interpreting a value. The detailed summary includes up to 12 priority positions: if more positions are open, this sample is not an individual review of the entire portfolio. Practical suggestions are limited to checks and monitoring habits, such as reviewing stale quotes or completing your profile and classifications.

Without a linked Google account, authorization is saved for your user in this browser: it remains after reloading or switching portfolios until you revoke it, and does not apply to other users or devices. To retain it across devices, select **Connect Google**, choose your account, and then authorize AI. Repeat the connection on each device. This link is separate from encrypted backup synchronization. Changing portfolios retains account authorization but clears the conversation.

The decision is stored in private Google Drive application data, separately from backups, and cached in the browser. Brújula checks in the background when a valid Google token is available; it does not wait for a Drive request before each AI query. Google tokens expire and reconnecting may require a sign-in. While offline or without a token, the cached decision remains in use: revocation on another device can remain undetected indefinitely until reconnecting. Turning AI off takes effect immediately here; if synchronization is pending, reconnect Google and check the status. If the local permission no longer matches the history in Drive, reconnecting safely revokes it and keeps AI off until you explicitly authorize it again. If the outcome of an authorization is uncertain, use **Turn off AI and retry revocation** before trying again. Disconnecting this browser does not revoke the remote permission; turn AI off first to revoke it on other devices. Browser storage failures are reported and can prevent a revocation surviving reload.

The permission history is not separately encrypted and does not contain portfolio data. It is limited to 1,000 changes; at that limit further changes cannot synchronize and a local revocation stays pending.

If Chrome reports that the model still needs downloading, open the chat and choose **Prepare model** before asking. Chrome starts only after that action; no portfolio data is needed for preparation. The chat shows download progress when provided by Chrome, then a preparation phase and a ready message. Sending questions is temporarily disabled during preparation; the rest of the app remains usable. **Cancel preparation** stops Brújula's preparation request, although Chrome may continue its own download. You can retry if preparation fails. Chrome may require an unmetered connection and sufficient free storage; the model is managed by the browser and may need downloading again after an update or cleanup.

The chat has one **Send** button and no query-mode or model selector. Ask your question naturally: a local coordinator chooses exact portfolio tools, an explanation, a clarification question or a proposed external search. Recognized exact queries such as “my positions”, “invested cost” and “cash balance” run directly in code without calling or downloading the model, although the chat itself requires authorization. Other questions use the active engine (Gemini Nano locally or Gemini API with your personal key); interpreting and explaining a question can take two model calls. The coordinator uses bounded conversation context and a structured plan that Brújula validates before using tools. No extra provider or billing is enabled.

Ask “What are the sector, region and currency of my positions?” to see the classifications saved for the active user and portfolio without an AI call or external search. Brújula marks empty fields as unclassified and shows at most 20 positions; use **Summary → Market → Detailed analysis** to review or fill them all. These saved labels are not independently verified. Currency exposure is not necessarily the quote currency, and neither fund holdings nor underlying exposures are inferred. Other wording, filters or additional requests may require normal coordination.

In the Summary, **Ask about this summary** and **Ask about this activity** open the chat with an editable question based on the visible section figures and limitations. Brújula does not generate an answer until you review the question and select **Send**. This contextual route uses only the bounded visible summary on the device, not your portfolio profile, chat history or general application context, and it does not consult external sources. AI authorization is still required; no AI request starts when the action is rendered or opened.

When local calculations accompany an AI explanation, their figures appear separately as **Brújula data**, so you can distinguish records from interpretation. The conversation identifies preparation stages. External searches always stop at a proposal: review the exact terms, identifiers and providers and choose **Confirm connection** before any request. Missing source details are clarified in the chat; your personal source catalog remains available through those choices. The coordinator cannot execute trades or change your records. Unsupported period-specific calculations require clarification rather than silently removing the period.

The composer stays at the bottom of the chat while the conversation scrolls. Changing sections preserves your reading position; if you are following the latest response, it stays in view. Sending a question returns to the latest message. By default, Enter adds a new line; enable **Enter sends** beside Send to submit with Enter and use Shift+Enter for a new line. This choice lasts until the page is reloaded. External connections still require their explicit confirmation button. Errors appear in the conversation, and a failed question remains in the composer for correction or retry. Revoke access in **Preferences → Assistant**.

The active engine identifier sits beside **View portfolio profile** above the conversation. On narrow screens the link reads **Profile** to leave more room for the chat.

### Follow the answer and read its timing

Explanations appear progressively when the browser supports streaming. **AI response · generating** identifies unfinished text; verify the completed response. If generation fails, the unfinished text is removed and replaced by a chat error, with your question ready to retry.

1. Read the discreet timing line beneath a completed answer. **No AI** identifies a direct calculation; other responses show total processing time and the number of AI calls.
2. Select the timing line to expand preparation, coordination, generation, first-fragment arrival and session-reuse measurements. Select it again to collapse them; keyboard access is supported.

These are temporary local measurements, rounded to seconds, not financial-data telemetry or a promise of device performance. First-fragment arrival shows when text starts arriving, not when the whole answer is complete. Total processing time may include other work, such as retrieving separately confirmed sources.

“What is my cash balance?” runs directly in Brújula. Immediate, clear follow-ups such as “Explain that estimate” and “What is the main limitation of that estimate?” also run directly when the result still matches current records and uses an assumed zero opening balance. Brújula explains how recorded cash flows are included and why this is not a confirmed bank balance. These questions do not call the model, but chat access requires authorization.

Explanations of other local calculations need one authorized model call when the preceding result still matches current records. If records changed or the reference is ambiguous, normal coordination remains necessary. The model receives the fresh verified facts and AI conversation history without duplicate calculation snapshots or unrelated profile/concentration data. General portfolio analysis still receives its relevant authorized context.

When Chrome supports the required checks, Brújula reuses the completed answering session only if its full context matches the current data and history exactly and the next question fits. Otherwise, it supplies the current context to an isolated session. If the browser reports context overflow, the answer is discarded rather than silently omitting earlier information. These sessions stay temporarily in browser memory; revoking access or resetting the assistant releases them without retraining or deleting the downloaded model.

For each authorized question, Brújula selects a bounded, relevant summary of the current portfolio, conversation and recent local results and sends it to the active engine. Gemini Nano runs locally; Gemini API receives the authorized context under the selected privacy level. Recent results may have changed; check them against current records. AI provides educational explanations that must be checked. Detailed model requirements, privacy, terms and source limitations live in **Preferences → Assistant**.

In **Preferences → Assistant → External sources**, you can add up to 12 public HTTPS HTML pages as personal sources. Each source has a name and exact URL, is saved to your private local preferences, and requires its own confirmation before every query. It is included in the encrypted Google Drive copy. Brújula reads a bounded excerpt and passes it to the active engine together with the authorized portfolio summary; the external provider receives only the page URL and your IP, never portfolio positions, amounts or transactions. The page is fetched directly from the browser, so the website must allow cross-origin access (CORS). PDFs, private hosts, credentials, localhost and CORS-blocked pages are not supported.

Suggested sources are starting points, not verified data feeds. After adding one, use **Test reading** to see the available excerpt; a successful read does not guarantee complete, current or relevant data. The Spanish Cadastre reference-value page is for manual authenticated consultation, not automatic access to a property's value. Never enter cadastral identifiers, tax IDs or credentials into Brújula.

**Gemini Nano** runs inside the assistant window through the browser's local Prompt API, without a cloud AI fallback. Once Chrome has downloaded it, the model remains in that browser profile and is reused in later sessions; Chrome may download an updated copy or remove/re-download it after profile deletion or low-storage cleanup. If the model is downloadable but not installed, the assistant is visible and Chrome may download or prepare it on the first authorized AI query, not when you open Brújula. Availability depends on browser support, hardware, storage and browser-managed model status, not the browser name alone. Gemma and Qwen are no longer offered; older model preferences cannot activate them, and other saved preferences are preserved.

Model availability depends on your installation and device. A local model may require a download and device resources. The assistant does not execute trades or replace professional advice; check important figures against the records and calculation explanations.

**Related:** [Personal finances](Personal-finances) · [Help](Help)

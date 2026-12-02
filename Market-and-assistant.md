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

When you focus the currency selector, Brújula identifies whether the currency came from the provider, a manual selection or a default. For currencies other than EUR/USD it checks Frankfurter's public catalogue and shows its general date range when available; this does not guarantee a valid EUR exchange rate on each date. Rates are verified when closing prices are loaded. If the catalogue is unavailable, you can still select a currency and a notice explains the limitation. The request downloads the complete catalogue without sending the selected currency, symbols, holdings or amounts; it is cached for 24 hours.

The normal free key allows 25 requests per day. Brújula makes requests for your Search or Refresh action and caches results for 24 hours. Opening a portfolio also starts one automatic closing-price refresh when a provider is configured and compatible linked open positions lack usable saved quotes or exchange rates. It reuses complete saved quotes, even if old, and does not schedule periodic refreshes or retry failed requests automatically during the same opening. Each uncached symbol can use one daily-history request; verifying non-EUR/USD currencies with Alpha Vantage may also require a search request. Search can return a limited set; refine the name, ticker or exchange if the expected listing is missing.

The notice next to the Market title identifies the configured provider, the latest close among loaded assets and any live stream. Other assets may have earlier closes; that date does not guarantee every asset is current.

Saving a different nonempty key or proxy address in **Settings → Market** also refreshes compatible linked open positions, respecting the same caches and quotas. Typing, saving an unchanged value or removing a provider does not request quotes. Settings shows loading and any refresh error; previously loaded closes are retained, and saving a configuration does not guarantee the provider is reachable or that quotes are more recent.
Each proxy address has a separate search/history cache; switching addresses does not reuse another proxy's cached responses.
Proxy history is also isolated by currency and is used only after the provider's currency is verified. Older proxies may need an additional search; for single-letter symbols, the asset name is searched instead and the symbol, exchange and currency are still checked. That search sends the name to the proxy and provider. If a single matching listing cannot be verified, update the Worker or check the link. To avoid presenting intraday prices as closing prices, the proxy omits the exchange's current day and the app also applies a conservative cross-time-zone cutoff. A recent close may therefore appear later. This improvement uses a new closing-price cache, so you may need to reload closes after updating.

### Show asset logos

1. Open **Settings → Market**.
2. Enable **Allow Logo.dev image requests** to let the browser request those images.

The request goes directly to Logo.dev and uses the linked position's ISIN, or the saved market ticker when no ISIN is available. The provider receives that identifier and your browser's IP address, not your transactions or amounts. Logos can appear for positions, movements associated with linked positions, search results, comparison assets, portfolio-composition breakdowns and per-position analysis. The choice is stored only on this device; disable it to prevent Logo.dev requests, although a configured market provider may still supply its own logos. If no matching image is available, Brújula keeps the monogram. For funds, an ISIN lookup can return the issuer's logo rather than a fund-specific mark.

This option is available only when the installation maintainer configures a Logo.dev publishable key. Its free Community CDN includes 500,000 image requests per month; the hard cap stops logos from loading until the next month, with no automatic paid upgrade or charge. Review Logo.dev's attribution terms before commercial use.

Quotes may be delayed, unavailable or unsupported. Brújula sends only the entered search or selected symbol and your API key to Alpha Vantage, never portfolio transactions. No external market connection is needed merely to read this guide. EUR/USD rates come from the ECB through Frankfurter, with no key or Alpha Vantage quota. When Alpha Vantage's daily limit is reached, or a provider is unreachable, Brújula shows the last saved history instead of failing. Yahoo is not offered directly through the PWA because its unofficial endpoints block browser CORS and its terms restrict automated collection without prior permission. The repository includes a ready-to-deploy free Cloudflare Worker (`workers/market-proxy`) that provides Yahoo search and history, including European ISINs; deploy it with your own free account and enter its https address in **Settings → Market**. The proxy it receives the search text and saved symbols, never transactions or amounts.

The Yahoo proxy provider and endpoint are saved with your private preferences. Assistant source URLs are also saved per account, and exposure/cash-flow classifications are scoped to both user and portfolio. In the local/mobile app these settings are included in the encrypted Google Drive copy; hosted account settings use private Firestore records. API keys are not included in remote copies. Avoid putting passwords or access tokens in source URLs: hosted preferences are private to your account but are not separately encrypted by Brújula.

Closes in other currencies, such as DKK, HKD, GBP or GBX, can also be valued in EUR when the provider verifies the quote currency and usable historical rates exist. GBX means pence: 100 GBX equal 1 GBP. Refresh closes after linking the correct listing; older prices without verified currency are not used for these new conversions. An older Yahoo proxy may need an additional search to verify the currency or, if that fails, a Worker update.

For these currencies Brújula queries Frankfurter: it prefers ECB rates and may use rates blended from other official sources when ECB coverage is insufficient and the alternative covers more dates. If a blend is pegged and its providers are marked excluded, it may instead query an individual official source, identified in the app; that rate is not presented as a blend. The free service needs no key, states no daily or monthly quota and can rate-limit requests; availability is not guaranteed. Requests send currency codes and a date range, not symbols, holdings or amounts. The interface identifies the source of loaded rates. The latest prior or same-date rate is used, at most seven days old; for blended rates the oldest contributing source date is also checked. Future or missing rates are not invented.

When rates are missing for only some dates, compatible closes remain usable and the app warns that the history is incomplete. Whole-portfolio returns remain unavailable until coverage is complete; check the date of the latest valued close.

These are **reference estimates**, not necessarily simultaneous with the close or equal to the broker's executed exchange rate. Coverage depends on dates and available sources; not every currency is guaranteed. Saved closes keep their original currency; recorded transactions, amounts and cash balances remain in EUR. The display currency remains EUR or USD, and live portfolio comparison remains limited to EUR positions. Check the coverage count: holdings without compatible data are excluded, not valued at zero.

Choose the comparison period in **Market** to update the chart. In the dashboard's detailed market analysis, **Loaded period** instead analyses only already-loaded data; its actual observation dates and exclusions are shown nearby.

**Year to date** (from 1 January) is the default for market comparisons, portfolio history and loaded-period analysis unless a saved choice is restored. You can choose other periods, including 2 or 5 years. Other market intervals are rolling: the dashboard analysis counts back from its latest loaded observation, while the Market request counts back from today. Market shows only loaded closes within the selected period; refresh to request more recent data. **All history** is not offered because provider history may be limited. Selecting an interval does not guarantee enough prices; check the displayed dates and coverage. From 1–15 January, an optional shortcut offers the last 12 months. Choosing it in Market follows the normal provider request behavior.

## When market appears in Summary

The Summary shows its Market tab when the active portfolio has an open position or market movements such as purchases, sales or free receipts. Dividends alone do not add market sections. The main **Market** page remains available from navigation.

When all positions are closed, the Summary keeps a historical Market view and a link to Transactions, but hides current composition and performance. Historical evolution and comparison appear only when their data is already loaded; the Summary does not fetch or update quotes just to fill this view.

With open positions, the tab first presents the snapshot, composition and results by position. **History and analysis** then groups historical close loading, detailed portfolio analysis and market comparison. Investment charts exclude cash; whole-portfolio performance includes reconciled cash.

### Explore portfolio composition

Move the pointer over a position in a composition list to emphasize its ring segment: the segment gently thickens, the remaining segments soften and the matching row gains a colour accent. Moving over a ring segment highlights its position in return and smoothly brings the row into view inside the list, without moving the page.

The centre temporarily shows that position's percentage and amount. When both the pointer and keyboard focus leave the chart, the total returns. Use **Tab** to inspect segments and positions without a mouse; scrolling beneath a stationary pointer does not override keyboard selection.

These highlights do not change holdings or valuations. If your device requests reduced motion, emphasis and list scrolling happen without animation.

### Compare your portfolio with the market

1. In **Market**, link the listings for your open positions, select the reference assets and refresh the comparison.
2. Open **Summary → Market → View loaded market comparison**. Your portfolio line appears automatically alongside the selected references; it does not need a separate checkbox.
3. Read the included-position count and the percentage changes from each series' first loaded observation. The Summary uses the same period, display currency and comparison calculation as Market, without requesting more data.

The comparison uses fine continuous lines, a clearly marked zero baseline and a colour-matched legend with each latest percentage. Only the latest observation stays marked, so dense histories remain readable; no observations are removed.

Move the pointer across the plot to compare one date: a vertical guide snaps to the nearest observed date and a shared card shows each series' colour, name, close in the display currency and normalized percentage change. A missing close is labelled **No observation**; it is not interpolated or replaced with another date's close. Focus the chart or a point and use **Left/Right** to move between observations, **Home/End** for the first/last date and **Escape** to dismiss the details. On narrow screens the plot scrolls horizontally to keep axes readable; keyboard inspection also brings the selected date into view.

The card glides to the opposite side to leave the selected date clear, without oscillating near the centre. Values update immediately; if your device requests reduced motion, the card changes sides without animation.

The portfolio line applies **today's quantities to historical closes**. It excludes cash and does not reconstruct past trades, deposits or withdrawals: it compares the current investment mix with references, not your actual historical return. Positions without compatible links are excluded and partial coverage is stated. Historical comparison requires at least two shared closing dates within the chosen period for every compatible linked position, with the necessary exchange rates. If those data are missing, the portfolio line is not drawn and the Summary explains what is needed. Live portfolio comparison retains its EUR-linked-position limitation.

### Follow invested cost and market value over time

Open **Summary → Market → View historical evolution · investments only**. This separate chart reconstructs the quantities and remaining acquisition cost you held **on each date**, using recorded purchases, sales and confirmed position balances. Market value uses those dated quantities and compatible daily closes, including historical currency conversion. Positions that are now closed can contribute while they were held if their market links and quotes remain available.

Choose the historical period to examine already-loaded data. If there are not at least two usable dates, select **Load historical closes** in this section; this is a manual provider request. Refreshing comparison or closing prices also makes those quotes available to the historical chart. Saved quotes remain in this browser after reload, up to the latest 2,000 observations per series; legacy installations that saved only one close need a manual refresh first.

Read the coverage count: unlinked or unsupported positions and those without usable history are excluded. Dates missing a required close for an included active position are omitted, not valued at zero. Unknown cost remains unknown; confirmed position balances may limit how far back holdings can be reconstructed. The difference between the lines is unrealized value versus remaining cost, **not lifetime contributions or total return**: realized gains, dividends and cash are not added to it.

This chart uses the same vertical guide and shared comparison card, showing remaining net cost, market value and estimated difference for the selected observation. The cost line remains dashed and the market-value fill is subtle. Unknown costs and differences remain **Unknown**, with no zero-cost marker or line connecting missing costs. Pointer and keyboard controls work as described above.

In **Gains and losses by position**, the summary stays visible. Expand **View results by position** and use **Sort by** to show the highest monetary result first (the default), the highest return, or positions A–Z. Bars keep a shared monetary scale. When sorting by return, unavailable percentages follow available ones; positions without enough data remain visible and are not treated as a zero result.

### Analyse cash flows and whole-portfolio performance

1. Open **Summary → Market → Detailed analysis → Analyse cash flows and whole-portfolio performance** and choose a **Loaded period**. This view uses data already in the browser; it does not request prices from a provider.
2. Confirm a dated cash balance for every account and make sure each investment has compatible EUR closing prices. The active portfolio includes linked sources once; external wealth assets and debts are excluded.
3. Classify each ambiguous incoming or outgoing cash record. Use **External contribution/withdrawal** only for money entering or leaving this portfolio, **Investment income** for an income record such as interest, and **Portfolio expense / fee** for an expense record. Choose **Transfer inside this portfolio** only when both accounts are included in the active portfolio.
4. Read the displayed observation dates and coverage before interpreting the result. If a cash balance, complete price history or flow classification is missing, Brújula withholds the whole-portfolio return instead of presenting a partial figure.

If the history warning appears, expand **Review investments without usable history** to see each affected investment and its available link status. Coverage currently checks the full recorded investment history, including positions sold before the selected period. In **Market**, search for the correct listing and link the historical position; verify the symbol, exchange and currency. Then open **Summary → Market → View historical evolution · investments only**, choose a suitable period and select **Load historical closes**. Conversion needs verified closes and valid historical rates for their dates. A provider may not offer the required listing, exchange rate or history, and resolving this warning may reveal other missing cash or flow information.

The estimate uses **Modified Dietz**: it combines priced investments with reconciled cash and weights classified external contributions and withdrawals by how long they were invested. Purchases, sales, dividends, recorded income and fees remain part of portfolio performance rather than external contributions. A free-share receipt needs a usable EUR closing price on its transaction date. Classifications are private to the user and portfolio, persist in Brújula, and are included in the market-classification export.

Hover over or keyboard-focus a point in the performance chart to compare its date-specific net external flows and portfolio result in the display currency.

This is an estimate, not exact time-weighted return, annualized performance, tax profit or investment advice. It covers the active portfolio only, not the external assets or debts in **Net worth**. The reference index is price-only and excludes dividends, costs and portfolio cash, so it is context rather than a like-for-like comparison.

### Classify every open position

1. In **Summary → Market**, expand **Detailed analysis → Configure sector, region and currency exposure**.
2. Choose **Edit classifications** to open the editable list of every open position. Values already saved for this user and portfolio are loaded into their rows; enter or revise sector, region and currency exposure as needed.
3. Optionally authorize AI in **Preferences → Assistant** and prepare Gemini Nano. For one position, use its **Suggest with AI** action; for several, select positions, open **Suggest classifications with AI** and choose **Suggest with AI**. Read the privacy notice, review the fields and their sources, then choose **Save all classifications**.

Opening the list does not start requests. Requesting a suggestion searches Wikipedia once per selected position with an empty field, without a further confirmation. Wikipedia receives the position name and your IP address, not the ISIN, symbol, amounts or transactions. Gemini Nano analyzes the retrieved excerpts locally with the name, ISIN and linked symbol. Only values literally present in an excerpt that also mentions the full name or ISIN are filled; this match does not prove that the article identifies the investment or supports the exposure. Each suggested field shows its source, last edit date and excerpt, which remain with the saved value and its export file. Editing the value removes its previous provenance. A search or analysis may take several minutes; cancel it if needed. If interrupted, earlier suggestions remain in the form.

Suggestions can be wrong, outdated or absent; they are not independently verified. Existing fields are never overwritten and nothing is saved automatically. Wikipedia may not identify a fund or provide actual geographic or underlying currency exposure; empty fields remain manual. Neither issuer country nor quote currency establishes underlying exposure. Check reliable sources before saving.

Older Brújula versions may not read classifications saved with source details. Export your classifications before changing versions and use the newer version to restore them if needed.

Each chart assigns the entire value of each covered position to one category per dimension; it is not a fund holdings breakdown. If filters or figures change after opening a contextual question, open it again to use the current summary.

## Use the assistant responsibly

Responses follow the language selected in Brújula (English or Spanish), not automatic detection of the language you type. Change the application's language to choose the response language.

The assistant uses **Gemini Nano only** and provides explanations based on available records and your selected portfolio. When the browser supports it, open **Preferences → Assistant** and authorize AI to reveal chat, contextual questions and form suggestions. The permission describes the data each feature can use; enabling it does not start a query. Revoking stops active requests and clears the conversation. Chat is hidden without authorization even for direct calculations that do not use AI; Overview and Transactions remain available. Profile ownership controls still apply. If the browser lacks the local Prompt API or reports Nano unavailable, Assistant preferences are absent and the rest of Brújula remains available. A previously saved Assistant view opens General preferences instead. Compatibility is checked without downloading or starting a model.

Without a linked Google account, authorization is saved for your user in this browser: it remains after reloading or switching portfolios until you revoke it, and does not apply to other users or devices. To retain it across devices, select **Connect Google**, choose your account, and then authorize AI. Repeat the connection on each device; on hosted installations the Google account must match your Brújula sign-in. This link is separate from encrypted backup synchronization. Changing portfolios retains account authorization but clears the conversation.

The decision is stored in private Google Drive application data, separately from backups, and cached in the browser. Brújula checks in the background when a valid Google token is available; it does not wait for a Drive request before each AI query. Google tokens expire and reconnecting may require a sign-in. While offline or without a token, the cached decision remains in use: revocation on another device can remain undetected indefinitely until reconnecting. Turning AI off takes effect immediately here; if synchronization is pending, reconnect Google and check the status. If the outcome of an authorization is uncertain, use **Turn off AI and retry revocation** before trying again. Disconnecting this browser does not revoke the remote permission; turn AI off first to revoke it on other devices. Browser storage failures are reported and can prevent a revocation surviving reload.

The permission history is not separately encrypted and does not contain portfolio data. It is limited to 1,000 changes; at that limit further changes cannot synchronize and a local revocation stays pending.

If Chrome reports that the model still needs downloading, open the chat and choose **Prepare model** before asking. Chrome starts only after that action; no portfolio data is needed for preparation. The chat shows download progress when provided by Chrome, then a preparation phase and a ready message. Sending questions is temporarily disabled during preparation; the rest of the app remains usable. **Cancel preparation** stops Brújula's preparation request, although Chrome may continue its own download. You can retry if preparation fails. Chrome may require an unmetered connection and sufficient free storage; the model is managed by the browser and may need downloading again after an update or cleanup.

The chat has one **Send** button and no query-mode or model selector. Ask your question naturally: a local coordinator chooses exact portfolio tools, an explanation, a clarification question or a proposed external search. Recognized exact queries such as “my positions”, “invested cost” and “cash balance” run directly in code without calling or downloading the model, although the chat itself requires authorization. Other questions use Gemini Nano; interpreting and explaining a question can take two model calls. The coordinator uses bounded conversation context and a structured plan that Brújula validates before using tools. No extra model or cloud service is used.

Ask “What are the sector, region and currency of my positions?” to see the classifications saved for the active user and portfolio without an AI call or external search. Brújula marks empty fields as unclassified and shows at most 20 positions; use **Summary → Market → Detailed analysis** to review or fill them all. These saved labels are not independently verified. Currency exposure is not necessarily the quote currency, and neither fund holdings nor underlying exposures are inferred. Other wording, filters or additional requests may require normal coordination.

In the Summary, **Ask about this summary** and **Ask about this activity** open the chat with an editable question based on the visible section figures and limitations. Brújula does not generate an answer until you review the question and select **Send**. This contextual route uses only the bounded visible summary on the device, not your portfolio profile, chat history or general application context, and it does not consult external sources. AI authorization is still required; no AI request starts when the action is rendered or opened.

When local calculations accompany an AI explanation, their figures appear separately as **Brújula data**, so you can distinguish records from interpretation. The conversation identifies preparation stages. External searches always stop at a proposal: review the exact terms, identifiers and providers and choose **Confirm connection** before any request. Missing source details are clarified in the chat; your personal source catalog remains available through those choices. The coordinator cannot execute trades or change your records. Unsupported period-specific calculations require clarification rather than silently removing the period.

The composer stays at the bottom of the chat while the conversation scrolls. Changing sections preserves your reading position; if you are following the latest response, it stays in view. Sending a question returns to the latest message. By default, Enter adds a new line; enable **Enter sends** beside Send to submit with Enter and use Shift+Enter for a new line. This choice lasts until the page is reloaded. External connections still require their explicit confirmation button. Errors appear in the conversation, and a failed question remains in the composer for correction or retry. Revoke access in **Preferences → Assistant**.

The **Gemini Nano · local** badge sits beside **View portfolio profile** above the conversation. On narrow screens the link reads **Profile** to leave more room for the chat.

### Follow the answer and read its timing

Explanations appear progressively when the browser supports streaming. **AI response · generating** identifies unfinished text; verify the completed response. If generation fails, the unfinished text is removed and replaced by a chat error, with your question ready to retry.

1. Read the discreet timing line beneath a completed answer. **No AI** identifies a direct calculation; other responses show total processing time and the number of AI calls.
2. Select the timing line to expand preparation, coordination, generation, first-fragment arrival and session-reuse measurements. Select it again to collapse them; keyboard access is supported.

These are temporary local measurements, rounded to seconds, not financial-data telemetry or a promise of device performance. First-fragment arrival shows when text starts arriving, not when the whole answer is complete. Total processing time may include other work, such as retrieving separately confirmed sources.

“What is my cash balance?” runs directly in Brújula. Immediate, clear follow-ups such as “Explain that estimate” and “What is the main limitation of that estimate?” also run directly when the result still matches current records and uses an assumed zero opening balance. Brújula explains how recorded cash flows are included and why this is not a confirmed bank balance. These questions do not call the model, but chat access requires authorization.

Explanations of other local calculations need one authorized model call when the preceding result still matches current records. If records changed or the reference is ambiguous, normal coordination remains necessary. The model receives the fresh verified facts and AI conversation history without duplicate calculation snapshots or unrelated profile/concentration data. General portfolio analysis still receives its relevant authorized context.

When Chrome supports the required checks, Brújula reuses the completed answering session only if its full context matches the current data and history exactly and the next question fits. Otherwise, it supplies the current context to an isolated session. If the browser reports context overflow, the answer is discarded rather than silently omitting earlier information. These sessions stay temporarily in browser memory; revoking access or resetting the assistant releases them without retraining or deleting the downloaded model.

The local model is not trained on or permanently given your database. For each authorized question, Brújula selects a bounded, relevant summary of the current portfolio, conversation and recent local results and sends that context to the model running locally. Recent results may have changed; check them against current records. AI remains an educational explanation that must be checked. Detailed model requirements, privacy, terms and source limitations live in **Preferences → Assistant**.

In **Preferences → Assistant → External sources**, you can add up to 12 public HTTPS HTML pages as personal sources. Each source has a name and exact URL, is saved to your private account preferences, and requires its own confirmation before every query. In the local/mobile app, it is included in the encrypted Google Drive copy; hosted settings are kept in private Firestore records. Brújula reads a bounded excerpt and passes it to the local model together with the authorized portfolio summary; the external provider receives only the page URL and your IP, never portfolio positions, amounts or transactions. PDFs, private hosts, credentials, localhost and CORS-blocked pages are not supported.

**Gemini Nano** runs inside the assistant window through the browser's local Prompt API, without a cloud AI fallback. Once Chrome has downloaded it, the model remains in that browser profile and is reused in later sessions; Chrome may download an updated copy or remove/re-download it after profile deletion or low-storage cleanup. If the model is downloadable but not installed, the assistant is visible and Chrome may download or prepare it on the first authorized AI query, not when you open Brújula. Availability depends on browser support, hardware, storage and browser-managed model status, not the browser name alone. Gemma and Qwen are no longer offered; older model preferences cannot activate them, and other saved preferences are preserved.

Model availability depends on your installation and device. A local model may require a download and device resources. The assistant does not execute trades or replace professional advice; check important figures against the records and calculation explanations.

**Related:** [Personal finances](Personal-finances) · [Help](Help)

# Portfolios

[Home](Home) · **English** · [Español](Carteras)

## Create a portfolio

Manage portfolios in **Preferences → Portfolios**. A new portfolio is stored locally and becomes active after successful creation.

## Rename and describe a portfolio

1. Select the portfolio and open **Preferences → Portfolios → Portfolio details**.
2. As its owner, edit the name (1–80 characters) and add an optional **Description for analysis**, up to 1,000 characters.
3. Choose **Save changes**. If another session changed those details, Brújula does not overwrite them: keep your draft and reload to review.

Describe its purpose, horizon or constraints; for example, “Long-term savings, quarterly reviews and a focus on diversification.” Do not include credentials or sensitive data. Changes do not affect transactions, sources or currency.

AI can use the **active portfolio's** description as declared context, not verified financial facts or instructions. It does not replace the structured risk, horizon and objective profile. Widget-scoped analyses do not include this additional context. With local AI it stays on-device; Gemini API receives it only with your authorization and **minimal** privacy. It is omitted under **balanced** and **high** privacy; **maximum** privacy keeps external AI blocked. Saving does not start an analysis or authorize a transfer.

## Choose the portfolio currency

When creating a regular, linked or combined portfolio, select its **working currency**, currently EUR or USD. It is used in forms, summaries and presentation. Transactions retain EUR bookkeeping and their original amounts, currency, rate and date.

Check it under **Preferences → Portfolios → Portfolio currency**. It is fixed at creation: this informational block is no longer in general preferences and does not allow reinterpreting records by changing currency.

A transaction uses its original amount when its currency matches the portfolio; otherwise it converts at its own date. Cash is reconstructed separately for each account and currency, then valued at the date being shown. Acquisition costs use acquisition dates; quotes use closing dates. Missing necessary data or rates leave the affected value unavailable rather than inventing a total.

Linked portfolios keep their sources separate and convert each component into the linked portfolio's currency before adding it. For example, EUR 100 plus USD 110 at 2 USD per EUR is **USD 310**, or **EUR 155**. USD 110 stays USD 110 without new movements; it does not become USD 200 because an old EUR bookkeeping amount is converted again. Switching portfolios also switches the working currency; it does not rewrite source records.

Original values appear in the amount explanation when the source was not EUR. Backups and restores retain this evidence.

## Choose a primary portfolio

With more than one portfolio, open **Preferences → Portfolios** and pick a **Primary portfolio**. Brújula opens it when the app starts. Clear the **Always open the primary on start** option to keep the primary marked but resume the last portfolio you used instead. If the primary no longer exists or you lose access, Brújula silently opens the last used or the first available portfolio. The choice is stored on this device for your account, so set it on each device.

In the header selector, a star identifies your configured primary portfolio, even while you are viewing another one.

## Delete a local portfolio

Select the portfolio and open **Preferences → Portfolios → Delete this portfolio**. Check its name and confirm. In local mode, you can also delete the initial portfolio as long as another remains.

Deletion removes its transactions and associated data and cannot be undone. Export a backup first if you want to keep them. The last local portfolio cannot be deleted; you can clear its data under **Data & backups**.

## Choose a transaction period

In **Transactions**, use the primary search bar for names, ISINs, types, accounts or labels; switch the search mode beside it, then open **Filters** for movement types and dates. Labels and recent import status remain together in a compact secondary panel, so every combination stays visible without hiding the transaction list. On narrow screens, search spans the full row and each advanced filter uses the available width. The current result count stays next to the controls.

In **Filters**, choose a **Period** or enter dates directly. Options include the current month, the previous complete month, the last 3, 6, 12 or 24 calendar months, and all history. The current month counts as one month and the range ends today, except for the previous complete month. Preset periods advance with the calendar, including after a reload; edit either date to use a fixed custom range. Older saved ranges without a known preset remain fixed. By default, Transactions shows **Year to date**, from 1 January through today. **Clear all** removes all transaction filters and restores that default period; **All history** removes only the date bounds. Individual labels can be removed from chips, and **Clear labels** removes only label filtering. If the selected period has no transactions but earlier records exist, the empty list offers **Show all history** to switch to the full period in one step. From 1–15 January, the optional **Show last 12 months** action provides a longer view without changing your selection automatically.

Under **Filters → Economic class**, choose the transactions' effective classification. It accounts for exceptions, label classes and automatic type classifications, just as Personal finances does. A split loan payment appears under both debt principal and consumption when it has components of both kinds. **Unclassified**, label conflicts, loans awaiting review and exclusions are separate options; their class is not guessed. The filter combines with the others and affects the list, analysis, selection and export. Remove it using its active-filter chip; the choice remains for this portfolio's session. If necessary data is unavailable, results remain pending and you can retry.

Transactions also show their effective class with text and a subtle colour accent in the list and related movement widgets. A single confirmed class softly tints the row; hovering highlights it without losing its class colour. Split payments can show two classes without a row tint; conflicts and other pending states remain neutral rather than guessing a class. If classifications cannot be loaded, transactions remain visible and you can retry. Import previews are not yet saved transactions and do not show an effective classification.

In search, **Exact phrase** matches the consecutive text without regard to letter case. Choose **All words** to require every space-separated term, even in a different order or across different fields: asset, ISIN, type, provider, account or labels. Each term can match part of a field. Search combines with filters and also affects analysis and selecting filtered transactions. The mode is retained during the portfolio's session; a new session starts in exact-phrase mode.

In **Transactions** and **Summary → Recent transactions**, **Cash amount** shows `+` for money in and `−` for money out, accounting for fees and taxes according to the account's gross or net convention. Zero has no sign, and `—` means the cash impact is unknown.

Month changes are marked within the first visible row's date, for example **JAN 2026 · 16**, without extra headings, rows or spacing. The actual day is retained: this means the start of a month in the displayed list, not necessarily its first calendar day. The same cue follows filters and continued loading in transaction widgets and related-movement lists; planner lists keep their compact dates.

## Compare open positions

In **Portfolio → Portfolio details → Open positions**, each holding shows its average cost per unit alongside invested cost and its latest close per unit alongside market value. Both use the portfolio currency and divide the underlying unrounded totals by the open quantity. Average cost may include fees; it is not necessarily the price of an individual purchase. The close includes its date and is not a live quote. If cost, price or a required exchange rate is missing, `—` is shown.

## Confirm history since opening

In **Portfolio → Cash analysis**, expand **How cash is calculated** to read the method alongside the cash figures and notices. In the positions card, **How positions are valued** explains the valuation alongside the holdings.

If an account started with zero cash and you have recorded **all** its transactions since opening, you can declare that starting point instead of entering a statement balance:

1. Open the editable source portfolio and choose **Portfolio → Cash analysis → Confirm history since opening**. For a linked portfolio, do this in its source portfolio.
2. Select the account if there is more than one and check the amount convention: **gross** amounts deduct fees and taxes separately; **net** amounts already include them.
3. Review the account, date and consequences before confirming. Brújula records zero at the end of the day before the first recorded transaction. It does not change transactions or units, and later closes remain.

This is your declaration: **it is not a statement and cannot verify missing transactions**. It may make historical performance available when sufficient price coverage and the other required data are also present. If a transaction from that account is later found on or before that starting date, affected cash becomes unavailable until you correct the confirmation or an applicable later close is available. You can void an incorrect confirmation in the cash balance log. Do not use this option if the account started with cash or investments not represented in the records.

## Review portfolio health

In **Portfolio → Portfolio details**, expand **Portfolio health**. This optional review covers the active portfolio, not external assets or debts. It brings together accounts without a recorded balance, differences between consecutive cash closes for each account, sales without sufficient recorded units, open positions without a compatible close, exclusions from already loaded history, and possible overlaps detected between linked sources. You can also open it from the historical return chart's notice.

For a cash difference, compare the dates and balances with your statements, then review transactions between those dates, their fees and taxes, and the gross/net convention. **Review transactions** opens the list: adjust the dates and other filters so they do not hide records. **Open cash balances** opens the reconciliation log. In a linked portfolio, balances are corrected in the source portfolio.

Consecutive closes are compared within the same account and original currency, so exchange-rate changes alone do not create cash discrepancies. Displayed amounts convert at their dates. Each account/currency needs its own starting balance: a EUR close does not confirm its USD pocket. A first close has no earlier close to compare. These checks do not verify statements, guarantee complete history or request new prices. History coverage only reports exclusions from already loaded history; performance analysis may use different coverage.

If an investment has no reliable history, **Review historical selection** opens a [voluntary, reversible exclusion](Market-and-assistant#temporarily-exclude-an-investment-from-history); it does not change current valuation or records.

A possible overlap may be legitimate, and reviewing it does not delete transactions. No diagnostic changes records or automatically attributes a difference to gains or contributions. **Do not record a balance merely to make a notice disappear**; if you cannot verify the cause, leave the records unchanged and consult your documents.

## Read estimated cash after each transaction

The second line below each cash amount shows estimated cash after that transaction, in the **portfolio's working currency**. It is reconstructed from that day's close by subtracting later transactions on the same day in the full list order. Actual times are not always known, so the order within a day is approximate, not a bank statement. Search, filters and the five-row recent list do not reduce the history used or change a row's balance.

The same line appears in recent-transaction widgets. It always refers to the **active portfolio**, including its independent origins in combined snapshots or linked portfolios; it is not a label subtotal. The monthly planner and goal-related movements do not show this balance.

- A reconciliation applies on its **effective date**, not the day it was entered. It already includes that entire day; only later transactions are added using its gross/net convention. When reconstructing that day's transactions, any reconciliation difference is implicitly placed before them: its actual timing is unknown. Voided reconciliations are ignored.
- Before an applicable reconciliation, **Relative** means accumulation from an estimated EUR 0. A later close is never used to invent an earlier balance. Import-derived opening balances and closes remain calculated, not independently verified bank balances.
- In a linked or multi-origin portfolio, each recorded origin follows its own effective closes before the amounts are added. If an origin has no applicable close, the combined amount remains **Relative**. Unrecorded history cannot be reconstructed.
- `—` replaces the balance for future dates, unavailable history or sources, unknown cash flows that prevent reconstruction, or unsafe totals. A later effective close can resolve earlier unknown flows from that date onward.

Focus or tap the secondary line's information control for the calculation and its limitations. This uses saved records only: it is neither a live bank lookup nor the value of your investments.

The latest transaction balance matches available cash only when there are no later reconciliations, later transactions or differences caused by currency conversion across dates.

Read it as **liquidity, not income, spending or return**. Purchases reduce cash and sales increase it; a free securities receipt adds no cash. Transfers between your own recorded accounts cancel in the total only when both sides have been recorded, apart from any fees. Different posting dates can leave a temporary cash gap. A reconciliation can change the calculated balance without creating income or a transaction.

## Add or edit a transaction

In **Transactions**, choose **Add** to enter a movement as shown on your statement. Enter amounts in the portfolio currency; Brújula normalizes them to EUR and retains the original values. After saving, you remain in the section where you opened the form. To change an existing record, choose **Edit** on its row: a foreign-currency record reopens with its original amounts. The account origin and transaction identity cannot be changed in that form.

The form opens in a focused dialog. Cancel, Close or Escape returns to the list; if you changed the form, Brújula asks before discarding those changes.

## Open transactions for an asset

In **Transactions → Period analysis**, expand **View monthly activity and breakdowns** and select the operation count on an asset card. The transaction list opens for that group, retaining your current search, dates, types and label filter. Remove the **Asset** chip to see the broader filtered list again.

Groups use the ISIN when available, otherwise the asset name. The temporary filter does not change your records.

## Reconcile a position

In **Portfolio → Position adjustments**, choose **Record opening balance or adjustment**. Select an existing asset or enter its name, then record the statement date and actual units. Choose whether it is an opening balance or a later reconciliation. If the remaining acquisition cost is unknown, leave it unknown rather than estimating it.

The saved balance replaces the calculated position for that asset at the selected date; transactions on or before that date remain for reference and are not added again. It does not create transactions or invent gains. Review the confirmation before saving. To correct a saved balance, void it and create a replacement.

The summary distinguishes active records from the full history. In **Adjustment log**, review dates, units, cost and reason, including voided adjustments. If there are more than 20 records, use the arrows to change pages.

## Create a linked portfolio

1. Open **Preferences → Portfolios → Create linked portfolio**.
2. Name the link, choose its working currency and select one or more portfolios you own. A linked portfolio cannot be used as a source.
3. Choose sources that represent non-overlapping accounts and transactions. Links do **not** copy or deduplicate records: selecting the same account or movement more than once counts it more than once and can overstate totals.
4. Create the link. Transactions, cash balances and position adjustments are read from the sources and retain the canonical EUR calculation base before aggregation; the linked portfolio's currency provides consistent presentation. Editing or deleting a transaction in the linked view changes its source record; label changes sync with the sources. Monthly spending limits belong to the linked portfolio. Personal-finance classifications made in a source portfolio also apply in the linked view unless you classify the transaction there.
5. To change sources later, open **Preferences → Portfolios → Manage source portfolios**. An unavailable-source warning appears above this section when applicable. Add an owned non-linked portfolio or remove a source; at least one source must remain. Removing a source leaves its transactions and labels in the original and removes them from the linked view. The linked portfolio's monthly limits are unchanged.
6. To remove the link entirely, delete the linked portfolio. A source portfolio cannot be deleted while a link refers to it.

When transactions from different sources have similar data, a warning appears in Overview, Portfolio and Transactions. Select **Review transactions** to compare every group and its source accounts; use **Load more** when needed. The comparison uses date, type, asset, ISIN, quantities, prices, amounts, fees and taxes, with rounded amounts and without requiring the same account; a missing tax is compared as zero. A match does not prove a duplicate: different accounts may have legitimate matching transactions, and other overlaps may go undetected.

For a transaction you know is legitimate, select **Confirm legitimate** in **Pending groups**. It is marked as confirmed by you and is no longer pending, without changing records or totals. The confirmation remains even if its details change, until you choose **Undo confirmation** in the **Confirmed** tab. If another unconfirmed transaction appears in the same group, it can trigger a new warning; the confirmed transactions retain their status. When no groups remain pending, open **Review confirmations**. Pending groups load progressively; in **Confirmed**, search by name, source, date or amount and browse pages of up to 20 transactions.

To resolve a duplicate, compare the details and choose **Edit** or **Delete from source** on the appropriate transaction. Deleting permanently removes it from its source portfolio and requires confirmation. The same dialog warns when a cash balance or position adjustment covers the transaction: those records are retained and are not recalculated automatically. Review actions are disabled while deletion is processed; afterwards the list updates without closing the dialog, even if no groups remain. You can close the dialog while waiting without cancelling the deletion. These actions are unavailable without edit access. Records are never deleted or excluded automatically; overlap detection does not check cash balances or position adjustments.

Confirmations are private to your user and linked portfolio. An encrypted Drive copy created or synchronized after confirming retains them when restored on another device; an older copy retains its earlier state. Update every device before synchronizing: older versions cannot understand the new confirmation format.

**Preferences → Data & backups** does not show **Delete this portfolio’s data** for a linked portfolio. Removing the link does not erase its source records.

Cash balances and position adjustments are read-only in a linked portfolio; change them in their source portfolio.

## Combine two portfolios

1. Select two nonempty portfolios you own and choose the result's working currency.
2. Review whether they represent independent accounts or the same complete real account.
3. Review the preview and warnings before confirmation.
4. Create the combined portfolio and check its totals.

The result is a **new private snapshot**. Originals are unchanged. Changing an original later does **not** update the combination, and importing into the combination does not update an original.

Use same-account mode only when the sources really describe the same complete account. Contradictions or partial overlap need review, not forced merging.

## Add another source without another portfolio

Select a combined portfolio, then use **Preferences → Portfolios → Add portfolio to this combination**. Review the incoming source before confirming. The destination keeps its identity and settings; the source stays unchanged.

If the destination is shared, its existing members can see added financial records. Repeated sources and ambiguous overlaps may be blocked.

## Keep future figures coherent

- Import and reconcile against the correct original origin; reuse its provider/account reference.
- Account cash closes, holdings adjustments and cost conventions remain independent.
- Review transfers between your own accounts; do not treat them as new income or consumption.
- Combining keeps the personal-finance exceptions of both sources; extending preserves the destination's exceptions. Label economic classes belong to your user and apply to every portfolio.
- Avoid editing sources or the destination during review/confirmation.

> If a warning says data was saved but opening or preference saving failed, reload and inspect the destination. **Do not repeat the combination/addition.**

**Related:** [Imports](Imports) · [Personal finances](Personal-finances) · [Backups](Privacy-and-backups)

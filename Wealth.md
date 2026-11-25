# Net worth

[Home](Home) · **English** · [Español](Patrimonio)

## Find your balance sheet

The **Overview** tab shows a compact **Net worth on record** card. Choose **View full balance sheet** or open the **Net worth** tab to review and edit its entries.

The figure is the active portfolio plus the external assets you record, minus the outstanding debts you record. If you have not added external balances, it shows only the active portfolio. It is a dated EUR snapshot, not investment performance or a complete household balance sheet; external valuations may be from different dates.

Read the notes alongside the balance and history for valuation dates, estimates and the limits of each figure.

## Add assets and debts

1. In **Net worth**, choose **Add an external asset** for property, savings, a pension, a vehicle or another asset that is not already represented in the active portfolio.
2. In the dialog, enter its current EUR value and the date that value applies to, then save. Use **Edit** on the entry when you have a more recent valuation.
3. Choose **Add an external liability** and enter the amount still owed in its dialog, using its current value date. For a mortgage, use the lender's current outstanding principal, not the original loan or the sum of past instalments. Brújula does not derive the remaining debt from recorded payments.

The dialog leaves the balance sheet in place. Choose **Cancel**, close it, or press Escape to return; if you changed the form, confirm whether to discard the unsaved changes.

If mortgage instalments are already recorded in the portfolio, they affect its cash balance. The debt entry should still be the current amount owed: amortized principal is reflected by a lower balance, not entered again as an asset. Planned future instalments affect the cash outlook in **Personal finances**; they do not automatically reduce the debt or project future net worth.

## Understand the portfolio value

The active portfolio uses calculated cash and available market prices. A position without a usable quote may use known invested cost, which is not market value. Check quote dates in **Portfolio**. If cash is ambiguous, position sales are unresolved or a value cannot be calculated safely, the total is unavailable rather than a guessed zero. Without a confirmed cash close, cash may start from an estimated EUR 0 plus recorded movements.

If the active portfolio is linked, its source records are already included; do not add or sum those balances separately. Overlapping records between linked sources are not deduplicated.

## Track net worth over time

1. In **Net worth**, choose **Record today's snapshot** when you want to save the current balance. Brújula keeps at most one snapshot per date; replacing today's snapshot requires confirmation.
2. Review the chart and latest dated snapshot to compare net worth, the active portfolio, external assets and outstanding debts. Hover over or keyboard-focus a chart point to inspect its date and recorded net worth. Choose **Earlier snapshots** to review all older entries in a dialog. The history starts with your first saved snapshot; Brújula does not reconstruct earlier values.
3. Use **Export wealth history and cash plan** to include the snapshots in your private JSON copy.

Snapshots are saved only in this browser. They record the calculated portfolio value and its cash/investment components, plus the external asset and debt totals and their oldest entered valuation dates. The history identifies estimated opening cash, positions valued at known cost rather than market prices, missing market prices and older quote dates where applicable. If positions have neither a usable market value nor known cost, a complete portfolio snapshot is unavailable.

The change between snapshots is an absolute change in recorded net worth, not investment performance: contributions, withdrawals, edited external balances, price changes and differences in valuation dates can all affect it. No pre-existing history is inferred. Older JSON exports remain importable, but contain no snapshots; importing one replaces the current snapshot history with an empty history.

## Plan financial goals

1. In **Net worth**, choose **Add a financial goal**. Enter a name, target amount, monthly contribution, contribution day and target date. Choose **Manual** to update the saved balance yourself, or **Follow labels** to calculate it from labeled movements.
2. Review the progress card. It shows the amount still needed, the monthly contribution required to reach the target, and the result of your entered plan. Edit the goal whenever its balance, contribution or dates change; delete it when it is no longer needed.

In manual mode, enter the saved balance and its date. In automatic mode, choose one or more labels and enter the opening balance and date. Only movements with **all** the goal's labels match; each movement supports up to five labels. Brújula adds matching cash movements leaving the active portfolio and subtracts those entering it, provided their dates are after the opening date. Each movement is counted once per goal. It uses recorded net EUR amounts: fees, taxes, commissions, “Other” and free receipts are not counted. It does not verify that money reached a savings account; review the related movements. If an eligible movement also contributes to another automatic goal, both goals show a warning: do not count the same savings twice. If tagged inflows exceed the opening balance, the displayed balance is floored at zero with a warning to review the inputs. Switching from automatic to manual copies the current calculated balance as today's manual balance.

After updating from an earlier version, review automatic goals with multiple labels: previously any one label matched, so their calculated balances and progress may change. The update does not modify saved labels or transactions. Update every device used to view these goals: older versions continue to use the previous rule.

Create or edit a goal in its focused dialog. The page stays in place while the dialog is open; scroll inside the dialog if needed. Cancel, Close or Escape returns to the balance sheet; if you changed the form, Brújula asks before discarding those changes.

The scenario counts monthly contributions on the selected day, starting with the next available date and ending on or before the target date. In shorter months, the contribution falls on the last day of the month. The required monthly amount divides what remains by those dates and rounds up to the nearest cent. The projected amount uses only the saved balance and those contributions; it assumes no interest, investment growth, inflation or tax and is not a forecast or investment advice. If the date has passed or no contribution date remains, update the goal rather than treating the result as a prediction.

Goal balances are entered separately and are not linked to portfolio balances or added to net worth. Do not count the same savings in both places when interpreting the figures.

### Relate movements to a goal

1. Assign personal labels to relevant transactions in **Transactions**. In the goal form, search for existing labels and select suggestions or enter a full label and choose **Add**; remove a selected label using its chip. Related movements must have all selected labels. In manual mode they are context only; in automatic mode they determine the calculated balance.
2. Choose **View movements** on the goal to review matching transactions in a dialog without expanding the card. The list shows recorded amounts, including movements outside the calculation period; load more when needed. Close the dialog or press Escape to return to the goal.
3. Edit the goal to change or remove its labels. If a label is renamed, merged or deleted, select the appropriate current label yourself; missing labels are identified on the goal.

The association uses each label's name. If a label is deleted and later recreated with the same name, it matches again. Labels and assignments are private to you, including in shared portfolios. Review the matches: linked portfolios may contain overlapping records, and a tagged amount does not prove available savings. If any selected label or portfolio data is unavailable, the automatic balance is unavailable rather than falling back to a partial result or the opening balance.

## Set a target portfolio allocation

1. Open **Summary → Market** and expand **Target allocation**, which is collapsed by default. Enter a target percentage for each asset class. The percentages must total 100%; leave them all at zero until you are ready to set a plan.
2. Expand **Classify open positions** and assign each holding a class yourself. Brújula does not infer a fund's or security's underlying exposure. Choose **Save target allocation** to store the targets and classifications for this user and portfolio.
3. Review the current weight, target and difference in percentage points for each class. Current weights are normalized over classified positions with a compatible market close already loaded, not over the entire portfolio. The coverage indicator shows how much of the priced value is included.

Cash and holdings without a compatible loaded close are excluded; their market value is not estimated. Close dates can differ, and the comparison uses your display currency. It does not request market data, place trades, recommend a change or represent a complete valuation. Classifications remain saved if a holding temporarily has no compatible close.

## Keep a private copy

External assets, debts, snapshots, financial goals and their tracking modes, target allocations and planned cash items are private to your user and active portfolio. They are stored locally and included in the optional encrypted Google Drive snapshot when that copy is synchronized. Use **Export private wealth, goals, allocation and cash plan** for a separate JSON copy or before moving data manually; importing it replaces these private records, not transactions, labels or portfolio balances. Older wealth exports remain importable but contain no goals or target allocation, so importing one replaces those current records with empty lists and an unconfigured allocation. Older goals with a label remain in manual mode. Keep both copies secure.

Existing single-label goals migrate automatically. The new wealth format cannot be read by older versions of Brújula; update every device before restoring or syncing a copy containing it.

**Related:** [Personal finances](Personal-finances) · [Portfolios](Portfolios) · [Privacy and backups](Privacy-and-backups)

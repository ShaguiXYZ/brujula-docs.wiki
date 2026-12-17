# Importing records

[Home](Home) · **English** · [Español](Importaciones)

## Before you begin

Keep the original export and make a backup before a substantial import. Use a format supported by the importer offered in your version; a file extension alone does not guarantee compatibility.

## Import with a reliable identity

1. Select the destination portfolio.
2. Open the import action and choose your export.
3. In the preview, check the highlighted **destination portfolio**, provider and a stable account reference.
4. In a combined portfolio, select the correct original account origin.
5. Review dates, amounts, cash direction, duplicates and rejected rows.
6. Optionally enter expected cash and review its amount convention, as explained below.
7. Save only after the preview agrees with the source, then review the import result.

Use the **same origin, provider and account reference** when reimporting the same account. Another real account needs its own identity.

The app does not currently offer automatic undo by file. If you import a statement into the wrong portfolio, review its transactions and any cash reconciliation before correcting them manually; do not delete unrelated existing records.

If an asset name or transaction description exceeds 200 characters, Brújula shortens it and adds a stable fingerprint to distinguish long names. If a source identifier is missing, it generates one to recognize that transaction on reimport, including after an edit. The ending is not saved, so keep the original statement. The import report counts adjusted processed rows, including skipped matches, and shows up to 20 positions among rows read; these are not necessarily file row numbers. Overlong ISINs and source identifiers are rejected, not truncated.

In **Messages**, open the report and select **Edit adjusted transactions** to review each saved transaction that can be linked to an adjusted row. The link opens its editor; deleted or unlinked transactions require a manual statement review.

If an import fails unexpectedly, check **Messages → Application errors** and select **Copy diagnostic**. The report includes the stage, recognized provider, version and runtime mode, but not the file name, original messages, traces, identities or financial data. You can add reproduction steps without personal data. If saving failed, check your transactions before retrying.

> Brújula does not ask for broker credentials or connect unofficially to your bank to complete missing records.

## Assign a new bank movement type

A new label in a recognized export does not require waiting for a provider update. In **Movement meanings**, unrecognized types appear first, with their row count and an example from your file.

1. Compare the bank's label, description and signed amount with the original statement.
2. Choose **Import as**: buy, sell, free receipt, dividend, income, withdrawal, fee or other. Choose **Exclude these rows** only when intentional.
3. Check the updated interpreted preview and totals before importing. A movement classified this way participates in the same portfolio calculations as any other transaction of that type.

Automatic types stay discreet; **Review all types** lets you inspect or change them too. Long lists are paginated without losing your choices. Universal import keeps its existing type selector in **Give them meaning**.

With **Remember settings and type meanings on this browser** enabled (the default), a completed import saves explicit choices for **your user, destination portfolio and provider in this browser**. This includes new labels configured in universal import. Reopening an export restores these meanings; you can change them before importing. Clear a dedicated provider's choice to restore its automatic rule, or leave an unknown label unassigned to exclude it. Explicit choices in named universal formats take precedence over portfolio type defaults.

Equivalences do not supply missing units, amounts or dates, bypass the provider's source-format validation, or rewrite existing transactions. Cash-only exports still lack the units required for a purchase or sale. A changed meaning conflicting with an already saved operation must pass the existing identity review. Brújula JSON backups retain their validated transaction types and are not reclassified.

Under **Adjust column mapping**, each field is marked required for the format, optional or dependent on the movement. Purchases and sales need an asset, units and an amount or price; dividends need an asset and amount, and free receipts need an asset and units. A provider may obtain some values from other columns or supply a cash description. Its original format checks still apply.

Free receipts add units at zero cost and do not change cash. Their amount, fees and taxes are not applied to cost or cash, even if some details are retained on the movement. The review warns about this treatment; check the original statement before importing any charges separately to avoid omissions or duplicates. The app does not infer the tax treatment of a corporate action.

If a row lacks valid data, open **Data needing review** in the summary to see the movement type, missing information and related columns. A row can appear under more than one reason, so do not add these counts together. Correct the file or mapping and check the updated preview. Invalid rows are not imported. Universal import displays reasons by row in its review.

Only valid rows continue; an unknown type left unassigned is excluded without blocking compatible rows. No unknown label is silently guessed to be “Other”. Meanings are private device/browser preferences, not shared with portfolio collaborators, synced to other devices or included in portfolio backups. If preferences cannot be read, manual import remains available without overwriting unread rules. If saving meanings fails after transactions are saved, the result says so: review the types next time rather than repeating an already completed import.

## Reuse a portfolio's import configuration

The same remembering option saves column associations (including an optional comment column), source-account nickname, account origin and gross/net convention. Universal imports also retain date/number interpretation, currency-column selection, worksheet/header position and an optional balance-cell reference—not its amount.

On the next matching file, **Remembered configuration applied** identifies the account. Check the preview and edit any field normally. Automatic reuse requires exactly matching headers and a single compatible account/sheet with an available account origin. New movement labels do not change the header structure: configure them in the type review without rebuilding the other settings.

- If several accounts or sheets match, choose their configuration under **Reuse and privacy options**, or explicitly select **Configure this account manually**. No account is chosen for you.
- If headers change or a saved origin is unavailable, no configuration is applied. Review the fields manually; a completed import can remember the new structure separately.
- Unchecking the remembering option prevents saving updates for this import. It does not delete earlier settings. To remove an applied profile, open **Reuse and privacy options → Forget this configuration and reset fields** and confirm once. This resets the fields and turns remembering off for that import. Transactions and separately remembered type meanings stay unchanged.
- A new account or structure does not overwrite another account's configuration. Up to 20 configurations are kept per portfolio/provider. They remain private to your user in this browser, without device sync or inclusion in portfolio backups.

Balances, imported rows, duplicate/conflict approvals, identical-occurrence permissions and currency-review confirmation are never saved in these automatic profiles. Review currency on every universal import and reread any balance cell. A fresh balance detected by the bank reader remains available for review; it is not the previous import's balance. Named universal formats remain separate and continue to work across portfolios.

## Guided import · your own CSV or Excel

When no dedicated provider recognizes a file, Brújula opens **Universal import**. Existing bank importers and Brújula backups keep their own workflow. File preparation shows the work in progress and what follows; it does not invent a completion percentage.

For introductory rows, Brújula suggests a likely header and detects the CSV separator from the first records, even if the title uses a different separator. Check the suggested header and select the sheet and row yourself if necessary. If columns are not separated correctly, check the CSV and save it again with a consistent separator. This does not confirm the currency or transaction interpretation.

1. **Connect columns.** Check the suggested date, operation type, asset/description and amount. Expand **Investment details** for units, unit price, ISIN/ticker and fees. Native `.xlsx` dates are recognized from 1900/1904 serial cells, typed ISO date cells and numeric formula results; existing ISO, DD/MM/YYYY and MM/DD/YYYY imports remain unchanged. Formula errors are rejected as invalid values rather than converted into a transaction. Use **Sheet and header row** when an Excel workbook contains several sheets or introductory text. Enter the actual Excel row number, including blank rows: a header on row 9 is **9**, not its position among non-empty rows. CSV uses the original line where each record starts, including quoted multiline records. Review issues use the same source references. **Example CSV** downloads a small fictional starting template: replace its rows, do not import the examples as your own history.
2. **Give them meaning.** Choose the exact date and decimal formats, then assign each operation type. Unknown values are not silently imported as “Other”; choose a meaning or explicitly exclude them. Cash-only files can use a signed amount or separate positive income/outgoing columns. Those modes create income/withdrawals, not security purchases or sales. Select a currency column when present and confirm the interpretation. EUR and USD are supported; other currencies are rejected. USD amounts are converted to the EUR calculation base using each transaction's dated rate while retaining the original amount, currency, rate and date. If a reliable rate is unavailable, no partly converted transactions are saved.
3. **Review & import.** Compare the interpreted sample with the original. Check valid/excluded counts, identity matches, the destination, account origin and a stable source-account nickname. The review highlights suspicious identities when an existing identifier or fingerprint conflicts with different financial data. Invalid or ineligible rows are always excluded and are shown as a warning, not as a checkbox permission. At final confirmation, suspicious rows are omitted only after your approval and the safe remainder continues; existing records are never replaced from this review. Optional cash reconciliation remains under its own expandable heading. The report records the reviewed count.

**Back** preserves the format within the open assistant. Returning through interpretation requires reviewing safety confirmations and reading a cell-derived balance again. Closing requires confirmation and discards this session's choices, not the original file or saved formats. A browser reload does not restore the open file. If a save was interrupted, review transactions before retrying.

### Read an optional balance cell

For a universal `.xlsx` import, open **Cash reconciliation · optional** in the final step. Enter a reference such as **C5** in **Balance cell in this sheet**, then choose **Read balance cell**. The reference belongs to the selected worksheet and uses the original Excel coordinates, including cells above the headers. The source sheet, cell and amount in the detected file currency appear beside the populated **Expected cash after import** field. You can edit or clear that field. The target is in the file currency; reading a cell does not save transactions or create a cash close.

Check that this is the **current cash total of the selected account origin in the file currency**, including existing transactions, not the file's movement total or a historical running balance. A provider/account nickname does not create an independent cash account. Normal reconciliation validation and confirmation still apply before any adjustment; see the reconciliation section below.

In a configured universal import, invalid movements and footer totals are excluded automatically and can be reviewed by original row number and reason. The single final confirmation lists up to 30 exclusions (with a count of any remaining ones), the expected cash, the calculated close preview and any closes being replaced. Only valid movements are imported: **matching the balance does not recover excluded movements or guarantee a complete history**. Leave expected cash blank to import without reconciliation. Other dedicated importers retain their exclusion safeguards.

Text uses the number format chosen in step 2. Zero and negative balances are supported, with up to two decimal places. Blank cells, currency-labelled unsupported text, invalid references, and formulas without a saved result are rejected visibly. Formulas are never calculated; even a cached result can be outdated, so verify it against the original. Numeric cells do not establish their currency: review the currency column and rate before confirming. Changing the sheet, interpretation or destination account origin clears a cell-derived target. Manual entry remains available for CSV and all other import flows. Saved formats remember the cell reference, **never its balance**: read and check the new file's cell each time. Reading it preserves any exclusion or identical-occurrence approvals already given for that file.

### Review identical movements

When valid rows have identical movement details, review their additional-occurrence count. By default they remain duplicates. Select **These are separate movements: keep every occurrence in this file** only when they represent distinct real movements. This choice applies to the current import and is not saved with a format.

With that choice, complete-file reimports using the same account origin retain occurrence identities and add no extra copies. The first occurrence remains compatible with older imports; importing a complete confirmed file can recover its previously omitted extra occurrences. These counters are not bank IDs: partial or overlapping exports can still hide a different identical payment. Keep the original, prefer complete exports, and do not alter dates or amounts to evade duplicate checks.

### Reuse a format next time

In the final step, review the account and optional cash settings, expand **Keep this format for next time**, name it and choose **Save format**. The saved format includes the header structure and position, column associations, date/number conventions, operation-type rules, EUR choice, source-account nickname, balance-cell reference and gross/net convention. Saving captures the fields as currently entered; you do not need to read a balance first. It never saves transaction rows, a cash amount, destination portfolio/account origin or permission to exclude rows or retain identical occurrences.

- A later file with exactly the same headers, order and header position automatically receives the configuration when exactly one saved format and sheet match. A visible notice names the applied format; review the new file before importing.
- New formats store original header-row numbers. Existing formats keep their previous non-empty-row interpretation for compatibility and show the actual source row when matched.
- If several formats or sheets match, Brújula does not guess. Choose the sheet and a saved format in the first step. Changed headers can also require manual adjustments.
- Automatic and manually selected formats restore the same available defaults. Check them against the new file, especially EUR, the account nickname and gross/net convention. Older formats remain usable; save the format again to add the new settings.
- Excluded rows are never imported or selected for import. Identical occurrences still require a separate choice for each file. Reading a balance or another review redraw retains that choice; returning through interpretation, changing the source sheet/header or applying another format requires a fresh review.
- Formats belong to your user in this browser only: they are not synced to another device or included in portfolio backups. Save up to 20; saving the same name replaces that format. **Remove saved formats** clears this user's formats from this browser after confirmation.
- Column names, source type labels and the account nickname are part of the configuration. Use a neutral nickname, not banking or personal details, and do not put personal data in format names or type rules.

**Supported scope:** UTF-8 CSV with comma, semicolon or tab separators, and `.xlsx` workbooks; up to 20 MB, 50,000 non-empty rows and 128 columns per sheet, subject to Excel decompression safety limits. Generic legacy `.xls` files must first be saved as `.xlsx` or UTF-8 CSV. Excel serial dates support the 1900/1904 calendars. Formulas are not executed; verify any cached values in the source workbook.

Bank importers first check their format's header; their specific limits and validation apply after recognition. Unrecognized `.xlsx` workbooks continue through universal import and its own limits.

Universal import accepts EUR and USD amounts. Purchases/sales need units and an amount, or units and a unit price from which to calculate the amount. This assistant maps the listed fields, not arbitrary broker-specific taxes, corporate actions or source IDs. Confirm identical occurrences only after reviewing their meaning; partial-file identity ambiguity remains. It is not a promise to interpret every spreadsheet automatically.

## ING account statements · binary XLS

Choose ING's original `.xls` export; renaming another format does not convert it. Brújula recognizes a single transaction sheet after its introductory rows, with **F. VALOR, CATEGORÍA, SUBCATEGORÍA, DESCRIPCIÓN, COMENTARIO, IMPORTE (€) and SALDO (€)**. Explicit EUR units are also accepted. Files are limited to 20 MB, 50,000 physical rows and 32 columns; invalid rows, other currencies and multiple sheets are rejected.

- **Value date, not operation date.** Keep F. VALOR and IMPORTE mapped to their original columns. Preview displays date, description, amount and running balance.
- **Cash movements only.** Positive amounts become income; negative amounts become withdrawals. Payments are not security purchases. Amounts default to net EUR.
- **Your classifications stay yours.** Descriptions become names, subject to the limit above; bank categories and comments do not create labels or automatic rules.
- **No invented closing balance.** Row balances support matching, not a document-level cash declaration. Expected cash starts blank; enter it only when you can verify the selected origin's current total, following the shared reconciliation below.
- **Reimport consistently.** Matches use date, normalized description, signed amount, balance and occurrence count. Changing a bank category or comment does not create another movement. Identical rows are retained separately; incomplete or overlapping exports may still skip a distinct occurrence. Reuse the same account nickname and prefer the complete statement.

The free XLS reader runs locally and is downloaded only when a binary XLS is opened. No bank credentials or file upload are required for parsing. Saving uses your existing local portfolio. The import form links to the reader's license.

## Banco Santander account statements · XLSX

Choose the original `.xlsx` account export; renaming another file does not convert it. Brújula searches the first worksheet for one header row containing **Fecha operación, Fecha valor, Concepto, Importe, Saldo and Divisa**, including after introductory rows. The export must have one worksheet, no more than 50,000 physical rows or 32 columns, and must stay within the 20 MB file limit.

- **EUR cash only.** Currency must be EUR. Positive amounts become income and negative amounts withdrawals; this does not create security purchases or sales.
- **Euro-formatted values.** Amount and balance cells may include a trailing `€` symbol.
- **Operation date.** This dates the movement; value date is also retained for reimport matching.
- **A row balance is not a portfolio close.** It is used to identify rows; expected cash stays blank until you verify and enter it.
- **No transaction ID.** Matches use both dates, concept, signed amount, balance, currency and occurrence count. Reuse the same account nickname and prefer the complete statement: a partial overlapping export may skip a distinct occurrence.

The file is processed locally in your browser. The concept is retained as the transaction name; use the shared cash-reconciliation guidance below.

## BBVA account statements · XLSX

Choose the original `.xlsx` report. Brújula recognizes the **Informe BBVA** layout after its title and report-date rows, including its two **Divisa** columns. It requires one worksheet, no more than 50,000 physical rows or 32 columns, and a file no larger than 20 MB.

- **Cash movements in EUR only.** Both currency columns must be EUR. Positive amounts become income; negative amounts become withdrawals. These are not security purchases or sales.
- **Operation date.** **Fecha** dates the movement. **Fecha valor** is retained to identify reimports.
- **Descriptions and notes.** **Concepto** is the transaction name. **Movimiento** and **Observaciones** are saved as its note.
- **Running balance is not a closing balance.** **Disponible** helps identify reimports; it does not prefill expected cash or create a portfolio balance.
- **No transaction ID.** Matches use both dates, concept, movement, signed amount, available balance and currency. Identical rows are kept separately by occurrence count. Reuse the same account nickname and prefer the complete report.

The report is processed locally in your browser. Expected cash stays blank until you verify and enter the current total for the selected account origin.

## Duplicates and incomplete files

Reimports use available identities and conservative matching. Exports without stable transaction identifiers can be ambiguous, especially when they overlap only partly. Prefer the complete original statement and follow duplicate warnings rather than changing the account reference to bypass them.

Matching is scoped to the portfolio, account origin, provider and account reference; it does not identify the same operation across different sources. Every provider receives the same preflight: a matching identity with conflicting financial data is marked **suspicious**, shown for review, and omitted after explicit confirmation while the safe remainder imports. Existing records are never replaced and the action appears in **Messages**. Notes are not part of the comparison; saved notes are retained. The older EUR record shape without currency metadata remains compatible with the new EUR evidence when all canonical financial fields agree. USD evidence or a genuine amount/rate difference is never treated as the old record. Correct the source rows and retry only the affected movements.

For ING, Openbank, Santander and BBVA, a row with the same date, description, type and amount as a saved transaction in the same account, but a different source fingerprint, is presented for review before saving. For example, Santander or BBVA may amend an exported operation's value date or running balance. Select only rows you want to import; the others are skipped without changing existing transactions or labels. Exact identity matches are still skipped automatically: a partial statement can hide a genuinely separate operation. If there are more than 500 possible matches, split the statement for review. If you skip any, expected-cash reconciliation cannot run for that import; review the statement or leave the target empty. Additional identical bank rows also require checking that they represent real movements before continuing.

## Reconcile expected cash · optional

The same cash section is available for every provider and backup import.

![Optional expected cash and gross or net amount controls in the import form, using a fictional EUR 70 target](https://raw.githubusercontent.com/ShaguiXYZ/brujula-docs/main/assets/import-cash-en.png)

*The common import form. This example uses synthetic data; entering a target does not certify the document's historical balance.*

1. **Check the scope.** Enter current cash in the file currency for the selected account origin, including transactions already saved in that currency through today. Without separate origins, this is the portfolio's cash in that currency. The provider/account nickname identifies imports; it does not create a separate cash ledger.
2. **Enter or review the target.** A supported document-level EUR balance prefills the field, for example an Openbank header balance. Without it, or for another currency, the field stays blank. Check its date and coverage, then correct or clear it. A row's running balance is not used. Blank skips reconciliation; **zero is a valid target**.
3. **Choose gross or net amounts.** Gross deducts fees and taxes separately; net assumes they are already included. This also affects purchase costs and reported results. Follow the document's convention, not a guess.
4. **Review and confirm.** Brújula lists active closes on or after the earliest imported date in this origin and currency. In a configured universal import, the same confirmation includes accepted exclusions and the calculated close preview, without counting existing identities twice. Any position-balance overlap warning is included in that confirmation too. Continuing voids those reviewed closes and saves the calculated replacement; cancelling makes no financial changes. Other origins, other currency pockets and earlier closes are preserved.

### Why the closing amount can differ from your target

The closing date is the **earliest imported day in that account/currency**, including duplicate rows. The close includes that whole day and earlier activity; only later saved, deduplicated nominal flows in the same currency through today are added.

**Calculated close = expected cash − later cash flows.**

For example, with a EUR 69.10 target and a later EUR 30.90 withdrawal, the earliest-day close is EUR 100.00. Adding that later withdrawal reaches EUR 69.10 without counting first-day activity twice.

For USD cash, the target and later flows stay in USD even when their exchange rates differ. Only the calculated close is converted to EUR bookkeeping at its closing date; its original USD amount is retained. A nonzero foreign close requires reliable dated FX; a known zero does not. Final verification compares nominal cash in the selected currency, not historical EUR totals. Files containing several currencies cannot use this single optional target: import without reconciliation and confirm each cash denomination separately.

This works in an existing portfolio too. It is a calculated reconciliation, not a bank-certified historical balance. Configured universal imports allow explicitly accepted exclusions with the warning above; other importers still block invalid or skipped rows. Unknown later cash flows, invalid or future imported dates and unsafe closing replacements still prevent reconciliation. The close is recalculated from saved, deduplicated transactions and final cash is checked against the target. Do not edit the account during review and saving.

## If cash verification fails

Transactions may already have been saved even if the cash close failed, or a lost response may leave its status uncertain. Read the warning, reload cash and inspect the balance log before continuing. Reimporting the same file with the same identity skips duplicates and asks for a fresh reconciliation confirmation. Do not delete valid transactions or change the account reference to retry.

## Enter a purchase or sale manually

In the full **Add transaction** form, enter the date, account origin when available, units and price per unit in EUR. Leave **Total amount** empty: for a purchase or sale using a gross account convention, a sparkle button proposes units × price, rounded to cents. Focus or hover over it to read the calculation, then activate it to fill the draft.

The amount excludes fees and taxes; check it against the statement and record applicable charges separately. No proposal is offered for other transaction types or an account using a net convention at that date. Entered amounts are never replaced. Suggestions are local calculations, not AI estimates or quotes, and applying one does not save the transaction. Historical editing retains manual amount entry.

## After importing

Check transaction counts and account activity. When you provided expected cash, look for **Expected cash verified**: the saved, deduplicated history must reach the target to the cent. Review the calculated close and any voided records in the cash log. Apply private labels and retain the import report. If the origin already has an active closing and the history already reaches your expected cash, Brújula creates no new closing and voids none; the report says the cash already matched. A correction does not justify deleting unrelated original records.

In **Transactions**, confirmed new records show **New** for seven days after import. Their rows respond to pointer and keyboard focus like other transactions. Use the × beside a record's mark to remove it earlier; the transaction and its labels remain unchanged. Marks are private to your user and portfolio, survive reloads and stay in this browser: they are not synced or included in backups. Duplicates, repairs and legacy source claims are not marked. For linked portfolios, check the portfolio where the import took place.

Choose **Import status → New only** next to the label filter to find marked records. This combines with search and date, type, asset and label filters: adjust the period if an import contains older transactions.

On narrow screens, the filters and bulk labelling tools stack vertically.


## Browse history by date

For lists of at least 12 transactions with distinct dates, **Transactions** shows a fine line on the right without narrowing the records. Its height follows the visible list without covering the header. Temporal references are spaced to suit the available height.

1. **Move the pointer close to the line itself**. References appear along a translucent wave, with a tooltip for the date under the cursor. They fade as you move away: they neither change the records nor block buttons or explanations underneath.
2. **Click or drag on the line** with a mouse or finger to navigate. Newest dates are at the top. The wave's days, months or years are informative, not buttons.
3. **Choose a precise date** using the calendar icon that appears at the lower end of the line when activated, then select **Go**. Only transactions matching your active filters are considered. If that day has no entries, the closest available date is shown; ties prefer the newer date.
4. **Keep reading** downwards using normal scrolling or **Load more**. After a distant jump, **View newer transactions** returns to the preceding block. The counter identifies the portion of the result currently displayed.

You can also focus the indicator and use arrow keys, **Home** and **End**. Jumps show blocks of 40 transactions without rendering the entire preceding history. They do not add filters or change selections or amounts, and respect your device's reduced-motion preference. Navigator distances represent positions among dates with entries, not empty calendar days.

**Related:** [Portfolios and origins](Portfolios) · [Labels](Labels) · [Help](Help)

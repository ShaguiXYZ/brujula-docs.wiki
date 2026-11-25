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

If an import fails unexpectedly, check **Messages → Application errors** and select **Copy diagnostic**. The report includes the stage, recognized provider, version and runtime mode, but not the file name, original messages, traces, identities or financial data. You can add reproduction steps without personal data. If saving failed, check your transactions before retrying: a hosted import may have been partly saved.

> Brújula does not ask for broker credentials or connect unofficially to your bank to complete missing records.

## ING account statements · binary XLS

Choose ING's original `.xls` export; renaming another format does not convert it. Brújula recognizes a single transaction sheet after its introductory rows, with **F. VALOR, CATEGORÍA, SUBCATEGORÍA, DESCRIPCIÓN, COMENTARIO, IMPORTE (€) and SALDO (€)**. Explicit EUR units are also accepted. Files are limited to 20 MB, 50,000 physical rows and 32 columns; invalid rows, other currencies and multiple sheets are rejected.

- **Value date, not operation date.** Keep F. VALOR and IMPORTE mapped to their original columns. Preview displays date, description, amount and running balance.
- **Cash movements only.** Positive amounts become income; negative amounts become withdrawals. Payments are not security purchases. Amounts default to net EUR.
- **Your classifications stay yours.** Descriptions become names, subject to the limit above; bank categories and comments do not create labels or automatic rules.
- **No invented closing balance.** Row balances support matching, not a document-level cash declaration. Expected cash starts blank; enter it only when you can verify the selected origin's current total, following the shared reconciliation below.
- **Reimport consistently.** Matches use date, normalized description, signed amount, balance and occurrence count. Changing a bank category or comment does not create another movement. Identical rows are retained separately; incomplete or overlapping exports may still skip a distinct occurrence. Reuse the same account nickname and prefer the complete statement.

The free XLS reader runs locally and is downloaded only when a binary XLS is opened. No bank credentials or file upload are required for parsing. Saving uses your existing local or hosted portfolio. The import form links to the reader's license.

## Banco Santander account statements · XLSX

Choose the original `.xlsx` account export; renaming another file does not convert it. Brújula searches the first worksheet for one header row containing **Fecha operación, Fecha valor, Concepto, Importe, Saldo and Divisa**, including after introductory rows. The export must have one worksheet, no more than 50,000 physical rows or 32 columns, and must stay within the 20 MB file limit.

- **EUR cash only.** Currency must be EUR. Positive amounts become income and negative amounts withdrawals; this does not create security purchases or sales.
- **Euro-formatted values.** Amount and balance cells may include a trailing `€` symbol.
- **Operation date.** This dates the movement; value date is also retained for reimport matching.
- **A row balance is not a portfolio close.** It is used to identify rows; expected cash stays blank until you verify and enter it.
- **No transaction ID.** Matches use both dates, concept, signed amount, balance, currency and occurrence count. Reuse the same account nickname and prefer the complete statement: a partial overlapping export may skip a distinct occurrence.

The file is processed locally in your browser. The concept is retained as the transaction name; use the shared cash-reconciliation guidance below.

## Duplicates and incomplete files

Reimports use available identities and conservative matching. Exports without stable transaction identifiers can be ambiguous, especially when they overlap only partly. Prefer the complete original statement and follow duplicate warnings rather than changing the account reference to bypass them.

Matching is scoped to the portfolio, account origin, provider and account reference; it does not identify the same operation across different sources. On browser storage, a matching identity with conflicting data stops the import rather than replacing the saved record. Review the original and saved transactions before retrying.

For ING and Openbank, a row with the same date, description, type and amount as a saved transaction in the same account, but a different source fingerprint, is presented for review before saving. Select only rows you want to import; the others are skipped without changing existing transactions or labels. Exact identity matches are still skipped automatically: a partial statement can hide a genuinely separate operation. If there are more than 500 possible matches, split the statement for review. If you skip any, expected-cash reconciliation cannot run for that import; review the statement or leave the target empty.

## Reconcile expected cash · optional

The same cash section is available for every provider and backup import.

![Optional expected cash and gross or net amount controls in the import form, using a fictional EUR 70 target](https://raw.githubusercontent.com/ShaguiXYZ/brujula-docs/main/assets/import-cash-en.png)

*The common import form. This example uses synthetic data; entering a target does not certify the document's historical balance.*

1. **Check the scope.** Enter the current cash of the entire selected account origin, including transactions already saved through today. Without separate origins, this is the whole portfolio. The provider/account nickname identifies imports; it does not create a separate cash ledger.
2. **Enter or review the target.** A supported document-level EUR balance prefills the field, for example an Openbank header balance. Without it, or for another currency, the field stays blank. Check its date and coverage, then correct or clear it. A row's running balance is not used. Blank skips reconciliation; **zero is a valid target**.
3. **Choose gross or net amounts.** Gross deducts fees and taxes separately; net assumes they are already included. This also affects purchase costs and reported results. Follow the document's convention, not a guess.
4. **Review and confirm.** Brújula lists active closes on or after the earliest imported date in this origin. Continuing voids those reviewed closes and saves the calculated replacement; cancelling makes no financial changes. Other origins and earlier closes are preserved.

### Why the closing amount can differ from your target

The closing date is the **earliest imported day**, including duplicate rows. The close includes that whole day and earlier activity; only later saved, deduplicated flows through today are added.

**Calculated close = expected cash − later cash flows.**

For example, with a EUR 69.10 target and a later EUR 30.90 withdrawal, the earliest-day close is EUR 100.00. Adding that later withdrawal reaches EUR 69.10 without counting first-day activity twice.

This works in an existing portfolio too. It is a calculated reconciliation, not a bank-certified historical balance. Invalid or skipped rows and unknown later cash flows prevent reconciliation rather than silently producing a plausible total. Do not edit the account during review and saving.

## If cash verification fails

Transactions may already have been saved even if the cash close failed, or a lost response may leave its status uncertain. Read the warning, reload cash and inspect the balance log before continuing. Reimporting the same file with the same identity skips duplicates and asks for a fresh reconciliation confirmation. Do not delete valid transactions or change the account reference to retry.

## After importing

Check transaction counts and account activity. When you provided expected cash, look for **Expected cash verified**: the saved, deduplicated history must reach the target to the cent. Review the calculated close and any voided records in the cash log. Apply private labels and retain the import report. If the origin already has an active closing and the history already reaches your expected cash, Brújula creates no new closing and voids none; the report says the cash already matched. A correction does not justify deleting unrelated original records.

In **Transactions**, confirmed new records show **New** for seven days after import. Their rows respond to pointer and keyboard focus like other transactions. Use the × beside a record's mark to remove it earlier; the transaction and its labels remain unchanged. Marks are private to your user and portfolio, survive reloads and stay in this browser: they are not synced or included in backups. Duplicates, repairs and legacy source claims are not marked. For linked portfolios, check the portfolio where the import took place.

Choose **Import status → New only** next to the label filter to find marked records. This combines with search and date, type, asset and label filters: adjust the period if an import contains older transactions.

On narrow screens, the filters and bulk labelling tools stack vertically.

If a hosted import fails after some batches were saved, confirmed batches are marked; an uncertain response may have saved transactions without a mark. If saving marks fails, Brújula warns separately and the imported transactions remain saved. Check the portfolio before retrying.

**Related:** [Portfolios and origins](Portfolios) · [Labels](Labels) · [Help](Help)

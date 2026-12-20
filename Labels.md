# Labels and automatic rules

[Home](Home) · **English** · [Español](Etiquetas)

## Organise your classifications

> **Next version:** this workspace is not deployed yet.

Open **Transactions → Organise your classifications** for connected access to labels and rules, Personal finances, investments and the performance cash-flow review. Each section retains its purpose: an asset class describes a holding, not the purpose of a transaction.
1. Expand **Related tools** and use **Manage labels** to assign economic classes, or **Automatic rules** to prepare labels for future movements. Rules are created and saved separately.
2. Label movements in the list. Their class helps the personal analysis and may suggest a performance treatment.
3. Under **Review incoming and outgoing cash**, filter the movements and choose **Prepare matching proposals**. It includes all pages matching those filters, without replacing saved treatments or existing drafts.
4. Check the draft and choose **Review and save classifications**. One confirmation summarises performance treatments; it does not save labels or rules or change transactions. Return to the classification workspace from Personal finances or Labels.

Performance treatments belong to the active portfolio; a label's economic class is shared across your portfolios. An own transfer can be external to one portfolio and internal to another. Review missing data and conflicts: proposals do not invent an answer.

### Ask for help with one movement

> **Next version:** this local suggestion is not deployed yet.

Open a movement's label editor, expand **Classification help** and choose **Suggest labels**. With the assistant authorized and Gemini Nano prepared, Brújula sends only that movement's description and type and up to 50 existing labels to the local model; it does not use a cloud model for this action. The model may suggest nothing or be wrong, and its explanation is not proof of the transaction's purpose. Check the original record when necessary.

Choose a suggestion to add it to the draft, then review and save the labels explicitly. Cancelling leaves the movement unchanged. This action does not learn from corrections, create rules or reconcile loans.

### Review similar transactions

In the label editor for a movement in the original portfolio, select existing labels and expand **Review similar transactions**. Choose **Save review rule**: this does not change the movement's labels. Save newly created labels first.

The private rule matches the name, type and complete origin; name matching ignores case, accents and repeated spaces. In **Preferences → Labels → Automation**, choose **View matches** to inspect them and **Apply to existing** to add labels with confirmation. You can also edit or delete the rule. A generic description does not prove its purpose: check the original record. Review rules belong to that portfolio and never label imports automatically; they are unavailable in linked portfolios.

Review rules are retained in encrypted Drive snapshots, but not in portfolio or label-settings JSON files. Sync before changing devices.

## Two tasks, two spaces

| Catalog | Automation |
| --- | --- |
| Create, find, rename or delete your vocabulary. | Review portfolio rules or define automation for future transactions. |

Open **Preferences → Labels**. The catalog has search and twenty-result pages; Automation has ten-result pages, filters by movement name or asset, and searches names, labels and ISINs.

> **Next version:** these catalog maintenance improvements are not deployed yet. Your installation may still show the previous catalog.

When you change pages, Brújula returns to the start of the results, below the fixed header.

In **Catalog**, search or filter by economic class, unused labels, labels without a class, or labels linked to rules/assets. Sort by name, transaction count or portfolio count. Each compact row shows its usage and lets you change its economic class directly. Classes apply across your portfolios; **Exclude from planner?** and **Group its monthly payments?** apply only to the active portfolio.

Expand **Usage / planner** for the per-portfolio breakdown and planner switches. For an accessible portfolio, choose **View transactions** to open its filtered transaction list. Annotations retained for portfolios you can no longer access appear only as an aggregate; their portfolio names are not shown.

Select labels on the current page or across pages to apply a class and/or planner settings together. A class change shows one combined impact confirmation and can be undone. Planner changes can also be undone, and remain scoped to the active portfolio. These bulk actions are reversible settings only; deletion and merging remain individual operations.

The information buttons next to **Exclude from planner?** and **Group its monthly payments?** explain the effect before you change a switch. Open them with a mouse or keyboard. Exclusion affects only the planner; grouping keeps every transaction in calculations while presenting one monthly total or historical average.

In **Automation**, search by movement name, asset name, ISIN or label. Separate terms with commas to show matches for any term; a single term works as before.

Use the **Catalog** and **Automation** tabs to switch between the two spaces. With a tab focused, the arrow keys, Home and End also change the selection.

Counts describe your assignments, not everyone else's, and include retained annotations for portfolios you can no longer access.

## Create a rule

1. First create the labels you need in **Catalog**, entering each name without the display prefix `#`.
2. In **Automation**, choose **New rule**. The rule is prepared in a dialog organised in tabs.
3. In **Match**, choose review for the current portfolio or automation for all your portfolios. Then choose movement name or asset and provide its identity. Asset links are always automatic.
4. In **Labels**, choose suggestions or enter full names separated by commas, then choose **Add** to include them. You can add up to five existing labels and remove them individually. If a name does not exist, is duplicated or exceeds the limit, correct the text: none of that entry is added. Before saving or previewing, add or clear any pending text.
5. If needed, narrow the rule in **Conditions** and check it against sample cases in **Tests**.
6. Use **Preview** to simulate the result on the active portfolio's loaded data, then choose **Create rule**.

If a label is missing, close the dialog, create it in Catalog and open **New rule** again. Closing with unsaved changes asks for a single confirmation before discarding them.

### Use a rule as a template

> **Next version:** this action is not deployed yet.

Choose **Use as template** on a name rule to open a new draft with its matching mode, text, labels, builder terms and additional conditions. Adjust what you need, check **Preview**, then choose **Create rule**. The original rule is never modified, and opening or cancelling the draft does not save or apply anything. The new rule has its own identity, even when you keep the same pattern. A paused template creates a paused rule; choose **Resume** separately when it is ready. Draft test cases and previous preview results are not copied.

Creating a label does not change existing assignments. In a linked portfolio, returning to Transactions retains labels from its source portfolios without reloading the page. Renaming or deleting a label updates assignments according to the confirmed action.

Exact matching ignores case, accents and repeated spaces. Other modes ignore case but distinguish accents. Under **Advanced regular expression**, use JavaScript patterns without `/.../` delimiters: `dividend|interest` means **OR** and `^(?=.*dividend)(?=.*interest)` means **AND**. Without `^` or `$`, a pattern can match within the name. Simple modes are stored in the existing regular-expression format without changing previous rules.

### Work in the advanced editor

> **Next version:** this editor is not deployed yet. Your installation may still show the previous text field.

**Exact name** keeps a simple field. **Contains**, **Starts with**, **Ends with** and **Advanced regular expression** show an editor with undo/redo, a character count and live syntax feedback. Asset links keep their simple fields.

- In the three literal modes, punctuation such as `(A)+` remains literal text. **Effective pattern** reveals the escaped pattern Brújula will use; changing the interface does not change matching or existing rules.
- In regular-expression mode, colours distinguish syntax, matching brackets are highlighted, and typing an opening parenthesis, bracket or brace can insert its closing partner. Escaped opening brackets and literal brackets inside character classes are not automatically paired.
- Choose **Suggestions** or press **Ctrl+Space**. Regular-expression mode offers syntax with brief explanations; literal modes offer up to twenty matching names from the active portfolio's loaded transactions. Choose with arrows and Enter, or click. **Escape** closes the list; **Tab** leaves the editor.
- Use one line, up to 200 characters. The effective stored pattern, including literal escaping and anchors, must also fit 200 characters.

Valid syntax does **not** certify correct matches or good performance. Keep patterns simple and use **Preview** before saving. The editor loads on demand; if it cannot load, an explicit warning restores the text field. Offline use of the installed web app requires the editor to have been cached previously.

### Build a rule without writing regex

Use the visual constructor to combine literal terms:

- **Any**: at least one of these terms must appear.
- **All**: every term must appear.
- **None**: none of these terms may appear.

The groups work together. For example, any of `supermarket` or `grocery`, all of `card`, and none of `refund` selects card purchases at those merchants while excluding refunds. Punctuation is literal, case is ignored and accents remain significant. The generated expression must still fit 200 characters.

Optional conditions refine the name match by movement type, source account, inclusive dates or inclusive amount bounds. All configured conditions must pass. Leaving types or accounts unselected adds no restriction. Accounts belong to a specific provider and ledger, not just an account nickname. Amount means the **absolute recorded gross cash effect**, including fees and taxes, not unit price; movements with an unknown cash direction do not pass an amount condition. Dates use the transaction day, not the import date.

Amount bounds keep the portfolio currency in which the rule was created. Editing retains that denomination. A USD 100 threshold stays USD 100 when the rule is used in a EUR portfolio; a transaction in another currency converts at its date for matching. Missing FX is reported in preview and prevents the affected application. Rules without amount bounds do not depend on currency. Rules assign labels only: they do not change amounts or trade investments.

In **Additional conditions**, open **Select types** to check the types to include and **Select accounts** to search and check one or more accounts. Selections remain visible when each selector is closed. Within each group, any selected option can match, but all configured groups and the name match must be satisfied. To include all types or accounts again, uncheck every option in that group. Explicitly selecting all current accounts does not automatically include accounts added later.

### Test before applying

Add positive examples that should match and negative examples that should not: up to ten cases, with names of up to 60 characters and example texts of up to 200 characters. The case name only identifies the result; the sample text is what gets evaluated. Run the tests explicitly and compare the actual results with your expectations. Highlighting identifies the actual matched substring; a lookahead-only expression may match without consuming any characters. This is a draft testing workspace, not a saved per-rule test suite.

These examples check the **name expression only**. They deliberately ignore pause and transaction conditions; use transaction **Preview** to check the complete rule with real loaded data.

Brújula runs matching in a disposable background worker. Requests are cancelled after 2.5 seconds by default, rather than allowing a pathological expression to freeze the interface. A timeout or unavailable worker produces an explicit error and no partial evaluation; simplify the expression or narrow the data and retry. This protection also covers automatic application and history planning, not just the editor.

Before relying on rules offline in the installed web app, run an evaluation while online so its matching worker can be cached. An uncached worker cannot run offline; reconnect and retry. Loading the editor alone does not ensure the matching worker is cached.

### Create, explain or correct a rule with AI

Prepare Gemini Nano in a compatible browser and authorize AI in **Preferences → Assistant**. The editor remains usable without AI.

1. Select a non-exact movement-name mode and expand **Create or review the rule with AI**.
2. Describe what should match, ask for a correction, or request an explanation of the current rule. You can include examples in the instruction.
3. Choose **Suggest rule**. Compare the original with the proposed **mode**, **text** and explanation; the model may recommend a simpler literal mode instead of a regular expression.
4. Review the model's positive and negative examples. Choose **Run tests** to let Brújula calculate the real matches. The model's expected results are suggestions, not evidence that the rule works; a failed example can reveal a wrong pattern or a wrong expectation.
5. Choose **Use in draft** only if appropriate. This replaces the draft's text and match mode, not its labels. Then review **Preview** and save separately.

Only your instruction (up to 600 characters) and the current text and mode reach the local model. No transactions, catalog or external sources are supplied to this action. Output is checked for its structure, supported mode, length and syntax; its meaning, accuracy and performance are not verified. Nothing is saved, matched against transactions or applied automatically. Cancel, edit the request or rule, or revoke permission to invalidate a pending proposal. Generation may take several minutes.

The preview shows matches, potential changes, labels exceeding the five-label limit and possible class conflicts. Manual exceptions may resolve those conflicts. It displays up to five names, does not change transactions and uses loaded data, which may change. Name rules only change history through **Apply to existing**; asset links apply only to new transactions. For a link, choose an identity loaded in the active portfolio or enter one manually. A link without an ISIN matches only transactions without an ISIN and with the same name; when an ISIN exists, it is matched by ISIN.

When searching loaded assets, wait for the list to update before choosing; previous results cannot be selected while it updates.

Each preview example identifies its current labels, additions, omissions, overlapping saved rules and possible class conflict. Previewing a paused draft explains what would happen if it were resumed; it does not resume or apply it.

Suggestions show up to twenty matches and exclude selected labels. Type to narrow the full catalog, use arrows and Enter to select, or Escape to close. The popup closes after selection so Save remains reachable.

With Gemini Nano prepared in a compatible browser, authorize AI in **Preferences → Assistant**; this shared permission also enables chat. Without a linked Google account it remains for your user in this browser until you revoke it; see [Market and assistant](Market-and-assistant) for account authorization and its synchronization limits. Expand **Suggest labels with AI** for an optional local suggestion and enter a rule or asset name. The model sees only that name and the first 50 available, unselected catalog labels; it can suggest up to three. Select a proposal to add it to the draft and review the resulting preview before saving. Suggestions may be incorrect, do not create labels or save rules, and do not change transactions. No external source is contacted; cancellation or revocation stops Brújula's request and generation may take several minutes.

### Retry automatic labels after a failure

If automatic labeling fails after adding or importing transactions, confirmed batches remain saved. Choose **Retry automatic labels** in the affected portfolio. The retry checks current transactions, saved labels and rules, adding only missing matches; removed transactions are skipped. Changed rules may produce different matches.

The pending transaction identifiers stay on this device, separately for each user and portfolio; they are not included in Drive backups or JSON exports. Reloading does not retry automatically. Restoring a Drive copy clears the pending list. If the browser cannot save it, the warning says it may be lost on reload. A browser interruption before a failure is recorded may also leave no retry notice.

## Label existing transactions with a rule

> **Next version:** viewing transactions matching a rule is not deployed yet.

Choose **View matches**, below a name rule's criteria, to inspect matching transactions without changing labels. This read-only action is separate from **Apply to existing**: matches include transactions already labelled, not just those awaiting changes.

Brújula clears previous transaction filters, searches the active portfolio's full history and checks the name together with every configured type, account, amount and date condition. On desktop and phone, **Rule matches** shows the copied pattern and a summary of these conditions. It keeps the rule as it was when opened: open it again after editing. A paused rule shows potential matches without resuming it. You can narrow the results with the transaction filters or use **×** in the rule summary to remove that condition set.

In the rule list, select **Apply to existing** next to a name rule. Brújula shows how many transactions match and how many are missing labels, and asks for confirmation. It adds only missing labels and keeps existing ones. If a transaction already has five labels, extras are skipped and reported. In a linked portfolio, automatic rules save labels in the source portfolios. If interrupted, apply the rule again: already labelled transactions are not changed twice. Asset links are not included.

Choose **Pause** to stop a name rule without deleting its expression, conditions or labels. Existing assignments remain unchanged. Choose **Resume** to use it again for future automatic matching; this does not relabel history.

### Undo the last manual application

> **Next version:** persistent undo is not deployed yet.

Choose **Undo last application** and review the single confirmation. Brújula remembers the last manual application for your account and active portfolio, even after reloading. Starting another application replaces that undo point, including if the new attempt stops early.

Undo restores the exact previous labels only where no later assignment change occurred. It skips subsequent edits, including removing and re-adding the same labels or renaming/deleting a label, missing transactions and unavailable sources. Existing labels are never discarded to force an undo. In linked portfolios, the count refers to source assignments: one displayed transaction can represent several.

Review the restored, skipped and remaining counts. If work remains, choose undo again to process the next batch; failures leave confirmed batches saved. Each batch handles up to 10,000 assignments. Once undo begins, a stale application retry cannot reapply that run.

Undo history is private operational data, not a portable backup. Portfolio/settings imports do not transfer it; restoring a browser Drive copy clears the local undo point.

## Move labels and rules between installations

In **Preferences → Labels → Catalog**, choose **Export settings** to download a versioned JSON file, or **Import settings** to select one. Imports accept Brújula label-settings files up to 20 MB and ask for confirmation before saving.

The file contains your private catalog, automatic name rules and asset links. Asset links can include asset names and ISINs, so keep the file safe. It does **not** contain private portfolio review rules, economic classes, assignments or transactions. To transfer classes, assignments and portfolio data, use a compatible portfolio backup instead.

Import merges into the current user's existing settings: new labels, rules and asset links are added, while existing identities are kept. Rules with a stable ID use that ID, so two distinct rules can share an expression; older rules retain their normalized-name identity. Asset links use their asset key. The operation does not relabel transaction history.

Keep all participating installations updated before transferring rules with pause, constructor or transaction conditions. These settings are preserved by compatible exports and backups; older clients may reject the additional fields.

## Assign labels to existing transactions

In **Transactions**, use **+ Label** and select an existing label. Search one or more labels by separating terms with commas; matches for any term remain available to select. To create a missing label, search for its name without a comma and choose **Create and assign**; the new label and assignment are saved together when you select **Save labels**. Cancel discards the unsaved label. Unchecking removes an assignment, not the catalog entry. Each transaction can have up to five labels.

In the transactions list, use row checkboxes or **Select filtered** in the selection bar to select up to **10,000 transactions**. The bar shows the selected count; choose **Label selection** to edit labels or **Clear selection** to deselect. Selection includes matching transactions even if their rows have not yet been displayed. If the limit is exceeded, narrow the filters; the app does not silently select only part of the result.

Selecting transactions does not reorder the table. In the label editor, labels assigned to all or some of the selection appear first, with catalog order within each group. A checked box means all selected transactions have the label; a dash means only some do. Unchecking removes the label only where it is assigned. Checking an unassigned label applies it to every selected transaction, so one save can add and remove different labels. **Save + link** also applies labels newly selected in this edit to future transactions for the asset.

Asset-breakdown cards allow larger sets, with confirmation when the batch size is exceeded. Browser/PWA storage saves up to 10,000 assignments in one atomic batch. Automatic labelling, restoring backup assignments and importing the catalog use the same batch size. Multiple batches are not a single atomic operation: if one fails, review progress and retry the remaining work.

## Filter transactions by labels

> **Next version:** regular-expression search is not deployed yet.

In **Transactions**, choose **Regular expression** beside the search field and enter a JavaScript pattern without `/.../` delimiters. It ignores case and checks the asset name, ISIN, translated type, provider, account, note and each label separately; anchors such as `^` and `$` apply to each field. For example, `^salary` matches a field beginning with “salary”. Empty search text applies no search filter. Invalid patterns, unavailable labels or a worker timeout show an explicit message instead of a partial result. Simplify a slow pattern and try again. The search runs locally in the same disposable worker described above.

In **Transactions**, type in **Filter by labels** and choose a suggestion with the mouse or with the arrow keys and Enter. You can also type several existing names separated by commas and choose **Add** or press Enter. Suggestions come from labels used in the active portfolio. The list and **Period analysis** include only transactions with all selected labels, once per transaction. To see transactions without labels, select **Unlabelled**: it replaces the selected labels, and choosing a label turns it off. Selected labels appear in **Active filters**: remove individual filters with **×**, or choose **Clear labels** on the right of that row to keep your other filters unchanged.

The navigation count shows transactions matching the active search and filters, including the selected period. It is separate from the count of checked rows used for bulk actions.

Open **Filters** beside the transaction search to choose movement types and dates. Under **Period**, choose **Year to date** for 1 January through today, or choose an interval up to 5 years. Month-based intervals include the current calendar month. Preset periods advance with the calendar; you can also select **All history** or edit the dates for a fixed custom range.

To download matching transactions, choose **Excel** beside the transaction count. Select the order and columns, and optionally include a summary, then choose **Download Excel**. The `.xlsx` includes all matching rows, including those not yet displayed. Period, label, search, type and other active filters apply; checked rows do not limit the export. The optional summary groups absolute recorded amounts by type and label; a transaction with multiple labels appears under each one, so label totals overlap. It is not cash flow or return. Wait for searches and labels to load first. The workbook is prepared in the background on your device; large exports can still take time. It is not a restorable backup; use the JSON backup for restoration. Keep the downloaded file private.

In **Period analysis**, expand **View monthly activity and breakdowns** to sort assets by transaction count (the default) or name. Under **View label breakdown**, sort by volume, absolute net flow, transaction count or name. These controls change the order, not the filters or amounts. In each card, the bar shows the share of incoming (green) and outgoing (orange) cash within that label; compare sizes between labels using the amounts or the volume sort.

## Give each label an economic class

In **Catalog**, use the row's **Class** selector to choose consumption, income, investment, investment income, own transfer, debt principal, investment tax or **No class**. The change is saved on selection and requires confirmation if transactions are assigned. It affects all your portfolios; manual exceptions take precedence. Personal finances uses it for personal analysis and spending limits; cash direction still comes from each transaction. An unclassified outgoing payment can also count towards a label limit.

Give a class to labels that describe a purpose (*groceries*, *salary*) and leave descriptive labels (*holiday*, *shared*) without one. If a transaction has labels with different classes, it is in conflict and does not count until you resolve it under **Personal finances → Exceptions**. See [Personal finances](Personal-finances).

Renaming a label keeps its class; when merging, the destination's class takes precedence if present, otherwise the source class is retained. Deleting a label removes its class. Classes are private to your user and are not part of the labels-and-rules transfer file; Brújula JSON version 12 backups include them.

The [cash-flow review](Market-and-assistant#how-the-classifications-connect) also uses these classes to propose performance treatments, respecting personal-finance exceptions and showing conflicts. This is not an automatic conversion: a salary suggests an external contribution, not an investment gain, and an own transfer needs the active portfolio's context. Changing a class never rewrites saved treatments.

## Rename and delete safely

Renaming/deleting in Catalog affects your assignments across portfolios, even when search is filtered. Choose **Merge** and select a destination to combine labels; renaming to an existing label is not an implicit merge. Before either merging or deleting, review the confirmation's transaction and portfolio counts, affected rules and asset links, current budgets, current/future plan references, and resulting class. A rule or link left without labels is deleted. Existing destination classes and limits take precedence on merge; past budget history is retained. Deleting a label does not delete transactions.

Labels are private and the vocabulary is reusable across your portfolios. If a batch partially succeeds, saved changes remain and **Retry remaining changes** continues the unfinished work.

**Related:** [Imports](Imports) · [Privacy](Privacy-and-backups)

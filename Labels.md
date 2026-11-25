# Labels and automatic rules

[Home](Home) · **English** · [Español](Etiquetas)

## Two tasks, two spaces

| Catalog | Automation |
| --- | --- |
| Create, find, rename or delete your vocabulary. | Define name rules or asset links for future transactions. |

Open **Preferences → Labels**. Both lists have search and ten-result pages. Automation also filters by movement name or asset and searches names, labels and ISINs.

In **Catalog**, type part of a label to search or select a suggestion. You can also filter by economic class. Each card shows the label's class and transaction and portfolio counts beneath its name, alongside contextual planner settings. Choose **Edit** to change its name or class, or delete it.

The information buttons next to **Exclude from planner?** and **Group its monthly payments?** explain the effect before you change the switch. Open them with a mouse or keyboard. Exclusion affects only the planner; grouping keeps every transaction in calculations while presenting one monthly total or historical average.

In **Automation**, search by movement name, asset name, ISIN or label. Separate terms with commas to show matches for any term; a single term works as before.

Use the **Catalog** and **Automation** tabs to switch between the two spaces. With a tab focused, the arrow keys, Home and End also change the selection.

Counts describe your assignments, not everyone else's, and include retained annotations for portfolios you can no longer access.

## Create a rule without losing your draft

1. Create a label in **Catalog**, entering its name without the display prefix `#`.
2. Open **Automation → Create or configure a rule**.
3. Choose movement name or asset; provide its identity. For a name, choose exact, contains, starts with, ends with or advanced regular expression.
4. Add up to five existing labels using suggestions or by entering the full name and choosing **Add**. Remove them individually if needed.
5. Use **Preview** to simulate the result on the active portfolio's loaded data, then save the rule.

You can switch to Catalog to create a missing label and return: the rule draft stays intact and the new label is immediately available.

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

### Create, explain or correct a rule with AI

Prepare Gemini Nano in a compatible browser and authorize AI in **Preferences → Assistant**. The editor remains usable without AI.

1. Select a non-exact movement-name mode and expand **Create or review the rule with AI**.
2. Describe what should match, ask for a correction, or request an explanation of the current rule. You can include examples in the instruction.
3. Choose **Suggest rule**. Review the proposed **mode**, **text** and explanation; the model may recommend a simpler literal mode instead of a regular expression.
4. Choose **Use in draft** only if appropriate. This replaces the draft's text and match mode, not its labels. Then review **Preview** and save separately.

Only your instruction (up to 600 characters) and the current text and mode reach the local model. No transactions, catalog or external sources are supplied to this action. Output is checked for its structure, supported mode, length and syntax; its meaning, accuracy and performance are not verified. Nothing is saved, matched against transactions or applied automatically. Cancel, edit the request or rule, or revoke permission to invalidate a pending proposal. Generation may take several minutes.

The preview shows matches, potential changes, labels exceeding the five-label limit and possible class conflicts. Manual exceptions may resolve those conflicts. It displays up to five names, does not change transactions and uses loaded data, which may change. Name rules only change history through **Apply to existing**; asset links apply only to new transactions. For a link, choose an identity loaded in the active portfolio or enter one manually. A link without an ISIN matches only transactions without an ISIN and with the same name; when an ISIN exists, it is matched by ISIN.

Suggestions show up to twenty matches and exclude selected labels. Type to narrow the full catalog, use arrows and Enter to select, or Escape to close. The popup closes after selection so Save remains reachable.

With Gemini Nano prepared in a compatible browser, authorize AI in **Preferences → Assistant**; this shared permission also enables chat. Without a linked Google account it resets on portfolio change or reload; see [Market and assistant](Market-and-assistant) for account authorization and its synchronization limits. Expand **Suggest labels with AI** for an optional local suggestion and enter a rule or asset name. The model sees only that name and the first 50 available, unselected catalog labels; it can suggest up to three. Select a proposal to add it to the draft and review the resulting preview before saving. Suggestions may be incorrect, do not create labels or save rules, and do not change transactions. No external source is contacted; cancellation or revocation stops Brújula's request and generation may take several minutes.

## Label existing transactions with a rule

In the rule list, select **Apply to existing** next to a movement-name rule. Brújula finds matching transactions in the active portfolio, shows how many match and how many are missing any of the rule's labels, and asks for confirmation. It only adds missing labels: existing labels are kept. If a transaction already has five labels, the extra labels are skipped and reported. In a linked portfolio, labels are saved in the source portfolios. If the operation is interrupted, apply the rule again: transactions already labelled are not changed twice. Asset links are not included in this action.

## Move labels and rules between installations

In **Preferences → Labels → Catalog**, choose **Export settings** to download a versioned JSON file, or **Import settings** to select one. Imports accept Brújula label-settings files up to 20 MB and ask for confirmation before saving.

The file contains your private catalog, automatic name rules and asset links. Asset links can include asset names and ISINs, so keep the file safe. It does **not** contain economic classes, transaction label assignments, transactions or other financial records. To transfer classes, assignments and portfolio data, use a compatible portfolio backup instead.

Import merges into the current user's existing settings: new labels, rules and asset links are added, while an existing label, normalized rule name or asset key is kept when there is a duplicate. The operation does not relabel transaction history.

## Assign labels to existing transactions

In **Transactions**, use **+ Label** and select an existing label. Search one or more labels by separating terms with commas; matches for any term remain available to select. To create a missing label, search for its name without a comma and choose **Create and assign**; the new label and assignment are saved together when you select **Save labels**. Cancel discards the unsaved label. Unchecking removes an assignment, not the catalog entry. Each transaction can have up to five labels.

In the transactions list, use row checkboxes or **Select filtered** in the selection bar to select up to **10,000 transactions locally** or **200 in the hosted web app**. The bar shows the selected count; choose **Label selection** to edit labels or **Clear selection** to deselect. Selection includes matching transactions even if their rows have not yet been displayed. If the limit is exceeded, narrow the filters; the app does not silently select only part of the result.

Selecting transactions does not reorder the table. In the label editor, labels assigned to all or some of the selection appear first, with catalog order within each group. A checked box means all selected transactions have the label; a dash means only some do. Unchecking removes the label only where it is assigned. Checking an unassigned label applies it to every selected transaction, so one save can add and remove different labels. **Save + link** also applies labels newly selected in this edit to future transactions for the asset.

Asset-breakdown cards allow larger sets, with confirmation when the batch size is exceeded. Locally, up to 10,000 assignments are saved in one SQLite transaction per batch; hosted batches remain at 200. Automatic labelling, restoring backup assignments and importing the catalog use the same batch sizes. Multiple batches are not a single atomic operation: if one fails, review progress and retry the remaining work.

## Filter transactions by labels

In **Transactions**, use **Filter by labels** to add one or more labels. The list and **Period analysis** include only transactions with all selected labels, once per transaction. To see transactions without labels, choose **Unlabelled**: it replaces the selected labels, and choosing a label turns it off. Selected labels appear only in **Active filters**: remove individual filters with **×**, or choose **Clear labels** on the right of that row to keep your other filters unchanged.

The navigation count shows transactions matching the active search and filters, including the selected period. It is separate from the count of checked rows used for bulk actions.

Open **Filters** beside the transaction search to choose movement types and dates. Under **Period**, choose **Year to date** for 1 January through today, or choose an interval up to 5 years. Month-based intervals include the current calendar month. Preset periods advance with the calendar; you can also select **All history** or edit the dates for a fixed custom range.

In **Period analysis**, expand **View monthly activity and breakdowns** to sort assets by transaction count (the default) or name. Under **View label breakdown**, sort by volume, absolute net flow, transaction count or name. These controls change the order, not the filters or amounts.

## Give each label an economic class

In **Catalog**, choose **Edit** and select an **Economic class**: consumption, income, investment, investment income, own transfer or **No class**. The change is saved on selection and requires confirmation if transactions are assigned. It affects all your portfolios; manual exceptions take precedence. Personal finances uses it for the personal analysis and spending limits; cash direction still comes from each transaction. An unclassified outgoing payment can also count towards a label limit.

Give a class to labels that describe a purpose (*groceries*, *salary*) and leave descriptive labels (*holiday*, *shared*) without one. If a transaction has labels with different classes, it is in conflict and does not count until you resolve it under **Personal finances → Exceptions**. See [Personal finances](Personal-finances).

Renaming a label keeps its class; when merging, the destination's class takes precedence if present, otherwise the source class is retained. Deleting a label removes its class. Classes are private to your user and are not part of the labels-and-rules transfer file; Brújula JSON version 12 backups include them.

## Rename and delete safely

Renaming/deleting in Catalog affects your assignments across portfolios, even when search is filtered. The confirmation shows affected transactions, rules and links and the resulting class. Current and future limits may also change; their count is unavailable, and past history is retained. A rule or link left without labels is deleted. Deleting a label does not delete transactions. Renaming to an existing label merges without duplicate assignments.

Labels are private per user, including shared portfolios; the vocabulary is reusable across your portfolios. If a batch partially succeeds, saved changes remain and **Retry remaining changes** continues the unfinished work.

**Related:** [Imports](Imports) · [Privacy](Privacy-and-backups)

# Labels and automatic rules

[Home](Home) · **English** · [Español](Etiquetas)

## Two tasks, two spaces

| Catalog | Automation |
| --- | --- |
| Create, find, rename or delete your vocabulary. | Define name rules or asset links for future transactions. |

Open **Preferences → Labels**. Both lists have search and ten-result pages. Automation also filters by movement name or asset and searches names, labels and ISINs.

In **Catalog**, type part of a label to see suggestions and choose one with the arrow keys and Enter, or click it. The list filters to the chosen label; you can also keep typing to search.

In **Automation**, search by movement name, asset name, ISIN or label. Separate terms with commas to show matches for any term; a single term works as before.

Use the **Catalog** and **Automation** tabs to switch between the two spaces. With a tab focused, the arrow keys, Home and End also change the selection.

![Catalog tab with fictional labels and separate creation and search controls](https://raw.githubusercontent.com/ShaguiXYZ/brujula-docs/main/assets/labels-catalog-en.png)

*Demonstration catalog. Counts describe your assignments, not everyone else's.*

## Create a rule without losing your draft

1. Create a label in **Catalog**, entering its name without the display prefix `#`.
2. Open **Automation → Create or configure a rule**.
3. Choose movement name or asset; provide its matching identity.
4. Select up to five existing labels, then save.

You can switch to Catalog to create a missing label and return: the rule draft stays intact and the new label is immediately available.

![Automatic-rule editor showing an exact-name rule with a fictional label](https://raw.githubusercontent.com/ShaguiXYZ/brujula-docs/main/assets/labels-automation-en.png)

*Rules label new transactions automatically. They change existing history only when you choose Apply to existing.*

For movement-name rules, select **Interpret as a regular expression** to use case-insensitive JavaScript patterns without `/.../` delimiters. Use `dividend|interest` for **OR** (either term) or `^(?=.*dividend)(?=.*interest)` for **AND** (both terms, in any order). Without `^` or `$`, a pattern can match within the name.

Suggestions show up to twenty matches and exclude selected labels. Type to narrow the full catalog, use arrows and Enter to select, or Escape to close. The popup closes after selection so Save remains reachable.

## Label existing transactions with a rule

In the rule list, select **Apply to existing** next to a movement-name rule. Brújula finds matching transactions in the active portfolio, shows how many match and how many are missing any of the rule's labels, and asks for confirmation. It only adds missing labels: existing labels are kept. If a transaction already has five labels, the extra labels are skipped and reported. In a linked portfolio, labels are saved in the source portfolios. If the operation is interrupted, apply the rule again: transactions already labelled are not changed twice. Asset links are not included in this action.

## Move labels and rules between installations

In **Preferences → Labels → Catalog**, choose **Export settings** to download a versioned JSON file, or **Import settings** to select one. Imports accept Brújula label-settings files up to 20 MB and ask for confirmation before saving.

The file contains your private catalog, automatic name rules and asset links. Asset links can include asset names and ISINs, so keep the file safe. It does **not** contain transaction label assignments, transactions or other financial records. To transfer assignments and portfolio data, use the portfolio backup instead.

Import merges into the current user's existing settings: new labels, rules and asset links are added, while an existing label, normalized rule name or asset key is kept when there is a duplicate. The operation does not relabel transaction history.

## Assign labels to existing transactions

In **Transactions**, use **+ Label** and select an existing label. Search one or more labels by separating terms with commas; matches for any term remain available to select. To create a missing label, search for its name without a comma and choose **Create and assign**; the new label and assignment are saved together when you select **Save labels**. Cancel discards the unsaved label. Unchecking removes an assignment, not the catalog entry. Each transaction can have up to five labels.

Use row checkboxes or **Select filtered** to select up to **10,000 transactions locally** or **200 in the hosted web app**. Selection includes matching transactions even if their rows have not yet been displayed. If the limit is exceeded, narrow the filters; the app does not silently select only part of the result.

Selected transactions appear first in the filtered list; deselecting one restores its original position. In the label editor, labels assigned to every selected transaction appear first, followed by partially assigned labels and then unassigned labels. A checked box means all selected transactions have the label; a dash means only some do. Unchecking removes the label only where it is assigned. Checking an unassigned label applies it to every selected transaction, so one save can add and remove different labels. **Save + link** also applies labels newly selected in this edit to future transactions for the asset.

Asset-breakdown cards allow larger sets, with confirmation when the batch size is exceeded. Locally, up to 10,000 assignments are saved in one SQLite transaction per batch; hosted batches remain at 200. Automatic labelling, restoring backup assignments and importing the catalog use the same batch sizes. Multiple batches are not a single atomic operation: if one fails, review progress and retry the remaining work.

## Filter transactions by labels

In **Transactions**, use **Filter by labels** to add one or more labels. The list and **Period analysis** include transactions matching any selected label, once per transaction. Add **Unlabelled** to include transactions without labels. Selected labels appear only in **Active filters**: remove individual filters with **×**, or choose **Clear labels** on the right of that row to keep your other filters unchanged.

The navigation count shows transactions matching the active search and filters, including the selected period. It is separate from the count of checked rows used for bulk actions.

Under **Filters → Period**, choose **Year to date** for 1 January through today, or choose an interval up to 5 years. Month-based intervals include the current calendar month. Preset periods advance with the calendar; you can also select **All history** or edit the dates for a fixed custom range.

In **Period analysis**, expand **View monthly activity and breakdowns** to sort assets by transaction count (the default) or name. Under **View label breakdown**, sort by volume, absolute net flow, transaction count or name. These controls change the order, not the filters or amounts.

## Give each label an economic class

In **Catalog**, each label has an **Economic class** selector: consumption, income, investment, investment income, own transfer or **No class**. The change is saved immediately and applies to every transaction with that label, in all your portfolios. Personal finances uses it for the personal analysis and spending limits; cash direction still comes from each transaction.

Give a class to labels that describe a purpose (*groceries*, *salary*) and leave descriptive labels (*holiday*, *shared*) without one. If a transaction has labels with different classes, it is in conflict and does not count until you resolve it under **Personal finances → Exceptions**. See [Personal finances](Personal-finances).

Renaming a label keeps its class; merging into an existing label keeps the destination's class; deleting a label removes its class. Classes are private to your user and are not part of the labels-and-rules transfer file; Brújula JSON version 12 backups include them.

## Rename and delete safely

Renaming/deleting in Catalog affects your assignments across portfolios, even when search is filtered. Confirm the scope shown on screen. Deleting a label does not delete transactions. Renaming to an existing label merges without duplicate assignments.

Labels are private per user, including shared portfolios; the vocabulary is reusable across your portfolios. If a batch partially succeeds, saved changes remain and **Retry remaining changes** continues the unfinished work.

**Related:** [Imports](Imports) · [Privacy](Privacy-and-backups)

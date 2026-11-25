# Getting started

[Home](Home) · **English** · [Español](Primeros-pasos)

## 1. Open the same application on every device

Brújula is a public beta. Verify important figures against the original statements and keep independent backups; it is not investment advice or the only place to keep financial records.

Open [brujulaxyz.web.app](https://brujulaxyz.web.app/) in Chrome, Edge or Safari. Brújula keeps the active database in that browser and device; the address serves the application files, not your financial records.

1. Open the address over HTTPS. With the new public presentation, choose **Open Brújula** to enter `/app/`; until that deployment reaches production, the address opens the app directly. The public presentation is available in English and Spanish and does not load financial records.
2. From inside the application, choose **Install Brújula** in the browser when it is offered.
3. On Android, use the browser menu and choose **Install app**.
4. On iPhone or iPad, open Safari's **Share** menu and choose **Add to Home Screen**.
5. On Windows or macOS, install it from the browser address bar or menu.

After the first complete load, the installed application opens from its own icon and the loaded views remain available offline. Imports, edits and synchronization require a compatible browser with local storage available. Clearing the site's browser data deletes that device's local database.

When a new version is available, Brújula can offer **Update** or **Later**. Save unfinished work before updating. An older installation affected by a missing update notice may need one manual reload after the fix is published; do not clear site data.

The new `/app/` entry stays on the same website: keep using the same browser and device to retain access to its local records. Existing installed web apps keep their identity and open the application rather than the presentation. Only the public presentation is intended for search engines; exclusion from search is not a substitute for permissions or device security. Search results can take time to appear and are not guaranteed.

## 2. Keep each device synchronized privately

Open **Settings → Data & backups**, choose a passphrase of at least 12 characters and connect your Google account; on a device without a link, a dismissible **Continue with Google** banner at the top takes you there. Brújula encrypts each copy on the device before saving it in the private app-data area of your Drive. With a remembered passphrase and valid Google access, synchronization runs automatically during the same page session. After a reload, reopening or expiry, use **Reconnect with Google** to resume. Brújula never opens Google's window in the background or merges different copies.

To move an existing portfolio into the unified application, export a Brújula JSON backup from the previous local or hosted version, open the new address and use **Import backup**. Review the active portfolio and import report before removing or overwriting the old copy. Existing Drive snapshots contain the older SQLite format and cannot be restored automatically by the browser application; keep the old installation until the JSON migration has been verified.

## 3. Keep a second backup

Google Drive synchronization is convenient, but it is not a replacement for an independent JSON export. Keep one in secure storage and record the date and portfolio.

## 4. Choose the correct portfolio

Review the active portfolio before importing or editing records. Creating a portfolio successfully selects it automatically. Start with a small, complete export and review its import preview.

In data lists, a subtle highlight follows the mouse or keyboard focus. It does not select a record; use the available checkboxes or actions for that.

**Next:** [Import your first records](Imports) · [Understand privacy and backups](Privacy-and-backups)

## 5. Read the Summary at a glance

**Summary → Summary** is the start screen and has no collapsed sections. Under your total wealth it groups everything in two categories: **Market** (composition by market value or cost, open positions, historical evolution when loaded, and purchase activity; shown only when you have market activity) and **Transactions** (this month's cash inflows, outflows and net flow compared with the previous month, a six-month chart, the largest labelled outflows of the last three months and your latest records). A final **Data status** strip shows price coverage, labelled transactions and sales to review. Month figures are cash flows, not savings, and an empty block explains what is missing instead of showing zeros.

On charts with point details, hover a bar or point—or move keyboard focus to it—to inspect its date or period and value. Legends and nearby notes explain what each series represents; missing data is not filled in.

When Gemini Nano is available, authorize AI in **Preferences → Assistant** to show the optional AI actions. Choose **Ask about this summary** beneath the portfolio figures or **Ask about this activity** under account activity. Brújula prepares an editable question using only the visible figures and their stated limitations. Review it, then select **Send**; no answer is generated until you send. This local explanation does not use your profile, conversation history or external sources.

## 6. Use the phone view

The next version introduces a simpler view automatically on phone-sized screens. Tablets and desktop retain the complete application. This is the same application and database, not another account or a separate copy of your records.

| At the bottom | What you can do |
| --- | --- |
| **Home** | Check calculated cash, this month's recorded inflows/outflows and the five latest transactions. |
| **Transactions** | Search, choose a period and open a record's details to edit or delete it. Records load progressively. |
| **Add** | Enter an expense/withdrawal or income/deposit using amount, description and date. Choose the account origin when there are several. |
| **More** | Open the cost-based portfolio summary, messages, theme, backups or the full application. |

![Phone Home with fictional cash figures and fixed Home, Transactions, Add and More navigation](https://raw.githubusercontent.com/ShaguiXYZ/brujula-docs/main/assets/phone-home-en.png)

*Phone view in English, with fictional demonstration data. Calculated cash is not a live bank balance.*

Use **More → Open full view** for statement imports, investment entry, classification, reconciliation and advanced analysis. On a phone, **Phone view** in the complete view's header returns to the simpler layout. This choice is remembered in the current browser, not synchronized to other devices.

Important details:

- Inflows and outflows include transfers and investment operations: they are not automatically salary, household spending or savings.
- Without a confirmed closing balance, cash starts from an estimated zero. Unknown flows and incomplete summaries remain clearly identified.
- Enter a positive EUR amount. Include charges in the quick-entry total; this form does not add a separate fee. An expense is stored as a withdrawal, not automatically classified as consumption.
- Existing advanced filters still apply in Transactions. A notice identifies them; **Reset search and filters** clears them and restores the default date range.
- Read-only and linked portfolios do not offer quick creation or direct record mutations in this simplified view.
- The layout does not itself connect devices. Use the existing encrypted Drive-copy workflow or a verified JSON backup, and retain an independent copy.

# Getting started

[Home](Home) · **English** · [Español](Primeros-pasos)

## 1. Open the same application on every device

Open [brujulaxyz.web.app](https://brujulaxyz.web.app/) in Chrome, Edge or Safari. Brújula keeps the active database in that browser and device; the address serves the application files, not your financial records.

1. Open the address over HTTPS.
2. Choose **Install Brújula** in the browser when it is offered.
3. On Android, use the browser menu and choose **Install app**.
4. On iPhone or iPad, open Safari's **Share** menu and choose **Add to Home Screen**.
5. On Windows or macOS, install it from the browser address bar or menu.

In **Preferences → General**, use **Show instructions** for your device. The **Install** button appears there only when the browser offers an installation prompt.

After the first complete load, the installed PWA opens from its own icon and the loaded views remain available offline. Imports, edits and synchronization require a compatible browser with local storage available. Clearing the site's browser data deletes that device's local data.

While Brújula opens, its welcome screen describes the current stage: preparing private storage, opening your workspace, loading records and preferences, or preparing the view. The stages are not a percentage or an estimate of remaining time. Large portfolios can still take time to prepare, and the animation may pause while the browser is busy.

When a new version is available, Brújula can offer **Update** or **Later**. Save unfinished work before updating. An older installation affected by a missing update notice may need one manual reload after the fix is published; do not clear site data.

To identify the application currently open, select **Preferences → General → View information** under **About Brújula**. The dialog shows its version, edition and, when included in the build, a shortened build identifier. **Unavailable** means that identifier was not provided; it does not indicate an update failure.

### Choose the appearance

Open **Preferences → General → Theme**. **System** is the default when no theme has been selected: it follows the light or dark preference reported by your browser/device and updates automatically when that preference changes, without reloading. Choose **Light** or **Dark** to keep a fixed appearance; an existing explicit choice is preserved.

The saved **System** option remains automatic when included in a restored copy: each device follows its own appearance, rather than inheriting the other device's resolved colour.

## 2. Keep each device synchronized privately

Open **Preferences → Data & backups**, choose a passphrase of at least 12 characters and connect your Google account; on a device without a link, a dismissible **Set up backup** banner at the top takes you there. Brújula encrypts each copy on the device before saving it in the private app-data area of your Drive. Automatic synchronization is off by default and can be enabled if you remember the passphrase. After a reload, reopening or expiry, **Reconnect with Google** only renews access: select **Synchronize now** to sync. If automatic synchronization is enabled, it resumes after the selected interval and may create copies without another click. Brújula never opens Google's window in the background or merges different copies.

To move an existing portfolio into the browser/PWA, export a Brújula JSON backup from the previous version, open the new address and use **Import backup**. Review the active portfolio and import report before retiring or overwriting the previous copy. Some older Drive snapshots use a format that the browser/PWA cannot restore directly; export and verify a JSON backup from the previous version instead.

## 3. Keep a second backup

Google Drive synchronization is convenient, but it is not a replacement for an independent JSON export. Keep one in secure storage and record the date and portfolio.

## 4. Choose the correct portfolio

Review the active portfolio before importing or editing records. Creating a portfolio successfully selects it automatically. Start with a small, complete export and review its import preview.

In data lists, a subtle highlight follows the mouse or keyboard focus. It does not select a record; use the available checkboxes or actions for that.

> **Coming in the next version:** in paginated lists, use the arrows around the central indicator to move between pages. The arrows are keyboard accessible and unavailable directions are disabled.

### Use contextual actions

Right-click a supported item or section for quick actions, such as editing a transaction, opening a goal or managing a label. With the keyboard, focus the item or one of its controls and press **Menu** or **Shift + F10**; use the arrow keys and **Escape** to navigate and close. Available actions depend on the item, your permissions and the current screen. Dialogs and popups do not offer actions from the screen behind them; where there is no relevant action, no menu appears.

Text fields and other form controls retain their browser menu. The quick menu is unavailable while screen privacy hides data. On touch devices, use the existing on-screen buttons; availability of a right-click gesture depends on the device and browser.

### Recognize an operation in progress

> **Next patch:** processing feedback is being unified across actions and dialogs.

- A moving light follows the initiating button's outline; compact text actions use a gentle glow and dotted underline. The label, button size and accessible name remain unchanged. Reduced-motion settings show a static indicator instead.
- A small descriptive bar appears only when Brújula knows the actual completed amount and total. It is not a prediction of time remaining.
- When work has identifiable phases but no measurable total, a nearby description explains the current phase without a percentage or a separate processing popup.

After any required confirmation, feedback starts before expensive preparation when possible. Browser authorization windows still open from your click. Do not repeat the action while its control is busy; if it fails, review the local message and retry. Protected dialog drafts remain available.

When an economic-class filter is being checked in **Transactions**, its results area keeps its reserved space and shows a compact, structured loading cover instead of a large blank region or outdated matches. Lists, charts and analytical panels use matching skeleton shapes on first load; when previous content exists it remains visible but dimmed, softened and blocked beneath a translucent updating cover and moving light, so it is not mistaken for the new result. The classification runs on this device; if it cannot be completed, retry from the displayed message.

**Transactions** separates the **Transactions** and **Classification** workspaces. The first keeps search, period filters, row actions and period analysis; the second opens cash-treatment review and links to labels and automatic rules. Filters and the selected workspace are retained during navigation. **Market** similarly separates **Analysis** from **Manage assets**. The latter is a complete catalogue workspace: it summarizes saved, linked and comparison-reference assets, presents search with explicit provider setup, and keeps saved-asset management visible instead of hiding it in nested disclosures. Each applicable result can accept an optional **manual-verification ISIN** before it is added. A valid ISIN entered as the search term is suggested automatically and remains visually identified as search-derived; it still requires checking that it belongs to that exact listing against a reliable document because the checksum alone is not proof. A linked position can prefill its recorded ISIN, while spot currencies omit the field because an ISIN does not apply.

In the monthly planner, changing the year, history window, view or calendar filter temporarily covers its analysis while it updates. The main planner controls and other Summary sections remain available; the analysis uses the latest selection.

### Find information

Choose the magnifying glass in the header or press **Alt + Shift + F** to search the active portfolio on this device. The index is prepared in the background; its progress appears only inside Search. Search covers transactions, investments, labels, goals, loans, external assets and debts, planned items and selected sections. Reports and backup contents are not indexed. Up to 40 matches are shown; refine the words if needed. If some private data cannot be loaded, the search says so.

Search waits for private data updates before indexing wealth and discards pending reads if you change portfolio or session. A temporary update is not treated as a storage failure; genuine failures still show the partial-search warning.

Search also finds indexed application sections and available subsections by title or related English and Spanish terms. Results identify their type and show the section's location; exact titles appear first. Sections that depend on unavailable data or permissions are omitted. Open a section result to select its tab and reveal its contents. Choose **What can I find?** for the indexed scope.

The selected result shows a subtle opening indicator while its destination is prepared.

Open a result to go to its information. For transactions, **Return** restores your previous view and filters. In the search dialog, use the privacy control beside **Close** to adjust screen privacy, or expand **Keyboard shortcut** to change the combination or restore the default. The shortcut is saved in this browser only; browser or system shortcuts may take precedence.

**Next:** [Import your first records](Imports) · [Understand privacy and backups](Privacy-and-backups)

## 5. Read the Summary at a glance

**Summary → Summary** is the start screen and has no collapsed sections. Under your total wealth it groups everything in two categories: **Market** (composition by market value or cost, open positions, historical evolution when loaded, and purchase activity; shown only when you have market activity) and **Transactions** (this month's cash inflows, outflows and net flow compared with the same days of the previous month, a six-month chart, the labels with the most spending over the last three months —investment and own transfers excluded— and your latest records). The purchase chart keeps all six months visible on narrow screens with compact labels, while its exact values remain available on focus or hover; the separate average reference stays clear of the bars. **Data status** points to issues that need review; portfolio health holds the detailed diagnosis. Month figures are cash flows, not savings, and an empty block explains what is missing instead of showing zeros.

On charts with point details, hover a bar or point—or move keyboard focus to it—to inspect its date or period and value. Legends and nearby notes explain what each series represents; missing data is not filled in.

When Gemini Nano is available, authorize AI in **Preferences → Assistant** to show the optional AI actions. Choose **Ask about this summary** beneath the portfolio figures or **Ask about this activity** under account activity. Brújula prepares an editable question using only the visible figures and their stated limitations. Review it, then select **Send**; no answer is generated until you send. This local explanation does not use your profile, conversation history or external sources.

## 6. Use phones and tablets

The complete application is available on phones and tablets. Use the side navigation to open Summary, Portfolio, Market, Transactions and Preferences; expand it when you need the labels. On narrow screens, open **Header options** for language and backup export. Search and screen privacy remain in the header.

When the assistant is authorized on desktop, **Brújula with you** can quietly generate at most one regular motivational thought per day while the browser is idle; achievement changes can produce additional announcements. It is never generated or shown on mobile. It uses only anonymous aggregate signals—never names, asset identifiers, amounts or transaction rows—and appears beside the animated avatar with a gesture suited to its intent.

The bubble retires after 20 seconds and returns when you hover over or focus the avatar. In the chat, find **A thought for you** at the start of the conversation and expand it to read the complete thought or choose **Hide thought until tomorrow**; it is not part of the message history or included in your questions' context. The thought stays in memory only for the current session and context, not after a reload. Both language versions are requested in one generation to follow the selected language, although text quality depends on the model. You can also turn the feature off in **Settings → Assistant**. Maximum-privacy mode never sends it to Gemini API; it uses local Gemini Nano only when available.

Open **Settings → Personal profile** to review **250 private achievements** in ten collections. Goals progress from simple, verifiable actions to broader financial organization and planning habits. Permanent milestones retain their earned date even if later conditions change; current goals are shown as active only while their condition remains true. Country of residence and motivation focus are optional context and never create a social-class label, country ranking or different thresholds. The gallery uses original trophy artwork, and the desktop assistant can announce new or lost current goals with a gentle expression. All progress travels only in encrypted Drive or portable backups.

Beside the trophies, **A constellation of small steps** offers a playful map with three paths: records, organization and planning. Expand **Explore your missions** to see nine new missions, separate from the trophies, combining active-portfolio data such as transactions, labels, budgets and cash records. The progress bar shows how many of those nine missions are complete. Each path advances in order from level 0 to 3; short, medium and long describe effort, not deadlines. Choose the paths that are useful to you. Levels are recalculated as records change, and imported dates do not demonstrate regular activity. This is a local summary of recorded data, not an assessment of your knowledge or financial risk.

Choose **Personal profile** from the account avatar at the bottom of the sidebar. You can replace “Local user” with a private name and choose a local avatar image or initials. PNG, JPEG and WebP files are reduced in this browser to a small WebP thumbnail; the image and name are not sent to market sources or the assistant. They are private to the current browser and travel to another device only when you restore the same encrypted Drive or portable copy. Use **Preferences → Personal profile** for the same editing view.

In **Latest transactions**, dates, types and economic classes align with the description, leaving the icon in its own column. On the narrowest screens, amounts move below the details so the description retains readable space; no records or calculations change.

While a destination loads, light follows its outline and gently illuminates its label and count; the indicator remains visible when the navigation is collapsed. Reduced-motion preferences are respected.
As the sidebar opens or closes, its icons, labels, counts and account details move together. On desktop, the privacy notice appears or disappears without reflowing its text during the transition.
In spending-limit cards, actions also highlight on hover or keyboard focus; removing a limit uses a distinct warning treatment.

When a tab bar does not fit, a faded edge indicates more tabs in that direction. Swipe or scroll horizontally to reveal them; with the keyboard, use the arrow keys, Home or End.

Scrollable panels use a discreet scrollbar that follows the theme. Scroll normally with your mouse or touch; system high-contrast settings use the native scrollbar.

The layout does not connect devices by itself. Use encrypted Drive copies or a verified JSON backup, and retain an independent copy.

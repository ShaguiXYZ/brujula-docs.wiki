# Help and common questions

[Home](Home) · **English** · [Español](Ayuda)

## I was approved, but I still cannot enter

Use the offered access-check/retry control or sign in again with the approved Google account. Authorization does not mean an invitation email was sent, nor does it automatically share an existing portfolio.

## Where is Administration?

Open **Settings → Administration**. This tab is available only in hosted mode to active application administrators, including those without a portfolio. It is not shown in local mode or to regular or disabled users; owning a portfolio does not grant administrator access.

Invitations, access authorizations and user permissions work as before. Administration does not share portfolios or grant access to other people's private data.

## A combined portfolio does not reflect an original's changes

This is expected: combinations are snapshots. Import subsequent records into the correct origin of the combined portfolio. Read [Portfolios](Portfolios) before adding another source.

## I cannot see another member's labels

Labels are private per user. Shared financial records do not make personal labels visible.

## Figures are partial or unavailable

Read the nearby explanation before interpreting a total. Check missing costs, cash directions, quote dates/currencies and import coverage. Do not equate unknown information with zero.

Important inline notices use a consistent bordered panel. Read the message and any suggested action: the text, not color alone, explains whether information is partial, an operation is in progress or an error needs attention.

Floating notices use a subtle translucent background where supported; they remain solid when reduced transparency is requested. Messages with the same text and presentation are shown once while they remain visible. Repeated success messages show how many times the action was confirmed. Different messages and notices with different actions still appear separately; a message can appear again after it is dismissed or expires.

Success confirmations disappear after a few seconds. Brief guidance, such as selecting a source portfolio or a read-only restriction, also disappears but can be dismissed sooner; its timer pauses while you hover over it or focus its close button. Errors, incomplete operations and other important warnings remain until dismissed so you have time to act.

On desktop, floating notices follow the sidebar as it collapses or expands, keeping a clear gap throughout the same smooth movement. Narrow screens retain their compact placement, and your system's reduced-motion preference also applies to this movement.

Optional floating reminders offer a discreet **Don't show again** action in a separate footer below the main buttons: the Google Drive invitation, reconnect/unlock reminders and unavailable update-check reminders. Hiding a Drive reminder does not hide synchronization conflicts or errors; the account badge and settings still show its state. **Not now** dismisses the invitation until you reload.

Available-update notices offer **Don't remind for this version**, so a later release can still be announced. Temporary operation results, explanations of blocked actions, synchronization conflicts/errors and update/restart progress do not offer permanent hiding.

Choices apply to your user in this browser; they are not synchronized or included in backups. To recover hidden reminders, choose **Settings → General → Restore messages** and reload to reset any session-only postponements. You can still connect Drive or check its state from Settings.

## Search text appears before the results change

Text filters keep typing immediate and update results after a brief pause, so a burst of keystrokes does not repeatedly rebuild the list. Press **Enter** or clear the field to skip that pause; the interface still gets an opportunity to show processing before applying the filter.

The search field shows local activity while its filter is pending, without moving surrounding controls. Continue typing to replace the pending query. Closing a dialog or changing the relevant workspace cancels obsolete work; text composition is allowed to finish before searching.

Selecting an item or changing a non-text filter remains immediate. Market-provider searches still require their existing explicit search action: typing does not introduce automatic remote requests.

When navigation takes time, a light follows the initiating menu button's outline, including with the sidebar collapsed. Its label, count, size and accessible name are preserved; no extra popup is opened.

## Inspect performance locally

A hidden, optional analyzer helps investigate slow screens without adding artificial delays.

1. Click or tap the **Brújula logo in the sidebar five times quickly**, or press **Alt+Shift+P**.
2. Leave it enabled and reload to capture startup operations. Use the app normally to collect screen-render and request timings.
3. Minimize it to keep a compact last-render indicator, or choose **Reset samples** to start a fresh measurement window.
4. Close it, press the shortcut again, or repeat the logo gesture to stop capture and clear the samples. Escape also closes it while focus is inside the panel.

The translucent panel keeps at most 120 samples in memory and shows the 12 slowest. Only technical categories and timings are retained: no URLs, portfolio identifiers, financial values or request bodies. Measurements are not uploaded or backed up. Only the enabled/disabled preference survives reloads in the same tab; samples start afresh. With the panel closed, no analyzer observers, sampling timers or captures run.

**Interpret the figures carefully:** document loading excludes asynchronous portfolio data; request spans finish at the Response, before JSON parsing; screen-render spans exclude later layout and paint. Hosted Firebase requests appear as generic network resources, not named portfolio operations. Browser support, caching, hidden-tab throttling and the small cost of measurement affect the results. Tasks over 50 ms indicate main-thread work, not necessarily a specific widget; this is a diagnostic aid, not a complete page-load score.

## What survives a refresh?

Within the same browser tab, Brújula restores screen filters, selected tabs and expanded information sections for the same user and portfolio. Unfinished manual transaction entries and edits are also restored; saving or cancelling clears that draft. Imported files, credentials and transaction checkboxes are not restored. Date-period controls default to **Year to date** (1 January through today), unless a saved choice is restored. In the full Transactions view, the default dates appear below the search controls; other date selections appear among the active filters. Choose **All history** to include earlier records; around New Year, a longer period can give a more useful view.

When Brújula detects an unfinished form, a pending import or a supported operation in progress, the browser may warn before reloading or leaving. Choose to stay and save or finish the operation. The browser controls the wording and may not show the warning, especially on mobile or when the app is closed abruptly; it does not save work for you. Not all transient screen selections are detected, so save important work before leaving.

## The transaction list does not fit the screen

The Transactions list keeps its columns on wider screens and lets long asset details wrap within the row. On narrow screens, each movement rearranges into a compact card so you can read the amount, date and type without horizontal scrolling.

When you change pages in a paginated list, Brújula returns to the start of its results and focuses them with the current page identified. Lists with **Load more** append items without returning to the start.

## An operation failed

In **Messages**, type counts reflect the selected read status and only the records loaded so far. If a source fails, the inbox warns that its contents may be incomplete; use the corresponding retry action instead of assuming it is empty.

1. Read the inline error and any saved-progress warning.
2. Keep the current draft and original files.
3. Use the specific retry action when offered.
4. If the warning says data was already saved, reload/review it instead of repeating creation or combination.
5. If you contact an administrator, describe the screen, action, approximate time and expected outcome without financial or identity details. Use the provided sanitized diagnostic when available.

Never send passwords, raw statements or backups in a public report. Do not promise that automatic reporting captured every problem.

### Choose what to copy from an error notice

In **Messages → Application errors**, each notice offers **Copy safe summary** for an initial enquiry. It contains only the event category, error class, screen and time, plus bounded import categories when applicable.

New locally saved notices can also offer **Local technical diagnostic**, initially collapsed. Open it to review the captured app version, build identifier when available, browser family, runtime, Settings section when relevant, and available positions in the generated application bundle. Up to five generic clicks, changes or form submissions from the preceding two minutes provide context, not proof of the cause. No field values or password interactions are recorded.

Choose **Copy technical diagnostic** only if you want to share that extra context. It is captured when the failure occurs, not when you read or copy the notice, and stays in this browser; it is not automatically sent to administrators or included in financial backups. Neither copy includes the original error text, raw stack, URLs, local paths, credentials, financial data or user identity.

Older notices cannot recover missing details. Source positions may be unavailable, and capture remains bounded to 20 local notices with the existing reporting rate limits; automatic reporting is not a complete activity history. A technical diagnostic may help investigation without reproduction steps, but cannot guarantee a diagnosis.

## A guide screenshot looks different

Examples use fictional data. Screenshots may be in English and the guide may be ahead of your deployed version. Start with the controls and warnings actually shown in your installation.

**Continue:** [Getting started](Getting-started) · [Privacy & backups](Privacy-and-backups)

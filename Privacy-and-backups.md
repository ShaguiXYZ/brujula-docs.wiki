# Privacy and backups

[Home](Home) · **English** · [Español](Privacidad-y-copias)

## Know what is shared

- The unified application stores its active database in the browser of each device. It is not protected by an application account or copied to the Hosting server.
- Google Drive contains only snapshots encrypted on the device; they sync automatically if you remember the passphrase there.
- The old local Windows installation still uses `%LOCALAPPDATA%\Brujula\data` SQLite files. Move its data through a Brújula JSON export; browser mode cannot directly restore legacy SQLite Drive snapshots.
- The old hosted address continues to be available during migration and still uses its existing authenticated Firestore storage.
- PWA updates use the normal static Hosting site. Requested market symbols may be sent to the selected quote provider; portfolio transactions are not sent to quote providers.
- Transaction labels and assignments remain private per user.
- Reading this public wiki neither signs you in nor grants portfolio access.
- The app's own privacy policy is published at `brujulaxyz.web.app/privacy.html`.

Do not post statements, account identifiers, screenshots with real identities, credentials or backups in public documentation.

## Keep two kinds of backup

1. Use **Preferences → Data & backups** for the portfolio's supported data export, including transaction labels and monthly spending limits by label.
2. Separately export personal-finance preferences from their panel.
3. Store both files securely and verify you can identify the intended portfolio and date.
4. Review scope and warnings before restoring; do not assume every setting is included.

Backups can contain sensitive financial information. Browser-private personal-finance exceptions require their separate exceptions file. Label economic classes (version 12) and monthly spending limits by label are included in supported Brújula backups; they are not part of that exceptions file.

JSON backup version 10 includes monthly limits by label. Version 9 backups remain importable; their legacy limits seed the current and next month. Earlier versions do not contain monthly label limits. Unified-app Drive snapshots capture the complete IndexedDB database, including linked-portfolio relationships and monthly limits. Legacy snapshots contain SQLite and require the old launcher.

A JSON export from a linked portfolio contains the records shown in that view, but does not preserve the source links; restoring it does not recreate a linked portfolio. Use an encrypted Drive snapshot to retain those relationships. Before relying on cross-device recovery, restore a snapshot on another local device and confirm the linked portfolio and its sources are available.

Local portfolio-file restoration accepts up to 10,000 cash closes and 10,000 position adjustments per request, with record validation, duplicate/conflict checks and SQLite rollback on failure. These limits do not change hosted write restrictions or Drive's encrypted-history limits. Label assignments are restored in batches of up to 10,000 locally or 200 hosted; the maximum of five labels per transaction still applies. Restoration can finish partially across different data types or batches: read every warning before retrying.

## Optional encrypted Google Drive copy

The browser database on the current device remains the active copy. Drive keeps an encrypted snapshot history. Automatic synchronization requires a remembered passphrase and valid Google access in the current page. After reloading, reopening or expiry, choose **Reconnect with Google** in **Settings → Data & backups** to resume. No Google window opens in the background, and local use remains available. Drive is not a substitute for a separate backup.

1. In the installed or browser app, open **Preferences → Data & backups**. Review the privacy and cost notices; expand **Privacy, limits and restore** for more detail. Choose a unique encryption passphrase of at least 12 characters, confirm it and accept the upload consent.
2. Opening **Data & backups** loads Google's sign-in library so the connection can normally start with one click. Google receives your IP address when the library loads; no sign-in or portfolio data transfer starts until you select **Connect and make first copy**. Then choose the Google account that should hold the copy. Brújula encrypts each snapshot on your device before uploading it to the app's private Drive data area. Google receives encrypted snapshot contents and visible file/revision metadata; the passphrase is never sent or stored by Brújula.
3. On another local device, use the same Google account and passphrase, then request synchronization. If copies differ, choose the local copy or a Drive branch; Drive branches show their creation date and a short revision ID, and the local option says whether this device has changes not yet uploaded. Brújula never merges them. If a review is pending and you open an editor, a notice warns that editing now will require choosing a copy.
4. With a remembered passphrase and valid access in this page, Brújula checks Drive periodically and when you return to the app. It uploads local changes or loads newer Drive changes if there are no local changes; the previous local database is kept as recovery data. If both sides changed, nothing is overwritten: use **Review synchronization** to choose which copy to keep. When Drive needs reconnection or review, a floating notice links to **Preferences → Data & backups**. Active notices stack so they do not cover one another. To renew expired access, select **Reconnect with Google**. Disconnecting a device removes its local link and remembered passphrase without deleting the encrypted Drive history.
5. To return to a specific version, open **Manage copies and versions**. On a device not yet linked to Drive, first confirm the encryption passphrase and consent to encrypted storage, then choose the Google account that holds the copies. This authenticates history access; it does not create a copy. Revisions are listed by date and short ID; **latest in Drive** marks the newest copy in your Drive history and **this device's base** marks the version your local data was built on (neither says whether the device has unsynchronized changes); you can restore a historical version too. Restoring replaces the active browser database without merging data, and the browser retains the previous database as recovery data. A legacy SQLite snapshot must be migrated through JSON in the old application.
6. The same manager can delete a current branch. Brújula removes its exclusive revisions and retains revisions shared with other branches. If that branch contains the entire history, confirming may delete every remote copy. Deletion can be partial if Drive changes or a request fails; close Brújula on other devices and authenticate the remaining history again before continuing.

When managing copies, the status shows whether access or history is being checked. If no Brújula copies remain in the selected account, it says so instead of opening the selector: the local database remains intact and you can create a new copy using manual synchronization.

When the sidebar is collapsed, a ✓ badge on the avatar indicates that Drive is linked to this device. It does not confirm that Google authorization is still active.

Select **Remember the passphrase on this device** so automatic synchronization does not ask again. The passphrase is encrypted with a non-extractable AES-GCM key generated by the browser (Web Crypto) and stored in the browser's IndexedDB; the entry is bound to your Google account and is discarded if it is damaged or belongs to another account. It is never sent to Google or the server. Same-origin scripts could still use the key while the page is open, so disable the option on shared devices; disabling it, unlinking or resetting the passphrase deletes the key and the stored passphrase. Browsers without IndexedDB or Web Crypto fall back to `sessionStorage` for the current tab only, without automatic synchronization. After Google authorization, Brújula keeps the short-lived OAuth access token only in the current page's memory, reuses it until shortly before expiry, and clears it when you unlink. It is not written to `localStorage` or `sessionStorage` and does not survive a reload or closing the page. The first operation in a page session, or one after expiry, may open Google's sign-in window; Google can reuse your active sign-in and prior consent when available. A new link or reconnect after unlinking lets you choose a Google account. The user section indicates a local account link, not a permanent OAuth token. To switch accounts, use **Unlink Google account from this device** in settings; this keeps the local database and remote encrypted copies.

If Drive is linked and no restore is pending, select the discreet **I forgot the passphrase** link beside the passphrase field in **Preferences → Data & backups**. After choosing and confirming a new passphrase, accepting encrypted storage, and acknowledging the data loss, Brújula shows how many copies it will delete. This removes only Brújula encrypted revisions found in the selected Google account's private app data; it does not delete other Drive files or the local SQLite database. Brújula then encrypts and uploads the local database with the new passphrase. Close Brújula on other devices; they must reconnect with the new passphrase too. If Drive changes during deletion or a request fails, cleanup may be partial; repeat this reset and do not use normal synchronization until cleanup completes. A pending local restore must be reconciled before resetting. The history remains subject to the 256-revision verification limit.

Keep the passphrase somewhere safe: Google cannot recover it. The copy uses your Google account storage. Google currently describes standard Drive API use as free, but future overage charges are possible; this project has no billing account, and Drive has no automatic spend cap. Do not enable billing. Brújula never deletes revisions automatically; verification stops above 256 revisions or 256 MiB encrypted.

When you choose the local copy, Brújula writes an encrypted resolution revision that acknowledges all current Drive branches while keeping the local database contents unchanged. When you choose a Drive branch, Brújula restores that snapshot and retains the previous local database in verified recovery backups; any other Drive branches remain in encrypted history. The manager can also restore a historical version: Brújula creates a new encrypted resolution based on the chosen contents and does not delete earlier versions. This is a choice, not a merge, and it applies only after Brújula authenticates the complete history and confirms it has not changed. If verification fails or exceeds its limits, synchronization stops without selecting or replacing a copy. The status identifies whether Brújula could not read the list, download a revision, decrypt it, or validate the history. If decryption fails, check that every revision uses the same passphrase; a damaged or incomplete revision may also be responsible. The verification check itself does not restore or delete copies. Keep a separate export before resolving important data.

## Important combination limitation

Financial ledgers survive supported backups, but combination source-history receipts do not. After restoring, do not re-add restored/cloned sources under new identifiers merely to bypass duplicate warnings. Older/restored combinations may block additions without reliable source history.

## Diagnostics and external pages

Some unexpected failures can generate a limited diagnostic for administrators. Diagnostics exclude financial records and original error messages; delivery depends on your mode and availability. This is not a guarantee that every failure is captured.

The guide opens on GitHub in another tab. GitHub has its own privacy policy and may record visits; the app does not attach your records or identity to the guide URL.

**Related:** [Portfolios](Portfolios) · [Help](Help)

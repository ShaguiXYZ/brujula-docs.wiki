# Privacy and backups

[Home](Home) · **English** · [Español](Privacidad-y-copias)

## Know what is shared

- The browser application and PWA store their active data in IndexedDB on each device. It is not protected by an application account or copied to the Hosting server.
- Google Drive contains only snapshots encrypted on the device. Browser and PWA copies retain durable, non-secret data and portfolio relationships.
- Some older Drive snapshots use a format that the browser/PWA cannot restore directly. Export a Brújula JSON backup from the previous version and import it in the browser/PWA.
- PWA updates use the normal static Hosting site. Requested market symbols may be sent to the selected quote provider. If you opt in to asset logos, the browser sends the ticker or ISIN and your IP address directly to Logo.dev; portfolio transactions and amounts are never sent.
- Transaction labels and assignments remain private per user.
- Reading this public wiki neither signs you in nor grants portfolio access.
- The app's own privacy policy is published at `brujulaxyz.web.app/privacy.html`.
- Firebase Hosting receives technical connection data when serving public/app files, not the browser's financial database. The optional Gemini Nano assistant processes questions on-device; requested external research sends search terms to the selected sources. Do not include confidential information in those queries.

Do not post statements, account identifiers, screenshots with real identities, credentials or backups in public documentation.

## Choose what is visible on screen

The compact **eye** control is available in the page header on desktop and phone. Press the eye to hide or show data in one action. Open the adjacent arrow for **Screen privacy**, a small selector using the same visual language as the assistant's privacy control.

Inside dialogs, one privacy icon sits beside **Close**, without adding a separate header row. Select it to open the same screen-wide options; opening them does not reveal data. The icon reflects the current state: an eye for visible data, a crossed-out eye for hidden figures and a shield for the curtain. Its accessible label also identifies that state. Privacy and close controls remain available behind the curtain.

Switching to **Curtain** keeps open dialogs and their drafts in place, including nested dialogs. With privacy options open, **Escape** closes only those options and returns focus to the privacy icon. Use the dialog's **Close** action to return without revealing the protected background; an unsaved draft still requires the usual discard confirmation.

To toggle screen privacy from the keyboard while Brújula is open, open the arrow, choose **Change** under **Privacy shortcut**, then press a combination that includes Ctrl, Alt or Meta plus another key. **Ctrl + Shift + Space** is the default. Press Escape to cancel or choose **Default** to restore it. The shortcut and selected privacy settings (level, chart shapes and form protection) are saved in this browser and included in encrypted Drive snapshots. To use them on another device, update Brújula there, create a snapshot after changing them, then restore that snapshot. Whether privacy is currently on is not synced. Some browser or operating-system shortcuts may be intercepted before they reach Brújula.

- **Visible** restores the original display.
- **Figures** replaces displayed numbers and financial dates with uniform textured strokes, including amounts, quantities, percentages, counts and tooltip figures. This also applies to the investments and cash comparison, including its savings date. Names and ordinary text remain visible. Today's date in the header is public context and stays visible.
- **Curtain** covers page content, open dialogs and account identity while keeping navigation and the privacy control available. Use this when names, assets or private descriptions should not appear either.

Slide between levels, select a tile, or use the keyboard. In figures mode, **Conceal chart shapes** hides curves, bars and proportions as well as their figures. **Protect forms** covers drafts and field values; show data before reviewing, editing or submitting them. Turning it off deliberately leaves field values visible. The curtain always protects forms and charts, regardless of those two figures-mode choices. Hovering over a mask does not reveal it.

Pressing a protected field opens privacy options: it does not reveal the value or turn off screen protection. To use fields while keeping figures elsewhere on screen hidden, deliberately turn off **Protect forms** in figures mode. The global eye and **Show all data** buttons do remove protection across the whole screen.

### Review changes without exposing the rest of the screen

With privacy on, a confirmation cannot apply an action while its details are hidden:

1. Choose **Review with data visible** in the existing confirmation. This first step does not change or delete anything.
2. Read the action and its impact. Only that confirmation becomes visible; the rest of the screen stays protected.
3. Use the action button, such as **Delete label**, or **Cancel**. No second confirmation opens.

The visible review lasts only for that dialog. Closing it or changing screen-privacy settings requires a new review. Protected forms cannot be submitted, and activating privacy does not discard an open draft. To create or edit individual records, deliberately turn off **Protect forms** in figures mode or show all data. Show all data before submitting a transaction import or saving bulk label assignments, so their summary and scope can be reviewed.

Whether screen privacy is currently on is remembered in this browser on this device and shared with its other open Brújula tabs; it does not turn privacy on or off on another device. The selected level and its options are included in encrypted Drive snapshots as described above. If the preference cannot be read, Brújula starts with the curtain rather than exposing the screen. A save failure is indicated on the eye control and explained in its panel; the current choice still applies during that session.

This is **visual privacy, not an application lock, encryption or anonymized export**. Someone with access to the browser or developer tools can still access loaded data. Exports and backups retain original data; external windows and files are outside the mask. Screen privacy does not change what the assistant may send to AI services: configure that separately in the assistant's privacy control.

## Independent encrypted backup

This encrypted file is separate from Google Drive. It includes all existing portfolios, durable links, transactions and compatible settings, with the same portable scope as current Drive snapshots. It excludes API keys, credentials, authorizations, caches, temporary views and diagnostics. A single-portfolio JSON export is not equivalent to this complete file.

1. Under **Preferences → Data & backups → Independent encrypted backup**, open **Create a backup**. Enter and repeat a passphrase of at least 12 characters, select **Create backup**, and once it is ready select **Download encrypted backup**.
2. Check that the `.brujula-backup` file was saved. Keep it outside the device and store the passphrase separately: without it the file cannot be decrypted.
3. On another browser where Brújula is already loaded and available offline, open **Restore a backup**, select **Choose file** and enter its passphrase. Close other Brújula tabs on that device and review the single confirmation before restoring. After confirmation, the button indicates activity and the restore phases appear below it, without estimated percentages.
4. Restoring replaces all portfolios and compatible settings in the browser; it does not merge them. Drive is not changed and automatic synchronization is paused on this device only; other devices keep their own settings. When you next synchronize manually, you must choose if Drive contains copies; if its history is empty, a new copy may be created. A pending Drive operation blocks restoration until resolved.
5. To undo, select **Recover previous version** in that same browser. This replaces active data with the previous compatible version and retains the version that was active in turn. Local recovery is unencrypted and is lost if browser data is cleared; it is not a substitute for the independent file.

Brújula validates the file and its integrity before activating data. A wrong passphrase or damaged file does not activate the backup. If a failure occurs after activation, the application says so after reload; review the data and local recovery before retrying. An earlier failure may also leave Drive synchronization paused even if active data has not changed.

The snapshot supports up to 256 MiB and requires additional temporary browser storage; creating the file also uses device memory. Temporary decrypted data is removed when the operation finishes, but an unexpected shutdown can leave it until the next operation, and deletion is not secure erasure. Offline use requires the application and its resources to have been loaded in that browser beforehand.

## Keep other backups

1. Use **Preferences → Data & backups** for the portfolio's supported data export, including transaction labels and monthly spending limits by label.
2. Separately export personal-finance preferences from their panel for an independent manual copy. Current encrypted Drive snapshots also include durable private wealth (including financial goals) and finance preferences.
3. Store both files securely and verify you can identify the intended portfolio and date.
4. Review scope and warnings before restoring; do not assume every setting is included.

Backups can contain sensitive financial information. Browser-private personal-finance exceptions require their separate exceptions file. Label economic classes (version 12) and monthly spending limits by label are included in supported Brújula backups; they are not part of that exceptions file. Drive excludes personal API keys, short-lived authorization and consent, caches, temporary view state and diagnostics.

JSON backup version 15 includes label-limit decisions. Version 14 added the portfolio description; versions 2–13 remain importable, but do not contain it. Monthly label limits were added in version 10, and market identifiers in version 13. When restoring a version 14 or later backup, the owner can explicitly choose to replace the active portfolio's description; otherwise it is left unchanged. The portfolio name is never changed by a JSON restore, and choosing an empty backup description clears the active description. Current Drive snapshots use a versioned format: they include durable portfolio records and relationships, cash balances, position adjustments, labels and limit decisions, market and assistant preferences, and durable private wealth (including goals), finance and display preferences. Browser/PWA restores them into IndexedDB. Older supported browser snapshots remain readable. If an older Drive revision cannot be restored, use a verified JSON backup from the previous version.

Local backups retain edited, fixed and excluded limits, but not automatically calculated amounts; recalculate them in **Personal finances** after restoring. Older limits with uncertain origins are retained as an exception pending review. Update every local device before sharing backups with these decisions. Older Drive revisions are not deleted automatically.

A JSON export from a linked portfolio contains the records shown in that view, but does not preserve the source links; restoring it does not recreate a linked portfolio. Use an independent encrypted backup or a Drive snapshot to retain those relationships. Before relying on cross-device recovery, restore a backup in another browser/PWA and confirm the linked portfolio and its sources are available.

When importing JSON into another browser/PWA portfolio, Brújula assigns new internal transaction IDs only where an ID already belongs to another portfolio. Financial data and source identities are retained, so reimporting the same backup into the destination does not add duplicates. Original-portfolio transactions remain unchanged; backup labels are matched to the destination's saved transactions. This does not change Drive restoration, which replaces the complete browser dataset rather than importing a portfolio.

Browser/PWA label assignments are restored in batches of up to 10,000. The maximum of five labels per transaction still applies. Restoration can finish partially across different data types or batches: read every warning before retrying.

## Optional encrypted Google Drive copy

The browser/PWA data on the current device remains the active copy in IndexedDB. Drive keeps an encrypted snapshot history. Automatic synchronization is off by default; if enabled, it requires a remembered passphrase and valid Google access. After reloading, reopening or expiry, choose **Reconnect with Google** in **Preferences → Data & backups**: this only renews access without synchronizing or creating a copy. Then you can select **Synchronize now**. No Google window opens in the background. Drive is not a substitute for a separate backup.

1. In the browser/PWA, open **Preferences → Data & backups**. Review the privacy and cost notices; expand **Privacy, limits and restore** for more detail. Choose a unique encryption passphrase of at least 12 characters, confirm it and accept the upload consent.
2. Opening **Data & backups** loads Google's sign-in library so the connection can normally start with one click. Google receives your IP address when the library loads; no sign-in or portfolio data transfer starts until you select **Connect and make first copy**. Then choose the Google account that should hold the copy. Brújula encrypts each snapshot on your device before uploading it to the app's private Drive data area. Google receives encrypted snapshot contents and visible file/revision metadata; the passphrase is never sent or stored by Brújula.
3. In another browser/PWA, use the same Google account and passphrase, then request synchronization. If copies differ, choose this device's copy or a Drive branch; Drive branches show their creation date and a short revision ID, and the device option says whether it has changes not yet uploaded. Brújula never merges them. If a review is pending and you open an editor, a notice warns that editing now will require choosing a copy.
4. If you enable **Synchronize automatically**, Brújula may check Drive, upload browser changes or load Drive changes without selecting **Synchronize now**. After reconnecting, it waits for the selected interval before the next automatic check. You can synchronize manually without waiting. When remote changes are loaded without local changes, the previous browser data is kept as recovery data. If both sides changed, nothing is overwritten: use **Review synchronization** to choose which copy to keep. When Drive needs reconnection or review, a floating notice links to **Preferences → Data & backups**. Disconnecting a device removes its local link and remembered passphrase without deleting the encrypted Drive history.
5. To return to a specific version, open **Manage copies and versions**. On a device not yet linked to Drive, first confirm the encryption passphrase and consent to encrypted storage, then choose the Google account that holds the copies. This authenticates history access; it does not create a copy. Revisions are listed by date and short ID; **latest in Drive** marks the newest copy in your Drive history and **this device's base** marks the version your browser data was built on (neither says whether the device has unsynchronized changes); you can restore a historical version too. Restoring replaces the active browser data without merging it and keeps the previous data in verified recovery backups. If an older revision is unsupported, use a verified JSON backup from the previous version.
6. The same manager can delete a current branch. Brújula removes its exclusive revisions and retains revisions shared with other branches. If that branch contains the entire history, confirming may delete every remote copy. Deletion can be partial if Drive changes or a request fails; close Brújula on other devices and authenticate the remaining history again before continuing.

Drive snapshots are captured, transferred and restored incrementally up to 256 MiB, rather than loaded as one large in-memory file. Snapshots also limit each record to 64 MiB. Temporary staging needs additional browser storage; staged plaintext is removed after the operation, but deletion is not a secure erase. The existing Drive history limit of 256 MiB encrypted and 256 revisions still applies.

On browser and mobile, the snapshot includes existing portfolios. If an earlier version left private records for a deleted portfolio, Brújula retains those remnants on the device but excludes them from new snapshots; restoring another copy retains the previous database as recovery data. Deleting a portfolio with the corrected version also deletes its associated private records, as the confirmation states.

Browser and mobile snapshots wait for ongoing personal-finance and wealth saves, including the automatic daily net-worth record, to finish. Genuine differences between saved preference versions still stop the copy rather than silently choosing one. If the warning persists, keep the browser data and existing backups; do not clear storage or reinstall to resolve it.

When preparing a protected restore, Brújula also checks and retains the local personal profile. If the data changes during review, check the copy again before continuing.

After a complete verification, **Data & backups** shows the number of revisions and encrypted MiB in that history and warns at 80% of either limit. The figures may have changed since that check and do not represent free space in the Google account. A new copy may not fit even before the warning. If verification fails, the previous figures are not presented as current. Brújula never deletes copies automatically.

During synchronization or copy management, the operation card identifies the active phase. When the application can count the work, it shows an exact percentage for local snapshot preparation or encrypted history verification. During transfer, upload or atomic activation, it shows an explicit ongoing state because those services do not expose a reliable total. The percentage belongs to the named phase, not the entire synchronization. Brújula continues to check that the history has not changed, and further checks may remain. Large browser databases are staged in bounded batches so the interface can continue responding between them. If a restore has already been activated but temporary staging cleanup or page reload is interrupted, Brújula keeps the restored data and recovery proof, explains that the restore should be checked after reopening, and does not request it again. After a restore or another-tab update, Brújula waits for private browser preferences to become ready before opening Market classifications. Durable Market instruments and comparisons return, while disposable closing-price caches may be absent; when a provider is configured, Brújula automatically reloads only the missing selected or linked series. If no Brújula copies remain in the selected account, the manager says so instead of opening the selector: the browser data remains intact and you can create a new copy using manual synchronization.

### Start a new history after deleting every copy

If you deleted all Drive copies, the device may still remember its last synchronized version. This does not mean another remote copy exists. Brújula checks the authorized account's history and, when it is empty, retains the local database and warns without automatically uploading it again.

1. Keep a separate export of the local data you want to save.
2. Under **Preferences → Data and backups**, click **Sync now** with your encryption passphrase.
3. In the single choice shown, select **This device** to start a new encrypted history. Cancelling leaves the data unchanged and creates no copy.
4. Wait for confirmation that the new encrypted copy has been verified, then check **Manage copies and versions**.

Before uploading, Brújula checks again that Drive is still empty. If a copy appears or the check fails, it stops without starting that upload; review the state before retrying. Do not clear browser data or reinstall to restart backups. Google Drive's connected-applications list does not replace Brújula's version manager.

### Resolve warnings without losing your data

If browser local storage fills up while saving Drive state, Brújula attempts to free only market caches and retries. Removed historical prices may need to be fetched again and may be unavailable offline. If space is still insufficient, an error is shown: keep a separate backup and free space before retrying; do not clear browser data, as this would also remove local data and recoveries.

Market also waits when a private-preference refresh starts during loading or saving, not only when the screen opens. This wait does not discard data or resolve genuine differences between classification versions; storage failures remain visible.

If browser and database classifications differ, open **Compare classification versions**, review both and choose which remains active. They are not merged. Before applying your choice, Brújula saves both versions in this browser; this requires durable storage and compatible browser locks. If either version changes during comparison, review them again. Close tabs running older Brújula versions before continuing: they may not apply the current checks and could overwrite changes.

With open positions, compare versions under **Overview → Market → Detailed analysis → Sector, region and currency exposure**. Without open positions, the warning is in **Classification backups** on the overview or its Market tab if there are past market transactions.

For a manual copy, open **Settings → Data & backups → Portable backups of private data** and choose **Export market classifications**. It includes exposure and cash-flow classifications for the active user and portfolio, not the entire portfolio. If versions were retained after resolving a conflict, you can also choose **Export market recovery** and select one. Keep these private files secure. To restore one, use **Import market classifications** and confirm replacement: the file must belong to the same user and portfolio and replaces both kinds of classification without changing transactions or balances.

If an older backup contains conflicting versions of finance or wealth preferences, synchronization stops without replacing local data. In **Manage copies and versions**, select that backup and the restore action; compare the two versions for each portfolio and choose which to keep. With your confirmation, Brújula creates and restores a new encrypted revision containing your choices. The original encrypted backup retains both versions. This uses space in your Google account and stops if the history or its limits cannot be verified.

If an ordinary upload is interrupted, use **Review pending upload** with the same passphrase. Brújula authenticates the complete Drive history without uploading again. If it finds the exact revision, it confirms the copy. If it does not, you can keep waiting or confirm that you want to stop waiting. This keeps local data and all Drive copies, pauses automatic sync and clears the device's previous synchronization base. Review the copies before syncing again. Without a synchronization base, Brújula cannot determine whether the local data has changed since the last sync. The earlier upload may still appear later as another branch; its absence is not proof that it failed. If the history cannot be authenticated, the operation stays pending.

If uploading a repair or branch resolution is interrupted, use **Review pending repair** with the same passphrase. Brújula will not repeat the upload: if it finds and authenticates the revision, it asks for confirmation before resuming the restore. If it has not appeared yet, you can keep waiting or stop waiting without deleting copies or changing local data. The earlier upload could still appear later; review the history again before syncing. If local data has changed, restoration stops and you can keep it to compare the copies again. Keep an independent backup as well.

An older browser/mobile recovery operation may also show **Review pending repair**. Before checking Drive, confirm that the current state should be archived: earlier recoveries are retained, but Brújula does not guess which one belongs to the operation. If you stop waiting, the active data remains unverified and is not uploaded until you review it or restore a verified copy.

Market provider and closing-price caches are gradually moved to this browser's local IndexedDB storage. An old cache is removed only after its copy is verified; if migration fails, it remains in place. These caches are not part of Drive backups and may need to be fetched again. Other caches and preferences may still occupy local storage.

In **Preferences → Data & backups**, Brújula shows the browser's estimated local usage and, when supported, lets you request persistent device storage. A granted request reduces the chance that the browser evicts the local database, but it is not an online backup. Keep the independent JSON export and an encrypted Drive copy; storage estimates and persistence decisions can change with browser or device availability.

If a browser/mobile restore remains pending, Brújula checks the restored data before resuming synchronization. Do not edit or clear the browser data while verification is pending. If prompted, enter the same passphrase and select **Check restore**, then authorize the linked Google account so Brújula can verify the encrypted history. If the recorded revision is missing, Brújula can use a uniquely matching current branch only after authenticating the complete history and matching the copy's contents. A historical restore also requires a matching authenticated base. This check does not upload or delete copies.

When loading restored personal-finance preferences, Brújula waits for any ongoing private-cache refresh. A temporary refresh is not a damaged-copy diagnosis; genuine concurrent changes and storage failures still stop that load and require review.

If verification cannot resolve it, **Recover a Drive copy** lets you choose another authenticated version; close other Brújula tabs on this device before confirming the replacement. Data is not merged and existing Drive copies are retained; a confirmed repair adds a new revision. Before proceeding, the browser retains the current data, its preferences and automation, the pending state and the previous recovery. You can also unlink while retaining that information, but the active data may be outdated or incorrect. A persistent notice blocks its upload until you recover a verified copy or explicitly confirm that you have reviewed it. If interrupted, check the operation again or choose another copy; do not clear browser data.

Protected recovery requires browser locks, durable storage and enough space; if unavailable, it stops without replacing data or unlinking. It accepts portable copies with complete preferences only. Protected recovery data remains in this browser: clearing browser storage deletes it, and there is currently no interface to restore it directly. Keep a separate backup of your data too.

If the check authenticates a stable history but cannot resolve the restore, **Local restore diagnostics** summarizes counts and matches, the historical base and the local proof without showing accounts, identifiers, fingerprints or financial data. Diagnostics do not modify copies and are not sent automatically: review them before sharing and do not include your passphrase or account screenshots. If there are zero revisions, the passphrase has not been checked against a copy. Authorization, decryption or history-stability failures show their own error instead of an empty-history diagnostic.

The avatar and account menu show the Drive state: not linked, checking or in progress, reconnect, offline, verification or review needed, error or unavailable, not checked, or checked. A ✓ means the last check succeeded with Google access still available; changes made afterwards may not yet be synchronized. Offline reflects the browser's network status, not a direct test of Drive. Open the account menu for an explanation and use its contextual action to go to **Preferences → Data & backups**. The action is disabled while loading or an operation is in progress; it does not itself sign in to Google or start synchronization. Opening the section does load Google's library and share your IP address, as explained above.

For older copies, verification accounts for optional screen-privacy settings added by newer versions. It still checks the complete restored content and stops on real local differences. After updating Brújula, use **Check restore** again if a previous check reported a different local projection; do not clear browser data or confirm unverified data just to dismiss the warning.

On a linked device, enter the passphrase and select **Remember the passphrase on this device**. It is saved locally even with automatic synchronization off or a restore awaiting verification. For a first link, storage requires Google authorization to identify the account. The phrase is available after refreshing or reopening the same app address in the same browser profile, including offline; reading it does not itself contact Google or start synchronization. Clearing site data, private browsing or browser storage cleanup may remove it, so keep an independent safe copy.

The passphrase is encrypted with a non-extractable AES-GCM key generated by the browser (Web Crypto) and stored in the browser's IndexedDB; the entry is bound to your Google account and is discarded if it is damaged or belongs to another account. It is never sent to Google or the server. Same-origin scripts could still use the key while the page is open, so disable the option on shared devices; disabling it, unlinking or resetting the passphrase deletes the key and the stored passphrase. Without IndexedDB or Web Crypto, a newly entered phrase stays only in page memory, without automatic synchronization or a plaintext storage fallback.

After Google authorization, Brújula keeps the short-lived OAuth access token only in the current page's memory, reuses it until shortly before expiry, and clears it when you unlink. It is not written to `localStorage` or `sessionStorage` and does not survive a reload or closing the page. Remembering the passphrase does not preserve Google authorization. The first operation in a page session, or one after expiry, may open Google's sign-in window; Google can reuse your active sign-in and prior consent when available. A new link or reconnect after unlinking lets you choose a Google account. The user section indicates a local account link, not a permanent OAuth token. To switch accounts, use **Unlink Google account from this device** in settings; this keeps the local database and remote encrypted copies.

If Drive is linked and no restore is pending, select the discreet **I forgot the passphrase** link beside the passphrase field in **Preferences → Data & backups**. After choosing and confirming a new passphrase, accepting encrypted storage, and acknowledging the data loss, Brújula shows how many copies it will delete. This removes only Brújula encrypted revisions found in the selected Google account's private app data; it does not delete other Drive files or browser data. Brújula then encrypts and uploads the browser data with the new passphrase. Close Brújula on other devices; they must reconnect with the new passphrase too. If Drive changes during deletion or a request fails, cleanup may be partial; repeat this reset and do not use normal synchronization until cleanup completes. A pending local restore must be reconciled before resetting. The history remains subject to the 256-revision verification limit.

Keep the passphrase somewhere safe: Google cannot recover it. The copy uses your Google account storage. Google currently describes standard Drive API use as free, but future overage charges are possible; this project has no billing account, and Drive has no automatic spend cap. Do not enable billing. Brújula never deletes revisions automatically; verification stops above 256 revisions or 256 MiB encrypted.

When you choose the local copy, Brújula writes an encrypted resolution revision that acknowledges all current Drive branches while keeping the local database contents unchanged. When you choose a Drive branch, Brújula restores that snapshot and retains the previous local database in verified recovery backups; any other Drive branches remain in encrypted history. The manager can also restore any version, including a historical one, on this device only. It does not upload copies unless you explicitly confirm the repair of conflicting preferences described above. Restoring the **latest in Drive** version without repair leaves the device in sync with it. Restoring an older version without repair keeps its data as a pending local change, and the next **Sync** publishes it as a single new revision on top of the latest one; if several branches exist, Sync asks you to choose. Earlier versions are not deleted. This is a choice, not a merge, and it applies only after Brújula authenticates the complete history and confirms it has not changed. If verification fails or exceeds its limits, synchronization stops without selecting or replacing a copy. The status identifies whether Brújula could not read the list, download a revision, decrypt it, or validate the history. If decryption fails, check that every revision uses the same passphrase; a damaged or incomplete revision may also be responsible. The verification check itself does not restore or delete copies. Keep a separate export before resolving important data.

## Important combination limitation

Financial ledgers survive supported backups, but combination source-history receipts do not. After restoring, do not re-add restored/cloned sources under new identifiers merely to bypass duplicate warnings. Older/restored combinations may block additions without reliable source history.

## Diagnostics and external pages

Some unexpected failures can generate a limited diagnostic stored in this browser. Diagnostics exclude financial records and original error messages and are not sent automatically. This is not a guarantee that every failure is captured.

The guide opens on GitHub in another tab. GitHub has its own privacy policy and may record visits; the app does not attach your records or identity to the guide URL.

**Related:** [Portfolios](Portfolios) · [Help](Help)

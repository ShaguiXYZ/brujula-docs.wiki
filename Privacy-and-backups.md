# Privacy and backups

[Home](Home) · **English** · [Español](Privacidad-y-copias)

## Know what is shared

- Local mode stores records on your device; it is not protected by a Google session.
- Hosted mode uses authenticated portfolio access. Sharing a portfolio exposes its financial records to permitted members.
- The installed Windows app is local mode: its SQLite file is stored in `%LOCALAPPDATA%\Brujula\data` and is not synchronized to the hosted website. The website continues to use its existing hosted storage.
- The local app needs internet to check and download an update after you approve it. Requested market symbols may be sent to the selected quote provider; portfolio transactions are not sent.
- Transaction labels and assignments remain private per user.
- Reading this public wiki neither signs you in nor grants portfolio access.

Do not post statements, account identifiers, screenshots with real identities, credentials or backups in public documentation.

## Keep two kinds of backup

1. Use **Preferences → Data & backups** for the portfolio's supported data export.
2. Separately export personal-finance preferences from their panel.
3. Store both files securely and verify you can identify the intended portfolio and date.
4. Review scope and warnings before restoring; do not assume every setting is included.

Backups can contain sensitive financial information. Browser-private classifications, budgets and recurring entries require their separate preference file.

## Important combination limitation

Financial ledgers survive supported backups, but combination source-history receipts do not. After restoring, do not re-add restored/cloned sources under new identifiers merely to bypass duplicate warnings. Older/restored combinations may block additions without reliable source history.

## Diagnostics and external pages

Some unexpected failures can generate a limited diagnostic for administrators. Diagnostics exclude financial records and original error messages; delivery depends on your mode and availability. This is not a guarantee that every failure is captured.

The guide opens on GitHub in another tab. GitHub has its own privacy policy and may record visits; the app does not attach your records or identity to the guide URL.

**Related:** [Portfolios](Portfolios) · [Help](Help)

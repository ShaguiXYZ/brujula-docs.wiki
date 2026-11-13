# Getting started

[Home](Home) · **English** · [Español](Primeros-pasos)

## 1. Understand your mode

| Local use | Hosted use |
| --- | --- |
| Records stay in a database on your device. There is no Google session protecting local access. | Sign in with Google. Application authorization and portfolio membership determine what you can open. |

Local information is not automatically moved to hosted storage when you sign in.

## Use the local Windows app

Choose this option if you want portfolio records to remain on your device instead of using the hosted service.

1. Download the [Windows 64-bit local app](https://shagui-finance.web.app/local-updates/brujula-windows-x64.zip) and extract the ZIP.
2. Run `Install-Brujula.cmd`; administrator permission is not required.
3. If you have been using Brújula from Visual Studio Code, provide the full path to its `data\brujula.sqlite` file when asked. The installer verifies and copies it; it does not change or delete the original.
4. Open Brújula from the Windows Start menu.

The installed app stores its database at `%LOCALAPPDATA%\Brujula\data\brujula.sqlite`, separate from files that are updated. It does not sync with the hosted website, which continues to work independently. Updates are checked against production only; Brújula asks before downloading and backs up the database before switching versions. Internet is needed for update checks and downloads. Portfolio records stay on your device; requested market symbols may be sent to the selected quote provider.

### Update while Brújula is open

When a production update is available, a notice offers **Update** or **Later**. Before updating, save pending work in **all open Brújula tabs**. The download is verified while the app is running; the service then restarts briefly and the tab that started the update reloads. Other tabs can offer a reload when they detect the new page. Keep the service window open, and check it if an update fails; the previous version and backup are restored when possible.

If your installation predates this feature, first restart Brújula and accept the update in its existing startup window after this feature reaches production. Updates after that can be initiated from the app.

## 2. Sign in, when required

1. Open your Brújula address.
2. Choose English or Spanish.
3. Select **Continue with Google**.
4. If you do not have application access, use the access request offered on screen.
5. After approval, use the available access-check/retry control or sign in again.

Approval is authorization, not evidence that an invitation email was sent. It does not automatically share someone else's portfolio.

![Brújula sign-in screen with the public user-guide link](https://raw.githubusercontent.com/ShaguiXYZ/brujula-docs/main/assets/login-en.png)

*Hosted sign-in appearance, rendered with no real identity. The public guide is available before signing in.*

## 3. Choose the correct portfolio

Review the active portfolio before importing or editing records. Creating a portfolio successfully selects it automatically. Start with a small, complete export and review its import preview.

**Next:** [Import your first records](Imports) · [Understand privacy and backups](Privacy-and-backups)

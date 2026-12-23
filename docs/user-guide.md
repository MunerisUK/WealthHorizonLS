# Getting started with WealthHorizon

This page gets you going. **Help** in the app has the whole manual, and
explains the page you are on.

Installing, updating and moving to another machine are in the
[README](../README.md). For using it away from home, read
[Reaching WealthHorizon from outside your home](remote-access.md) first.

> **Not financial advice.** The planning, tax and forecast pages work from the
> figures you enter. They help you think things through. They are not advice,
> a recommendation or a promise.

To open any page by name, press **Ctrl+K** (**Cmd+K** on a Mac).

## 1. Sign in and make it safe

1. Open WealthHorizon: on Windows, the **WealthHorizon** shortcut or
   `http://localhost:8082`; with Docker, `http://<your-server>:8082`.
2. Choose **Register**. The first account becomes the administrator, so make it
   yours. The set-up wizard then offers a sample household to look around in.
3. Paste in your licence key and click **Activate**. If you left it for later,
   it is under **System Admin → Licence & storage**.
4. Turn on **two-factor authentication** in **My Account**.

## 2. Bring in your accounts

- **From Microsoft Money, Quicken, Monarch or YNAB:** close the program, then on
  **Accounts** choose **⋯ → Import → From another program**. Check each
  account's type, currency and balance before you import. Nothing is created
  until you do.
- **From your bank:** on **Accounts**, choose **Import** and pick the file you
  downloaded (OFX, QFX, QIF, CSV or a PDF statement).
- **By hand:** choose **Add account** on **Accounts**.

If you bring in the wrong file, choose **Undo this import** when it finishes.

## 3. Back up

Back up before every update, and keep a copy somewhere other than the machine
WealthHorizon runs on. Open **Backup & Restore**:

- **Manual Backup** saves a file. If you set a passphrase, keep it safe: nobody
  can open the backup without it.
- **Schedule** makes backups for you. To write them to a folder as well: on
  Windows, choose **Back up to OneDrive**; with Docker, enter `/backups`, which
  is `data/backups` next to your `docker-compose.yml`, and copy that folder
  somewhere else.

## 4. Your licence

- The key works on one machine at a time. To change machines, follow
  [Moving to another machine](../README.md#moving-to-another-machine).
- When a licence ends, the version you have keeps working if it came out before
  the end date. A later version is read-only until you renew.
- You can always see and export your data.

## 5. Get help

- **Help** explains the page you are on.
- **Feedback** sends me a problem or an idea. It never includes an account name
  or a figure.
- If something went wrong, quote the **Reference** shown with the message, and
  attach the log: **System Admin → Settings → Log files → Download the last 3
  days**.

# Using WealthHorizon

This guide covers the main things you will do in WealthHorizon, from bringing
in your Money file to backing up. It is a starting point, not the whole manual:
every page in the app has a **Help** button that explains that page in more
detail.

Installing, updating and moving WealthHorizon to another machine are covered in
the [README](../README.md). Using it away from home is covered in
[Reaching WealthHorizon from outside your home](remote-access.md).

> **Not financial advice.** The planning, tax and forecast pages work from the
> figures you enter. They help you think things through. They are not advice,
> a recommendation or a promise.

## Contents

1. [First steps](#1-first-steps)
2. [Bringing in your Money file](#2-bringing-in-your-money-file)
3. [Accounts and transactions](#3-accounts-and-transactions)
4. [Payslips](#4-payslips)
5. [Prices and exchange rates](#5-prices-and-exchange-rates)
6. [Keeping documents with your accounts](#6-keeping-documents-with-your-accounts)
7. [Planning ahead](#7-planning-ahead)
8. [Tax and your estate](#8-tax-and-your-estate)
9. [Reports](#9-reports)
10. [Backups](#10-backups)
11. [Your licence](#11-your-licence)
12. [Help and feedback](#12-help-and-feedback)

---

## 1. First steps

1. Open WealthHorizon: on Windows, the **WealthHorizon** shortcut or
   `http://localhost:8082`; with Docker, `http://<your-server>:8082`.
2. Choose **Register** and create your account. The first account on a new
   install becomes the **System Administrator**, so make this one yours. A
   set-up wizard walks you through what the installation needs (its
   address, email, security and legal details), and at the end offers a
   **sample household**: the Smith family, with twenty-six years of their
   money, signed in to as `johnsmith`, so you can look around without
   touching your own figures. Delete `johnsmith` in **System Admin** to remove
   it.
3. Enter your licence key: WealthHorizon asks for it straight after you
   register. Paste it in and click **Activate**. (If you chose "I'll do this
   later", it is under **System Admin → Licence & storage → Activate on this machine**.) Until a key is active you can look around, but you cannot add or
   change anything.
4. Turn on **two-factor authentication**: open **My Account** (your name at
   the foot of the menu) and, under **Two-factor authentication**, choose
   **Enable**. It asks for a code from an authenticator app when you sign in.
   Your finances deserve it.

   - On a computer only you use, tick **This is a private computer** at the
     code step: that computer then asks for your password but not the code
     for 30 days (your administrator sets how long, from 0 to 90). **My
     Account → Security** lists remembered computers, with **Forget** and
     **Forget all**; changing your password, **Sign out everywhere**, or
     switching two-factor off or on again forgets them all.
   - Authenticator app not to hand? Tick **Email the code to my registered
     address instead**: a code that lasts 10 minutes and works once goes to
     your email (if your administrator allows it and email is set up).
   - WealthHorizon signs you out after a while without use, on every device
     (choose up to 60 minutes under **My Account → Security**; 30 unless you
     choose).

Finding your way around:

- The menu groups the pages by what you do: **Overview** (where you stand),
  **Money** (Accounts, Payees, Categories, Recurring, Cash Flow, the Month-end
  Plan and Renewals), **Portfolio**, **Tax**, **Planning**, **People &
  access**, **Tools** and **System**. It starts across the top; to
  move it, use the four-arrow **Navigation position** button beside your name
  and choose left, right, top or bottom. **Search** is at the top of
  **Tools**, where Money kept Find; the box in the top bar searches the same.
  The **WealthHorizon logo** takes you
  back to your home page from anywhere. **Help** is in the top bar. On a
  computer, **Ask Alfred** and **Quick Access** float at the bottom right, and
  every page leaves room at the bottom so nothing sits under them; on a phone
  all three are at the top beside the logo.
- There are three looks: **Light**, **Dark** and **Blue mode**.
- **Compact** row spacing is the starting point in every theme: with a mouse,
  each account and transaction is on one line, as in Money. On a phone, an
  account's transactions are two lines each (payee and amount, then date, type
  and balance); tap one to edit it, or use **⋯** at its end. **My Account →
  Text size and row spacing** sets the text size and switches to
  **Comfortable** if you prefer more room. Compact also tightens panels, cards
  and the total tiles at the top of pages, so more fits on the screen.
- The **Accounts** page has the title and its buttons on one line (including
  **Import**, for a bank file), with **Totals by currency** across the page
  beneath; the **ⓘ** at the end of the totals explains them. Where your
  accounts are in more than one currency, **Show totals in …** converts each
  section's total, and the grand total, into your household's currency, as
  Money does; **Show each currency** goes back.
- In a **US household** WealthHorizon uses US spelling and terms (Checking,
  Tax treatment, Favorites); everywhere else it uses UK spelling.
- **Quick Access** (the lightning-bolt button, or **Ctrl+K** / **Cmd+K**)
  jumps to any page by name.
- WealthHorizon works on a phone or tablet as well as a computer.

Other people in your household can have their own sign-in. Invite them under
**System → Family**. A child member can look at the household's accounts but
not change them.

Someone who keeps their money separately (a brother, say) can have a household
of their own on the same WealthHorizon: add them under **System Admin → Users
→ Add user**. A household licence counts people, 4 on Standard and 8 on Pro, whichever
household each is in.

## 2. Bringing in your Money file

Go to **Accounts**, open the **⋯** menu and choose **Import → From another
program**. As well as Money, it reads files from Quicken, Monarch, YNAB and
other programs.

WealthHorizon reads:

- a Money **`.mny`** file directly, including one with a password (it asks
  for the password)
- an Access `.mdb` / `.accdb` file
- an Excel export workbook, a `.qif` file, or a `.csv` **Account Transactions**
  report from Money

**Close Money first.** WealthHorizon reads the `.mny` file itself, so Money
does not need to be open, and it is best closed (with OneDrive finished
syncing) before you choose the file. The file is read once, when you choose
it, so typing the password afterwards still works if the file changes. If the
file cannot be read at all, WealthHorizon says so: close Money, then choose
the file again.

Nothing is created until you have checked it. The review screen lists every
account with what WealthHorizon thinks it is, worked out from the name and the
file. For each one you can change:

- **Type**: current, savings, investment, retirement, credit card, loan,
  mortgage and so on
- **Wrapper** (**Tax treatment** in a US household): ISA, Cash ISA, Lifetime
  ISA, SIPP, a 401(k), an IRA, or none
- **Currency** and **Jurisdiction** (where the account is held), and whether it
  is **Offshore**

If most of your accounts are outside the UK, set the **Default jurisdiction**
and **Default currency** at the top once rather than changing every row.

**Check the balances before you import.** Each account shows the balance it
will have, worked out the way Money works it out, so you can compare it with
Money line by line:

- a cash account is its opening balance plus its transactions
- an investment account is the value of what it holds, not the sum of its
  transactions
- the **Not counted** column shows Money's scheduled items that were never
  entered. They come across, but no balance counts them, just as in Money.

**Undo an import.** If you brought in the wrong file, or the right file into
the wrong account, press **Undo this import** on the import's last screen, or
**Undo** beside it under **Import Profiles**. It removes exactly what that file
added and leaves everything else, and what it removes is kept under **Recently
deleted**. It is not offered once any of the file's transactions has been
reconciled.

**Regular loan payments.** Each scheduled loan payment in your Money file
comes across as a loan payment on **Recurring**: one payment from the account
it is paid from that splits itself each time into the period's interest, the
principal and any extras such as escrow. A Money file does not hold the loan's
interest rate, so add it on the loan account. Nothing is posted until you press
**Enter payment** or switch it to post automatically. To set one up by hand:
**Recurring → New loan payment**.

Splits, memos, payees and categories all come across, and Money's
`Parent : Child` categories become a proper hierarchy. Money's **EXPENSE** and
**INCOME** are not brought across as categories: each category is filed at the
top level as an expense or an income category, as Money had it. A category
that differs from one you already have only in capitals, punctuation or
spacing joins the one you have. Money's **Category Group** comes across for the
groups named so far, and an account's number comes across where Money kept it
readable (the import says how many were scrambled, so you can type them in). Closed accounts come
across too, closed, with their history; switch on **Show inactive** on
Accounts to see them.

**What didn't come across.** Each `.mny` file you read makes an **import
report** you can save and send on: what came in, what was left out and why,
and every Money table and field in your file that the import doesn't read
yet, with how many records hold something there. It lists names of fields
and counts only, never amounts, names or memos. Choose **Download import
report** on the review screen or when the import is done; the first step of
Import lists your last few reports to download again.

A large file can take several minutes. The import runs in the background with
a progress bar, and a second import cannot start while one is running.

**When it finishes, each cash account is checked against Money at every
year-end.** For an account that differs, the result names the first year its
balance parts company with Money's, with both balances and that year's
entries, and a link opens those entries, so you go straight to what is wrong.

If you need to clear everything and import again, use **Start again** under
**Backup & Restore → Restore** (My Account and System Admin link to it). Tick
**Keep my categories, payees, rules and account settings** first if you want
to keep them: only your accounts, transactions, investments and plans are
cleared, and the next import starts each account from the settings it had.
Start again takes a complete backup first, which you will find under **Backup
& Restore → Snapshots**, and shows which step it is on.

## 3. Accounts and transactions

**Accounts** lists everything you hold, in sections: current accounts,
savings, investments, pensions, property, credit cards, and loans and
liabilities. To put the sections in another order, choose **⋯ → Arrange
sections**. Open an account to see:

- **Transactions**, with a **running balance** on every row, as in Money. If
  your statement and WealthHorizon disagree, look for the row where the two
  balances part company.
- **Holdings**, for investment accounts: what you hold, its price, value, cost
  and gain or loss. Beside the tabs, an investment account names its cash
  account: each buy takes its money from there, and each sale or dividend pays
  into it. Choose **Cash** to see that register.

From an account you can **Add**, **Edit** and **Split** transactions, and move
money between accounts. Checking, savings and card registers read as Money
does, with **Num** after the date and money out and in as **Payment** and
**Deposit** columns; **⋯ → One Amount column** switches back. A transaction, an account or a regular item (from
Recurring or the Month-end plan) you delete can be brought back from
**Accounts → ⋯ → Recently deleted**. A split keeps its total fixed and counts down what is
left to allocate, so you cannot save one that does not add up.

**Categories** shows the whole list on one screen, as Money does: Expense,
then Income, A–Z, each subcategory under its parent, with its Category Group,
tax line and number of transactions. Choose one to rename it, set it to
income or expense, or change its group, beside the list; **New**, **Move**,
**Merge into** and **Delete** work from the same screen. When you type a new
category, here or in a transaction, WealthHorizon tells you if you already
have one like it, and **Tidy up** lists likely duplicates to merge.

Lists delete by ticking: tick one or many entries (in an account's register,
choose **Select** first; the box in the heading ticks them all), then choose
**Delete** once above the list.

To add statements after the first import, use **Import** with a file from your
bank. Common formats work, including OFX, QFX, QIF, CSV and PDF card
statements. Rows you have already imported are recognised and skipped. Where a
row is one side of a transfer whose other side is already in another account,
the import asks whether to link the two as one transfer, keep them apart or
skip the row; nothing is linked without your yes. A Money file that holds both
sides of a transfer brings them in as one transfer.

**Your investments on one page.** **Portfolio → Portfolio Manager** shows
every holding as Money's Portfolio Manager does: each account a heading, its
holdings beneath, its cash and its total. **Customise view…** chooses the
accounts, the columns (Money's, and more from your trades and prices, such as
total return over a week to three years), the grouping and the sort, and you
can save the layout under a name. On a computer or a tablet the page
scrolls as one, as Accounts does, and the column headings stay just under the
page title down to the last holding; only a layout with more columns than the
screen is wide scrolls in a box of its own. **Find** narrows the page to the
investments whose name, symbol or memo has what you type, and the totals
follow. **Portfolio Quick View** is the shorter summary, and can include your
bank accounts.

**Watch accounts**, as in Money: an investment account with nothing in it
can be made a watch account with the **Watch account** switch in its
settings, and importing a Money file brings its watch account across as one,
with its investments and their memos, and its notes ("-- NOTE --") as note
rows. If the account holds anything, Save (or
the import's finished screen) says what, and nothing changes until you've
dealt with it, for example with **Delete all transactions**. It follows investments without holding any, and is marked with
binoculars. On Portfolio Manager each investment it watches shows its price,
change, returns and your memo, with no quantity or value, and it adds nothing
to any total. Add one with **Watch an investment**; the ✕ on a row stops
watching it.

**Notes kept in Money as investments.** If you kept notes in Money as made-up
investments named "-- NOTE --" (a beneficiary, a cash sweep), they come across
with their memos and show as rows at the top of their account on Portfolio
Manager, as Money shows them, in any investment account or watch account.
They hold nothing, so no figure changes, and they are never listed among the
instruments without a price. A note is known by its name: an investment
whose name starts with dashes and the word NOTE, with any marks before them
("➽ -- NOTE -- Medicare"). Anything else is an investment, even at nought. To have them behind the **ⓘ** beside
the account's name instead, untick **Show notes as rows, as Money does** under
**Customise view**.

**Dividends and reinvested dividends.** Each holding on an investment
account has its own menu, as in Money: right-click it, or choose **⋯** at the
end of its row (a long press on a phone). It records a buy, a sell, a dividend
or a reinvested dividend with the instrument already chosen, and opens the
holding's activities, price history and details. The same menu is on
Portfolio Manager and the Dividend Tracker. A reinvested dividend asks for the
dividend, the shares bought and the price (give any two and it works out the
third), and is saved as two linked entries: the dividend paid into cash as
income, and the buy of the shares out of that cash. Deleting either deletes
both. To have an account reinvest every dividend, turn on **Reinvest
dividends** in its settings; a holding's menu can say yes or no for that
holding alone. Dividends count as income in Income and Spending and the
other income reports.

**Checking an investment account's cash.** On an investment account with a
cash side, **⋯ → Check the cash side of trades** lists trades and dividends
whose cash entry is missing or wrong and puts right the ones you tick.
**Reconcile cash** compares the cash balance your provider reports with
WealthHorizon's and helps you find the difference; each investment account
shows whether it is reconciled beside its balance.

If you hold shares with **Trading 212**, you can connect it with an API key
and your holdings are fetched for you. Create the key **read-only** in the
Trading 212 app: WealthHorizon only ever reads, but a key created with trading
permissions could place orders in anyone's hands.

**Tools → Bank Connections** brings automatic downloads together:
**SimpleFIN** for US banks and brokers, **Trading 212**, and **Open Banking**
for UK banks where your administrator has set it up. Automatic connections are
part of the **Pro** edition; on Standard you import your bank's files as
above.

## 4. Payslips

When your salary arrives in an account, you can split it into the lines on your
payslip: gross pay, tax, National Insurance, pension and so on.

- **From a PDF.** On the pay transaction, click the **PDF icon** and attach the
  payslip. WealthHorizon reads the pay lines and deductions and shows each one
  beside the amount your bank actually paid. Nothing is changed until you
  apply it, and you can only apply it when the lines add up to what was paid.
  This works with payslips your employer's payroll system produced as a PDF. A
  scan or photo of a paper payslip will not read.
- **Without a PDF.** Open the transaction, choose **Split…** and then **Split
  it as a payslip**, and type the lines in. If you have split an earlier
  payslip on the same account, **Use last payslip's lines** fills them in for
  you to check.

Use the transaction that is already in the account. Do not create a new one
for the payslip, or your pay will be counted twice.

## 5. Prices and exchange rates

**Prices** keeps the prices of your shares and funds, and **FX Rates** keeps
your exchange rates.

Exchange rates are **kept by date**. When you add a new rate, older
transactions keep the rate that applied on their own date, so your history
does not change behind your back. If you hold accounts in more than one
currency, this is the part of Money that WealthHorizon does differently.

- Press **Update prices** to fetch the latest prices and rates. It tells you
  which ones it could not update, and why.
- Automatic updates are **off** until you switch them on, because they contact
  outside price sources on a timer.
- An account in a currency with no exchange rate on file is **left out** of
  your totals and named, rather than added in at a guess. Add the rate and it
  joins.

## 6. Keeping documents with your accounts

- Every account has a **Documents** card. Attach statements, contract notes,
  policies, anything that belongs with that account.
- **Tools → Documents** lists everything in one place. Files can be up to
  25 MB, and you can link each to an account and add a note.

Documents are stored with the rest of your data (on Windows, in
`C:\ProgramData\WealthHorizon`; with Docker, in the `data/documents` folder
next to your `docker-compose.yml`), so include them in your backups.

## 7. Planning ahead

- **Planning** is a guided set of questions that builds an indicative plan. You
  choose the kind of plan first: traditional retirement, early retirement
  (FIRE), financial independence while still working, semi-retirement, or
  selling a business. It only asks what applies to you and fills in what it
  already knows from your accounts.
- **Advanced Planner** is the same engine with every assumption in your hands.
  You can carry your answers across from Planning.
- **Pension Calculator** gives a quick answer: pick the age you stop work and
  how much tax-free cash you take, and it shows what that leaves you each
  month.
- **Cash Flow** shows what each account will hold, day by day, so you can see a
  shortfall before it happens.
- **Goals** tracks what you are saving for, from the account the money sits in.

## 8. Tax and your estate

This is where a lot of the work in WealthHorizon has gone, with the UK first.

- **Tax** models income, dividends and capital gains for a person and a tax
  year. Its **Residency** tab records where each person was resident and
  domiciled over time, and **Days present** counts days in each country against
  the residence tests (the UK Statutory Residence Test among them). Useful if
  you live, work or hold money in more than one country.
- **Tax lines.** On **Categories**, mark the categories a tax return asks
  about and choose the line each one feeds: a short set for the US or the UK,
  plus any lines of your own (a Schedule C business, a spouse's W-2, a second
  property). **Export categories (CSV)** and **Import categories (CSV)** move
  the whole list in and out of a spreadsheet; an import is previewed first.
  Importing a Microsoft Money file brings Money's tax categories and their
  lines with it.
- **Tools → Tax Software Export** adds up a tax year by tax line, Personal or
  Business, as a TXF file for US tax software such as H&R Block or TurboTax,
  and as a CSV for anyone. Anything it cannot put in the file is listed so
  you can enter it by hand.
- **CGT Optimiser** helps you use your capital gains allowance, lot by lot.
  Gains inside an ISA or pension are left out, because tax cannot reach them.
- **Irish funds**: a fund or ETF domiciled in Ireland is taxed as if sold every
  eight years. **Tax → Ireland** lists when each holding's next one falls.
- **Estate & IHT Planner** models your estate and a possible inheritance tax
  bill, including gifts and reliefs, from your accounts as they stand today.
- **Renewals** reminds you of things that cost money when they lapse:
  insurance, the MOT, a fixed rate ending.
- **Nominees** lets you name someone who can see (but not change) your accounts
  if you cannot. If they have their own sign-in on the same WealthHorizon,
  **Viewing: My accounts** at the top of the page lets them switch to your
  accounts and back without signing out, with the same waiting period and
  code. You choose how long their access lasts (1, 7, 30 or 90 days, or **No
  end date**, for example under a lasting power of attorney) and, if you like,
  how often to be emailed a reminder while it is open. Every time you sign in,
  a bar says who can see your accounts and until when, with **End access now**.
  **Readiness** checks whether your affairs would be usable by
  someone else on the day they are needed.

## 9. Reports

**Reports** has the reports Money users will know, among them income and
spending, spending by category and payee, budgets, account balances, loan
terms, investment performance and tax-related transactions. You can customise
a report and print it or save it as a PDF.

**Monthly Income and Expenses** is Money's cross-tab: each category down the
side, income above expenses, the months across, with a total for every row and
column and what was left each month. **Investment Income** is the same layout
for what each investment paid in dividends. In **Customise**, **Columns**
turns the months into quarters or years.

**Tax Summary** puts one person's tax year together from your own records:
where they are recorded as resident and the days they recorded in each
country, with anything inconsistent marked as worth checking; their income,
deductions and tax already paid under each tax line, by the country each
account is in; and the household's capital gains. **Open in the Tax
calculator** takes the figures to the calculator, and you can choose to see
its estimate on the summary. It is information from your own records, not tax,
legal or financial advice, and it does not decide residence or what you owe.

**Wealth Report** produces a summary of everything you hold at a point in time.

## 10. Backups

Back up before every update, and keep a copy somewhere other than the machine
WealthHorizon runs on.

Go to **Tools → Backup & Restore**:

- **Manual Backup** saves your data as a file. You can encrypt it with a
  passphrase. Do not lose the passphrase: nobody can open the backup without it.
- **Schedule** makes backups automatically, daily, weekly or monthly.
- **Restore** brings a backup back.

**All data** is the whole household: accounts and transactions, investments
and their trades, valuations, loan details, plans and pensions, recurring
items, budgets, goals and your documents. Restore it on another computer and
everything is there. Backups made by earlier builds still restore.

**How many are kept.** As Money did, a schedule keeps the newest backup of
each of the last so many days, weeks and months. You choose the numbers under
**Keep** on the **Schedule** tab; they start at 7 days, 6 weeks and 24 months,
about 35 backups reaching two years back. This applies to the schedule's own
backups, in WealthHorizon and in its folder. Backups you take yourself, and
the one taken before **Start again**, are never removed by it.

**A backup when WealthHorizon stops.** On Windows, WealthHorizon also takes a
backup when it stops (for an update, a restart or the computer shutting
down), as Money did on exit, unless one was taken in the last hour. It needs
a schedule, and goes wherever the schedule's backups go. Switch it off with
**Also back up when WealthHorizon stops** on the **Schedule** tab.

- **Snapshots** keeps the backups stored inside WealthHorizon, including the
  one taken before **Start again**. **Download** saves one as a file.

For a scheduled backup to land outside the database, choose **Also write a copy
to a folder**:

- **On Windows with OneDrive,** press **Back up to OneDrive**. It makes a
  WealthHorizon Backups folder in your OneDrive and writes each scheduled
  backup there, encrypted with your backup passphrase.
- **With Docker,** enter **`/backups`**. That folder is `data/backups` next to
  your `docker-compose.yml`. Press **Check the folder** before saving, then
  copy `data/backups` (and `data/documents`) to another disk, another machine
  or a cloud drive.

A backup on the same disk as the database will not help if that disk fails.

The database does not shrink when you clear data, for example after **Start
again**: it keeps the space for reuse, and Start again stores a complete
backup first. **System Admin → Licence & storage → Where your data is** says
how much of the size is backups, and **Give the space back** compacts the
database and shows the size before and after.

**Take everything away**, on **Backup & Restore**, gives you your records as
CSV files any spreadsheet opens, as JSON for another program, and as a PDF
summary to read or print, whatever the state of your licence. The documents
themselves stay in a backup.

**Download my data**, under **People & access → Account Access**, gives you a
file of everything WealthHorizon holds about you and your household at any
time.

## 11. Your licence

- You activate your key once, under **System Admin → Licence & storage**. The key works
  on one machine at a time. If a key is refused, the Licence card says why in
  plain English (for example, that it is already in use on another
  installation and how to release it there) and what to do.
- WealthHorizon checks the key with the licensing service from time to time.
  If your server is offline for a while, it carries on working for a grace
  period before it needs to check in again.
- **A licence buys updates; the version you have keeps working.** When a
  licence ends, a version released before its end date keeps working for good,
  and the Licence card says updates have ended. A version released after it is
  **read-only** until the licence is renewed: you can still sign in, see
  everything and export it, but not add or change anything. Your data is never
  locked away from you.
- If the licence provider reports your key as expired without saying when, the
  Licence card says so and when it last checked. If you have renewed, press
  **Check now**.
- Moving to a new machine: **System Admin → Licence & storage → Move this licence** on
  the old one first, then activate the key on the new one. The
  [README](../README.md#moving-to-another-machine) has the full steps.

## 12. Help and feedback

- **Help**, in the top bar, explains the page you are on: each entry is a
  short heading you tap to read, with **Show all** for the rest.
- **Ask Alfred**, the chat button (bottom right on a computer, at the top on
  a phone), answers questions about your own money in plain words: what you
  spent on subscriptions this month, which bills are due, how your net worth
  has changed, how your investments have done. Ask it why a figure on the page
  is what it is, and it shows you the working; on a page with figures it
  offers **Why is a figure on this page what it is?** to start. It works with AI switched off; if
  you switch it on under **AI Assistance**, your AI model is sent only your
  question, never your figures.
- **Feedback**, the speech-bubble button beside Help, sends me a bug report or
  an idea from any page. It includes the build number, the page, your browser
  and the last error the app saw, so I can usually fix a problem without
  needing to ask you questions. It never includes an account name, a figure or
  your licence key. **My reports**, underneath, shows where each of your
  reports has got to.
- After your first import that works, and when your first forecast has
  loaded on the Planner, the app asks once how it went. It sends the build and
  the page, and none of your figures; **Not now** stops it asking on that
  device.
- **Log files.** WealthHorizon writes one log file a day of what it did:
  start-up, each change and each failure, imports and Start again step by
  step, and licence checks. It never holds a figure, a name, a password or a
  key. When something has gone wrong, go to **System Admin → Settings → Log
  files**, press **Download the last 3 days** and attach the file when you
  write to me. Files are kept for 30 days unless you change it there (1 to
  365). On Windows they are in `C:\ProgramData\WealthHorizon\logs`; with
  Docker, in `data/logs` next to your `docker-compose.yml`.
- **An error reference.** When something fails on the server, the message
  ends with a short reference such as `Reference a1b2c3d4`. Quote it when you
  report the problem: the same reference is in the log file, beside what
  happened.
- **About WealthHorizon** (click the build number at the top) shows your
  build number, with a button to copy it when you write to me, and a link to
  the releases page, where every new build and its notes are.
- **What's new** in the app lists the changes in your build, and WealthHorizon
  tells you when a newer build is out.
- **Privacy & connections**, under Tools, lists every connection WealthHorizon
  makes to the internet: what it is, where it goes, what it sends and whether
  it is on by default.

Please use the Feedback page rather than a public issue on GitHub for anything
that involves your data. Public issues here are only for problems installing or
updating.

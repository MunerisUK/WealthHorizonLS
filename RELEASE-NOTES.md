# Release notes

What changes in each build of WealthHorizon. The newest is at the top.

Every release on the [Releases](https://github.com/MunerisUK/WealthHorizonLS/releases)
page also carries **release-notes.html**: download it and open it in your
browser to pick any release and see what it fixed and what it added. This page
has the same notes as plain text.

Builds come two ways:

- **Windows:** an installer, `WealthHorizon-Setup-B….exe`, on the
  [Releases](https://github.com/MunerisUK/WealthHorizonLS/releases) page. To
  update, run the newer installer over the top.
- **Docker:** an image tag with the build's name, for example `B1378`. To run a
  particular build, set `WH_TAG` in your `.env` file (see
  [Updating](README.md#updating)).

Back up before every update.

---

## B1758

*9 December 2026*

- **Windows:** `WealthHorizon-Setup-B1758.exe` on the
  [B1758 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1758).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1758`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **An update survives a dropped connection (Docker and NAS installs).** A build
  that lost its connection while downloading packages stopped the update and
  could leave one new image beside one old one. Downloads are now retried for
  longer; if either image still fails to build, both are put back as they were
  and nothing is restarted; and a build that fails on the network is tried once
  more on the machine's own network, which is then kept for later builds. Option
  21 in the operations menu shows and changes this.
- **Reinvested dividends from a Money QIF file keep their shares.** Money's
  "ReinvDiv" (and its reinvested capital gains and interest) came across as a
  cash dividend: the shares it bought never arrived and the cash went up
  instead. They now come across as reinvested dividends, with their shares at
  the dividend as their cost, and the cash does not move.
- **A dividend typed into an investment account names the holding that paid
  it.** Without one it reached no dividend report, and on an account with a cash
  register it moved no cash. The form now asks for the instrument, and the
  dividend counts in the Dividend Tracker, dividend tax and the holding's
  income, and is paid into the cash register.
- **A reinvested dividend no longer lowers the account's cash.** On an
  investment account with no separate cash register, typing one took its amount
  out of the cash with nothing paid in.
- **US dividends count every cash dividend.** The 1099-DIV figure on Capital
  gains left out each dividend paid into an account's cash register.
- **Portfolio Manager scrolls once, and keeps its headings to the last row.**
  The table scrolled in its own box with its headings pinned, then near the
  bottom the page scrolled on and took the headings away. The page now does the
  scrolling, as on Accounts, and Symbol, Name, Market value and the rest stay at
  the top all the way down. On a tablet the cells are a little tighter so the
  columns fit. Only where more columns are chosen than the screen is wide does
  the table still scroll in its own box.

Added or enhanced:

- **Payees sort by their headings, and show how many transactions each has.**
  Click Payee to sort A to Z, and again for Z to A, as the headings on Accounts
  do; click Transactions, a new column, for the busiest first, and again for the
  fewest. The Sort drop-down beside the search box has gone. On a phone, where
  there are no headings, Sort by and an arrow above the list do the same, as on
  an account's register.
- **The operations menu says which machine it is on.** The first line of
  `wh-ops.sh` now shows the server's name and addresses, so a live machine and a
  test machine can be told apart before an update or a restore.
- **A reinvested dividend is a dividend and a buy, linked.** As in Money, it is
  now saved as the dividend paid into the account's cash, as income, and the buy
  of the new shares out of that cash, so only what is left over stays. The two
  are one: deleting either deletes both. Reinvested dividends saved before this
  build have been turned into the pair once, with the same holdings, cost and
  dividend income; on an account with a cash register the dividend in and the
  buy out now show there too.
- **Dividends count as income in Income and Spending.** A dividend paid into an
  investment account's cash register was left out of Income and Spending, the
  Monthly Income and Expenses cross-tab, the Transactions report and the
  tax-line report, and counted only in the Dividend Tracker. It now counts in
  each, once, under its category, reinvested or paid out; the shares a
  reinvested dividend bought are not spending. Income figures for a period with
  dividends will be higher than before by those dividends.
- **Record a reinvested dividend in one form.** Add → Dividend → Reinvested asks
  for the dividend, the shares bought and the price (give any two and the third
  is worked out), with a dealing charge and tax withheld if there were any. It
  shows what is left in cash and says in a sentence what it will record before
  you save. The separate Re-invest Dividend type has gone from the list. Opening
  either half of a reinvested dividend opens this form.
- **A holding has its own menu, as in Money.** On an investment account's
  Holdings, ⋯ at the end of a row, or a right-click on it (a long press on a
  phone), offers Record a buy, Record a sell, Record a dividend and Reinvest a
  dividend, each with the instrument already chosen, and See investment
  activities, Price history and Investment details. The same menu is on
  Portfolio Manager, opening the holding's own account on the action, and on the
  Dividend Tracker, to record or reinvest a holding's next dividend.
- **Mark an account or a holding as reinvesting dividends.** Reinvest dividends
  in an investment account's settings applies to every holding in it; a
  holding's menu can say yes, no or as the account for that holding alone.
  Record a dividend then opens on Reinvested for it, and importing a broker's
  file links a dividend and a buy of that holding on the same day as one
  reinvested dividend.

## B1740

*8 December 2026*

- **Windows:** `WealthHorizon-Setup-B1740.exe` on the
  [B1740 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1740).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1740`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **A note is no longer listed as an instrument without a price.** After a Money
  import, notes were counted among the instruments "without a price" and offered
  to Check tickers. They are left out now; the investments you watch are still
  listed.

Added or enhanced:

- **Where new builds are, on the About page.** About WealthHorizon (click the
  build number) now links the releases page, where each new build and its notes
  are, whether you are signed in or not.
- **Notes kept in Money, recognised by name.** An investment whose name starts
  with dashes and the word NOTE ("-- NOTE -- Medicare", with any marks before
  it) is a note: it comes across from Money in any account, a watch account
  included, shows as a note row with its memo on Portfolio Manager, and adds
  nothing to any total. Anything else is an investment, even at nought.
- **Portfolio Manager keeps its column headings in view.** On a computer or a
  tablet, Symbol, Name, Market value and the rest stay at the top of the table
  however far you scroll, as they do on Accounts. On a phone each holding is a
  card with its own labels, as before.
- **Search is under Tools.** It moved from Overview to the top of Tools, where
  Money kept Find. The box at the top of every page searches the same.
- **Payees are in alphabetical order, and sort as you choose.** The list is A to
  Z by name. Sort, beside the search box, turns it round to Z to A, or orders it
  by how many transactions each payee has, most or fewest first. The list has
  headings, Payee, Web site, Save and Logo, and each column lines up under its
  heading on every row, the logo beside Upload. On a phone each payee stacks as
  before. Past 300 payees it says it shows the first 300, not the busiest, as
  the order is now yours.

---

## B1734

*8 December 2026*

- **Windows:** `WealthHorizon-Setup-B1734.exe` on the
  [B1734 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1734).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1734`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **Alfred finds your groceries however you filed them.** Asking "How much did
  I spend on groceries last month?" answered "no spending" unless a category,
  payee or memo had the word "groceries" in it. Alfred now also counts
  payments to the supermarkets WealthHorizon recognises, as the Spending by
  Kind report already did, and the same for eating out, petrol, energy,
  insurance and other kinds of spending. It says how many payments it counted
  by the name, and when it finds nothing it says what it looked for.
- **Alfred says why it found nothing.** "I found no spending on groceries last
  month" could mean nothing is recorded for those dates, or that it is
  recorded under another name, and Alfred did not say which. It now does: it
  either gives the date of the latest transaction it has ("anything since then
  has not been imported or entered yet"), or says how much you spent in the
  period, the categories most of it is filed under, and what it looked for.
- **Notes in a Money watch account come across.** Notes kept in Money as
  made-up investments named "-- NOTE --" in a watch account (such as a Notes
  account) were left out with the watch account's other records, so they never
  appeared, and the finished screen said none of the transactions were
  imported. They now come across with their memos and show as note rows at the
  top of the account on Portfolio Manager, and the finished screen says how
  many notes came in.
- **The backup when WealthHorizon stops now runs on Windows.** When the
  service stopped (for an update, a restart or the computer shutting down),
  the database shut down at the same moment, so the backup found nothing to
  back up and the log said "Backup on stop failed". The database now waits
  until the backup is done before it stops.

---

## B1724

*7 December 2026*

- **Windows:** `WealthHorizon-Setup-B1724.exe` on the
  [B1724 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1724).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1724`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **A restore keeps your categorisation rules and reconciliations.** Restoring
  a backup used to remove the rules that sort transactions into categories,
  your statement reconciliations (so no transaction was ticked off against a
  statement any more), plan baselines and a few other records, without saying
  so. A backup now carries them and a restore puts them back. A backup taken
  before this version does not hold them: take a new one before restoring an
  old one over a household whose rules you want to keep.
- **Importing a password-protected Money file no longer says WealthHorizon
  can't be reached.** After you typed the password, your browser read the file
  from the disk again to send it, and if Money (open beside it) or OneDrive
  had changed the file in between, the browser refused, and the page said
  "Your browser could not reach WealthHorizon". The file is now read once,
  when you choose it, and that copy is what is sent. A file that can't be read
  at all now says so, and to close Money and choose it again. Money doesn't
  need to be open to import: it's best closed.

Added or enhanced:

- **Connect your own assistant.** Where your administrator allows it, an
  assistant you already use can read your records over MCP at `/api/mcp`, with
  an access token from My Account. It only reads, sees only what you can see,
  and is never given dates of birth or a contact's phone or email.
- **The assistant does not recommend investments.** Ask Alfred what to buy,
  sell or hold and it says it cannot recommend that, and offers what it can
  answer. An explanation from a connected model that reads as a recommendation
  is no longer shown; you get WealthHorizon's own breakdown.
- **Tax calculators without signing in.** The sign-in page has a link to quick
  tax estimates for the United Kingdom, Jersey and Jamaica. Pick a country,
  type the year's amounts and see the tax and each step that led to it. No
  account is needed, nothing you type is saved, and it is an estimate from
  template rates, not tax advice.
- **Every export is in the household's activity.** Household activity on the
  Family page now lists each file a member takes away, in words: the list of
  accounts, an account's transactions, a report spreadsheet, a plan report,
  prices, tax software figures and the rest, beside the household export, the
  estate pack and backups. It says what kind of file left and who took it, not
  which account. A table saved as CSV straight from the screen is made in your
  browser and is not listed.

---

## B1714

*7 December 2026*

- **Windows:** `WealthHorizon-Setup-B1714.exe` on the
  [B1714 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1714).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1714`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **A pension in another currency is counted at what it is worth.** A pension
  or income entered in euros or dollars went into the plan, and its tax, as
  the same number of pounds. It is now converted at the latest exchange rate,
  so a plan with foreign pensions will show different income than before.
- **A backup now carries your reminders, estate records and more.** Dated
  events on Renewals, the tax calendars you switched on, your will and gift
  records, saved import mappings, scenarios, saved reports and alert rules
  were left out of a backup, so a restore on another computer came back
  without them. They are in it now, and a document keeps what it is and what
  it is filed with.
- **A report could not be saved as a spreadsheet once a licence had lapsed.**
  With the evaluation over or a licence unconfirmed, Export to Excel on a
  report was refused although nothing else about reading your data was. It
  works now.
- **Start again's remembered account settings reach the Money import, and
  Merge duplicate accounts finds them again.** When you used Start again
  keeping your settings, each account's type, currency and tax wrapper were
  saved for the next import, but the import's review step was refused them
  every time, so it started from scratch. Merge duplicate accounts was refused
  the same way and said it could not look for duplicates. Both work now.

Added or enhanced:

- **Know how old a value is, and where it came from.** Adding a valuation now
  asks whether the figure was typed in, read from a statement, imported or an
  estimate. An account whose value is 13 months old or more is marked on the
  Accounts list and on its own page, so an old figure isn't mistaken for a
  current one. The valuation history is drawn by date, and the line breaks
  where more than 13 months passed with nothing recorded.
- **Pension income by country in your plan.** Under the drawdown plan, the
  year's pensions are now added up by the country each is paid from, with a
  plain note on how the tax is worked out.
- **Say what a document is, and where the original is.** On Documents, press
  Details to mark a file as a passport, a will, a policy and so on, with its
  country, when it expires and where the original is kept.
- **A document that expires reminds you.** Give a document an expiry date and
  it appears on Renewals with reminders, earlier for a passport than for a
  policy. Change the date and the reminder moves with it.
- **One document, several accounts and people.** A document can now be filed
  with more than one account and with people, such as a joint statement or a
  will. Taking it away from one of them never deletes it.
- **Encrypt a document before it leaves your device.** On Documents, an owner
  can switch on document encryption with a passphrase. A file you tick Encrypt
  for is sealed on your device, so what is stored cannot be read by anyone
  without the passphrase. You are shown a recovery code once: write it down.
  If the passphrase and the code are both lost, those documents cannot be
  opened by anyone, so this is switched off until you choose it.
- **Undo an import.** Brought in the wrong file, or the right file into the
  wrong account? The last screen of an import now has Undo this import, and
  Import Profiles lists your recent imports with Undo beside each. It removes
  exactly what that file added and leaves everything else, and what it removes
  is kept under Recently deleted. It is not offered once any of the file's
  transactions has been reconciled.
- **Take everything away.** Backup & Restore now has Take everything away:
  your records as CSV files any spreadsheet opens, as JSON for another
  program, and as a PDF summary to read or print. It works whatever the state
  of your licence, so your records are never locked in. It holds what you can
  see; the documents themselves stay in a backup.
- **An insurance register, and what has no policy.** On Renewals, say what
  kind of cover a policy is and what it insures, and the new Insurance card
  lists your policies by property, vehicle and person. It also lists a house
  with no home policy, a let property with no landlord policy, a vehicle with
  no policy, and dependants when no life policy is recorded. Dismiss a line
  with a reason if it does not apply. It reports what you have recorded and
  does not recommend cover. Mark a property as let on its account.
- **Name an executor or attorney, and choose what they see.** On Nominees, say
  whether somebody is your nominee, your executor or your attorney, and limit
  what opens to them: everything, only the accounts in the countries you
  choose, or only the kinds of record you choose, such as documents and estate
  records. Until access opens they see only that they have been named.
- **What an executor would need for each account.** Readiness now keeps, for
  every account, the country it is in, which will covers it, who it goes to
  and who to ring, and shows how many accounts say where they are and who to
  ring. Accounts short of something are listed first, with a Fill in button.
- **An estate pack.** Readiness can now make what an executor or attorney
  would be handed: what is owned and owed, policies, income pensions,
  documents and who to ring, grouped by country, as a PDF and as data. Make
  one yourself to check it. Somebody you have named makes one once access has
  opened, holding only what you limited them to. The values are estimates as
  recorded, not probate valuations.
- **Open access if you stop signing in.** On Nominees, an owner can choose a
  number of days, from 30 to 180. If no owner signs in for that long, access
  opens to the nominees you tick, each seeing only what you limited them to.
  Every owner is emailed 14, 7 and 1 day before, and signing in starts the
  count again. Nothing opens unwarned. It needs email to be set up, and is
  switched on again after a restore on another computer.
- **Let Property: the landlord's records.** A new page under Money. Mark a
  property as let on Accounts and it appears there with its tenancies (who
  lives there, the dates, the rent and the deposit), the dates you keep for it
  (a tenancy ending, a gas safety certificate, a licence), and a ledger of
  rent received, expenses and finance costs. Add entries by hand or bring in a
  CSV. Each property shows the tax year's rent, expenses and finance costs
  added up. A tenancy's end date goes on Renewals with reminders.
- **Let property in the Tax Summary.** The Tax Summary now takes each let
  property's rent, expenses and finance costs from Let Property, at each
  person's share, and passes the rental profit to the Tax calculator. Where
  the United Kingdom works out the tax, mortgage interest is relieved at the
  basic rate instead of being taken off the rent; the page says which was
  done. The calculator has a new box, Residential finance costs.
- **Access tokens and a read-only API.** On My Account you can make a token
  for a spreadsheet, a script or an assistant of your own to read your
  household's records: accounts, transactions, holdings, net worth history and
  the rest. A token only reads, sees only what you can see, always has an end
  date, can be limited to some kinds of record, and can be stopped at any
  time. It is shown once when you make it. What a program can ask for is
  described at `/api/v1/openapi.json` on your installation.

---

## B1682

*7 December 2026*

- **Windows:** `WealthHorizon-Setup-B1682.exe` on the
  [B1682 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1682).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1682`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **The backup folder you choose on Docker is the one used.** Setup asked for
  a folder for database backups, saved it, and then put the backups beside the
  app anyway. They now go where you said. If you named a folder when you set
  up, check it with option 20 of the ops menu.
- **A backup now holds your whole household, and restores on another
  computer.** Backup & Restore's **All data** backup, and every scheduled one,
  used to carry accounts, transactions, prices and documents only. It left out
  investment trades, valuations, loan details, plans and pensions, recurring
  items, budgets, savings goals and card cycles. On another computer it would
  not restore at all once you had made a transfer. It now carries all of
  these, and loan payments, the months you left out, minimum planned balances
  and the funding day. Restoring it, or using Start again, also no longer
  fails when a recurring item has a category or payee. Backups you already
  have still restore. A restore never adds a member or changes anyone's role,
  and anything in a file that points at another household's records is left
  out.

Added or enhanced:

- **Choose where your data is kept.** On Windows, the installer now asks where
  to keep the database and your documents, so they can go on another drive.
  Run the installer again later and pick a different folder, and WealthHorizon
  moves your data there the next time it starts, checks the copy and keeps the
  old one until you delete it. On Docker, setup asks for the data folder and
  the backup folder, and a new option 20 in the ops menu shows where both are,
  moves the data for you, or switches to a folder that already holds your
  data, such as one copied from another machine. System Admin, Where your data
  is, names the folder and says how to change it.
- **Notes show as rows on Portfolio Manager, as in Money.** Notes kept in
  Money as made-up investments named "-- NOTE --" are now listed as rows at
  the top of their account, with their memo and no figures, instead of being
  tucked behind the ⓘ beside the account's name. They still add nothing to any
  total. To have them behind the ⓘ again, untick **Show notes as rows, as
  Money does** under Customise view → Grouping.
- **Loan payments that split themselves, as in Money.** Recurring → New loan
  payment sets up a regular payment from your checking account into a loan or
  mortgage, with any escrow or fees taken out of it. Each payment is entered
  as one transfer from checking, with the interest since the last payment
  worked out from the loan's rate and charged on the loan, so the loan goes
  down by exactly the principal. Enter payment enters the next one and says
  how it split, or switch on Auto-enter to have each one entered on its due
  date.
- **Your regular loan payments come across from Money.** Each scheduled loan
  payment in your Money file now comes in as a loan payment on Recurring, with
  its amount, how often, the next date and any escrow or fee lines, and it
  splits itself into interest and principal each time it is entered. Set the
  loan's interest rate first: Money doesn't keep it in the file, and the
  finished screen reminds you. Nothing is entered automatically until you
  switch Auto-enter on.
- **Roles for everyone in the household.** A member can now be an Owner, a
  Partner, a Viewer, an Adviser or a Child. A Viewer sees the household and
  changes nothing. An Adviser, such as your accountant, sees it, changes
  nothing and can take reports away. An owner changes a role on the Family
  page and it takes effect straight away, and a household can have more than
  one owner. The page also shows who can do what, and gives owners a list of
  household activity: who joined, who was invited or removed, each change of
  role and each backup or export.
- **Keep an account to yourself.** An account can now be private to you, or
  shared with people you choose, from the ⋯ menu on the account's page. An
  account other people can't see is left out of their lists, totals, search
  and exports; they are told only that an account is hidden. A padlock marks
  one that isn't the whole household's. An owner can also limit a member to
  the accounts of some countries or of some people, on the Family page. A
  household backup still contains private accounts.
- **Backups kept as days, weeks and months, and a backup when WealthHorizon
  stops, as Money did.** A backup schedule now keeps the newest backup of each
  of the last 7 days, 6 weeks and 24 months (you can change the numbers),
  about 35 backups reaching two years back. This applies to the schedule's own
  backups, both those kept in WealthHorizon and its files in your folder, such
  as OneDrive. Backups you take yourself, and the one taken before Start
  again, are no longer removed by a schedule. On the Windows app,
  WealthHorizon also takes a backup when it stops for an update, a restart or
  the computer shutting down, unless one was taken in the last hour. A new
  schedule runs daily. Set it up under Backup & Restore → Schedule.
- **Reminders for every date that matters, to the right person.** Each row on
  Renewals can now say what kind of date it is (a renewal, an expiry, a fixed
  rate ending, a review, a tax deadline), who in the household is responsible,
  who it is about, and when to be reminded: 90, 30 and 7 days before, say,
  instead of once. Reminders arrive by email and at a new bell beside Help,
  and stop when you press Done, which keeps a note of what was done and a
  document as evidence.
- **Your dates in your own calendar.** Renewals → In your own calendar makes a
  private link for Google Calendar, Outlook or Apple Calendar. It carries
  names and dates only, shows only what you can see, and stops working the
  moment you stop it or make a new one.
- **Tax deadlines for the UK, Jersey and Jamaica.** Switch a country on under
  Renewals → Tax deadlines and its personal filing and payment dates appear as
  events, each linked to the tax authority's page. A diary, not tax advice.
- **A fixed rate ending adds itself.** When a loan or mortgage has a fixed
  rate with an end date, its end appears on Renewals with reminders 180, 90
  and 30 days before. The home page's Coming up now says why a fixed rate
  ending, or a policy that renews by itself, needs acting on.
- **Income pensions, beside your net worth.** Net Worth now lists every
  pension that pays an income rather than being a pot (final salary, state
  pension, annuity) as so much a year, from when, with the country it is paid
  from. It warns when one looks to be in the plan twice. You can now say which
  country and currency a final-salary pension or a pension income is paid in,
  under Planning.
- **A final-salary pension is no longer counted in your net worth.** What was
  paid into a defined-benefit scheme is not money you hold, so those accounts
  are now left out of net worth and labelled Income pension. If your net worth
  fell with this update, it fell by what had been paid in to them. To count
  one anyway (a transfer value, say), press Include beside it on Net Worth.

---

## B1662

*6 December 2026*

- **Windows:** `WealthHorizon-Setup-B1662.exe` on the
  [B1662 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1662).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1662`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **Install WealthHorizon on a NAS in any folder.** The operations menu
  (`wh-ops.sh`) always used one fixed folder, and changing it in the script
  did not last: the next update put the old folder back. Now you can choose
  the folder on the first install, and the script then finds its own folder
  every time after, nightly backups included. The runbook also explains how to
  move the database to another disk later.
- **Notes in your investment accounts show on Portfolio Manager.** Notes kept
  in Money as made-up investments named "-- NOTE --" (a beneficiary, a cash
  sweep) now appear behind the ⓘ beside each account's name, with their memos,
  in your real investment accounts as well as a watch account. Before, only a
  watch account's notes showed. They hold nothing, so no figure changes.

---

## B1658

*6 December 2026*

- **Windows:** `WealthHorizon-Setup-B1658.exe` on the
  [B1658 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1658).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1658`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **The Dividend Tracker adds up your dividends, in your own tax years.**
  Dividends brought in from Money counted as nothing in the tiles and the
  chart, so they read $0 beside a full list. They now count, in your
  household's currency (converted at the day's rate where they were paid in
  another). The years are your own country's tax years: calendar years in the
  US, from 6 April in the UK. A dividend with no exchange rate on file is
  listed but left out of the totals, and the page says how many.

Added or enhanced:

- **The daily licence check proves it holds the key.** It now sends the
  licence key with its request, as the licence server requires before it hands
  out a renewed key. Nothing changes on screen: renewals are still picked up
  by themselves, and Move this licence still frees the installation.
- **Monthly Income and Expenses, as Money drew it.** The report is now Money's
  cross-tab: each category down the side, income above expenses, the months
  across, with a total for every row and column and what was left each month.
  Customise turns the months into quarters or years. It used to open the Cash
  flow page instead.
- **Investment Income report.** The same layout for your investments: what
  each one paid in dividends, month by month (or by quarter or year), with
  totals, using the Dividend Tracker's figures. It is under Investment on the
  Reports page.
- **Find on Portfolio Manager.** A Find box narrows the page to the
  investments whose name, symbol or memo has what you type, so a ticker, part
  of a fund's name or a word you keep in your memos brings up just those
  holdings. The totals follow, adding up only what is found. Clear the box to
  see everything again.

---

## B1652

*5 December 2026*

- **Windows:** `WealthHorizon-Setup-B1652.exe` on the
  [B1652 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1652).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1652`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **Switching on Watch account saves, or says why not.** Turning on Watch
  account for an account that holds anything used to fail with "changed on
  another device", and every Save after that failed too. Now Save says what
  the account holds, for example "Notes holds 3 transactions", and changes
  nothing until you've dealt with it.
- **What's new no longer says "Not yet built".** The top section of What's new
  was headed Unreleased and marked "Not yet built", although everything in it
  was already running on your server. It is now headed Latest changes and
  marked "In this build", and the line at the top says the same.

Added or enhanced:

- **Your Money watch account comes across.** Importing a Money file now brings
  its watch account (the binoculars) in as a WealthHorizon watch account, with
  the investments it watches and their memos. Money's records in it are left
  out, as a watch account holds no money, and the finished screen says what
  came across. Importing onto an account you already have that holds anything
  leaves it as it is and says why.

---

## B1646

*4 December 2026*

- **Windows:** `WealthHorizon-Setup-B1646.exe` on the
  [B1646 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1646).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1646`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **An account with years of history opens quickly.** On an account of ten
  thousand transactions, a page of the register could take more than half a
  minute to appear. It now takes a fraction of a second.
- **System Admin's tabs fit a phone.** The "More" button at the end of the tab
  strip ran off the edge of the screen. Where two tabs do not fit beside it,
  one is shown and the rest are in More.
- **The Accounts list fits a narrow window.** In a browser window about as
  wide as a tablet, the Edit button at the end of each row was cut off. The
  list now leaves out the wrapper column, and then the type column, where
  there is no room for them.
- **A request that makes no sense is refused with a reason.** Saving a
  transaction or an account, importing a file or reconciling cash with a value
  of the wrong kind (an amount that is not a number, a date that is not a
  date) used to end in a server error, or was sometimes saved wrongly. It is
  now refused with a message naming the field.
- **A save made of several steps can no longer be left half done.** Some saves
  wrote in several steps, for example replacing a tax profile's bands,
  changing a password and signing out other devices, or applying several
  corrections in Reconcile cash. If a later step failed, the earlier ones
  stayed. These now succeed or fail as a whole.
- **A penny no longer goes astray in a converted trade.** A trade's cash entry
  in another currency was worked out in a way that could round a half-penny
  down, so £1.005 became £1.00 where your broker shows £1.01. Reconciliation
  figures and trade cash entries are now worked out exactly.
- **An investment account opens faster.** Its reconciliation status was worked
  out from every transaction on each visit. The result is now kept and worked
  out again only when the account's records change.
- **Changes that reported success but were not saved.** In 19 places (deleting
  or splitting transactions, merging accounts or holdings, pairing a cash
  side, joining a household and others), WealthHorizon wrote an audit entry as
  part of the change. If that entry could not be written, the whole change was
  undone while the screen said it had worked. The change is now kept and the
  failure is recorded in the log.
- **Failures that left no trace now reach the log.** About 200 background
  steps (scheduled backups, audit entries, exchange-rate and logo refreshes
  and more) used to fail silently. Each now writes a line to the log saying
  what it was doing and why it failed.
- **AI Assistance keeps what you type as the page opens.** On System → AI
  Assistance, anything typed into a connection's Model, Address or Key in the
  first instant after the page appeared could be wiped a moment later, leaving
  Save connection greyed out. What you type now stays.
- **Trading 212 by its proper name.** The import screen, an account's page and
  the help called it by the wrong name.

Added or enhanced:

- **A second lock keeping households apart.** Each household's accounts and
  transactions were kept separate by the program alone. The database now
  enforces it too: while you are signed in, it will only show or change your
  own household's accounts and transactions, even if a part of the program
  were to ask for more. Nothing changes in what you see.
- **Reconciliation status on the Accounts list.** Each investment account now
  shows beside its name whether it is Reconciled, needs attention, is Out of
  balance or is Not verified. Before, you had to open the account to see it.
- **A reference on server errors.** When something fails on the server, the
  message now ends with a short reference such as "Reference a1b2c3d4". The
  same reference appears in the log file (System Admin → Settings → Log
  files), so a report can be matched to exactly what happened.
- **Help you can scan.** The help for a page (the ? button) used to be one
  long numbered list, on some pages sixty paragraphs. Each entry now shows as
  a short heading. Tap one to read it. The first five are listed, with **Show
  all** for the rest. Nothing has been removed.
- **WealthHorizon opens faster.** The first screen after signing in downloads
  well under half of what it did, because the help text now loads when you
  first open Help.

---

## B1635

*2 December 2026*

- **Windows:** `WealthHorizon-Setup-B1635.exe` on the
  [B1635 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1635).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1635`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **A couple's pensions now start at each person's own age.** In a plan with a
  spending target, a partner's pension was timed by the other person's age. If
  one of you is younger, their tax-free lump sum came and their contributions
  stopped years early. Each pension now goes by its owner's age.
- **Invitation links survive signing in.** Opening a household invitation
  while signed out, then signing in, used to drop you on the home page and
  lose the invitation. You now land back on it.
- **Printed suitability letters are whole.** Printing a suitability report
  printed only the part of the letter visible in its scrolling box on screen.
  The whole letter now prints, over as many A4 pages as it takes.
- **An investment account's cash is counted with it everywhere.** Where an
  account's cash register came in from Money as a different kind of account,
  or pointed back at the wrong account, the account's own page added the cash
  to its holdings but the Accounts list showed the cash as a separate row and
  the account at its holdings alone. The Accounts list, Portfolio Quick View
  and Portfolio Manager now take the account's cash side from the same link
  its own page uses, so the account shows the same value on every page.
- **Portfolio Quick View: Portfolio, Cash, Realised and Total return now add
  up.** An investment account whose purchases were imported without the money
  that went in to pay for them showed a large negative Cash, and so a negative
  Portfolio, although the Accounts list valued it correctly. Cash now follows
  the Accounts list's rule — the cash side's balance, and the account's own
  only where it is money left over — so Portfolio matches the Accounts list.
  Realised counted shares that left by transfer as sold (a loss of their whole
  cost) and shares that came in with no recorded cost as all profit when sold;
  only sales count now, and a sale of shares whose cost was never recorded is
  left out and noted under Realised. The Total return percentage is now on the
  money put in (the cost of what you hold and of what you sold), not on the
  cost of what you still hold, which read several hundred per cent on an
  account that had sold most of its holdings.
- **Unrealised gain no longer counts shares with no recorded cost as profit.**
  Shares that came in with no cost recorded (a transfer in, or shares added
  with no amount) were counted as costing nothing, so their whole value showed
  as gain. The gain is now measured on the shares whose cost is known; the
  value of the rest is still in the account's value and is shown beside the
  gain as left out. A holding with no cost recorded at all shows no cost and
  no gain. This applies on the account's holdings, Portfolio Quick View and
  Portfolio Manager's best and worst performers.
- **A trade's blank price is worked out.** The edit window says to enter any
  three of quantity, price, commission and total, and the fourth balances —
  but it always worked out a fixed field, so a trade with a quantity and total
  and no price kept a blank price, and typing the total changed the quantity
  instead. The field left blank is now the one filled in, including when the
  trade is opened.
- **A broker file's interest, deposits and withdrawals land on the cash
  side.** Importing a file (a Trading 212 export, for example) into an
  investment account with a cash side put its "Interest on cash", deposits and
  withdrawals in the investment register, where the account never counts them,
  so that money was missing. They now go on the cash side, as entering one by
  hand does, and importing the same file again still finds them. Ones already
  in the investment register are listed by **Check the cash side of trades**,
  grouped by kind, and fixing moves them across.
- **The cash side of a trade goes the right way, and says what it was.** On an
  investment account with a cash side (dividends, other income and returns of
  capital are paid into the cash side the same way): - A trade imported from a
  file (a Trading 212 export, for example) now takes its money out of, or pays
  it into, the cash side. Before, imported trades posted nothing there, so the
  cash side read too high. - Naming the cash side under **Other side of this
  entry** on a buy paid the money **in** rather than out, and on an existing
  trade copied a dollar figure into a sterling cash account as pounds. It now
  takes the money out for a buy and pays it in for a sale, in the cash
  account's own currency. - Naming any account on an existing entry now
  converts it into that account's currency. - The cash entry says what the
  trade was, for example "Buy: Example Co EXA 450 @ $88.75 @ 1.31152983 £:$
  Total £30,496.76", instead of a blank beside "Withdrawal" — including cash
  entries posted before this change.
- **Trading 212 exports import again.** Trading 212 now heads its date column
  "Time (UTC)", which the importer did not recognise, so every row of a
  current export failed with "missing date". Both headings are read. A dollar
  trade on a day an exchange rate was already held also failed to import; it
  now imports and the day's rate is left as it was. A dividend's exchange
  rate, which Trading 212 writes the other way up (pounds per dollar), is
  stored the same way round as a trade's (dollars per pound).
- **A sterling account keeps every transaction in pounds.** A US share bought
  in a sterling ISA was recorded in dollars, so the register mixed currencies
  and its running balance meant nothing. It is now recorded as the pounds that
  left the account, with the dollar price and exchange rate kept beside it;
  the edit window works out the pounds from the dollar price and rate (or the
  other way round). Trades already stored in dollars are listed by **Check the
  cash side of trades** and fixing restates them in pounds.
- **Correcting a trade corrects its cash entry.** Editing a trade's total,
  date, exchange rate, or changing a buy to a sale updated the trade and its
  holding but left its cash entry with the old figure, so the cash side no
  longer agreed. The cash entry now follows the trade; words you wrote on it
  yourself are kept. Changing only a trade's exchange rate now re-prices what
  it cost in pounds, too.

Added or enhanced:

- **Your forecast by age.** In the Advanced Planner, **My forecast** has a new
  **By age** chart. It shows net assets across your whole plan by age, with
  your income and spending each year underneath. Years where spending can't be
  met are marked in red. Click a year to jump to it in the table. Advisers see
  it on a client's plan too.
- **Levers on your forecast.** Under the forecast chart, move **Pensions start
  at**, **Target spending**, **Growth** or **Inflation** and the forecast
  updates straight away, without saving anything. On the chart by age, your
  saved plan shows as a faint dashed line beside it. **Reset** puts the plan
  back; **Keep as scenario** saves the change on the What if… tab.
- **A smaller account heading.** On an account's page, the account name and
  its balance are now 80% of their old size, in every look.
- **More levers: retiring, state pension and extra spending.** Under the
  forecast, each person now has **retires at**, which starts their pensions
  and stops their salary the year before. Each also has **state pension
  from**: put off, a UK state pension is raised by 1% for every nine weeks.
  **Add extra spending** adds an amount a year between two ages, or just once
  (a new car, help for the children), on top of your target. Like the other
  levers, nothing is saved until you keep it as a scenario.
- **A market crash on the forecast.** Under the forecast, pick a 20%, 30% or
  40% fall in your investments, ISAs and pensions at an age (your retirement
  age to start with). Set how many years they take to recover, or none. A line
  under the chart then shows the plan as you have it and with the crash, side
  by side: the first year your spending would fall short, or, without a
  spending target, what is left at the end. Cash and property do not fall.
- **Advisers model on your numbers without changing them.** On a client's
  Advanced Planner, an adviser can now move the levers on the client's own
  plan. They can keep the result as a private working scenario, and choose
  which ones to propose to the client. Clients are asked before accepting a
  proposal: it adds a scenario to their plans and never changes their own
  figures.
- **Scenarios that change a pension or an income.** An adviser's scenario can
  now change one of your pensions: its contributions, the age it is taken,
  growth or tax-free cash. It can also change an income (its amount, its years
  or its yearly rise, or stop it altogether) or a final salary pension's
  amount and start age. These changes only apply while that scenario runs.
  Your own pension and income records are never changed.
- **Client files for advisers.** An adviser can open a client file for a
  prospect, or a client who never signs in: press **New client file** by the
  client switcher and name the household. Inside it they get the household's
  own pages, so they can enter its people, pensions, income and spending,
  import what the client sends, and plan in the Advanced Planner. The file
  sits in their book and on the Client Roadmap like any client.
- **Take over the plan your adviser prepared.** An adviser can invite the
  client of a file they prepared to take it over. The client opens the link
  signed in with the invited address, picks which person they are, and the
  file becomes their household, with everything already entered.
- **A cash-flow pack in the suitability report.** For a client who shares
  their planning, an adviser can attach a cash-flow pack to a suitability
  report. It is taken from one of the client's plans, as it is or with a
  scenario, and frozen into the report: the plan cited by id and version, what
  the scenario changes, the chart by age, the outcomes year by year, the
  assumptions with where each came from, and the risk profile. The letter
  cites it, and it prints on A4 with the letter.
- **More of Money's columns in Portfolio Manager.** From your trades and
  prices you can now add **Close**, **Exchange rate**, **Purchases**,
  **Sales**, **Reinvestments**, **Commissions**, **Realised gains**, **Last
  transaction date**, **Total return** over 1 week, 4 weeks, 3 months, YTD, 1
  year and 3 years, **Total annualised return**, **Risk category**, and
  **Maturity date**, **Expiration date** and **Strike price** where an
  investment has them. Group totals add up the money columns. **Find a
  column** narrows the list in Customise view, and each group's **Total** is
  indented, as in Money.
- **Portfolio Quick View on a phone: four figures an account.** Each account
  in the Accounts list now shows its Value, Cost, Day gain and Total gain,
  each gain with its percentage (a bank account shows its balance), instead of
  seven figures stacked down the screen. Tap the account for everything else.
- **A report of what didn't come across from Money.** Reading a .mny file now
  makes an import report you can save and send on: what came in, what was left
  out and why, and every Money table and field in your file that the import
  doesn't read yet, with how many records hold something there. It lists field
  names and counts only, never amounts, names or memos. **Download import
  report** is on the review list and the finished screen, and the first step
  of Import lists your last few reports.
- **Check the cash side of trades.** On an investment account with a cash
  side, **⋯ → Check the cash side of trades** lists every trade or dividend
  whose cash entry is missing, the wrong way round, the wrong amount, or
  counted beside the trade as well, with what it shows and what it should
  show, and puts right the ones you tick — a wrong entry is replaced, the
  trade itself kept. Trades that look entered twice are listed separately,
  unticked, for you to delete the copy that is wrong first.
- **Watch accounts, as in Money.** An investment account with nothing in it
  can be made a watch account: switch on **Watch account** in its settings. It
  follows investments without holding any. On Portfolio Manager it is marked
  with binoculars, and each investment it watches shows its price, change,
  returns and your memo, with no quantity or value. It adds nothing to any
  total and is never on Portfolio Quick View. Add investments with **Watch an
  investment**; the ✕ on a row stops watching one.
- **Reconcile an investment account's cash against your provider.** Enter the
  cash balance your provider reports (Trading 212, for example) and the date,
  and WealthHorizon shows the cash it worked out, the difference, and what the
  cash is made of. It looks for what explains a difference: trades with no or
  the wrong cash entry, entries held twice, a hand-typed withdrawal repeating
  a trade, withdrawals with no source, missing days of interest, prices that
  disagree with their totals, and an opening that differs. Each is marked
  confirmed or suspected, with its effect on cash and what to do. It never
  changes your balance to make the figures agree, and it will not call an
  account reconciled until its starting point is verified. Open it from an
  investment account's **⋯ → Reconcile cash**.
- **An integrity status beside every investment account's balance.** It reads
  Reconciled, Attention required, Out of balance or Not verified, and opens
  the reconciliation.
- **Shorter holdings on a phone.** On a Stocks & Shares account's page, each
  instrument's figures now sit on the same line as their labels, at the right,
  instead of underneath, so each instrument takes about a quarter less room.
  Figures are never broken across lines, and a price's date reads "30 Nov".
- **Buttons no longer run across a page's title on a phone.** On a Stocks &
  Shares account's page, "Open account" and "Remove from Portfolio Quick View"
  were drawn over the back link and the account's name. On a phone, buttons
  that do not fit beside a page's title now go on the line under it.
- **By account keeps its key beside the chart.** On a phone, the By account
  chart on Stocks & Shares now has its list of accounts to the right, as By
  holding does, with a long account name wrapping in place rather than pushing
  the list underneath.
- **Put reconciliation findings right from Reconcile cash.** Tick the findings
  WealthHorizon can correct, such as a trade's missing cash entry or a
  duplicate. Preview what they would do to your cash, holdings and account
  value, and the difference they would leave, then apply them together. Any
  deletion can be undone. Any finding can be marked investigated or deferred,
  with a note, and **History** shows each balance recorded and each set of
  corrections.
- **A clearer summary after every import.** It now shows New, Already
  imported, Conflicts requiring review and Rejected, and you can open each
  conflicting or rejected row to see why. A transaction your provider has
  changed since you imported it is now shown as a conflict for you to check,
  instead of being quietly skipped. The summary also gives the dates the file
  covers, and warns when a month or more before them has nothing recorded.
- **Link a hand-typed payment to its trade, and edit entries, from Reconcile
  cash.** Some withdrawals are typed in by hand for money a trade already
  took. Such a withdrawal can now become the trade's cash entry instead of
  being deleted. Your entry and its description are kept, and the duplicate
  the trade created is removed. Any finding's entry can also be edited (date,
  amount, memo, and a trade's quantity and price) without leaving the
  reconciliation, which then works itself out again.

---

## B1590

*1 December 2026*

- **Windows:** `WealthHorizon-Setup-B1590.exe` on the
  [B1590 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1590).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1590`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **Signing out after a while without use now works, on every device.** The
  **Auto-lock after inactivity** setting was saved but nothing acted on it, so
  a phone left unlocked stayed signed in for up to thirty days. WealthHorizon
  now signs out after that many minutes without use. If you haven't chosen a
  time, your administrator's maximum applies (30 minutes unless changed). A
  phone or tablet left unused signs out the moment it's picked up again.
  Reopening the app after the time has passed asks you to sign in first. A
  minute before, **Still there?** offers **Stay signed in**. Working in one
  tab keeps your other tabs signed in, and signing out of one signs out all of
  them. The sign-in page says why you were signed out.
- **A session left unused is ended on the server too.** Until now, if your
  sign-in was copied off a device, the copy kept working for up to thirty
  days. The server now ends a session that has not been used for longer than
  your auto-lock time, so a copy stops working within minutes. While you are
  using WealthHorizon it tells the server so, about once a minute, and your
  session stays open. If the server has ended it, the sign-in page says you
  were signed out after that many minutes without use.
- **Automatic savings interest no longer misses a day.** Each month's interest
  left out the day the previous month's interest was added, so it came out
  about 3% short. Every day now counts.
- **Bank logos come from the right country.** WealthHorizon recognises the
  firm an account is with from the account's name. In a US household,
  "Fidelity Savings" showed Fidelity UK's logo, and JP Morgan and Schwab
  accounts showed none, because the list writes "JPMorgan Chase" and "Charles
  Schwab". The account's own jurisdiction, or else the household's country of
  residence, now decides which country's firms it can be, so a firm from
  another country is never used. The big firms are also known by the names
  people use: Fidelity, Schwab, JP Morgan, Chase, Merrill, E*Trade, Amex and
  others. The same applies when you type a firm's name for a new account.
- **Index comparisons have the full daily history.** Comparing a holding with
  the S&P 500, FTSE 100, FTSE All-World or AJ Bell Cautious drew the index
  from one figure a year that stopped at the start of 2026. Each index now has
  every daily close (the S&P 500 back to 1988, the others for at least nine
  years), adds each new day automatically, and keeps it all. AJ Bell Cautious
  is now the fund itself, no longer an approximation.
- **Portfolio Manager shows every column side by side.** Beside the charts,
  the columns after Income ran off the edge of the table. A holding's name now
  wraps onto two or three lines, between whole words and never inside one, so
  the columns fit. Where even that is not enough room, such as many columns on
  a laptop screen, the charts move above the table instead.
- **Monte Carlo now agrees with My forecast for a plan with no target
  spending.** Such a plan was simulated by an older, simpler model of its own,
  so its typical case could be well above or well below the forecast shown
  beside it (about £28.6m against £36.9m on one plan, £22.2m against £17.3m on
  another). It now runs your plan's own forecast many times, with each year's
  returns drawn at random, as a plan with a target already did. The typical
  case now sits close to My forecast (a little below it, since a run of bad
  years costs more than a run of good years earns). There is still no chance
  of success without a target, only the range of wealth. This shows on Risk
  Pyramid → Risk and return and on Planner → What if… → Check my chances.
- **System Administration settings line up.** Fields side by side, such as
  Auto-lock maximum and Remember computers, now start level even when one
  label runs to two lines, with their notes underneath level too. The page is
  no taller than before.
- **Portfolio Manager no longer splits words.** When the table was squeezed,
  the total's label could be drawn as "Total portfoli / o value", and a long
  symbol could be cut in two. Every cell now keeps its words whole, and each
  total's label sits across the Symbol and Name columns so it has room.
- **Sign out shows in Blue Classic.** The sign-out button at the top right was
  drawn in black on the blue bar, so it could not be seen. It now matches the
  help and feedback buttons beside it, in every look.
- **"Forgot password?" is a link again on the sign-in page.** In Blue Classic
  it showed as a small boxed button pressed against **Sign in**.
- **The "Remember computers" setting says how it works.** A computer is
  remembered only when **This is a private computer** is ticked at the code
  step at sign-in; the setting is how many days that lasts. The hint now says
  so, because on its own the setting remembers nothing.
- **Signing in and stored secrets are better protected.** The "Remember this
  computer" cookie now holds only an encrypted key that the page's own scripts
  cannot read, and nothing kept in the database could be used to forge one; it
  is opened only at sign-in. Backups, saved broker credentials and
  bank-connection tokens now refuse to open unless their full-length security
  check matches, which closes a way to tamper with them. A library the pages
  use was updated for two security advisories. You don't need to do anything.

Added or enhanced:

- **Mortgage and loan interest added for you.** Edit account on a mortgage or
  a loan now has a Loan section: the loan amount, the term left in months, any
  balloon payment, and the interest rate (with when a fixed rate ends and what
  it becomes). Tick **Add the interest charged automatically**, choose how
  often (every month, 3 months, 6 months or once a year) and on which day, and
  the interest is entered for you, worked out day by day on what you owe.
  Record your payments as usual and the balance owed stays right. Savings
  accounts can now choose how often too.
- **A price chart opens where you can see it.** On Prices, the chart button on
  a row now opens the price history in a pop-up sized to your phone, tablet or
  computer, instead of far below the table where you had to scroll to find it.
  Close it with the cross, **Close**, Escape, or a tap outside. On a phone the
  prices down the side of the chart are no longer cut off.
- **Portfolio Manager: every holding on one page.** Portfolio → Portfolio
  Manager lays out your investments as Microsoft Money's Portfolio Manager
  does. Each account is a heading, with its holdings beneath, its cash and its
  total, and the whole portfolio's total is at the foot. The columns are
  Money's: symbol, last price and the day's change, quantity, cost basis,
  income, market value, price appreciation and total return. Memos and notes
  are behind an ⓘ rather than beside the figures, including the "-- NOTE --"
  investments Money users keep as account notes. You choose the columns, and
  you can group by account, investment, tax treatment or owner. Add or leave
  out any account, and switch on **Include bank accounts** to add your current
  and savings accounts, which Money leaves out. Click a holding to open its
  account.
- **Portfolio Manager has charts beside the numbers.** Choose **Numbers**,
  **Visual** or **Side by side**. The charts follow the accounts and grouping
  in the table: total, cost, gain and a year's income; value, money put in and
  investment gain over any range, so a deposit is never shown as a return;
  where the money is, by account; the best and worst holdings, cost against
  value; and income month by month against the year before. Click a holding or
  an account to turn the chart to it. A **Performance** column shows each
  holding's last six months of prices. **Since records begin** gives your
  lifetime figures, but only once every account shown agrees with Money's
  year-ends and your bank. Until then it names the accounts that don't, rather
  than show figures that would be wrong.
- **Instruments come with their price history.** A share or fund priced
  automatically now has its daily prices for up to the last twenty years
  fetched by itself, so comparing something you bought this year with the S&P
  500 over five years draws both lines over the whole five years. It happens
  in the background soon after an instrument is added, or straight away when
  you first open its chart, and keeps itself up to date. Only days with no
  price are filled: a price you typed is never replaced. Pages that value your
  holdings over time also load faster.
- **Remember this computer.** When you sign in with your authenticator code,
  tick **This is a private computer: don't ask for the code here for 30
  days**. That computer then asks for your password but not the code, and
  fills in your email, for 30 days. **My Account → Security** lists your
  remembered computers, with **Forget** and **Forget all**. Changing your
  password, **Sign out everywhere**, or switching two-factor off or on again
  forgets them all. A System Administrator sets how long, from 0 to 90 days,
  where 0 asks for the code at every sign-in.
- **Auto-lock up to 60 minutes.** Choose up to 60 minutes without use before
  WealthHorizon signs you out, under **My Account → Security**. If you don't
  choose, it stays at 30. A System Administrator's maximum is now 1 to 60
  minutes, 60 unless set.
- **Transactions, realised gains and analysis on Stocks & Shares.** Three new
  buttons on the Stocks & Shares page open pop-ups: **Transactions** (every
  trade, all, closed or still open, with what each cost or realised),
  **Realised** (what selling has made, by year, month or day, and by holding)
  and **Analysis** (the portfolio's figures, and every holding ranked by gain,
  gain %, day gain or day gain %). They fit a phone, a tablet or a computer.
- **Dismiss several items on Needs attention at once.** Each item now has a
  tick box, with **Select all** at the top of the list and one **Dismiss N
  selected** button, instead of one tap per item. Under **Dismissed**, the
  same tick boxes put several back at once with **Restore N selected**.
- **Stocks & Shares has an Accounts pick list.** Beside **Transactions** at
  the top of the page, as on Portfolio Manager: every investment account,
  ticked if it is on the page, with **Show all** and **Show none**. It
  replaces the "Kept off this list" panel, and also offers an empty pension,
  which that panel never listed.
- **Pop-ups use smaller, matching text.** Every pop-up now has the same title
  size, and its figures are a little smaller and the same everywhere: Stocks &
  Shares' Transactions, Realised and Analysis, the price chart, Balance
  account and the import wizards. A figure with its percentage, such as a day
  gain, no longer splits across two lines in the middle of a number.
- **Portfolio Manager: lay it out your way, and save it.** **Customise view…**
  works like Money's Customize View, with tabs for Accounts, Columns,
  Grouping, Sorting and Security type. Add, remove and reorder columns, see
  what each column means, and set decimal places. New columns include yield, %
  of portfolio, average cost, 52-week high and low, sector and security type.
  Sort by any column, show only some kinds of investment, or group by security
  type. **Save as…** keeps a layout under its own name, and **View** switches
  between your saved layouts and Standard. Your views are yours alone and are
  the same on any computer you sign in on.
- **Portfolio Quick View (was Stocks & Shares) takes bank accounts.** The page
  is renamed **Portfolio Quick View**. Its **Accounts** list now offers your
  current and savings accounts after the investment accounts. A bank account
  you tick shows its balance, counted in the portfolio's total and cash but
  not in the gain. Its form has the same **Show on Portfolio Quick View**
  switch, off unless you turn it on, and Portfolio Manager starts from the
  same choice.
- **Sign-in code by email.** At the code step you can tick **Email the code to
  my registered address instead** when your authenticator app isn't to hand. A
  six-digit code goes to the address on your account; it lasts 10 minutes and
  works once. Administrators can switch this off under System Administration →
  Settings → **Allow sign-in codes by email**. It needs outbound email to be
  set up.

---

## B1538

*30 November 2026*

- **Windows:** `WealthHorizon-Setup-B1538.exe` on the
  [B1538 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1538).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1538`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.
- **Docker, log files:** to keep WealthHorizon's log files on disk, add
  `WH_LOG_DIR: /data/logs` under the `api` service's `environment` and
  `- ./data/logs:/data/logs` under its `volumes`, as in the latest
  [docker-compose.yml](docker-compose.yml). Without them the log goes only to
  `docker compose logs api`.

Fixed:

- **Tabs use the whole width of the page.** On an iPad, System Administration
  put Backup and Audit log under **More** with room to spare, and the Tax page
  did the same with several of its tabs. The tabs now run across the full
  width under the title, so all seven System Administration tabs show, and
  **More** holds only tabs that really do not fit.
- **The database size makes sense after Start again, and you can give the
  space back.** Clearing your household left System Admin saying the database
  was as big as ever, because the database keeps the space cleared data used,
  for reuse, and Start again stores a complete backup first. **Where your data
  is** now says how much of the size is backups and why it doesn't shrink, and
  **Give the space back** compacts the database and shows the size before and
  after.
- **"License" in a US household on System Admin.** The License & storage tab
  and the license card used the UK spelling.
- **Tax-related categories fit a phone.** The table kept its four columns on a
  phone, so category names broke every few letters down the edge of the
  screen. Each category is now a card: its name on one line, then its
  settings, labelled. The category list above it leaves Category Group and
  Transactions to the details on a phone.
- **Readable on a phone, everywhere.** On an iPhone the Month-end plan's
  entries came out a letter or two to a line. Each entry is now a short card:
  the name and amount, then the date, kind and account. A check of every page
  at phone width found the same squeeze on sixteen more, and all are fixed: -
  Cash Flow's account names now have a line of their own. - Wide tables keep
  their columns and scroll sideways inside their box, instead of squeezing
  every word: Alerts, category rules, the Month-end plan's account totals, My
  Book and the compliance pages. - Buttons such as **Add a renewal** and **Add
  person** no longer break their words onto separate lines. - Logo statuses on
  Connections have room to read.

Added or enhanced:

- **Ask Alfred and Quick Access float again on a computer.** They are back at
  the bottom right, which leaves the top bar more room for the menus. Each
  page now leaves space at the bottom, so its last rows scroll clear of the
  buttons instead of sitting under them. Help stays in the bar. On a phone all
  three stay at the top beside the logo.
- **WealthHorizon keeps a log, and you can send it.** One file a day records
  what WealthHorizon did: start-up, each change and each failure, imports and
  Start again step by step, and licence checks. Nothing in it is a figure, a
  name, a password or a key. Files are kept for 30 days unless you change it
  under System Admin → Settings → **Log files** (from 1 to 365), and
  **Download the last 3 days** saves them as one file to send when something
  has gone wrong. On Windows they're in C:\ProgramData\WealthHorizon\logs,
  which replaces the api.log that grew for ever; on Docker in data/logs.
- **One Ask instead of two.** Ask why and Ask Alfred are now one box,
  Alfred's. A question asking why a figure on the page is what it is, or how
  it is worked out, is answered from WealthHorizon's own working, with **Which
  figure do you mean?** and **Show the breakdown** as before. Anything else,
  such as spending, bills, net worth or investments, is answered as before. On
  a page with figures, Alfred offers **Why is a figure on this page what it
  is?** to start. The separate ✦ button has gone from the top bar. **Ask why**
  in Help now opens Alfred.
- **Payee logos come by themselves.** When a payee's name is a brand
  WealthHorizon knows (TESCO STORE 2668 is tesco.com), the payee is given its
  website as it is added, by an import, a new transaction or a Money file, and
  its logo is fetched a few seconds later. You no longer press **Save** on
  every row. Payees you already had are done when you open **Payees** and
  overnight. A name it does not recognise gets nothing, so no wrong logo is
  invented. A website you type is never replaced. Clear one and it is not
  guessed again. **Refresh logos** (it was **Fetch logos**) does it all again
  now, for your household only. Netflix and Disney+ are now among the brands
  it knows. A row with a logo in the register is no taller than one without,
  in Compact as in Comfortable.

---

## B1524

*29 November 2026*

- **Windows:** `WealthHorizon-Setup-B1524.exe` on the
  [B1524 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1524).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1524`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **Less empty space above your accounts on a phone.** The totals at the top
  of Accounts took four rows, with ⓘ and **Show totals in …** each on a row of
  its own. They now sit beside *Totals by currency*, with the figures on the
  row below.
- **Categories and Payees are back in the menu for an administrator who is
  also an adviser.** They had moved to Overview, which that menu does not
  show, so they could not be found, on a phone or a computer. They are now at
  the top of System for you.
- **No more buttons covering your balances.** Ask Alfred, Help and Quick
  Access were round buttons floating at the right edge of every page, over the
  end of each balance on a phone and the last column of a table on a computer.
  They are now at the top: right of the logo on a phone, in the bar beside
  Help on a computer, and at the foot of the menu if you keep it at the side.
- **On Windows, a failed request no longer stops WealthHorizon for everyone.**
  If WealthHorizon couldn't read one of its own files, for example while an
  update was replacing it, the whole program stopped and restarted, and
  anything in progress, such as an import, broke off with "could not reach
  WealthHorizon". It now answers and carries on. If the server stops part-way
  through an answer, the page now says so instead of waiting for ever, and the
  log says what happened.
- **Your choices on the import's review list are no longer lost.** A click on
  the page behind the review closed it, and every type, tax treatment and
  unticked account went with it. A click there now does nothing, and Cancel or
  Esc asks first once you've changed something. Your choices are also saved as
  you make them: the next time you open a file, after closing the window,
  after an import or after any Start again, the list starts as you left it,
  and the accounts you unticked stay unticked. **Start from the file instead**
  forgets them.

Added or enhanced:

- **The menus are grouped by what you do.** **Overview** is where you stand
  (Home, Net Worth, Wealth Over Time, Needs attention, Search). A new
  **Money** menu holds the day to day: Accounts, Payees, Categories,
  Recurring, Cash Flow, the Month-end Plan, What the Plan Knows and Renewals.
  **Tax & Planning** is now two menus: **Tax** (Tax, CGT Optimiser, Tax
  Summary and Tax Software Export, which was under Tools) and **Planning**
  (Planning, Advanced Planner, Pension Calculator, Goals, Estate & IHT
  Planner). Dividend Tracker joins **Portfolio**, Family joins **People &
  access**, and Import Profiles joins **Tools**. The phone's tabs are
  unchanged.
- **System Administration in tabs.** The page was one long scroll. It now has
  a tab for each part: **Users**, **Licence & storage**, **Settings**, **Tax
  rates**, **Account types**, **Backup** and **Audit log**. **Select** and
  **Add user** show on the Users tab, and a link can open a tab directly.

---

## B1510

*29 November 2026*

- **Windows:** `WealthHorizon-Setup-B1510.exe` on the
  [B1510 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1510).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1510`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **A payslip's non-taxable payments are read as such.** Reading a payslip
  PDF, a payment the payslip marks as not taxed, such as "Misc Travel NP NT"
  on an NHS payslip (NT means non-taxable), was counted as ordinary pay, which
  overstated what you earned and understated your tax rate. It is now filed as
  Non-taxable pay, as are payments described as non-taxable or tax free.
- **The top menu bar no longer flickers on an iPad.** On some iPads the menus
  at the end of the bar switched back and forth between showing in the bar and
  folding into More, several times a second, so nothing could be tapped. The
  bar now settles on one arrangement and keeps it until the screen changes
  size, for example when the iPad is turned.
- **Ask Alfred's question box and Ask button are the same height.** On a phone
  the box stood taller than the button beside it. They now sit on one line,
  level, each a comfortable size to tap. Enter still asks.
- **"The model server could not be reached" says why.** Testing an AI
  connection now says whether the machine answered but nothing was listening
  on that port, nothing answered at all, or the name was not found. An Ollama
  address on another port than Ollama's own (11434) says so, since that is the
  usual mistake.
- **Ask Alfred is no longer sold as Pro.** Alfred answers from your own
  records and needs no model, but its address begins `/ai/` and the licence
  gate matched on that, so a Standard household was refused a feature that
  would have worked for them. Alfred now answers on every edition. AI
  assistance is still Pro, and the line is held where it belongs: at the call
  to the model, so every feature that reaches for one is covered, not just the
  ones whose address happens to start `/ai/`. On Standard a question Alfred
  cannot read itself gets the shorter answer rather than a refusal.
- **A backup keeps the days you spent in each country.** The days recorded for
  each person, country and tax year (Tax profiles, Days in each country) were
  left out of a backup, so a restore came back without them and Tax Summary
  could no longer say where anybody had spent the year. Every backup carries
  them now, and a restore puts them back.
- **The build number shows again in Blue Classic and Dark.** In the top bar it
  had taken on the page's dark text, which on Blue Classic's navy bar could
  not be seen, and was faint on Dark. It is now drawn in the bar's own text
  colour on every look.
- **The Month-end plan shows the accounts that pay your bills.** A current
  account marked Not in net worth was left out of *What each account sees this
  month*, and switching it into the plan did nothing. Switched in, it is now
  in, whatever its net worth setting.
- **The WealthHorizon icon shows in the browser tab on a Docker install.** The
  Docker image was built without the folder holding the icon, so the tab was
  blank, and the app could not be added to a phone's home screen with its icon
  or work offline. The Windows install was not affected.
- **Two accounts with the same name are listed apart in Reports.** Listings
  grouped by account used to merge two accounts that share a name into one
  group; each is now its own.
- **A licence key that is refused says why, in plain English.** Activating a
  key that was already in use on another installation showed a single word,
  "LICENCE". The Licence card now says what happened and what to do: for
  example, that the key is already in use on another installation and how to
  release it there, that the key is not recognised and should be copied again
  in full, that it has expired or been switched off, or that the licence
  server could not be reached and nothing has changed. The daily licence check
  reports its result in the same words.
- **An import no longer adds a second copy of a category you already have.** A
  category in the file whose name differs from one of yours only in capitals,
  punctuation or spacing (for example "car-insurance" beside "Car Insurance")
  is now filed under yours, at any level, instead of being added beside it.
- **Money's categories are no longer filed under EXPENSE and INCOME.** Money
  keeps every category under one of those two, and an import made them two
  categories with everything beneath them, beside WealthHorizon's own. An
  import now files each category at the top level, as an expense or income
  category as Money had it. If you imported before, Categories offers to
  **bring them out** in one go, joining any with the same name as one you
  already have.
- **The crosshair on a chart is where your pointer is.** On a wide screen the
  net worth chart (and the Cash Flow and Dividend Tracker charts) lined up in
  the middle but drifted further off towards either edge. They now follow the
  pointer exactly.
- **A US household's charts use US words.** The net worth and Wealth Over Time
  charts say *Retirement accounts* and *Investments (taxable)* instead of
  Pensions, ISA and GIA, and the Dashboard no longer shows the UK's year-end
  allowances, CGT exempt amount or dividend allowance to a household outside
  the UK.
- **Start again shows its progress, and is still there when you come back.**
  It sat at "0 of 252,000" until it had finished; it now counts its steps.
  Leaving the page and coming back showed nothing, and pressing the button
  again reported a Start again already done; the card now picks up one still
  running, or says what one that finished while you were away did.
- **AI Assistance keeps every change you make before saving.** A change made
  just as the page appeared could be undone, so switching AI on and saving
  sometimes saved it switched off.
- **Spreadsheets are read more safely.** The part of WealthHorizon that reads
  Excel files was an old version with two known faults: a deliberately crafted
  workbook could interfere with the program or slow it right down. It is now
  the maker's fixed version, and the Microsoft Money file reader has a similar
  small fix. Nothing changes in how imports and exports look or work.

Added or enhanced:

- **About WealthHorizon.** A new page with the build number (to quote to
  support, with a button to copy it) and the legal information for the UK, the
  EU and the US: who makes WealthHorizon and who runs your installation, your
  privacy rights and where to complain, that your information is not sold or
  shared, what is kept in your browser, that the figures are not advice, an
  accessibility statement, and the open-source software inside it. Open it
  from the build number, from About WealthHorizon in the phone menu, or from
  About & legal on the sign-in page before signing in.
- **Legal details in System Admin.** Whoever runs an installation enters who
  they are (name, address, company number, privacy contact, ICO number, GDPR
  representatives, regulatory status, complaints, terms and privacy-notice
  links), and About WealthHorizon shows them.
- **A set-up wizard for a new installation.** The first administrator is
  walked through what the installation needs, one step at a time: its address,
  email (with a test send), security, and legal details. Every step except the
  address can be skipped and done later in System Admin, where the wizard can
  also be run again. Existing installations are not shown it.
- **Read a payslip PDF from the transaction.** Edit transaction on a salary
  now offers Payslip PDF… (or More → Read a payslip PDF…): choose the PDF, on
  an iPhone from Files, and WealthHorizon fills in the lines so there are no
  numbers to type. On a salary you split by hand, Replace the lines puts the
  payslip's lines in place of yours, still checked against what the bank paid.
- **Non-taxable pay on a payslip.** Alongside Pay, Deduction and Employer, a
  payslip line can now be Non-taxable pay, for expenses repaid through payroll
  or a tax-free allowance. It counts towards what reached your bank and shows
  on its own "Not taxed" row, but is left out of what you earned and what you
  were taxed on. On a phone, each payslip line is now two rows, so the
  description and category are no longer cut to a few letters.
- **A Money import says where each account stops matching Money.** When an
  import from Microsoft Money finishes, every cash account is checked against
  Money at each year-end. For an account that differs, the result names the
  first year its balance here parts company with Money's, with both balances
  and that year's entries on each side, so you go straight to the wrong
  entries instead of exporting both registers and comparing them row by row. A
  link opens that account's entries for that year in Search, in a new tab.
  Search can now be opened on one account and a date range from a link.
- **See what you dismissed on Needs attention, and put it back.** Under the
  list, **Dismissed** opens each item you have dismissed with its note, who
  dismissed it and when. **Restore** puts one back on the list.
- **Dismiss on Needs attention goes in one tap.** It no longer asks why the
  item is not a problem first. To leave a note, choose **Add a note**, type
  it, then **Save and Dismiss**. Who dismissed what, and when, is still
  recorded either way.
- **Start with a sample household.** The set-up wizard for a new installation
  ends by offering the Smith family: John, sixty-two, and Sarah, with
  twenty-six years of their money (about thirty thousand transactions across
  banks, investments, pensions and property) while they lived in the UK, Dubai
  and Lisbon. John took the tax-free cash from his SIPP at sixty and draws an
  income from it. It is a household of its own, signed in to as **johnsmith**
  with a password you choose, so your own household stays empty for your real
  figures; delete johnsmith in System Admin to remove it. Each release also
  carries it as a file, `WealthHorizon-Sample-John-Smith.wealthhorizon.json`,
  to restore under Tools, Backup.
- **The top menu bar has its arrows back, and More.** Where the menus do not
  all fit, the bar scrolls again behind its **‹ ›** arrows, a menu at a time,
  and **More** at the end of the bar lists the menus out of view, so you can
  go straight to one, such as System, without scrolling. More is easy to spot:
  an outlined button with the number of menus it holds, whose names show when
  you point at it.
- **Delete by ticking, starting with the Month-end plan.** Entries no longer
  each have a bin. Tick one or many (the box in the heading ticks them all),
  then one **Delete** above the list, which asks once and says which of them
  repeat. The rest of WealthHorizon follows in the next releases.
- **Choose the Month-end plan's accounts from the plan.** **Choose accounts**,
  beside *What each account sees this month*, lists your current, savings,
  card and loan accounts: tick the ones that pay your bills, untick the ones
  you never touch. Each account's name in the plan now opens its transactions,
  and the back arrow brings you back.
- **Risk Pyramid: close a tier to one line.** Tap Foundation, Security, Growth
  or Speculative (▼) to close it to its heading, total and share (▶), and tap
  again to open it. Each tier stays as you left it while you move around
  WealthHorizon.
- **Names are links, starting with the Risk Pyramid.** A holding's name opens
  its account with that holding open; an account's name opens the account.
  More pages follow in the next releases.
- **← takes you back to where you were.** Back or Forward to a page returns
  you to the same place on it, with sections you closed still closed and the
  plan you chose still chosen. The ← on an account's page now goes back to the
  page you came from, such as the Risk Pyramid, rather than always to
  Accounts; opened directly, it still goes to Accounts.
- **More names are links.** Account and investment names now open their page
  on Wealth Over Time, Net Worth, Stocks & Shares, Cash Flow, the Estate
  planner, Irish funds on Tax, Reports (cards, loans, bonds, performance,
  balance history, Account Balances), the Wealth Report, the Monthly Pack and
  Search. Capital gains and dividends follow.
- **Capital gains and dividends: names are links.** On Tax, the CGT Optimiser
  and the Dividend tracker, each holding opens its account with that holding
  open, and each account opens the account. This includes US sales and losses
  to harvest.
- **More names are links in Reports and Stocks & Shares.** Investment and
  transaction listings, a loan's "paid from" and "secured on" accounts, the
  accounts each kind covers in Performance, and the names beside the Stocks &
  Shares charts now open their page.
- **Delete by ticking: transactions, accounts, instruments and users.** The
  account register, Accounts, Prices and System Admin's users now delete the
  same way: **Select**, tick one or many, then one **Delete**, with **Clear**
  and **Done** beside it. The bins on each transaction and each user are gone.
  Deleting a transaction that was posted to two accounts names the other
  account before anything happens, as before. A row hidden by a filter is no
  longer deleted along with the ticked rows you can see.
- **Delete by ticking: more lists.** Recurring, category rules, FX pairs and
  rates, Wealth Over Time's snapshots, an instrument's recent prices, base
  rates, financial institutions and import profiles have lost the bin on each
  row: tick one or many, then one **Delete**. An institution your accounts
  still name has no tick box, since it cannot be removed yet.
- **Delete by ticking: planning, tax, goals and alerts.** The Planner's
  scenarios, pensions, State Pensions, income streams and inflation schedules;
  Tax's rate profiles, day counts and residency records; goals; regular items
  in What the plan knows; planning notes; gifts on the Estate planner; and
  alert rules now delete the same way. A planning note you cannot delete (a
  colleague's) is now said, where it used to fail silently.
- **Delete by ticking: everywhere else.** An account's documents and
  valuations, documents attached to a transaction, Tax & ID references,
  addresses, Documents, backup snapshots, saved reports, vulnerability flags,
  suitability reports, recorded corporate actions and System Admin's wrapper
  mappings now delete the same way, and a phone's account card no longer has a
  Delete account of its own (use **Select to delete…**). Removing someone from
  the family, withdrawing a nominee and revoking an adviser, a portal link or
  an API key keep their own button, now without a bin on it, since they end
  access rather than delete anything. A document or valuation that could not
  be deleted is now said, where it used to fail silently.
- **Set up your categories on one screen, as in Money.** Categories now opens
  with the whole list: Expense, then Income, A–Z, each subcategory under its
  parent, with its Category Group, tax line and number of transactions. Choose
  a category to see its latest transactions and total this year, and to rename
  it, set it to income or expense, or change its group or comment, all beside
  the list. **New**, **Move**, **Merge into** and **Delete** work from the
  same screen. When you type a new category, here or in a transaction,
  WealthHorizon tells you if you already have one like it. **Tidy up** lists
  categories that look like one under two names, such as "Bank Chrg" and "Bank
  Charges", to merge or to mark as different.
- **Totals in your own currency on the Accounts page.** Where your accounts
  are in more than one currency, **Show totals in …** converts each section's
  total, and the grand total, into your household's currency at the latest
  rates on file, as Money does. **Show each currency** goes back. Your choice
  is remembered on that device.
- **Start again can keep your settings.** Tick **Keep my categories, payees,
  rules and account settings** before you type RESET, and only your accounts,
  transactions, investments and plans are cleared. Your next import starts
  each account from the settings it had (type, tax treatment, jurisdiction),
  so re-importing your Money file no longer means setting everything up again.
- **The bank is not said twice on the Accounts page.** Where an account's name
  already names its bank ("Barclays Current" at Barclays Bank plc), the line
  under it no longer repeats it. The logo and the tooltip still do.
- **Money's Category Groups come across with your categories.** A Money import
  now sets each category's Category Group as Money had it, for the groups
  named so far (Car Expenses, Bank Charges, Clothing Expenses and Childcare
  Expenses). A group you set yourself is kept. You can set or change any
  category's group on the Categories screen.
- **Account numbers come across from Money.** Where Money kept an account's
  number readable, the import brings it into the account's details. Money
  usually stores them scrambled; those cannot be read, and the import says how
  many there were so you can type them in.
- **An investment account says where its trades' money goes.** Beside the
  tabs: each buy takes its money from the account's cash register, named, and
  each sale or dividend pays into it. Choose **Cash** to see it.
- **Two short questions for testers.** After your first import that works, and
  when your first forecast has loaded on the Planner, the app asks once how it
  went: *It went well*, *Something was wrong* or *Not sure*, with room for a
  note. It is sent like a Feedback report, with the build and the page and
  none of your figures. **Not now** stops it asking on that device.

---

## B1442

*28 November 2026*

- **Windows:** `WealthHorizon-Setup-B1442.exe` on the
  [B1442 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1442).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1442`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Behind-the-scenes changes only; nothing you will notice.

---

## B1438

*28 November 2026*

- **Windows:** `WealthHorizon-Setup-B1438.exe` on the
  [B1438 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1438).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1438`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **An account's name fits an iPhone.** At the top of an account on a phone,
  the name was held to just over half the screen, so "Barclays Martin Current
  Account" stood one word to a line with the rest of the screen empty. It now
  uses the full width.
- **AI Vulnerability Scoring fits the screen.** A client's score factors stood
  on one line and pushed the table's right-hand columns out of sight. They now
  wrap, to three lines at most, with the whole list in the tooltip.
- **Pages fit an iPad.** On an iPad the accounts list, Recurring, Price
  Management, Stocks & Shares, Cash flow and others ran off the right of the
  screen, in Compact and in Comfortable. Where a table has no room for every
  column it now leaves out the ones you can do without (on Accounts, Expat,
  then Country, which moves under the account's name, then Txns and Updated),
  so Balance and the buttons are always on screen. System Admin's users and
  households tables, AI Vulnerability Scoring and My Book do the same, and the
  buttons on Wealth Over Time wrap rather than run off the card. Menus across
  the top that do not fit go into **More** at the end of the bar.
- **An adviser's client list is a drop-down.** "View as advisor" showed a
  button for every client: 29 clients filled seven rows on an iPad. With more
  than five it is now one drop-down, Choose a client.

---

## B1436

*27 November 2026*

- **Windows:** `WealthHorizon-Setup-B1436.exe` on the
  [B1436 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1436).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1436`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Added or enhanced:

- **Imports spot the other side of a transfer.** When a statement holds a
  transfer whose other side is already in another account, the import wizard
  now stops before saving and asks: link the two as one transfer, keep them
  apart, or skip the row. It shows both entries, how strong the match is and
  why. A strong match comes chosen; nothing is linked without your yes, and
  nothing already in WealthHorizon is changed.
- **What the plan knows lists a credit card once, as its balance.** Repeating
  purchases charged to a card no longer fill What repeats one by one. The card
  shows its balance under How your cards bill and says how many repeating
  items it holds; they are still on Recurring.
- **Delete regular items from What the plan knows.** Each regular item under
  What repeats has a Delete button, as on Recurring and the Month-end plan's
  list. It asks first, and the item can be restored from Recently deleted.
- **Ask Alfred.** A new chat button above Help, bottom right on every page,
  answers questions about your own spending: "How much have I spent on
  subscriptions this month, and who to?", "How much did I spend on groceries
  last month?", "How much did I spend in October?". The answer comes in words
  with a table of who was paid, how often and how much, added up the same way
  as Where the money goes. It works with AI off; with Ask Alfred switched on
  under AI Assistance, your model is sent only the question, never your
  figures.
- **Money imports bring transfers in as transfers.** When a Money file, a QIF
  file of several accounts, or another program's file holds both sides of a
  transfer, they are now joined as one transfer instead of two unrelated rows,
  so the money no longer counts as spending out of one account and income into
  the other. And when you import onto an account you already have, a row whose
  other side is already in another account is offered as in a file import:
  link as one transfer, keep apart, or skip.
- **Transfers from a bank feed are marked new.** A bank feed or broker sync
  never links a transfer on its own. The pairs it brings in now show first on
  the Accounts page's transfers card, marked "New since your last sync", and
  in Needs attention, until that account syncs again.
- **Alfred answers more.** As well as spending, Ask Alfred now tells you which
  bills are due ("What bills are due in the next 30 days?"), what you are
  worth and how that has changed ("How has my net worth changed this year?"),
  and how your investments have done ("How have my investments done?"). Each
  answer comes from the page that already shows those figures, with a table
  beside it.
- **The demo household pays for its subscriptions.** Netflix, Spotify,
  Disney+, a gym, Microsoft 365 and a newspaper are now paid monthly in the
  demo, so Ask Alfred's subscriptions question has something to show.

---

## B1422

*27 November 2026*

- **Windows:** `WealthHorizon-Setup-B1422.exe` on the
  [B1422 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1422).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1422`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **The figures in a Stocks & Shares account line up.** In the positions
  table, the quantity, price, cost, value and income now sit on one line, and
  the average cost and the day's move sit under their own figures instead of
  drifting to the left.
- **Asset Allocation's total matches Gross assets.** The By Asset Class donut
  said £4M beside Gross assets of £3M, because what you owe was drawn as a
  slice and its shares came to more than 100%. The classes are now what you
  own; the Net worth tile says what is owed instead. The home page's
  allocation donut is fixed too.
- **Plain links can be read in dark mode.** Links in a sentence, such as Add a
  price on Data health or Categories on Tax summary, were the browser's dark
  blue. They now take the theme's link colour.
- **Small things.** The Accounts filter headings say Country, Expat and
  Wrapper in full. On Family, the Role choice no longer runs over Create
  invite. Add transaction lists its types in words (Shares removed, not
  REMOVE_SHARES). The Consumer Duty bars say "1 client". A system
  administrator who manages nothing no longer sees a Management menu whose
  pages sent them home.
- **The demo's salary is income again.** In the demo household, the Month-end
  plan listed Monthly Salary as a bill of −£8,500. The salary and bonus are
  now money coming in. Savings top-ups, ISA and pension contributions,
  mortgages, car finance and card payments are transfers from the account that
  pays them.

Added or enhanced:

- **Delete regular items from the Month-end plan list.** Every entry in the
  list now has a Delete button, not only one-offs. Deleting a regular item,
  such as a duplicate bill, removes it from every month and from Recurring, so
  you are asked first; to skip it just this once, use Leave out.
- **Undo deleting a regular item.** A regular item deleted on Recurring or
  from the Month-end plan's list, or a one-off entry, now goes into Recently
  deleted (Accounts → ⋯), like a deleted transaction. Restore puts it back
  with its changes for single months, matched again to the transactions that
  paid it.
- **The third look is now called Blue Classic.** The look after light and dark
  has a new name. It looks the same, and if you use it, it stays chosen.
- **The Risk Pyramid's lists are tighter.** Each holding in a tier now takes
  two lines instead of three: its name with its value and share side by side
  on the right, then why it is in that tier with Move… on the right.
- **The WealthHorizon logo takes you home.** Click it, at the top left or at
  the top of the side rail, to go back to your home page from anywhere.
- **Compact view uses less empty space everywhere.** It used to tighten table
  rows only. Now panels and cards have less padding, the total tiles at the
  top of pages are shorter, and plain tables follow the same row height.
  Several pages no longer leave much of the screen empty: Alerts, Tax summary
  and Tax export use the full width, Bank connections fit five to a row,
  Institutions, Payees and expected items are one line each, and Needs
  attention, Planning and Goals are tighter. With a mouse, a tab bar is one
  line high, with each icon beside its label.
- **Cash flow: one line per account.** What each account will hold lists each
  account on one line instead of in its own box: its balance now, its lowest
  point and the day, and what is due. The Horizon choice sits on the title
  line.
- **Add transaction knows the instrument.** In an investment account that
  holds one instrument, a new transaction starts on it, so you do not have to
  choose it.
- **More pages use less space.** What the plan knows shows each fact in two
  lines instead of five. Asset Allocation draws each class and region as one
  row: its name, its bar, its amount and its share. Data health says a section
  with nothing wrong on one line. Consumer Duty's tiles and risk bars are
  closer together, with each severity beside its count. Each report's Run or
  Open button sits on its title line. Rebalance shows where each suggestion
  stands on its title line. Family shows a date of birth after the name. The
  tax calculator puts its fields two to a row when it has the room.
- **Readiness and System Admin use less space.** Each pension's expression of
  wish is one row, under one heading row, instead of repeating Who, Dated and
  The form for every pension. The System Admin platform settings sit in three
  columns (Application, Email, Open Banking) instead of one narrow one.

---

## B1406

*27 November 2026*

- **Windows:** `WealthHorizon-Setup-B1406.exe` on the
  [B1406 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1406).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1406`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **The page you are on shows in the menus in the Money style.** Opening a top
  menu in the Money style, the page you were on (for example Dividend Tracker)
  was drawn white on the white menu and looked as if it had vanished. It now
  shows in blue, in bold, on a light blue band; light and dark mark it the
  same way in their own colours.
- **Colour back in the register.** With Payment and Deposit columns, every
  amount had lost its colour. Payments are red again, deposits green, and a
  balance below nought red, on a computer and on a phone.
- **Clearer bank logos.** Chase's logo now comes from chase.com rather than
  the JPMorgan Chase company site, so it is the Chase octagon you know, and in
  Compact the bank's mark beside an account is a little larger (20px, the
  height of the line) so you can make it out.
- **Split transactions with deductions, as Money's paycheck splits have
  them.** A Social Security payment split into the benefit less Medicare and a
  penalty showed the deductions as if they were added, and **Edit split**
  could not save it. Each line now shows with its sign (Medicare as −$202.90),
  Edit split opens with deductions marked by **−** and keeps them as
  deductions, and $0.00 placeholder lines are allowed. The **Rest** button is
  now **Fill rest**, with a tooltip saying it puts what is left to allocate in
  that line.
- **The cleared mark is readable in dark mode.** In an account's register, the
  C beside a cleared transaction was drawn almost black, so on the dark theme
  you could barely see it. It now takes the same colour as the rest of the
  text, in every theme.

Added or enhanced:

- **Pension: every figure in the answer is the same large size.** The tax-free
  cash and the pot at retirement are now as large as the monthly income, which
  keeps its colour as the headline.
- **Tax lines for the UK, and your own lines for anything more.** A UK
  household now chooses each tax-related category's box from a short set of
  Self Assessment lines (SA100 interest, dividends, pensions, Gift Aid and tax
  paid; SA102 employment; SA103 self-employment; SA105 property), named by
  form and what the box asks for. The built-in lists stay short on purpose.
  For anything more, such as a Schedule C business, a spouse's W-2 or a second
  property, add **your own tax lines** on the Categories page: a code, a
  description, the form and, for a US line, its TXF number for tax software.
  The US lines now carry their official TXF numbers too.
- **Categories in and out as a spreadsheet.** **Export categories (CSV)**
  writes your whole category list with each category's tax-related and
  business marks, its tax line, and your own lines spelled out. **Import
  categories (CSV)** reads the same layout back: it shows what it will add and
  change, and any rows it will leave out, before anything is written. A full
  set, such as the one you kept in Money, can be built in a spreadsheet and
  brought in at once.
- **A Business mark on tax-related categories**, as Money had, ready for the
  tax software export's Personal or Business choice.
- **Your Money tax categories come across.** Importing a Money file now brings
  every category Money marked tax-related or business, with the tax line Money
  gave it, including categories you have not used yet. A line that matches one
  of the built-in US lines lands on it; any other, such as a Schedule C
  expense or a spouse's W-2, becomes one of your own tax lines, named as the
  tax form names it. Anything you had already set is kept. The import tells
  you how many came across.
- **Tax Software Export, as Money had.** **Tools → Tax Software Export** adds
  up a tax year by tax line from the categories you have marked tax-related,
  Personal or Business, and gives you a **TXF file** to import into H&R Block,
  TurboTax and similar US tax software, and a **CSV** of the same totals for
  any household, the UK included. Anything that could not go in the file, such
  as a line tax software has no number for, is listed for you to enter by
  hand. The totals come from your own records and are not tax advice: check
  them before you file.
- **Tax Summary.** **Reports → Tax Summary** puts a person's tax year together
  from your own records: where they are recorded as resident and the days they
  recorded in each country, with anything that looks inconsistent marked as
  worth checking; their income, deductions and tax already paid under each tax
  line, at their share of each account and by the country each account is in;
  and the household's capital gains. **Open in the Tax calculator** takes the
  figures straight to the calculator, and you can choose to see the
  calculator's estimate on the summary too. It says plainly, on screen and in
  the CSV and printout, that it is not tax, legal or financial advice and does
  not decide residence or what you owe.

---

## B1388

*26 November 2026*

- **Windows:** `WealthHorizon-Setup-B1388.exe` on the
  [B1388 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1388).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1388`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Added or enhanced:

- **A slimmer Accounts header, in every theme.** The title, its description
  and the buttons now share one line, and Totals by currency is one line
  across the page instead of a tall box in the corner, so the account list
  starts much higher up. The explanation of the totals is behind the ⓘ at
  their end. Import accounts is now a normal **Import** button beside Add
  account.
- **Compact rows in every theme, and on your phone.** Light and dark now start
  with Compact row spacing, as Money does, so far more accounts and
  transactions fit on the screen. On a phone, an account's register shows each
  transaction on two lines (payee and amount, then date, type and balance),
  about ten to a screen instead of one or two cards. Tap a transaction to edit
  it, or use **⋯** at its end. Comfortable is still under My Account → Text
  size and row spacing.
- **You choose how long a nominee's access lasts, and you are reminded of
  it.** On Nominees, set **Access lasts** for each nominee to 1, 7, 30 or 90
  days, or **No end date** (for example under a lasting power of attorney).
  Every time you sign in, a bar says who can see your accounts and until when,
  and who has asked, with buttons to end access, decline or allow. You can
  also be emailed a reminder as often as you choose, in days, while their
  access is open.

---

## B1382

*26 November 2026*

- **Windows:** `WealthHorizon-Setup-B1382.exe` on the
  [B1382 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1382).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1382`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **The navigation-position button shows in the Money style.** In the top bar
  of the Money style the button was drawn dark on the navy bar and was hard to
  see. It now takes the bar's own light colour.

Added or enhanced:

- **Retirement accounts, in a US household.** The Accounts section that holds
  401(k)s and IRAs, and the account directory report, now say Retirement
  accounts, the US term. Everywhere else it is still Pensions.
- **The menu starts across the top.** As Money has it, for everyone who has
  not chosen a position, not only someone new. A position you have chosen is
  kept, and phones keep the bottom tabs.
- **Num straight after Date.** In a register, the check number is now the
  column after the date, as in Money.
- **Payment and Deposit columns by default.** Checking, savings and card
  registers now show money out and money in as two columns, each as a positive
  figure, in place of a Type column and one signed Amount. ⋯ → One Amount
  column switches back. Investment registers keep their Action column.
- **Dividend, not "Div".** Investment actions read in full words: Dividend,
  Shares transferred in and out, Shares added and removed, in the register and
  in its filter.
- **A clear logo on the sign-in screen.** In the light theme the WealthHorizon
  name nearly disappeared against the blue. The sign-in screen's left panel is
  now the dark version in every theme, with the white wordmark.
- **Switch to the accounts of somebody who named you as their nominee, without
  signing out.** If you have your own sign-in and someone on the same
  WealthHorizon (a brother with his own household, say) names you as their
  nominee, "Viewing: My accounts" appears at the top of the page. Choose their
  accounts there. The same checks as the nominee sign-in apply: you ask first,
  their waiting period runs unless they allow it sooner, and you enter their
  six-digit code if they set one. The visit is read-only, lasts an hour and is
  recorded for them. "Back to my accounts" returns you to your own.
- **A household licence counts people, not households.** Its 4 people
  (Standard) or 8 (Pro) can be in any mix of households, so a brother can have
  his own household on your WealthHorizon. The "1 of 1 household" line has
  gone from the Licence card. The Adviser and Firm editions still count client
  households.

---

## B1378

*26 November 2026*

- **Windows:** `WealthHorizon-Setup-B1378.exe` on the
  [B1378 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1378).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1378`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Added or enhanced:

- **Add a logo from the account.** Where the bank's logo could not be found (a
  Bank of America account showed "AM"), the mark at the top of the account's
  page is now a button for a System Administrator, Add a logo for the bank,
  which opens that bank on Financial Institutions ready to upload one.
- **Payment and Deposit columns, as in Money.** In an account's register, ⋯ →
  Payment and Deposit columns shows money out and money in in two columns,
  each as a positive figure, in place of Type and one Amount. It is kept on
  this device, and One Amount column switches back.
- **Arrange the Accounts sections.** Accounts → ⋯ → Arrange sections moves
  each section, Current, Savings, Credit cards and the rest, up or down, so
  they sit in the order you want. It is kept on this device, and Usual order
  puts it back.
- **Categories as a tree.** The Categories page lists each sub-category
  indented under its parent, as Money does, and a parent folds its
  sub-categories away. They were listed level by level, so a sub-category
  could sit a screen away from its parent.
- **Start again is easier to find.** My Account and System Admin each have a
  Start again card that takes you straight to it, under Backup & Restore →
  Restore, where it still lives.
- **The menu starts across the top for someone new.** As Money has it. Anyone
  already using WealthHorizon keeps the side menu unless they move it, and a
  choice made on a device is kept there.

---

## B1374

*26 November 2026*

- **Windows:** `WealthHorizon-Setup-B1374.exe` on the
  [B1374 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1374).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1374`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **Unticking Repeat stops the payment repeating.** The tick shows when any
  recurring item in the account names the payee, but unticking removed only
  one, so a payment with two (a salary imported from Money and also ticked in
  the register) stayed ticked and nothing seemed to happen. Untick now stops
  every recurring item that row belongs to in the account, and says so if
  there is none.
- **The Payslip and Split badges stay readable beside a long payee.** They
  were squeezed onto two lines ("Paysli / p").
- **Card purchases no longer show as Income on the Month-end plan.** Money
  into a credit card is never income: a regular item recorded that way shows
  as *Into the card* and is not counted, and regular money into a card is no
  longer offered as an income item. A card whose purchases are recorded as
  money in (an Amex statement imported before 4 October 2026) is named under
  the list, with how to import it again.
- **"Tax treatment" everywhere in a US household.** The Wrapper columns, the
  Tax wrapper labels, the account import and merge screens, Rebalance,
  Allocation, the Planner, Tax, the report list and System Admin all read
  "Treatment" or "Tax treatment" in a US household. Everyone else sees no
  change.
- **Error messages name WealthHorizon, not "the server".** When WealthHorizon
  is slow or still starting it now says "WealthHorizon is still working on
  that…" or "WealthHorizon is starting up or not running", instead of "Gateway
  Time-out".
- **One household on first sign-in.** Signing in for the first time could
  create several empty households for the same person. It now creates exactly
  one.
- **An expired licence no longer counts down to read-only on a version it
  covers.** When the licence provider reports a key as expired, WealthHorizon
  now keeps its end date: a version released on or before that date keeps
  working and the Licence card says updates have ended; a later version
  becomes read-only and says to renew. With no end date known, the banner says
  the provider reports the key as expired, when it last checked, and to press
  Check now if you have renewed.
- **"A newer build is available" works on the Windows app.** The update check,
  and the heartbeat if you switch it on, now use the relay the app was built
  with, as feedback already did.
- **A big Money import no longer goes in twice (or three times).** On the
  Windows app a large file outlasted the wait for an answer: the page said
  nothing had been imported while it carried on and finished, and each retry
  brought the whole file in again. The import now runs in the background with
  a progress bar, a second import cannot start while one runs, and the dialog
  only says nothing was imported when that is so.
- **Start again finishes, and shows how far it has got.** On a large household
  it timed out, then said it was already running with nothing to show for it,
  and every attempt stored another complete backup. It now runs in the
  background with progress, keeps only the newest "before Start again" backup,
  and says where that backup is kept (inside WealthHorizon, under Snapshots,
  with Download to save it as a file). Deleting is much faster: 41 links
  between tables were missing the index that makes it quick.

Added or enhanced:

- **One icon everywhere: the white arrow on green.** The browser tab, an
  installed app and the Windows desktop and Start-menu shortcuts now show the
  same mark as the app's top bar, a white rising arrow on a green square. They
  showed an older navy "WH" design. Windows may keep the old shortcut picture
  until its icon cache refreshes or you sign out and back in.
- **Back up to OneDrive.** Where WealthHorizon runs on a Windows computer with
  OneDrive set up, Backup → Schedule offers **Back up to OneDrive**: it makes
  a WealthHorizon Backups folder there and writes each scheduled backup into
  it, encrypted with your backup passphrase, so OneDrive keeps a copy away
  from the computer. Anyone can choose it; other folders still need a System
  Administrator. Restore the latest file on any computer to recover.
- **The Month-end plan's list can be worked with.** Click a total (Coming in,
  Bills, Credit cards, Transfers, Left after bills and cards) to see only the
  entries that make it up. Change one entry's amount or date this time only,
  leave one out (a duplicate, say) and bring it back, and add a one-off entry
  such as an expected refund, which can be deleted again. From and To choose
  the dates the list covers, without changing the plan's.
- **Where your data is.** System Admin shows where WealthHorizon keeps its
  data (on Windows, C:\ProgramData\WealthHorizon unless it was moved; on
  Docker, the database container's volume) and how big the database is.
- **Privacy & connections.** A new page under Tools lists every connection
  WealthHorizon makes to the internet: what it is, where it goes, what is
  sent, when, and whether it is on by default. There is no analytics and no
  tracking.
- **Remove empty household.** System Admin → Backup & Restore lists one row
  per household, marked Primary or Empty extra household; Export and Restore
  act on that row's household, and a System Administrator can remove an extra
  household that has nothing in it, after confirming. The removal is recorded
  in the audit log.
- **The help explains "the server".** WealthHorizon runs a small server on
  your own computer and your browser talks to it; nothing leaves your machine
  except the data fetches listed under Privacy & connections.
- **Compact is now as dense as Money.** With a mouse, Compact draws each
  transaction and each account on a single line, about 25 pixels high instead
  of 33 to 47. The bank's name follows the account's name, a transaction's
  Attach, Edit and Delete buttons appear when the pointer is on its row, and
  anything cut short shows in full when you hover over it. Comfortable is
  unchanged, and touch screens keep larger rows.

---

## B1362

*25 November 2026*

- **Windows:** `WealthHorizon-Setup-B1362.exe` on the
  [B1362 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1362).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1362`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **The all releases link on What's new can be read in every skin.** It kept
  the browser's own dark blue, which all but vanished on the dark skin and on
  the Blue Classic skin's blue title band. It now takes the heading's text
  colour, underlined.
- **Dropping a file onto an import box reads it.** The Import, Import
  transactions, Import accounts and balance-history boxes said "Drop a file"
  but had nothing to catch one, so the browser offered to save or open the
  file instead. A file dropped anywhere else in the app is now ignored rather
  than opened by the browser.
- **Currency pairs switched on are kept up to date, crypto included.** Most
  pairs (BTC/USD, ETH/USD, XRP/USD, EUR/USD and others) are listed switched
  off, and switching one on, or adding it, left its automatic updates off, so
  it was never fetched. Switching a pair on now turns its updates on, and
  pairs already switched on are mended.
- **A currency pair can be removed from FX Rates.** The bin beside a pair's
  On/Off button takes it off the list; its stored rates are kept and adding it
  again brings it back.
- **Sorted oldest first, the register says which way it pages.** It loads 500
  entries at a time, and the button at the bottom said "Load older
  transactions" even when it would load newer ones. It now says older or newer
  by the sort order, the line under the balance says latest or earliest, and
  **Show all** loads the rest in one go.
- **Closed accounts in a Money file can be imported.** They could not be
  ticked at all. Every account is now ticked, closed ones included, and a
  closed account comes in closed, with all its history, hidden from the list
  until Show inactive. The file's warnings are listed once, one to a line,
  instead of a run-on banner repeated on the done screen.
- **A new account from an import starts in your household's currency.** An
  account a file names no currency for, and a new account made from Import
  accounts, started in pounds; they now start in the household's own currency
  (dollars in the United States).
- **"Checking" wherever a US household sees an account type.** The search box,
  the Import dialog's account picker, an institution's accounts, the stocks
  list and the balance-history import still said "Current".

Added or enhanced:

- **Release notes on every release.** Each release on the downloads page now
  carries **release-notes.html**: every release down the left, and for the one
  you pick, what it fixed, then what it added or enhanced. The same two lists
  are in the release's own description on the page.
- **Household licences cover a number of people, and have no public sign-up.**
  A Standard licence covers 4 people who sign in and a Pro licence 8; children
  under 16 are not counted. The Licence card says how many are counted, and at
  the limit Add user, inviting another adult and reactivating somebody are
  refused with the reason. Nobody already in is ever locked out. Public
  sign-up is for the Adviser and Firm editions: on a household licence the
  switch stays off, and somebody invited can still create their account. An
  install that needs no licence is unchanged.
- **One household per household licence; named seats for Adviser and Firm.** A
  household licence covers one household, counted once it has accounts. The
  Adviser and Firm editions are licensed per named seat (every adviser with a
  client, manager, compliance manager and administrator, signed in or not):
  Adviser starts at 2 seats and 50 client households, Firm at 10 seats and
  250. Clients are not seats. The Licence card shows both, and the step that
  needs another seat or household is refused with the reason. A backup restore
  is never limited, and an install that needs no licence is unchanged.
- **One licence key, one installation.** A MUN1 installation sends a random
  installation id (and nothing else about itself) with its daily check, and
  the Licence card warns when the licence server has seen the key on another
  installation too. Nothing stops; Move this licence releases the
  installation.
- **A subscription buys updates; the version you have keeps working.** A
  licence's end date is now the end of its updates. A version released before
  then keeps working after it, for good, and the Licence card says updates
  have ended; a version released later is read-only until the licence is
  renewed, and says so. Each customer build carries its release day.
- **Licensed to.** Where the licence names its owner, "Licensed to …" shows
  under the logo and at the foot of the plan report (workbook and print). It
  is the name from the purchase, never an email address.
- **Standard and Pro differ in features.** Pro adds AI assistance, bank and
  broker feeds (Open Banking, SimpleFIN, Trading 212), the plan report, and
  more than three scenarios a plan; the Adviser and Firm editions have them
  all. On Standard each says where it lives that it is part of Pro, and the
  server refuses it with the reason. A feed connected before can still be
  looked at and disconnected. The evaluation is Standard. An install that
  needs no licence is unchanged.
- **Future-dated entries are shaded light grey in the register.** Each entry
  dated after today, the ones the balance leaves out until their date, has a
  light grey background, so they stand apart whichever way the register is
  sorted, newest first included. Every skin has its own grey: light, dark and
  Blue Classic.
- **The release notes page has a theme picker.** In its title bar choose
  **System**, which follows your device's light or dark setting, **Light**,
  **Dark** or **Blue Classic**, the same as the app's skins. The page
  remembers your choice next time you open it.
- **Compact rows.** Profile → Text size and row spacing has Row spacing:
  Comfortable or Compact. Compact fits more accounts and transactions on the
  screen, as Money does. Blue Classic starts compact until you choose.
- **Create a category as you categorise.** Typing a name no category has into
  a transaction's Category now offers "Create category: …" first, and the
  field says it is created when you save. (Typing a new name always created
  it; nothing said so.)
- **Credit cards have their own section on the Accounts page**, apart from the
  mortgage and the loans, which are now under Loans and liabilities.
- **The A/C button is gone for now.** The All accounts / UK / Ireland / US /
  Jersey button beside the search stored a choice that no page used, so it
  changed nothing. It comes back when pages filter by it.
- **US spelling for a US household.** A household in the United States now
  reads Favorites, license, color, organize, catalog, center and the rest in
  the menus, the page titles and every page's help; every other household, the
  UK and its Crown Dependencies included, keeps UK spelling. On the account
  form the Tax wrapper field reads Tax treatment in the US.
- **No GIA for a US account.** A US brokerage account no longer offers "No
  wrapper / GIA" beside "Taxable brokerage account", which was the same choice
  twice (and GIA, to an American, is the Gemological Institute of America).
  The badge on a US account's taxable account reads Taxable rather than GIA,
  on the account list, the account page, the account cards and in search.

---

## B1339

*25 November 2026*

- **Windows:** `WealthHorizon-Setup-B1339.exe` on the
  [B1339 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1339).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1339`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **Checking, not Current, everywhere in a US household.** Each account's type
  already read Checking, but the Accounts page still filed them under a
  "Current" section, as did the account directory report and a forecast's
  workings, and the account-type picker in Import from another program showed
  the raw code (CURRENT). All now follow the household's country: Checking in
  the United States, Current elsewhere.
- **Risk and return, and Check my chances, show wealth in today's money.** The
  simulated wealth at the end of a plan was in pounds of its last year without
  saying so: £26m forty years out buys about what £12m does now. Both now show
  today's money and name the year, and Risk and return says what a chance of
  success measures. The simulation returns both figures.

Added or enhanced:

- **How is this worked out?** A link beside net worth (Home and Net Worth),
  the amount at the end of a plan (My forecast), a goal's shortfall and the
  gap from the plan (Roadmap), the risk pyramid and its tiers, and an
  account's closing balance (Month picture). It opens the figure's breakdown,
  adding up, with what it rests on, what moves it most and any warning. The
  plan's drivers are measured by running the plan again. No AI is involved.
- **Ask why.** Ask about a figure on any page, from the ✦ button in the top
  bar or from Help: "I don't understand why there is a £726k shortfall". The
  figure is found by its amount (you pick if several fit); the model that
  answers you, where AI is switched on, explains it from WealthHorizon's own
  breakdown, and every amount in the answer is checked against it. With AI
  off, or an answer that does not match, the breakdown is shown instead. The
  administrator switches it on under System → AI Assistance → Features.
- **What's new links to every release.** Under the build line, **all
  releases** opens the public releases page: each build with its notes and
  downloads (Docker images, Windows installer, QNAP zip). When a newer build
  exists, the line says to download it from there as well as the ops menu,
  which a household without the System Admin menu does not have.
- **Planning keeps its landing page.** The journey cards stay Planning's front
  page after a plan exists, led by a Continue your plan card (journey, answers
  so far, last saved, progress to financial independence) with shortcuts to
  Results, Roadmap and Goals. The current journey is marked Your plan;
  Planning home inside the plan returns to it. Picking another journey keeps
  your answers.
- **The Risk Pyramid is drawn as a solid pyramid.** Each tier is a 3D slab
  with a shaded side and a lit top, riskiest at the top, as wide on average as
  the money in it. The slabs lean like a pyramid, or the other way up when the
  shape is inverted, and an empty tier is a gap. The share and amount stand
  beside each slab, on two lines that fit a phone.
- **Bank Connections, in Tools.** Connecting banks and brokers (UK Open
  Banking, SimpleFIN for US banks and brokers, broker links) is one page,
  **Tools → Bank Connections**, renamed from System → Connections. The Open
  Finance Hub, the operator's Open Finance readiness page, moved from Tools to
  System and is shown to a system administrator only; an old link to it takes
  anyone else to Bank Connections.
- **A SimpleFIN sync matches payments entered ahead of the bank.** A synced
  row that can be exactly one entry already in the account (same amount,
  within five days, not reconciled) is merged into it, keeping its payee and
  category; it used to be added beside it. A row that could be two entries is
  added and listed in **Needs attention** as **Duplicate?**, where **Yes**
  merges it. The sync summary counts the rows merged.

---

## B1319

*24 November 2026*

- **Windows:** `WealthHorizon-Setup-B1319.exe` on the
  [B1319 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1319).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1319`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **Deleting an account that something points at.** Deleting an account that a
  credit card is paid from (or that a scheduled transfer or a split line
  names) was refused with a database message: "violates foreign key constraint
  card_terms_payment_account_id_fkey". Now the card is kept and forgets its
  payment account, a scheduled transfer into the deleted account is removed
  with it (as one out of it already was), and a split line keeps its amount.

Added or enhanced:

- **Find duplicates** (Accounts → ⋯, or an account's own ⋯ menu). Lists every
  row an import added beside an entry you had already made (the same amount,
  within five days), your entry beside the copy, each pair ticked. Untick any
  that are really two payments, then **Merge N selected**: your entry keeps
  its payee, category and memo, takes the bank's date and is marked cleared,
  and the copy is removed. The next import still recognises the bank's row.
  For tidying up imports made before matching existed, without deleting
  accounts.
- **Recently deleted** (Accounts → ⋯). Deleting a transaction, a selection, an
  account's transactions or whole accounts no longer loses them at once: each
  delete is kept, and **Restore** puts back everything it removed, as it was,
  with the links to what stayed (a card's payment account, the other side of a
  transfer). **Keep deleted items for** is the household's choice: not at all,
  7, 30 (the default) or 90 days, a year, or until removed. The delete
  confirmations now say where to restore from instead of "This cannot be
  undone".

---

## B1313

*24 November 2026*

- **Windows:** `WealthHorizon-Setup-B1313.exe` on the
  [B1313 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1313).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1313`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **Monte Carlo: a scenario that sets growth keeps its range of outcomes.** A
  scenario with a growth override — Bear Market, Bull Run, Stagflation — was
  simulated at that rate with no volatility, so its 10th, 50th and 90th
  percentile final wealth were one figure and, in the demo data, every such
  scenario showed a 100% chance of success. The override now replaces the mean
  of every asset class's return, as it replaces every pot's rate in the
  forecast, and each class keeps its own volatility from the Monte Carlo
  assumptions. This applies to plans with no spending target; plans with one
  already worked this way. Portfolio → Risk Pyramid no longer prints "This
  scenario fixes the growth rate, so it has no spread to show".
- **Importing from another program matches the entries you already made.** A
  My Financial Picture export (or Monarch, YNAB, Quicken and the rest)
  imported onto an account you keep by hand used to put every row in beside
  the entry you had made, so a card payment typed ahead of the statement
  appeared twice. Now, before anything is written, **From another program**
  lists each row that is the same amount as one of your entries within five
  days, your entry beside the bank's row, with **Merge** (the default) or
  **Keep separate**, and **Merge all** / **Keep all separate**. A merge keeps
  your payee, category and memo, takes the bank's date and marks it cleared,
  as the single-account import already did. Rows already imported are still
  skipped as duplicates. **Import accounts** now recognises such a file and
  hands it to this importer, instead of reading it as a generic multi-account
  CSV (which matched nothing, read the dates day first and dropped the payee).

Added or enhanced:

- **Needs attention: a Yes button** (a tester's ask). A *Transfer?* or a
  payment *to confirm* is answered in the list in one click: Yes pairs the two
  rows as one transfer, or links the payment to its recurring item, the same
  as on Accounts and Recurring.
- **Risk Pyramid** (Portfolio → Risk Pyramid). Your money drawn as a pyramid:
  Foundation, Security, Growth and Speculative tiers, each holding placed by
  its published risk rating or by what kind of holding it is, with the reason
  shown and guesses marked Estimated. The shape is named (pyramid, oblong,
  diamond, inverted or uneven), the foundation is measured in months of your
  spending against a target you set, and guaranteed income is drawn as a
  floor. Move a holding to another tier with a reason, include your home or
  not, and set each plan scenario's chance of success and range of outcomes
  beside the pyramid. No AI is involved.
- **AI Assistance** (System → AI Assistance), phase 0. Connect a language
  model of your choice at three levels: the installation (system
  administrator), the household (its owner) and each person. Ollama is the
  first provider; others follow on the same connection. The administrator sets
  the rules: AI on or off, which connections may exist, which networks a model
  may be on, how much data it may receive, and monthly limits. Keys are sealed
  with `WH_CREDENTIAL_KEY` and never shown again. **Test connection** sends
  one fixed sentence with no personal data. Every save, test and call is
  audited. AI is off by default and no feature uses it yet.
- **Plainer words, and prices from where you are** (a US tester's points). The
  Accounts column *Juris.* is now **Country**, and the Home net worth panel
  says "every country and currency" rather than "multi-jurisdiction". Home's
  panel is **Most recent transactions** and stops at today, so pre-entered
  future rows no longer sit at the top. An investment account's **Holdings**
  card has **Update prices** for its own instruments, so you don't have to go
  to the Prices page.

---

## B1289

*23 November 2026*

- **Windows:** `WealthHorizon-Setup-B1289.exe` on the
  [B1289 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1289).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1289`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **A fetched exchange rate is checked before it is stored.** The automatic
  refresh stored GBP→USD at 46,927.04 against about 1.31 the day before, and
  every dollar holding was converted at it: nothing compared what a source
  sent back with anything. A rate more than half as much again as the middle
  of the pair's last five, or less than two thirds of it (three times either
  way for crypto), is now refused, the second source is asked, and if neither
  agrees the pair is reported with both figures and nothing is written.
  Stooq's close is read by its column's name rather than its position, and a
  row for another symbol is not read as this pair's.
- **Accounts: the Updated date follows your date setting.** It was the one
  date still written dd/mm/yy; a US household now sees mm/dd/yy, and the
  tooltip the same way round.
- **No more "�" in an account's mark.** A name starting with an emoji (🚙, 💳)
  had the emoji cut in half for its initials; symbols are now skipped, and a
  character is never split.

Added or enhanced:

- **The mark beside an account with no bank recorded shows its type** (a
  tester's question: "is there any means of determining account type, rather
  than just depending on name?"): a card, a car, a house, a loan, a building,
  a chart, a savings pot or a box, instead of letters cut from its name.

---

## B1285

*23 November 2026*

- **Windows:** `WealthHorizon-Setup-B1285.exe` on the
  [B1285 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1285).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1285`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Added or enhanced:

- **Month-end plan: coming in and going out.** The plan now opens with the
  month as a plain list: income, bills (direct debits and standing orders),
  what each credit card needs paying (the Credit Card Debt report's Payment
  due, on its payment day, from the paying account), and transfers between
  your accounts, by date, with totals and what arrives in and leaves each
  account. Nothing is counted twice: a recurring payment to a card that
  already has its statement payment, and a bill charged to a card, are listed
  greyed and not added in.
- **Add the regular payments your history shows, in one click.** The Month-end
  plan's list says how many regular payments are not set up yet; **Show them**
  opens them there, and **Add all** (also on Recurring) adds every one, each
  as its own Add would. A standing order to another of your accounts is now
  offered as a transfer to that account, and a payment to a credit card is not
  offered, because the card's statement payment already covers it.

---

## B1281

*23 November 2026*

- **Windows:** `WealthHorizon-Setup-B1281.exe` on the
  [B1281 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1281).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1281`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **Prices: the auto-refresh interval shows in full.** The "Every … min" box
  had room for one digit, so 220 minutes read as "22". It is now wide enough
  for four, on a computer and on a phone.

Added or enhanced:

- **Needs attention** (smart reconciliation, phase 3). One list of everything
  across every account that needs you, with a count on Home: a balance that no
  longer agrees with the bank, and the last day it did, so only the rows since
  need checking; a statement started and not finished; a recurring item late
  or at a different amount; a payment or a transfer to confirm; and check
  numbers missing recently. Each item has one button to where it is put right,
  and a Dismiss that asks for the reason. A dismissed balance comes back when
  the bank reports a new figure.
- **Growth & income, after a tester's first run.** Look back opens with a live
  example (GOOGL, a year ago, 10,000) that runs as it stands, rather than a
  greyed hint taken for a value already there; "Yield growth" is now "Yield
  change a year", which is what it is; the Holding column is left-aligned.
- **Row highlight you can follow** (a tester's suggestion). The row under the
  pointer now stands out the way it does in Money and Outlook, in every skin,
  and every table has it, including the Advanced Planner's (Growth & income,
  the drawdown plan and options, the growth breakdown, tax checks), which had
  none. One setting (`--wh-row-hover` in each skin) drives every table.
- **Import accounts, as a button.** The Accounts page has an **Import
  accounts** button under its description, naming the files it takes (CSV,
  OFX, TXT, QIF, QFX, PDF), instead of the import being two levels into the ⋯
  menu. It is still in the menu, which now names the same formats.

---

## B1273

*23 November 2026*

- **Windows:** `WealthHorizon-Setup-B1273.exe` on the
  [B1273 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1273).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1273`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **Fund distributions Money shows as "Unknown" are dividends.** A Money
  activity the import has no name for (a tester's NEOS fund distributions)
  came in as other income. Where the row's memo or category says dividend or
  distribution ("CASH DIV ON 1250 SHS"), it is now a dividend: in the Dividend
  Tracker, for dividend tax, and in Stocks & Shares income. Rows imported
  before this are updated on upgrade; no re-import needed.

Added or enhanced:

- **Growth & income** (Advanced Planner). A holding's price and what it pays,
  side by side. **Look back**: a ticker, a start date and an amount, on the
  fund's real prices and distributions, comparing reinvesting all, none or a
  share you pick, with current yield, yield on cost, price change a year and
  income vs decay. **Look forward**: every holding at its own yield to start;
  change the yield, its growth, how much is reinvested and the price growth
  beyond your Stock price forecast, and see each holding and the portfolio
  year by year. Your assumptions, not advice; tax not deducted.

---

## B1269

*22 November 2026*

- **Windows:** `WealthHorizon-Setup-B1269.exe` on the
  [B1269 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1269).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1269`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **The Stocks & Shares chart drew a holding at $0 until its first price.** A
  day with no price now uses the price paid.

Added or enhanced:

- **Expected items** (smart reconciliation, phase 2). A downloaded payment
  that matches a recurring item exactly is linked to it as it is imported, and
  the import result says how many were. The forecast no longer counts a linked
  occurrence a second time, even when the bill went out a day or two early.
  The Recurring page has a new **Expected items** card, shown only when
  something needs you: a suggested link to confirm or turn down, a payment
  more than three days late (skip it this time), and one that arrived at a
  different amount (unlink it if wrong). Every link is recorded with its
  reason.
- **Transfers between your accounts, found for you** (smart reconciliation,
  phase 2). Money moved between two of your accounts arrives from the two
  banks as two unrelated rows, and both counted as spending and income. The
  Accounts page now lists pairs that look like one transfer (same amount, one
  out and one in, within five days; within 1% at the day's rates across two
  currencies), each with its reason. **Link as one transfer** ties them, with
  an Undo; **Not a transfer** is remembered. Nothing is linked without a
  click.
- **Income counts in investment performance.** Stocks & Shares shows what each
  holding has paid (dividends, reinvested dividends, other income), its yield
  on today's value and on cost, and a **Total return** beside the price gain:
  price change plus income plus anything realised. New **Total return** and
  **Income, 12 months** figures lead the page. A high-income fund down on
  price now shows what it has really made.
- **Profit this year / 1 year** on Stocks & Shares is measured on the holdings
  (value, purchases, sales and income), not on how the cash legs were
  labelled. A Money file that labelled the purchase money twice showed −50% on
  funds 9% below cost.

---

## B1261

*22 November 2026*

- **Windows:** `WealthHorizon-Setup-B1261.exe` on the
  [B1261 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1261).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1261`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Added or enhanced:

- **Statements balanced, with a record of each.** The Balance dialog lists an
  account's past statements; each downloads as a CSV or prints (or saves as
  PDF) with its balances, whether it was forced, who closed it, and every
  transaction it reconciled with who ticked it: the bank's download, you, or
  the adjustment.

---

## B1259

*22 November 2026*

- **Windows:** `WealthHorizon-Setup-B1259.exe` on the
  [B1259 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1259).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1259`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Added or enhanced:

- **Balance an account from your bank's download** (smart reconciliation,
  phase 1). An OFX download's closing balance and date are now kept, as a
  SimpleFIN sync's already were. Balance this account fills the statement in
  from them, ticks every row the bank sent up to the statement date as soon as
  the session starts, and lists only what is left: the rows the bank has not
  shown. Most months that is nothing, and balancing is one click on Finish,
  which is never pressed for you. Each automatic tick is recorded with its
  rule; **Tick what the bank sent** repeats it on a resumed session.

---

## B1257

*22 November 2026*

- **Windows:** `WealthHorizon-Setup-B1257.exe` on the
  [B1257 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1257).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1257`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **Prices no longer says the provider "could not be reached" after fetching
  fifty-three prices from it.** Any provider error in any round of a refresh
  raised the red banner, and the instrument that had met it was left off the
  list, so the one thing worth retrying could not be found. The banner now
  means what it says, nothing priced at all; when others priced, the
  instruments the provider did not answer for are listed with the provider's
  reason and a note to try them again.

Added or enhanced:

- **Missing Checks report.** Under Income and Expenses: for each account with
  check numbers, the range used, the numbers missing between the first and the
  last, numbers used twice, and how many were voided (a voided check counts as
  used). EFT, ATM and the like are not check numbers; a gap of more than 200
  is shown as a new checkbook rather than counted. A Money user voids spoiled
  checks "so there is no check number gap"; this is what finds the gaps.

---

## B1253

*22 November 2026*

- **Windows:** `WealthHorizon-Setup-B1253.exe` on the
  [B1253 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1253).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1253`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **A dividend dated ahead counted twice in "still to come".** On an
  investment account with its own cash register, Money's dividend sits in the
  investment register and its cash in the (Cash) account, tied as one
  movement. The "still to come" note added both sides, so two dividends of
  $2,076.17 read "$4,152.34 still to come in 4 entries". The cash row is the
  money; the investment-register row tied to it is no longer counted again.
- **Money's voids came across as reconciled and counted.** Money keeps a void
  in a flag bit, not in the cleared state: a row reconciled and then voided
  still reads R, and Money shows both marks with the void prevailing. The
  engine read the cleared state alone, so every such row arrived as R and in
  the balance (engine 0.6.4 reads the flag; a voided row is V here and counts
  towards nothing, whatever mark it also carried). Start again and re-import
  the file to pick it up.

---

## B1251

*21 November 2026*

- **Windows:** `WealthHorizon-Setup-B1251.exe` on the
  [B1251 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1251).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1251`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Behind-the-scenes changes only; nothing you will notice.

---

## B1249

*21 November 2026*

- **Windows:** `WealthHorizon-Setup-B1249.exe` on the
  [B1249 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1249).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1249`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Added or enhanced:

- **Prices come across from Money, and an instruments step after the import.**
  Money's last price for each holding is written with the import, dated as
  Money dates it, so an investment account is worth something the moment the
  import finishes instead of reading as cash alone. The done screen then says
  how many instruments came across, how many Money's prices covered, and names
  the rest, with **Check tickers and fetch prices** to ask the price provider
  for each and report what it found, and a pointer to the Prices page for a
  ticker to set or a price file to import by ISIN or SEDOL.

---

## B1247

*21 November 2026*

- **Windows:** `WealthHorizon-Setup-B1247.exe` on the
  [B1247 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1247).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1247`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Added or enhanced:

- **No running balance on the Investments view.** The trades' cash legs summed
  are a cost flow, not a balance ("−200,000 for investments seems weird"), and
  Money's investment register has none. The Cash view keeps it.
- **Performance panel while holdings are unpriced.** With no stored price on
  any holding the value, gain and returns are withheld rather than shown as
  the cash alone (which read as a 99% loss on a new account); with some
  unpriced they are shown and marked as short. Paid in and cost stay.

---

## B1245

*21 November 2026*

- **Windows:** `WealthHorizon-Setup-B1245.exe` on the
  [B1245 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1245).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1245`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Added or enhanced:

- **Money's C column in the register.** Blank, C (cleared), R (reconciled) or
  V (void) on every row, in the cash and investment registers and on the
  phone; click to tick a row cleared or untick it, R and V are settled
  elsewhere. A Money user asked to see the flag.

---

## B1243

*21 November 2026*

- **Windows:** `WealthHorizon-Setup-B1243.exe` on the
  [B1243 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1243).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1243`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Added or enhanced:

- **Start again accepts RESET in any case.** A tester typed "reset" and the
  button stayed grey; the word is now matched whatever the case and sent to
  the server in capitals.
- **Void a transaction.** Money's *Mark as → Void*, under **More** on the edit
  form: the row stays in the register, marked **Void** and struck through, and
  counts towards no balance. Unlike deleting it, voiding keeps the row's
  import fingerprint, so the next import of the same file reports it as a
  duplicate instead of entering it again. Both legs of a transfer go together;
  **Restore (not void)** counts it again; a reconciled row is refused. A
  tester whose Money voids had come in as ordinary rows asked for it.

---

## B1241

*20 November 2026*

- **Windows:** `WealthHorizon-Setup-B1241.exe` on the
  [B1241 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1241).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1241`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **"Coming up" on the front page no longer breaks a renewal's name a syllable
  to a line on a phone.** The name sat beside a subtitle that would not wrap,
  so the subtitle took the width and the name was left a sliver, nineteen
  lines tall. The name has the row to itself and the subtitle sits beneath it,
  as the Renewals page already lays them out.

Added or enhanced:

- **US banks and brokers through SimpleFIN**. System → Connections → SimpleFIN
  → Connect with a setup token. You sign in to your banks, cards and brokers
  at the SimpleFIN Bridge (bridge.simplefin.org, a few dollars a year), never
  in WealthHorizon, and paste the one-time token it gives you. WealthHorizon
  exchanges it for a read-only access it keeps sealed and never shows, lists
  every account you connected, and lets you link each to an account here or
  create one for it. Sync brings balances and transactions across for all of
  them in one request (the last 90 days, overlapping the previous sync so
  nothing posted late is missed; pending rows left out); Fetch earlier history
  goes back a window at a time; a nightly sync keeps them current and stops
  after three failures. Revoking the access at the bridge is honoured: the
  card asks for a new token.
- **State income tax for every state, and a move mid-year.** The planner now
  knows all fifty states and the District of Columbia, each with its
  deduction, brackets, Social Security rule and retirement exclusion and a
  note of what it leaves out. Beside the state on My forecast, **State applies
  from** takes the date you moved or will: that year is charged the state's
  tax for the share of the year from the date, earlier years none.
- **State estate taxes on the Estate tab.** Where the plan's state has an
  estate tax of its own — Illinois from $4 million, Oregon from $1 million,
  Massachusetts from $2 million, Washington and Minnesota from $3 million, New
  York from $7.35 million, among a dozen — the Estate tab adds a column for
  it, taken from what passes, with Illinois's whole-estate cliff and New
  York's 105% cliff worked the way the states do.
- **The US return's lines, and the US tax categories in one go.** A category
  can now carry the retirement, investment, withholding and adjustment lines
  of a US return as well as Schedule A's: taxable IRA distributions, Roth and
  qualified charitable distributions, pensions, Social Security, tax-exempt
  interest, Treasury interest (Schedule B, state-exempt), qualified and
  ordinary dividends, capital gain distributions, return of capital, accrued
  interest, early-withdrawal penalties, HSA, federal and state tax withheld
  and estimated. **Add the US tax categories** on the Categories page creates
  thirty categories already on their lines and keeps any you have; the
  suggestions read Money's own names. State tax withheld counts as a SALT
  deduction in the standard-or-itemise comparison. The user guide gains a
  chapter, "Coming from Money: recording the awkward ones", with a how-to for
  each of the practices Money users built by hand: Treasury bills, savings
  bonds, brokered CDs and accrued interest, RMDs and QCDs, Roth conversions,
  dividends on the right lines, return of capital, splits and spin-offs,
  options, money market earnings, tax categories, retirement income, alerts.

---

## B1233

*19 November 2026*

- **Windows:** `WealthHorizon-Setup-B1233.exe` on the
  [B1233 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1233).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1233`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **The account balance reports group as the Accounts page does.** Account
  Balances and Account Balances with Details grouped by the type's broad
  category, which filed pensions under Investments and every current and
  savings account together. They now use the page's sections — Current,
  Savings, Investments, Pensions, Property & assets, Liabilities — with a
  pension under Pensions whatever type it was set up as.
- **On an iPad, a long report printed the screen.** The print sheet was taken
  down a second after printing was asked for, which is fine on a desktop,
  where the print dialog blocks, but iPad Safari builds its preview in the
  background and *Account Balances with Details* took longer than a second, so
  the preview caught the page. The sheet now stays until the browser says
  printing is over.
- **Outbound and output.** SMTP certificates verified; e-mail templates
  HTML-escaped; CSV cells that would start a formula prefixed with `'`; logo
  fetches connect only to the address that was checked (DNS rebinding); relay
  URL must be `https://`; renewal and directory links only for web addresses;
  JSON bodies capped at 1 MB except imports; the brand font is bundled, so the
  browser no longer contacts Google; the vulnerability-score widget is opt-in.
- **QIF and OFX files can be chosen on an iPad.** iPadOS files a `.qif` or an
  `.ofx` as plain "data" and greys out anything a file picker does not name by
  type, so a bank's QIF or OFX download could not be selected while the CSV
  beside it could. The transaction and Money-file pickers no longer carry an
  accept list: every file is offered, the caption says which formats are read,
  and the wizard says what the file is or that it cannot read it.
- **A Money Home & Business file's receivables and sales tax import as what
  they are.** The two account kinds that edition adds had no entry in the
  table that reads Money's account-type code, so both fell to the default and
  arrived as savings accounts. Accounts Receivable is now an asset and Sales
  Tax a loan. Settled against the sample file that ships with Money Plus Home
  & Business, which reads in full: 28 accounts, 2,039 transactions, 17
  holdings.
- **"Are you tracking to plan?" compared today's money with the plan's
  year-end figure, and a plan that started in the past grew today's balances
  for the years already gone.** The projection seeds its first year with what
  the accounts and pensions are worth today, so a plan starting in 2020
  reached "2026" with six years of growth and contributions stacked on today's
  money, and the Roadmap reported a £3.0M household £2.3M behind a £5.3M plan.
  Years already gone are no longer projected: the projection begins at this
  year, says so above the comparison, and a new or changed start year in the
  past is refused. The comparison is now against this year's opening plus the
  part of the year gone, and the Roadmap says what the plan opened the year
  at, so a gap reads as a difference in what is counted rather than a verdict.
- **A fresh install no longer stops on its first screen with
  "LICENCE_REQUIRED".** A public install is read-only until a licence key is
  entered, and the first-run wizard's save of your date of birth was refused,
  showing the bare code with no way forward. The wizard now asks the System
  Administrator for the key first, in words (**Activate**, or **I'll do this
  later**), and its own questions are saved either way. A change refused for
  want of a key now says so in a sentence everywhere, not as a code.
- **A password-protected MS Money file now asks for its password.** Importing
  a locked .mny showed an error and no box to type the password into, so the
  file could not be imported at all. The server answered a locked file as if
  the sign-in had expired, and the upload lost the server's reason on the way
  back. Now the import asks for the password, and says so if it's wrong.
- **A password-protected MS Money file really does ask for its password now.**
  The earlier fix (below) was needed but not enough: the Money engine wraps
  its "needs a password" error in its own, so WealthHorizon still read a
  locked file as an unreadable one and showed "This Microsoft Money file is
  password-protected. Enter the password…" with nowhere to enter it. The
  password error is now found inside the wrapping, and the tests lock a Money
  file and send it through the real engine.
- **"Show inactive" can be seen in the Blue Classic look.** On Accounts the
  switch sat on the navy title banner in dark grey and was all but invisible.
  It is now light on the navy, and a white track with a navy thumb when on.
- **Everything on Blue Classic's blue banner can be read.** An account page's
  name, its back arrow and its subtitle were dark grey on the navy banner and
  all but invisible; on an investment account **Transfer cash** was white on
  white; and the subtitles on Planner, Planning, Profile and Renewals were
  dark on navy too. The banner now draws its controls light on dark, as dark
  mode does, and the white panels on it keep their usual colours. A browser
  test measures every word and icon on the banner across eight pages.
- **An OFX file with several accounts is no longer read as one.** The
  transaction import (and Smart Import) put every statement in a combined OFX
  file, as PocketSense writes them, into the one account chosen, so a savings
  account's interest landed in checking. Such a file is now refused with the
  accounts named, and pointed to **Import from MS Money**, which reads each
  account separately and now says it takes OFX.
- **A long account name is shown in full at the top of its page.** The name is
  a button (it opens the account switcher), and the title row held every
  button in it to one height so the controls line up; a name long enough to
  wrap lost its second line. Sooner in Blue Classic, whose Tahoma is wider,
  but in every skin.
- **Blue Classic's text is no longer larger than the other looks'.** Money is
  set in Tahoma at the same sizes as light and dark, and Tahoma is the bigger
  face (its x-height is about 9% taller), so a tester found it too large. With
  a mouse it now draws itself at 92%; on a touch screen it stays full size so
  its controls stay large enough to tap.
- **The top menu bar clipped its last groups, and the side rail's foot took a
  third of the rail.** The menu strip was never allowed to be narrower than
  its menus (a flex item's minimum width is its content), so it overflowed the
  bar instead of itself, was clipped there, and the scroll arrows, which read
  the strip's own overflow, never appeared: "Tools" was cut to "Too" under the
  build number and System could not be reached. And the arrows had a second
  reason to stay away: their hook attached its listeners once, on first
  render, when the bar did not exist yet (the shell draws it once the session
  has loaded), so nothing was ever watching the strip. The strip now shrinks
  and scrolls, the hook follows the element, and a change to what the strip
  holds measures again. The four navigation-position chevrons in the bar are
  one small menu. In the side rail the "Nav Position" section, the two-line
  user tile with its Exit chip, the Dark mode row and the build stamp are one
  row: avatar, name, then the look, the navigation position and Exit as icons,
  with the role and build beneath — 70 pixels where there were about 170.
- **Re-importing a Money file now brings in investment memos.** The memo was
  stored only alongside a NEW transaction, so a file whose transactions were
  all already in the household (the re-import a tester was told to do) stored
  none. It is now stored for every row that names the investment, a duplicate
  included.
- **A re-import no longer says "Nothing was imported".** Importing onto the
  accounts already there creates no account, and the result screen read that
  as nothing at all. It now says what came in ("25 transactions imported into
  3 existing accounts", "9 investment memos updated") or that the household is
  already up to date.
- **One list of pension wrappers.** Four hand-kept lists said which wrappers
  are retirement money and disagreed: Portugal's PPR was in none, and a Jersey
  pension on a non-pension account type was a pension on some pages and an
  investment on others. They are one list now, checked by a test against every
  pension wrapper in the database, and the screen's copy against the server's.
- **A voided Money transaction counted towards its account's balance**.
  Money's V had no mapping, so the row arrived uncleared and counted. It is
  now imported as void and, as in Money, excluded from every balance; the row
  is kept.
- **Money investment accounts imported wrongly**. From a US tester's file: a
  purchase arrived as a deposit, every dividend as a withdrawal, a sale as a
  purchase, and each dividend cancelled against its own cash, so no income
  showed. Money's own action codes now say what each row is; the investment
  row is written the way a trade entered here is and tied to its cash row, so
  a dividend counts once, in the Dividend Tracker; and shares added, removed,
  transferred, granted or expired move the holding. On the sample every
  position now matches Money (none did). A file imported before is still
  recognised; use Start again to re-import it with the fix.
- **Quicken QIF files.** Dates written the Quicken way (`1/ 5'26`) were not
  read; a whole-file export brought each account in twice and turned its
  category and security lists into transactions; and the accounts came in as
  pounds. Now each account comes in once, the lists are skipped, the
  household's currency is used, and a check's number is kept.
- **US card statements as PDF.** The PDF statement reader knew only pounds and
  day-first dates. It now reads dollar amounts, the short month-first date a
  US statement prints on each line (11/09, its year from the closing date),
  and "Previous Balance" / "New Balance", so the lines still check against the
  statement's own totals.
- **US dates in any file.** A date that could be either way round (03/04/2026)
  was read day first everywhere. It is now read the household's way: month
  first in the US. A date that can only be one way is read that way.
- **The import from another program** started each account on Britain and
  pounds; it starts on the household's own country and currency.
- **A Money investment activity the import had no name for** (a tester's
  monthly ETF distributions) arrived as "Unknown" with its cash deposit shown
  beside it. Such a row, which moves money but no units, now comes in as
  income or expense by its sign, tied to its cash like a dividend, and the
  import says which Money code it met and one example row, so the activity can
  be named from a real file.

Added or enhanced:

- **Reports print as a document, not a screenshot.** *Export → Print, or save
  as PDF* on a report now prints a sheet of its own: the title and what it
  answers, *Prepared for* your name, the dates it is true for, when it was
  printed and the currency, the report's summary line, and the table set for
  A4 with the headings on every page, rows gathered under their group, figures
  right-aligned and a column with nothing in it left off (a foot-note says
  which). Nothing of the app prints. Built from the same rows the CSV and
  Excel exports are.
- **Account Balances is a report, the summary.** It pointed at the Accounts
  page. It now draws every open account with its institution, type, currency
  and balance, grouped with a subtotal per group and the total at the foot,
  and prints in portrait; *Account Balances with Details* is the same rows
  with every column.
- **An account's controls are one corner, and Select starts from the
  register.** The search box and the account filter sat on the name's line and
  the action tiles on the balance's, as two rows that happened to be near each
  other — 2px apart, their right-hand edges out of line — with a "Select"
  button on the search line for the table two rows below it. The corner is one
  block at the right: the tiles, then the search and the filter, flush right
  and 8px apart; with room they share the name's line. Select is now the small
  list-with-ticks button at the left of the register's heading row, where the
  checkbox goes once you are selecting, so nothing moves when you press it.
- **An institution catalogue for the UK, the US and Ireland, with logos
  fetched for the lot.** Financial Institutions now ships more than three
  hundred institutions across the three countries — high-street and challenger
  banks, building societies, card issuers, savings banks, brokers and
  platforms, fund houses, credit unions, pension and life providers — each
  with its website, on top of the larger banks elsewhere in the world it
  already had. Logos are fetched for the whole catalogue, your own accounts'
  banks first, and **Fetch logos** collects everything due in one sitting
  rather than forty a night. A row you add yourself is marked "added here" and
  is never touched by a release; catalogue rows are kept current by them. The
  `DeGiro`/`Degiro` pair the original seed shipped is merged into one.
- **Stocks & Shares, under Portfolio.** Every investment account as one
  portfolio: Portfolio, Day gain, Unrealised gain, Realised, Profit this year
  and over the last year; market value against cost over a chosen range; the
  spread across holdings and across accounts; and each account on its own
  line. Click an account for it position by position — quantity at average
  cost, price and the day's move, cost, value, the gain today or in all, and
  each holding's weight — with the same figures, chart and donut for the
  account alone. Nothing here is a new valuation: it reads the lots, prices,
  valuer and cash flows the Accounts, Wealth Over Time and Returns pages
  already read, and adds only the arithmetic between them.
- **Which accounts are on Stocks & Shares is each account's own setting.**
  Accounts → edit → "Show on Stocks & Shares", offered on investment accounts
  and on by default; an account's page there has Remove, and the overview
  names the accounts kept off with a Show button. The chart, profit and
  realised figures follow the list. On a phone the accounts and positions are
  cards rather than a table, each figure under its own label, so words are no
  longer broken in half to fit eight columns in 360 pixels.
- **Choose the currency your totals are shown in.** Profile now has
  **Reporting currency**: the currency Net Worth, Wealth Over Time, Allocation
  and every other total are added up in, for the whole household. Every
  household started in GBP and nothing could change it, so a household whose
  accounts were all in dollars saw its totals in pounds. The household
  principal chooses it; the history worked out from the transactions is
  rebuilt in it at once, and snapshots typed in or imported keep the currency
  they were recorded in.
- **A new household reports in its own country's currency.** Finishing the
  first-run wizard sets the reporting currency from the country chosen (United
  States → USD, Ireland → EUR, the UK and Crown Dependencies → GBP), for the
  household principal and only while the household has no accounts. The last
  screen says which currency, and where to change it.
- **Text size.** Profile now has **Text size**: Small, Normal, Large or
  Larger, on this device, in every look, applied at once. Menus and dialogs
  keep their usual size.
- **The app speaks the household's country.** Profile has **Household
  country** (every household was Jersey, and nothing could change it). In a US
  household a current account is **Checking**, money is written with a plain
  **$** (not US$, and an Australian dollar is still A$), dates start as
  month/day/year, and the ISA allowance reminder is not shown. The first-run
  wizard sets the country with the currency for a new household. Elsewhere
  nothing changes.
- **Investment memos from Microsoft Money.** The memo Money keeps on each
  investment is now imported from a `.mny` file and shown in grey under the
  instrument's name in an investment account's register. It takes two lines at
  most, and hovering shows the whole memo. **⋯ → Hide memos / Show memos**
  turns them off and on, per device. Memos are kept per household, so a memo
  never shows to a household that shares the instrument. A re-import replaces
  a changed memo. They are included in the household backup. Reading the memo
  needs the Money engine at 0.6.3; with an older engine, nothing is imported
  and nothing else changes.
- **Start again.** **Tools → Backup & Restore → Restore → Start again** clears
  the household's data so a file (a Money `.mny`, say) can be imported from
  scratch. It removes accounts, transactions, investments and their memos,
  categories, payees, budgets, scheduled payments, plans and pensions. It
  keeps the sign-ins, the household's people, its country and reporting
  currency, and its documents and renewals. It is the household principal's
  alone, and only with RESET typed. A **complete** backup (the System
  Administrator's format, plans and pensions included) is stored under
  Snapshots first; restoring it from there brings the household back whole.
  The card says what no backup carries yet: scheduled payments, budgets,
  category rules, reconciliations, wealth targets, plan goals and scenarios,
  and bank connections. Audited as `HOUSEHOLD.RESET`.
- **A balance is what the account holds today.** Entries dated after today
  (Money enters a dividend weeks early, below a line) were counted, so a
  tester's cash total was what it would be in December. The account list, the
  account page, an investment account's cash card, the accounts export and
  Data Health's comparison with a reported balance now count up to today. The
  account page says what is still to come: "Balance as of today. $2,076.17
  still to come in 2 entries dated after today ($12,391.26 including them)."
  The planner and the forecast still count entries already booked for the
  future, because they look forward.
- **US account types**. An account in the US can be a Traditional or Roth
  401(k), 403(b) or IRA, an HSA or a 529, alongside a taxable brokerage
  account (the GIA, named so for a US account). Each carries how it is taxed:
  Traditional pre-tax in and taxed out, Roth taxed in and never again, HSA and
  529 tax-free for medical and education spending. The 401(k), 403(b) and IRAs
  count as retirement money on every page; the Accounts list calls them
  401(k), Roth IRA, HSA. Choosing the United States at first run or in
  Household country now also makes the US where that person's new accounts
  start, so the form offers these rather than ISAs.
- **Social Security in the planner**. Planner → Pensions → State pension, in a
  US household, is **Social Security**. It asks for the monthly benefit at
  full retirement age from the person's Social Security statement and the age
  they will claim it, 62 to 70, and shows what that age is worth beside 62,
  full retirement age and 70. Full retirement age goes by year of birth (66,
  rising to 67 for 1960 on). Claiming early reduces the benefit by 5/9 of 1% a
  month for 36 months and 5/12 of 1% after; waiting adds 8% a year to 70. A
  spouse whose own benefit is under half the other's gets the spousal top-up
  from when both have claimed. The plan pays it from the claiming age and
  raises it with inflation (the cost-of-living adjustment), not the UK triple
  lock. Each line is named for its person ("Social Security — Pat"). A
  state-pension record saved with no currency now takes its country's, so a US
  record is in dollars rather than pounds.
- **Required minimum distributions**. From the starting age (72 if born 1950
  or earlier, 73 for 1951–1959, 75 from 1960) the plan takes at least last
  year-end's balance over the IRS Uniform Lifetime Table divisor from each
  Traditional 401(k), 403(b) and IRA, even when it would rather spend cash. It
  is taxed as income; it pays towards the year's spending; what it nets beyond
  that is kept as cash. The Drawdown plan marks it **R**. A Roth account has
  none.
- **A US retirement account is drawn by US rules.** A Traditional 401(k),
  403(b) or IRA is income in full when withdrawn (the planner had been giving
  it the UK's quarter tax free), a Roth one is not taxed at all, and either
  can be drawn from 60 (penalty-free from 59½) rather than the UK's pension
  age.
- **Medicare's income surcharge, IRMAA**. In a US household, from 65, the plan
  charges each adult the IRMAA surcharge on Part B and Part D when its own
  taxable income two years earlier passes a tier, joint for a couple, and adds
  it to that year's spending. CMS's 2026 and 2027 tables (2027 announced 17
  November 2026: tiers from $112,000 single and $224,000 joint); later years
  indexed with the plan's inflation. The Drawdown plan shows it in a Medicare
  IRMAA column, with the tier and the income that set it. The standard Part B
  premium is not added: a spending target is taken to include it.
- **Roth conversion planning**. A US household's plan can convert Traditional
  401(k), 403(b) and IRA money to Roth each year: to the top of a chosen
  federal bracket (Full tax), under a Medicare surcharge (IRMAA) tier two
  years on, or both, the lower winning, until a chosen year. Conversions come
  after the year's spending is drawn, land in the household's Roth IRA (or one
  the plan opens), and are taxed as income with the tax paid from cash (what
  cash cannot cover is kept back from the conversion). The Drawdown plan shows
  a Roth conversion column; plan files carry the settings.
- **Bank of America My Financial Picture: import its CSV export**. The export
  is recognised by its columns, with nothing to map and dates read month
  first. Pending rows are left out, and so are moves into and out of a
  broker's cash sweep fund (Chase reports its sweep as an investment, so each
  dividend appeared twice); the sweep's interest is kept. Dividends and
  interest are typed as such, MFP's categories are kept, and each row carries
  a key from what it says, so next month's export adds only what is new. A
  file of several accounts is refused, naming them.
- **US drawdown order**. A Traditional 401(k)/IRA and a Roth account each have
  their own place in the withdrawal order, which used to file both as "other
  pensions" and draw them in whatever order the accounts were listed. A US
  plan defaults to cash, then taxable brokerage, then Traditional, then Roth;
  an order saved before keeps working, with Traditional then Roth where the
  pensions were. The drawdown optimiser compares Roth before Traditional too,
  and calls a US band fill "the 10% bracket". Settings sheets accept
  TRADITIONAL and ROTH.
- **US capital gains reporting**. A US household's capital gains page shows
  each calendar year's sales from taxable accounts, short-term apart from
  long-term as Schedule D has them, with the $3,000 limit on a net loss and
  what carries forward; downloads the year's Form 8949 rows as CSV; and checks
  the totals from a broker's 1099-B and 1099-DIV, typed on the page and not
  kept. IRAs, 401(k)s, Roths, HSAs and 529s are left out.
- **Standard deduction or itemising**. A US household's Tax page has a
  Deductions tab: the standard deduction for the filing status (2026: $16,100
  single, $32,200 joint, $24,150 head of household, more for each person 65 or
  over or blind) against Schedule A — medical over 7.5% of AGI, state and
  local taxes under the $40,400 cap (cut above $505,000 of income), mortgage
  interest, and charity over 0.5% of AGI — from what was paid under the
  categories marked with those lines, and which is larger. Cash gifts of up to
  $1,000 ($2,000 joint) count with the standard deduction from 2026.
- **US tax categories**. A US household marks a tax-related category with a
  line of the return chosen from a list — Schedule A's medical, state and
  local taxes, mortgage interest and charity, and Form 1040's wages, interest
  and dividends — and the Categories page suggests lines from what the
  categories are called (Mortgage Interest is line 8a), applied only when you
  say so. Tax-Related Transactions shows each line in words.
- **Check numbers**. Money's Num column, an OFX download's check number and a
  QIF file's number now come across as the transaction's check number; the
  register shows a Num column on an account that has any, and the transaction
  form has a field for it.
- **Tax-loss harvesting suggestions**. A US household's capital gains page
  lists investments in taxable accounts worth less than they cost, with each
  loss, whether selling today would be short- or long-term, and the first day
  it could be bought back without a wash sale; one bought in the last 30 days
  is flagged, as selling it now would be a wash sale. It says what the losses
  would offset this year and the tax that saves at the rates you type.
- **Wash sales**. US capital gains now disallow a loss where the same
  investment is bought within 30 days either side of the sale, in any account:
  Form 8949 marks it W with the amount, Schedule D's totals include it, and
  the loss is added to the new shares' cost with the old holding period
  carried in, or lost for good where they were bought in an IRA or similar.
  The page lists what is waiting and what was lost.
- **Import from Quicken and other programs**. The import that read Microsoft
  Money files is now **Accounts → ⋯ → Import → From another program**, and it
  reads the transaction exports of Quicken (QIF), Quicken Simplifi, Monarch
  Money, YNAB, Rocket Money, Copilot Money, Empower (was Personal Capital),
  Mint and Tiller, each recognised from its columns: every account in the file
  comes in on its own, signs the right way round (Rocket Money and Copilot
  write spending as a positive number), categories with their parent, pending
  rows left out, YNAB transfers naming the other account and Simplifi's split
  transactions with their parts. Importing a later export again adds only the
  new rows. The dialog says where in each program the export is. Such a file
  offered to one account's import is sent to this one rather than misread.
- **State income tax in the planner**. A US household's plan names the state
  it lives in or will retire to (My forecast → State income tax), and with Tax
  set to Full the plan adds that state's income tax each year, on each
  person's income after the state's own exclusions: Social Security, which
  none of the states included taxes; all of a pension and IRA in Pennsylvania
  and Illinois, $20,000 a person in New York, up to $65,000 in Georgia,
  $67,610 in Michigan, New Jersey's exclusion and its income cliff; and a
  California, Massachusetts or North Carolina pension taxed in full. The
  Drawdown plan shows the state's share in a State tax column. States
  included: the nine with no income tax (Alaska, Florida, Nevada, New
  Hampshire, South Dakota, Tennessee, Texas, Washington, Wyoming), California,
  Georgia, Illinois, Massachusetts, Michigan, New Jersey, New York, North
  Carolina and Pennsylvania.
- **Payees and Categories** are in the sidebar beside Accounts, under
  Overview. They were under System, next to the SDK, where a tester could not
  find them.
- **A My Financial Picture export of every account** imports in one go from
  Accounts → ⋯ → Import → From another program: each account on its own,
  pending rows and cash-sweep moves left out and counted, dividends and
  interest typed, and a later export adding only the new rows. The import into
  one account still takes a one-account file and points at this one otherwise.
- **US estate planning in the planner**. For a US household the Estate tab
  gives the federal estate tax if death at the end of each forecast year: the
  estate with IRAs and 401(k)s in full, the exemption ($15,000,000 a person
  for 2026, doubled where a late spouse's unused part transferred, indexed
  with the plan after that year), 40% above it, the beneficiaries' income tax
  on an inherited Traditional account, what passes, and the **step-up in
  basis**: the gains your taxable accounts hold at death, which nobody pays
  capital gains tax on. **Qualified charitable distributions**: My forecast
  takes what each of you gives to charity straight from a Traditional IRA each
  year from 70½ (up to $111,000 a person in 2026); it leaves the pot untaxed,
  meets no spending, and counts towards the required minimum distribution. The
  Drawdown plan shows it in a **QCD** column.

---

## B1125

*19 November 2026*

- **Windows:** `WealthHorizon-Setup-B1125.exe` on the
  [B1125 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1125).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1125`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **Saving an account's details looked temperamental.** When a save was
  refused, the reason was written at the top of the edit dialog, which had
  scrolled out of view, so on an iPad Save appeared to do nothing. The
  commonest case was an introductory rate end date with no rate afterwards.
  The reason now sits beside the Save and Cancel buttons and is scrolled into
  view, the rate box at fault is marked with it, and Save is disabled while a
  save is in flight, so two quick taps no longer send two saves (the second of
  which was refused as a clash with "another device").
- **The Accounts title no longer runs down the page one letter per line.** The
  totals band in the title row's corner sat in a grid, and a grid gives its
  content columns their whole width before the title's share: at 1600px the
  band's one-line width took the lot and the title column was 0px wide
  (B1123); on a 1194px iPad the controls alone left it 42px. The row is a flex
  line again, with the controls and the band in a right-hand column that
  cannot squeeze the title below its heading; below about 1170px the column
  takes a line of its own. A browser test measures the title.

Added or enhanced:

- **Sort and filter are one row on the accounts list.** The filter control is
  the heading: Account is a text box named for the column, and Juris., Expat,
  Type and Wrapper are drop-downs whose first entry, the column's name, means
  all. The sort arrow sits beside each. The separate filter row is gone, which
  gives the list another row's height.
- **An account's actions are small tiles beside the balance.** Add, Split,
  Payslips, Import, Balance, Edit, Export, Docs and the ⋯ menu are one-word
  small buttons, right-aligned on the balance's own line, so they no longer
  wrap to a second row under it on an iPad; the full name of each is on its
  tooltip. The register's Detail and Type filters live in their headings, as
  the accounts list's do. Together the transactions start about two rows
  higher.
- **Interest added automatically to a savings account.** Under the rates on a
  savings account's edit form, *Add the interest automatically each month*
  with a day of the month (the last day, or the 1st to the 28th). Every month
  on that day an Interest entry is dated to the account for the month before,
  at the rate on file applied day by day to each day's balance, gross. The
  first entry covers from the day the switch went on. The entry is an ordinary
  transaction: edit or delete it and it stays as left, never re-posted. A
  month whose interest the bank has already paid is left alone. The account
  page says "added automatically on the …" under the balance.

---

## B1101

*18 November 2026*

- **Windows:** `WealthHorizon-Setup-B1101.exe` on the
  [B1101 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1101).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1101`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Behind-the-scenes changes only; nothing you will notice.

---

## B1095

*18 November 2026*

- **Windows:** `WealthHorizon-Setup-B1095.exe` on the
  [B1095 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1095).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1095`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Behind-the-scenes changes only; nothing you will notice.

---

## B1093

*18 November 2026*

- **Windows:** `WealthHorizon-Setup-B1093.exe` on the
  [B1093 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1093).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1093`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **A QIF file's dates were read in two conventions at once.** QIF carries no
  locale, and Money writes dates the exporting machine's way, so `05/07/2026`
  is 5 July on a UK machine and 7 May on a US one. The reader decided per row:
  a day above 12 forced the order, everything else fell to day-first, so a
  file proving itself month-first with `01/13/2026` still read `07/05/2026` as
  7 May. The order is now decided once from the whole file; an undecidable
  file is read day-first and the import preview says so. An ISO date is no
  longer read twenty-one years out, and 31 February is rejected rather than
  rolled into March.

---

## B1085

*17 November 2026*

- **Windows:** `WealthHorizon-Setup-B1085.exe` on the
  [B1085 release](https://github.com/MunerisUK/WealthHorizonLS/releases/tag/B1085).
  Run it over the top of the build you have; your data is kept.
- **Docker:** tag `B1085`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **Table rows three lines tall on an iPad.** Sized to its content, a table
  could shrink a column by breaking what was in it: on Prices the action icons
  stacked down a column, an ISIN split in two and SEDOL became "SEDO L". A
  heading now stays on one line, an actions column takes only the width its
  buttons need, and a code column is never broken.

---

## B1069: the licence key is asked for first

*16 November 2026*

- **Windows:** `WealthHorizon-Setup-B1069.exe` on the
  [latest release](https://github.com/MunerisUK/WealthHorizonLS/releases/latest).
  Run it over the top of B1067; your data is kept.
- **Docker:** tag `B1069`. Back up in the app, then run `docker compose pull`
  and `docker compose up -d`.

Fixed:

- **A new install no longer stops on its first screen with
  "LICENCE_REQUIRED".** WealthHorizon now asks for your licence key straight
  after you register, in plain words: paste it in and click **Activate**, or
  choose **I'll do this later**. Your home country and date of birth are saved
  either way.
- **When a change needs a licence key, WealthHorizon says so in a sentence**
  instead of showing a code.

---

## B1067: WealthHorizon for Windows

*16 November 2026*

**WealthHorizon now installs on Windows 10 and 11 without Docker.** Download
`WealthHorizon-Setup-B1067.exe` from the
[latest release](https://github.com/MunerisUK/WealthHorizonLS/releases/latest)
and run it. See [Install on Windows](README.md#install-on-windows).

**Docker:** the images are tagged `B1067`. Back up in the app, then run
`docker compose pull` and `docker compose up -d`.

New:

- **Stocks & Shares, under Portfolio.** All your investment accounts together
  as one portfolio. Each account has its own setting for whether it appears
  there.
- **Banks and providers for the UK, the US and Ireland**, with their logos, to
  choose from when you add an account.

Fixed:

- **Money files:** credit cards no longer come in as bank accounts, and a Money
  Home & Business file's receivables and sales tax come in as an asset and a
  loan.
- **Statements:** an OFX or QIF download is read for what it is, whatever the
  file is called. An American Express `.csv` no longer reads charges as
  deposits. QIF and OFX files can be chosen on an iPad.
- **Planning:** "Are you tracking to plan?" compares like with like. A plan
  that starts in a past year no longer grows today's balances through the years
  already gone.

---

## B1047: first release

*11 November 2026*

The first build available to download. It includes:

- **Your Money file, read directly.** Import a `.mny` file, including one with
  a password, check every account's balance against Money before anything is
  created, and keep your splits, memos, payees and categories.
- **Accounts, investments, pensions and property in one place**, with prices
  and exchange rates updated from public sources when you ask, or on a
  schedule you switch on.
- **Exchange rates kept by date**, so a new rate never changes the history of
  your older transactions.
- **Payslips split for you** from a payroll PDF attached to the pay
  transaction, or typed in by hand.
- **Planning**: a guided plan for retirement, early retirement (FIRE) and
  financial independence, an advanced planner, a pension calculator, cash flow
  by account and savings goals.
- **UK tax and estate planning**: income, dividends and capital gains,
  residency and days present across countries, a CGT optimiser, Irish fund
  deemed disposals, and an estate and inheritance tax planner.
- **Documents** attached to accounts and transactions.
- **Backups** you can encrypt and schedule, written to a folder you can copy
  off the machine.
- **Feedback** from inside the app, with the details I need to fix a problem.

Not in this build:

- Open Banking bank connections are not switched on yet.

See the [user guide](docs/user-guide.md) for how to use each part.

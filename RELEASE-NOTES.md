# Release notes

What changed in each build, newest first. The **Help** button on each page of
the app explains how it works. Builds after B1758 are on the
[Releases](https://github.com/MunerisUK/WealthHorizonLS/releases) page, each
with its own list.

Back up before you update. How to update is in the [README](README.md#updating).

## B1758

*9 December 2026*

Fixed:

- An update survives a dropped connection (Docker and NAS installs).
- Reinvested dividends from a Money QIF file keep their shares.
- A dividend typed into an investment account names the holding that paid it.
- A reinvested dividend no longer lowers the account's cash.
- US dividends count every cash dividend.
- Portfolio Manager scrolls once, and keeps its headings to the last row.

Added or enhanced:

- Payees sort by their headings, and show how many transactions each has.
- The operations menu says which machine it is on.
- A reinvested dividend is a dividend and a buy, linked.
- Dividends count as income in Income and Spending.
- Record a reinvested dividend in one form.
- A holding has its own menu, as in Money.
- Mark an account or a holding as reinvesting dividends.

## B1740

*8 December 2026*

Fixed:

- A note is no longer listed as an instrument without a price.

Added or enhanced:

- Where new builds are, on the About page.
- Notes kept in Money, recognised by name.
- Portfolio Manager keeps its column headings in view.
- Search is under Tools.
- Payees are in alphabetical order, and sort as you choose.

## B1734

*8 December 2026*

Fixed:

- Alfred finds your groceries however you filed them.
- Alfred says why it found nothing.
- Notes in a Money watch account come across.
- The backup when WealthHorizon stops now runs on Windows.

## B1724

*7 December 2026*

Fixed:

- A restore keeps your categorisation rules and reconciliations.
- Importing a password-protected Money file no longer says WealthHorizon can't be reached.

Added or enhanced:

- Connect your own assistant.
- The assistant does not recommend investments.
- Tax calculators without signing in.
- Every export is in the household's activity.

## B1714

*7 December 2026*

Fixed:

- A pension in another currency is counted at what it is worth.
- A backup now carries your reminders, estate records and more.
- A report could not be saved as a spreadsheet once a licence had lapsed.
- Start again's remembered account settings reach the Money import, and Merge duplicate accounts finds them again.

Added or enhanced:

- Know how old a value is, and where it came from.
- Pension income by country in your plan.
- Say what a document is, and where the original is.
- A document that expires reminds you.
- One document, several accounts and people.
- Encrypt a document before it leaves your device.
- Undo an import.
- Take everything away.
- An insurance register, and what has no policy.
- Name an executor or attorney, and choose what they see.
- What an executor would need for each account.
- An estate pack.
- Open access if you stop signing in.
- Let Property: the landlord's records.
- Let property in the Tax Summary.
- Access tokens and a read-only API.

## B1682

*7 December 2026*

Fixed:

- The backup folder you choose on Docker is the one used.
- A backup now holds your whole household, and restores on another computer.

Added or enhanced:

- Choose where your data is kept.
- Notes show as rows on Portfolio Manager, as in Money.
- Loan payments that split themselves, as in Money.
- Your regular loan payments come across from Money.
- Roles for everyone in the household.
- Keep an account to yourself.
- Backups kept as days, weeks and months, and a backup when WealthHorizon stops, as Money did.
- Reminders for every date that matters, to the right person.
- Your dates in your own calendar.
- Tax deadlines for the UK, Jersey and Jamaica.
- A fixed rate ending adds itself.
- Income pensions, beside your net worth.
- A final-salary pension is no longer counted in your net worth.

## B1662

*6 December 2026*

Fixed:

- Install WealthHorizon on a NAS in any folder.
- Notes in your investment accounts show on Portfolio Manager.

## B1658

*6 December 2026*

Fixed:

- The Dividend Tracker adds up your dividends, in your own tax years.

Added or enhanced:

- The daily licence check proves it holds the key.
- Monthly Income and Expenses, as Money drew it.
- Investment Income report.
- Find on Portfolio Manager.

## B1652

*5 December 2026*

Fixed:

- Switching on Watch account saves, or says why not.
- What's new no longer says "Not yet built".

Added or enhanced:

- Your Money watch account comes across.

## B1646

*4 December 2026*

Fixed:

- An account with years of history opens quickly.
- System Admin's tabs fit a phone.
- The Accounts list fits a narrow window.
- A request that makes no sense is refused with a reason.
- A save made of several steps can no longer be left half done.
- A penny no longer goes astray in a converted trade.
- An investment account opens faster.
- Changes that reported success but were not saved.
- Failures that left no trace now reach the log.
- AI Assistance keeps what you type as the page opens.
- Trading 212 by its proper name.

Added or enhanced:

- A second lock keeping households apart.
- Reconciliation status on the Accounts list.
- A reference on server errors.
- Help you can scan.
- WealthHorizon opens faster.

## B1635

*2 December 2026*

Fixed:

- A couple's pensions now start at each person's own age.
- Invitation links survive signing in.
- Printed suitability letters are whole.
- An investment account's cash is counted with it everywhere.
- Portfolio Quick View: Portfolio, Cash, Realised and Total return now add up.
- Unrealised gain no longer counts shares with no recorded cost as profit.
- A trade's blank price is worked out.
- A broker file's interest, deposits and withdrawals land on the cash side.
- The cash side of a trade goes the right way, and says what it was.
- Trading 212 exports import again.
- A sterling account keeps every transaction in pounds.
- Correcting a trade corrects its cash entry.

Added or enhanced:

- Your forecast by age.
- Levers on your forecast.
- A smaller account heading.
- More levers: retiring, state pension and extra spending.
- A market crash on the forecast.
- Advisers model on your numbers without changing them.
- Scenarios that change a pension or an income.
- Client files for advisers.
- Take over the plan your adviser prepared.
- A cash-flow pack in the suitability report.
- More of Money's columns in Portfolio Manager.
- Portfolio Quick View on a phone: four figures an account.
- A report of what didn't come across from Money.
- Check the cash side of trades.
- Watch accounts, as in Money.
- Reconcile an investment account's cash against your provider.
- An integrity status beside every investment account's balance.
- Shorter holdings on a phone.
- Buttons no longer run across a page's title on a phone.
- By account keeps its key beside the chart.
- Put reconciliation findings right from Reconcile cash.
- A clearer summary after every import.
- Link a hand-typed payment to its trade, and edit entries, from Reconcile cash.

## B1590

*1 December 2026*

Fixed:

- Signing out after a while without use now works, on every device.
- A session left unused is ended on the server too.
- Automatic savings interest no longer misses a day.
- Bank logos come from the right country.
- Index comparisons have the full daily history.
- Portfolio Manager shows every column side by side.
- Monte Carlo now agrees with My forecast for a plan with no target spending.
- System Administration settings line up.
- Portfolio Manager no longer splits words.
- Sign out shows in Blue Classic.
- "Forgot password?" is a link again on the sign-in page.
- The "Remember computers" setting says how it works.
- Signing in and stored secrets are better protected.

Added or enhanced:

- Mortgage and loan interest added for you.
- A price chart opens where you can see it.
- Portfolio Manager: every holding on one page.
- Portfolio Manager has charts beside the numbers.
- Instruments come with their price history.
- Remember this computer.
- Auto-lock up to 60 minutes.
- Transactions, realised gains and analysis on Stocks & Shares.
- Dismiss several items on Needs attention at once.
- Stocks & Shares has an Accounts pick list.
- Pop-ups use smaller, matching text.
- Portfolio Manager: lay it out your way, and save it.
- Portfolio Quick View (was Stocks & Shares) takes bank accounts.
- Sign-in code by email.

## B1538

*30 November 2026*

Fixed:

- Tabs use the whole width of the page.
- The database size makes sense after Start again, and you can give the space back.
- "License" in a US household on System Admin.
- Tax-related categories fit a phone.
- Readable on a phone, everywhere.

Added or enhanced:

- Ask Alfred and Quick Access float again on a computer.
- WealthHorizon keeps a log, and you can send it.
- One Ask instead of two.
- Payee logos come by themselves.

## B1524

*29 November 2026*

Fixed:

- Less empty space above your accounts on a phone.
- Categories and Payees are back in the menu for an administrator who is also an adviser.
- No more buttons covering your balances.
- On Windows, a failed request no longer stops WealthHorizon for everyone.
- Your choices on the import's review list are no longer lost.

Added or enhanced:

- The menus are grouped by what you do.
- System Administration in tabs.

## B1510

*29 November 2026*

Fixed:

- A payslip's non-taxable payments are read as such.
- The top menu bar no longer flickers on an iPad.
- Ask Alfred's question box and Ask button are the same height.
- "The model server could not be reached" says why.
- Ask Alfred is no longer sold as Pro.
- A backup keeps the days you spent in each country.
- The build number shows again in Blue Classic and Dark.
- The Month-end plan shows the accounts that pay your bills.
- The WealthHorizon icon shows in the browser tab on a Docker install.
- Two accounts with the same name are listed apart in Reports.
- A licence key that is refused says why, in plain English.
- An import no longer adds a second copy of a category you already have.
- Money's categories are no longer filed under EXPENSE and INCOME.
- The crosshair on a chart is where your pointer is.
- A US household's charts use US words.
- Start again shows its progress, and is still there when you come back.
- AI Assistance keeps every change you make before saving.
- Spreadsheets are read more safely.

Added or enhanced:

- About WealthHorizon.
- Legal details in System Admin.
- A set-up wizard for a new installation.
- Read a payslip PDF from the transaction.
- Non-taxable pay on a payslip.
- A Money import says where each account stops matching Money.
- See what you dismissed on Needs attention, and put it back.
- Dismiss on Needs attention goes in one tap.
- Start with a sample household.
- The top menu bar has its arrows back, and More.
- Delete by ticking, starting with the Month-end plan.
- Choose the Month-end plan's accounts from the plan.
- Risk Pyramid: close a tier to one line.
- Names are links, starting with the Risk Pyramid.
- ← takes you back to where you were.
- More names are links.
- Capital gains and dividends: names are links.
- More names are links in Reports and Stocks & Shares.
- Delete by ticking: transactions, accounts, instruments and users.
- Delete by ticking: more lists.
- Delete by ticking: planning, tax, goals and alerts.
- Delete by ticking: everywhere else.
- Set up your categories on one screen, as in Money.
- Totals in your own currency on the Accounts page.
- Start again can keep your settings.
- The bank is not said twice on the Accounts page.
- Money's Category Groups come across with your categories.
- Account numbers come across from Money.
- An investment account says where its trades' money goes.
- Two short questions for testers.

## B1442

*28 November 2026*

Behind-the-scenes changes only; nothing you will notice.

## B1438

*28 November 2026*

Fixed:

- An account's name fits an iPhone.
- AI Vulnerability Scoring fits the screen.
- Pages fit an iPad.
- An adviser's client list is a drop-down.

## B1436

*27 November 2026*

Added or enhanced:

- Imports spot the other side of a transfer.
- What the plan knows lists a credit card once, as its balance.
- Delete regular items from What the plan knows.
- Ask Alfred.
- Money imports bring transfers in as transfers.
- Transfers from a bank feed are marked new.
- Alfred answers more.
- The demo household pays for its subscriptions.

## B1422

*27 November 2026*

Fixed:

- The figures in a Stocks & Shares account line up.
- Asset Allocation's total matches Gross assets.
- Plain links can be read in dark mode.
- Small things.
- The demo's salary is income again.

Added or enhanced:

- Delete regular items from the Month-end plan list.
- Undo deleting a regular item.
- The third look is now called Blue Classic.
- The Risk Pyramid's lists are tighter.
- The WealthHorizon logo takes you home.
- Compact view uses less empty space everywhere.
- Cash flow: one line per account.
- Add transaction knows the instrument.
- More pages use less space.
- Readiness and System Admin use less space.

## B1406

*27 November 2026*

Fixed:

- The page you are on shows in the menus in the Money style.
- Colour back in the register.
- Clearer bank logos.
- Split transactions with deductions, as Money's paycheck splits have them.
- The cleared mark is readable in dark mode.

Added or enhanced:

- Pension: every figure in the answer is the same large size.
- Tax lines for the UK, and your own lines for anything more.
- Categories in and out as a spreadsheet.
- A Business mark on tax-related categories.
- Your Money tax categories come across.
- Tax Software Export, as Money had.
- Tax Summary.

## B1388

*26 November 2026*

Added or enhanced:

- A slimmer Accounts header, in every theme.
- Compact rows in every theme, and on your phone.
- You choose how long a nominee's access lasts, and you are reminded of it.

## B1382

*26 November 2026*

Fixed:

- The navigation-position button shows in the Money style.

Added or enhanced:

- Retirement accounts, in a US household.
- The menu starts across the top.
- Num straight after Date.
- Payment and Deposit columns by default.
- Dividend, not "Div".
- A clear logo on the sign-in screen.
- Switch to the accounts of somebody who named you as their nominee, without signing out.
- A household licence counts people, not households.

## B1378

*26 November 2026*

Added or enhanced:

- Add a logo from the account.
- Payment and Deposit columns, as in Money.
- Arrange the Accounts sections.
- Categories as a tree.
- Start again is easier to find.
- The menu starts across the top for someone new.

## B1374

*26 November 2026*

Fixed:

- Unticking Repeat stops the payment repeating.
- The Payslip and Split badges stay readable beside a long payee.
- Card purchases no longer show as Income on the Month-end plan.
- "Tax treatment" everywhere in a US household.
- Error messages name WealthHorizon, not "the server".
- One household on first sign-in.
- An expired licence no longer counts down to read-only on a version it covers.
- "A newer build is available" works on the Windows app.
- A big Money import no longer goes in twice (or three times).
- Start again finishes, and shows how far it has got.

Added or enhanced:

- One icon everywhere: the white arrow on green.
- Back up to OneDrive.
- The Month-end plan's list can be worked with.
- Where your data is.
- Privacy & connections.
- Remove empty household.
- The help explains "the server".
- Compact is now as dense as Money.

## B1362

*25 November 2026*

Fixed:

- The all releases link on What's new can be read in every skin.
- Dropping a file onto an import box reads it.
- Currency pairs switched on are kept up to date, crypto included.
- A currency pair can be removed from FX Rates.
- Sorted oldest first, the register says which way it pages.
- Closed accounts in a Money file can be imported.
- A new account from an import starts in your household's currency.
- "Checking" wherever a US household sees an account type.

Added or enhanced:

- Release notes on every release.
- Household licences cover a number of people, and have no public sign-up.
- One household per household licence; named seats for Adviser and Firm.
- One licence key, one installation.
- A subscription buys updates; the version you have keeps working.
- Licensed to.
- Standard and Pro differ in features.
- Future-dated entries are shaded light grey in the register.
- The release notes page has a theme picker.
- Compact rows.
- Create a category as you categorise.
- Credit cards have their own section on the Accounts page.
- The A/C button is gone for now.
- US spelling for a US household.
- No GIA for a US account.

## B1339

*25 November 2026*

Fixed:

- Checking, not Current, everywhere in a US household.
- Risk and return, and Check my chances, show wealth in today's money.

Added or enhanced:

- How is this worked out?
- Ask why.
- What's new links to every release.
- Planning keeps its landing page.
- The Risk Pyramid is drawn as a solid pyramid.
- Bank Connections, in Tools.
- A SimpleFIN sync matches payments entered ahead of the bank.

## B1319

*24 November 2026*

Fixed:

- Deleting an account that something points at.

Added or enhanced:

- Find duplicates.
- Recently deleted.

## B1313

*24 November 2026*

Fixed:

- Monte Carlo: a scenario that sets growth keeps its range of outcomes.
- Importing from another program matches the entries you already made.

Added or enhanced:

- Needs attention: a Yes button.
- Risk Pyramid.
- AI Assistance.
- Plainer words, and prices from where you are.

## B1289

*23 November 2026*

Fixed:

- A fetched exchange rate is checked before it is stored.
- Accounts: the Updated date follows your date setting.
- No more "�" in an account's mark.

Added or enhanced:

- The mark beside an account with no bank recorded shows its type.

## B1285

*23 November 2026*

Added or enhanced:

- Month-end plan: coming in and going out.
- Add the regular payments your history shows, in one click.

## B1281

*23 November 2026*

Fixed:

- Prices: the auto-refresh interval shows in full.

Added or enhanced:

- Needs attention.
- Growth & income, after a tester's first run.
- Row highlight you can follow.
- Import accounts, as a button.

## B1273

*23 November 2026*

Fixed:

- Fund distributions Money shows as "Unknown" are dividends.

Added or enhanced:

- Growth & income.

## B1269

*22 November 2026*

Fixed:

- The Stocks & Shares chart drew a holding at $0 until its first price.

Added or enhanced:

- Expected items.
- Transfers between your accounts, found for you.
- Income counts in investment performance.
- Profit this year / 1 year.

## B1261

*22 November 2026*

Added or enhanced:

- Statements balanced, with a record of each.

## B1259

*22 November 2026*

Added or enhanced:

- Balance an account from your bank's download.

## B1257

*22 November 2026*

Fixed:

- Prices no longer says the provider "could not be reached" after fetching fifty-three prices from it.

Added or enhanced:

- Missing Checks report.

## B1253

*22 November 2026*

Fixed:

- A dividend dated ahead counted twice in "still to come".
- Money's voids came across as reconciled and counted.

## B1251

*21 November 2026*

Behind-the-scenes changes only; nothing you will notice.

## B1249

*21 November 2026*

Added or enhanced:

- Prices come across from Money, and an instruments step after the import.

## B1247

*21 November 2026*

Added or enhanced:

- No running balance on the Investments view.
- Performance panel while holdings are unpriced.

## B1245

*21 November 2026*

Added or enhanced:

- Money's C column in the register.

## B1243

*21 November 2026*

Added or enhanced:

- Start again accepts RESET in any case.
- Void a transaction.

## B1241

*20 November 2026*

Fixed:

- "Coming up" on the front page no longer breaks a renewal's name a syllable to a line on a phone.

Added or enhanced:

- US banks and brokers through SimpleFIN.
- State income tax for every state, and a move mid-year.
- State estate taxes on the Estate tab.
- The US return's lines, and the US tax categories in one go.

## B1233

*19 November 2026*

Fixed:

- The account balance reports group as the Accounts page does.
- On an iPad, a long report printed the screen.
- Outbound and output.
- QIF and OFX files can be chosen on an iPad.
- A Money Home & Business file's receivables and sales tax import as what they are.
- "Are you tracking to plan?" compared today's money with the plan's year-end figure, and a plan that started in the…
- A fresh install no longer stops on its first screen with "LICENCE_REQUIRED".
- A password-protected MS Money file now asks for its password.
- A password-protected MS Money file really does ask for its password now.
- "Show inactive" can be seen in the Blue Classic look.
- Everything on Blue Classic's blue banner can be read.
- An OFX file with several accounts is no longer read as one.
- A long account name is shown in full at the top of its page.
- Blue Classic's text is no longer larger than the other looks'.
- The top menu bar clipped its last groups, and the side rail's foot took a third of the rail.
- Re-importing a Money file now brings in investment memos.
- A re-import no longer says "Nothing was imported".
- One list of pension wrappers.
- A voided Money transaction counted towards its account's balance.
- Money investment accounts imported wrongly.
- Quicken QIF files.
- US card statements as PDF.
- US dates in any file.
- The import from another program.
- A Money investment activity the import had no name for.

Added or enhanced:

- Reports print as a document, not a screenshot.
- Account Balances is a report, the summary.
- An account's controls are one corner, and Select starts from the register.
- An institution catalogue for the UK, the US and Ireland, with logos fetched for the lot.
- Stocks & Shares, under Portfolio.
- Which accounts are on Stocks & Shares is each account's own setting.
- Choose the currency your totals are shown in.
- A new household reports in its own country's currency.
- Text size.
- The app speaks the household's country.
- Investment memos from Microsoft Money.
- Start again.
- A balance is what the account holds today.
- US account types.
- Social Security in the planner.
- Required minimum distributions.
- A US retirement account is drawn by US rules.
- Medicare's income surcharge, IRMAA.
- Roth conversion planning.
- Bank of America My Financial Picture: import its CSV export.
- US drawdown order.
- US capital gains reporting.
- Standard deduction or itemising.
- US tax categories.
- Check numbers.
- Tax-loss harvesting suggestions.
- Wash sales.
- Import from Quicken and other programs.
- State income tax in the planner.
- Payees and Categories.
- A My Financial Picture export of every account.
- US estate planning in the planner.

## B1125

*19 November 2026*

Fixed:

- Saving an account's details looked temperamental.
- The Accounts title no longer runs down the page one letter per line.

Added or enhanced:

- Sort and filter are one row on the accounts list.
- An account's actions are small tiles beside the balance.
- Interest added automatically to a savings account.

## B1101

*18 November 2026*

Behind-the-scenes changes only; nothing you will notice.

## B1095

*18 November 2026*

Behind-the-scenes changes only; nothing you will notice.

## B1093

*18 November 2026*

Fixed:

- A QIF file's dates were read in two conventions at once.

## B1085

*17 November 2026*

Fixed:

- Table rows three lines tall on an iPad.

## B1069: the licence key is asked for first

*16 November 2026*

Fixed:

- A new install no longer stops on its first screen with "LICENCE_REQUIRED".
- When a change needs a licence key, WealthHorizon says so in a sentence.

## B1067: WealthHorizon for Windows

*16 November 2026*

New:

- Stocks & Shares, under Portfolio.
- Banks and providers for the UK, the US and Ireland.

Fixed:

- Money files: credit cards no longer come in as bank accounts, and a Money Home & Business file's receivables and sales…
- Statements: an OFX or QIF download is read for what it is, whatever the file is called.
- Planning: "Are you tracking to plan?" compares like with like.

## B1047: first release

*11 November 2026*

It includes:

- Your Money file, read directly.
- Accounts, investments, pensions and property in one place.
- Exchange rates kept by date.
- Payslips split for you.
- Planning.
- UK tax and estate planning.
- Documents.
- Backups.
- Feedback.

Not in this build:

- Open Banking bank connections are not switched on yet.

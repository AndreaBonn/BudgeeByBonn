# Budgee - User Guide

<div align="center">

**Everything Budgee does, in the order you are likely to need it**

[Back to the README](./README.md) · [Open the app](https://financial-management-by-bonn.web.app)

[![Italiano](https://img.shields.io/badge/Leggi_in_Italiano-009246?style=for-the-badge)](./USER_GUIDE_IT.md)

</div>

---

## Table of contents

1. [Before you start](#1-before-you-start)
2. [Your account](#2-your-account)
3. [Finding your way around](#3-finding-your-way-around)
4. [Recording an expense](#4-recording-an-expense)
5. [Recording income](#5-recording-income)
6. [Scanning a receipt with AI](#6-scanning-a-receipt-with-ai)
7. [Payment methods](#7-payment-methods)
8. [Recurring transactions](#8-recurring-transactions)
9. [Budgets](#9-budgets)
10. [Savings, liquidity and goals](#10-savings-liquidity-and-goals)
11. [Investments](#11-investments)
12. [Loans and financing](#12-loans-and-financing)
13. [Open accounts](#13-open-accounts)
14. [Deductible expenses](#14-deductible-expenses)
15. [Reading your numbers](#15-reading-your-numbers)
16. [Documents on Google Drive](#16-documents-on-google-drive)
17. [The weekly backup](#17-the-weekly-backup)
18. [Documents for your accountant](#18-documents-for-your-accountant)
19. [Importing and exporting](#19-importing-and-exporting)
20. [Your data and your privacy](#20-your-data-and-your-privacy)
21. [Working offline](#21-working-offline)
22. [When something does not add up](#22-when-something-does-not-add-up)
23. [Budgee and AI assistants (MCP)](#23-budgee-and-ai-assistants-mcp)

---

## 1. Before you start

Budgee runs in the browser. There is nothing to download from a store and nothing to install by hand.

**What you need**

- A recent browser: Chrome, Safari, Firefox or Edge
- An email address you can read, for the verification message
- A connection, at least the first time. After that Budgee also works offline.

**Installing it like an app (optional, recommended on a phone)**

1. Open [financial-management-by-bonn.web.app](https://financial-management-by-bonn.web.app).
2. On a phone, accept the browser's "Add to Home Screen" prompt. On a desktop, click the install icon in the address bar.
3. Budgee gets its own icon and opens without the browser bars.

Installing also unlocks one thing the browser tab cannot do: sharing a photo to Budgee from the gallery. See [chapter 6](#6-scanning-a-receipt-with-ai).

---

## 2. Your account

### Registering

1. Open the app and choose **Register**.
2. Enter your email and a password of at least 8 characters, with an uppercase letter, a lowercase letter and a digit.
3. Tick the box accepting the terms of use and the privacy notice. Both documents are linked next to the box, and the box is never pre-ticked: a consent that arrives already given is a button, not a consent.
4. You will receive a verification email. Click the link inside it.
5. Come back to Budgee and sign in.

The verification step is not optional: an unverified account cannot use the app. If the message does not arrive within a few minutes, check the spam folder before asking for another one.

If more than one field blocks the form, each error appears under its own field, all at once: fix everything and submit once.

### Signing in and out

The **Profile** menu in the header holds the sign-out button, together with the theme, the language and the currency. See [chapter 3](#3-finding-your-way-around). Budgee keeps you signed in until you sign out yourself: on a shared device, remember to sign out from the **Profile** menu.

### Forgot your password

On the sign-in screen press **Forgot password**, enter your account email and confirm: Budgee sends you an email with a link to choose a new password. If the message does not arrive within a few minutes, check your spam folder. Password recovery is switched off in the demo.

### Changing your password

Open the **Profile** menu in the header and choose **My profile**. The same screen holds the password change, the data export and the account deletion.

### Trying the demo first

If you would rather look around before registering, press **Try the demo** on the sign-in screen. Budgee opens in full with sample data, and no account is needed.

![The sign-in screen with the demo button](./docs/screenshots/en/28-sign-in-demo.png)

The demo lives in the browser tab only: a banner at the top says so, and the sample data disappears when you close the tab. Nothing you do there is saved to an account, and it does not touch the data of anyone signed in on the same browser. A few features are switched off and show "Not available in the demo": Google Drive, receipt scanning, data export, account deletion and password reset. The banner offers **Sign up** and **Exit the demo**.

---

## 3. Finding your way around

Budgee is divided into ten sections, and it opens on **Home**. On a desktop they are the tabs under the title. On a phone a bar at the bottom keeps the four you use every day, **Expenses**, **Income**, **Savings** and **Budget**, and a fifth button, **More**, opens a panel with the other five: Categories, Investments, Financings, Open Accounts and Documents.

![The expenses section on a phone, with the bottom bar](./docs/screenshots/en/26-mobile-expenses.png)

| Section | What lives there |
|---|---|
| **Home** | The month at a glance, the comparisons, the due dates and the latest expenses |
| **Expenses** | Everything you spend, the calendar, the trends, the cash share |
| **Income** | Everything you earn |
| **Savings** | What is left over, your available liquidity and your goals |
| **Categories** | Category analysis, comparisons, the year-on-year view |
| **Investments** | Your portfolio and its movements |
| **Financing** | Mortgages, loans and instalments |
| **Open accounts** | Money you owe and money owed to you |
| **Budget** | Monthly limits per category |
| **Documents** | Your paperwork on Google Drive |

### The controls in the header

The settings you rarely change live in one place, the **Profile** menu at the right of the title, so the top of the page is left to your data.

![The Profile menu](./docs/screenshots/en/20-profile-menu.png)

The menu holds:

- **My profile**: settings, AI keys, meal vouchers, privacy, password, export, deletion.
- **Home country**: the country you live in. It is used by the location of expenses, see [chapter 4](#4-recording-an-expense).
- **Currency**: the currency amounts are shown in. Budgee handles EUR, USD, GBP and PLN and converts between them.
- **Language**: a dropdown with Italian and English, shown here as the short code (IT, EN). The interface, the categories, the charts and the document folder names all switch.
- **Theme**: light or dark. The choice is saved and follows you across devices.
- **Help**: reopens the guided tour that you saw the first time.
- **Logout**: signs you out.

Two things stay outside the menu. The **meal vouchers** button appears next to it only if you declared that you have them, and shows how many you have left; see [chapter 7](#7-payment-methods). The **sync indicator** tells you whether Budgee is online and whether everything has been saved.

### The buttons of a section

Each section opens with a row of actions. In **Expenses** and **Income** it reads **Add expense** or **Add income**, **Scan** (the receipt scan, [chapter 6](#6-scanning-a-receipt-with-ai)), **Import** (Excel, [chapter 19](#19-importing-and-exporting)), **Search**, **Customize** and **Recurring** ([chapter 8](#8-recurring-transactions)). Investments, Financings, Open Accounts and Budget have the **Add** button and, except Budget, **Search**. On a phone the buttons wrap into full rows.

### The Home tab

Budgee opens on Home, the tab that answers "how am I doing this month?". From top to bottom:

![The Home tab](./docs/screenshots/en/29-home.png)

1. **Your month**: how much you have left to spend and, if you have a budget, the most you can spend per day. Without a budget the calculation starts from the month's income and the tab offers **Set a budget**.
2. **Comparison cards** for income, expenses and savings, set against last month, the same month last year and the start of the year. Tap **See the items** on a card to open the entries behind the number, split by category and by transaction.
3. **Upcoming due dates**: recurring items and financing instalments for the next seven days. If recurring items are waiting for confirmation, a button opens the confirmation.
4. **Categories at risk**: the ones that have already used more than 80% of their budget limit.
5. **Latest expenses**: the five most recent, with **See all** to open the Expenses section.
6. **The period report**, at the bottom of the tab.

The **+ Expense** and **+ Income** buttons open the right form with the cursor already on the amount. The shortcuts of the installed app do the same: long-press the Budgee icon on your phone and **+ Expense** and **+ Income** appear. Like the other tabs, Home can be reordered and simplified from **Customize**.

### Simple mode

Budgee has two modes on the same data: **Full**, with every feature, and **Simple**, for people who only want to record expenses and income and see how things are going.

![Simple mode](./docs/screenshots/en/30-simple-mode.png)

**Choosing the mode**

- On your first sign-in, before the tutorial, Budgee asks **How do you want to use Budgee?**. If you already have data, you go straight to Full without being asked.
- To change at any time, open the **Profile** menu and use the **Mode** row. The simple Home also has a **Switch to the full version** link.

**What changes in Simple mode**

- Four tabs remain: Home, Expenses, Income and Financing.
- The forms ask only for the essentials: country, links, deductible, meal vouchers and subcategory are hidden.
- The payment method is picked with one tap on a button, and Budgee suggests the one you used last for that kind of entry.
- Home shows the month (what you earned minus what you spent), the due dates and the latest entries.
- Customize is not available, and the choices you made in Full are waiting for you, untouched, when you go back.

**What does not change.** The data is the same: an entry recorded in one mode shows up in the other, and the hidden fields an entry already had are left alone if you edit it.

**To complete.** When you return to Full mode, Home lists the entries created in Simple mode that miss a detail (the country, for example). You complete them from there, one by one, and tap **I am done** once you have reviewed the period. If there is nothing to complete, the section does not appear.

### Filtering by period

Most sections have a period filter: current month, previous month, year, or a custom range. The statistics, the charts and the lists follow the period you pick.

### Hiding what you do not use

Each section has a **Customize** button (title: "Select sections to show"). Not everyone wants the calendar, or the Sankey diagram (a flow chart that shows where your money comes from and where it goes), or the cash chart. Turn off what you do not read: the choice is saved and synced, so you set it once.

Two blocks start hidden for new users because they repeat what is already on screen: **Savings Rate** in Expenses, since the Period Summary already says how much of your income you kept, and **Totals Summary** in Savings, which repeats the income and expenses of the summary. Open **Customize** to show them. In Expenses and Income the list follows the summary, and in Savings the key numbers do. A layout you saved yourself is never changed.

### When a new version ships

On open, Budgee checks whether one has been published. If so a notice appears with two choices: **Update** applies the new version and reloads the page, **Later** leaves it waiting and offers it again next time you open the app.

The update never starts on its own. A version taking over while you are typing an expense is the fastest way to lose it, so until you accept you keep using the one you opened. If you have several Budgee tabs, accepting in one updates the others, so old code never keeps running underneath a new release.

---

## 4. Recording an expense

1. Open the **Expenses** tab.
2. Press **Add expense**. The form opens.
3. Fill in what applies:

| Field | Notes |
|---|---|
| **Amount** and currency | Required. Choose the currency next to the number; it stays the one you used last time in that form, so a week abroad means changing it once. |
| **Description** | Free text, such as "weekly shop". |
| **Category** | Required. Pick the macro-category first. |
| **Subcategory** | Optional but recommended: it is what makes the analyses readable. |
| **Date** | Defaults to today. |
| **Payment method** | Required when you fill the form by hand. See [chapter 7](#7-payment-methods). |
| **Location** | Optional. The country where you made the expense, picked from a list you can search by typing. At the top of the list you find the last three countries you used. See "Where you spent" below. |
| **Link to a financing or an investment** | The two link fields sit behind this toggle, closed by default. Open it to tie the expense to a loan instalment (the balance goes down by itself) or to an investment. |
| **Recurring** | Turns the expense into a recurring one. See [chapter 8](#8-recurring-transactions). |
| **Tax-deductible** | Flags the expense for the end-of-year report, whether it is a deduction or a tax credit. See [chapter 14](#14-deductible-expenses). |

4. Press **Add Expense**.

The expense appears in the list, and the totals, the calendar and the charts update immediately.

### Editing or deleting

Open any expense from the list, or from a detail popup in the analyses. Every detail view has **Edit** and **Delete** inside it, so you do not have to go hunting for the original entry.

### Where you spent

Set your **Home country** once in the Profile menu. From then on:

- An expense made in another country shows that country's name next to it in the list. Expenses in your home country carry no label, so the ones that stand out are the foreign ones.
- The optional **Location** field can be set when you add an expense, changed later in the edit popup, and carried by recurring expenses and by the CSV and Excel import and export.
- The first time you choose a home country, Budgee assigns it quietly to the expenses you recorded before. Because this writes a value you never entered for any past trip, Budgee saves a safety copy first.
- Expenses that still have no country are counted by a badge (a small number) on a gear in the corner of the **Geographic Distribution** section ([chapter 15](#15-reading-your-numbers)).

### Searching

The **Search** button in the section header looks by keyword, date, category, amount range, payment method, location (**All locations** or **Without location**) or linked item.

Above the results a summary bar gives the number of expenses found, their total and the average. The **Statistics** button opens a panel with the breakdown by category, a monthly chart of the results and a few highlights: the largest item and the top month. Where an amount cannot be converted for lack of an exchange rate, the bar says how many entries are left out of the total.

![Search results with the statistics panel](./docs/screenshots/en/06-search-stats.png)

Click a result to expand it in place. The expanded entry has **Edit** and **Delete**, and when you close the edit Budgee returns you to the same spot in the results instead of sending you back to the top.

![The expense calendar and the monthly trend](./docs/media/features/en/spese.gif)

*The daily calendar marks heavier days with a stronger colour. The trend below shows how the month builds up.*

---

## 5. Recording income

The same form, with two differences: there is no deductible flag, and the payment methods on offer are the ones that make sense for money coming in (a direct debit is not a way of being paid; a voucher is).

1. Open the **Income** tab.
2. Press **Add income**.
3. Fill in amount, currency, category, description, date and payment method.
4. If the money is a return on an investment, open **Link to an investment** and pick it there: the investment records the actual return by itself.
5. Press **Add Income**.

![The income section](./docs/screenshots/en/07-income.png)

---

## 6. Scanning a receipt with AI

Instead of typing a receipt, you can photograph it. Budgee sends the image to Google Gemini, gets back the amount, the date, the description and a category suggestion, and fills the form in for you.

![The AI scan modal](./docs/screenshots/en/05-ai-scan.png)

This feature is off until you switch it on, and it needs two things: an API key of your own, and your explicit consent.

### Setting it up, once

1. Open the **Profile** menu, choose **My profile** and scroll to the **AI** section.
2. Paste a Google Gemini API key. Budgee tests it on the spot and tells you whether it works.
3. You can add more than one key: if one hits its limit, the next one takes over.

The key is yours, it is stored in your account, and it is the one piece of data left out of both the export and the backup, so it never ends up in a file you might forward to someone.

### Giving consent

The first time you press **Scan**, Budgee explains what is about to happen: the image leaves the app and reaches Google. A receipt can say a lot about you, from medicines to medical visits, so this is a separate decision from using Budgee itself. You accept it once and can withdraw it whenever you like, from the same profile screen. Withdrawing it turns the scan off; nothing else changes.

### Scanning

1. In **Expenses** or **Income**, press **Scan**, next to **Add expense** or **Add income**.
2. Upload a photo, a screenshot or a PDF. The limit is 10 MB.
3. Press **Extract data** and wait a few seconds.
4. The form opens already filled in. **Check it**, correct what is wrong, and save.

Budgee never saves the result on its own. What the AI reads is a proposal, and a receipt photographed at an angle in bad light can be misread.

### If the direction does not match

Scanning an invoice that reads as income while the expense form is open makes Budgee stop and ask which of the two you meant. It is the one mistake that would quietly corrupt your figures, so it asks rather than guesses.

### Sharing a photo from your phone

If you installed Budgee on your phone, it appears among the apps you can share to. Take the picture, hit share, choose Budgee: the app opens on the scan with the image already loaded. If the app was closed, the photo waits for it to open.

---

## 7. Payment methods

Every transaction can say how it was paid: cash, card or app, cheque, bank transfer, crypto, direct debit for expenses, voucher for income, meal voucher for both.

The field is required when a person fills in the form. Records the app generates on its own, such as a confirmed recurring entry or an investment return, keep filling it in their own way.

### It is pre-filled for you

Budgee looks at what you normally use for that category. If your groceries are always cash and your utility bills always direct debit, the field arrives already set. It only pre-selects when the field is still empty, so it never overrides a choice you made.

### If your history predates the field

In the **Expenses** tab, find the **Cash outflows** section and press the gear in its corner (**Manage payment methods**). A badge on the gear counts the expenses and income that have no payment method yet, and disappears when there are none. The window shows how much of your history is covered, on expenses and on income, and which categories are the worst off.

![The cash outflows section, where the payment method coverage opens](./docs/screenshots/en/04-cash-share.png)

Press **Complete the missing methods** and Budgee groups what is missing by category, proposing for each one the method you use most often there. You confirm the groups you agree with and it fills them in one go, rather than one entry at a time.

### Why it matters

Without this field, the cash chart in the Expenses tab has no total to calculate the percentage on, and the tax check cannot tell which of your deductible expenses were paid in cash. Both are described further down.

### Meal vouchers, a method with a balance

The meal voucher is the only method that works both ways: you receive it as compensation, then you spend it. It is also the only one that carries a balance of its own.

**Turning them on.** Open **My profile** and tick **I have meal vouchers**. From then on the method appears in the forms, and a button at the top next to the currency shows how many you have left. If you do not have them, the option is never offered anywhere: not in the entry forms, not in the edit dialogs, not in the recurring ones, and not in the assisted completion, which would otherwise assign past expenses to a channel you never had.

**The opening balance.** Click the button at the top. The first time, the panel shows no figure: it asks what to start from and on which date. The balance is worked out from your movements starting there, and without a starting point the count would run from the beginning of your history. A zero in place of the prompt would tell someone with vouchers in their pocket that they have none.

![The meal voucher balance panel](./docs/screenshots/en/19-meal-vouchers.png)

After that, every income in vouchers raises the balance and every expense lowers it. The figure updates as soon as you record the movement. The opening balance can be corrected at any time from the same panel.

**Paying partly with meal vouchers.** An expense can be paid half with vouchers and half with another method, in a single entry.

1. In the expense form choose **Meal Voucher** as the payment method.
2. Choose **All of it** if you paid entirely with vouchers, or **Only part of it**.
3. With **Only part of it**, type the share paid with vouchers. Budgee works out the rest by itself and updates it if you change the amount or the share.
4. Choose the method you used for the rest, for example cash, and save.

Example: a 12.50 expense with 8.00 in vouchers and the rest in cash lowers the voucher balance by 8.00 and the liquid balance by 4.50. The share must be above zero and below the total, otherwise the form flags the field and does not save. A split expense cannot be recurring, and an expense paid with vouchers, wholly or partly, cannot be flagged as deductible. In the list and in the detail the expense appears as "Meal voucher 8.00 + Cash 4.50", and search finds it when you filter by either method.

**Trend and autonomy.** With vouchers switched on, Budgee also shows a **Trend** panel: received, spent and the cumulative difference, with a chart over the period you choose (weekly for the last three months, monthly for the last twelve, monthly since the start of the year, yearly over the whole history). When there is enough history, a sentence tells you how many months your balance lasts at the current pace.

**They stay out of your liquidity.** In the current balance card, meal vouchers sit on a line of their own and do not enter the total, nor the month-end projection. They are real money, but spendable only in certain places: adding them in would say you can count on them for the rent. In period totals, budgets and savings they count like any other movement.

**A negative balance is not hidden.** If the count goes below zero, the panel shows the sign and explains it: either the opening balance is wrong or a credit is missing. Zeroing it would remove the only useful signal.

**Turning them off erases nothing.** Unticking the box removes the button and the option from the forms, but the movements you already recorded stay in the list with their label and keep counting in the totals. The opening balance stays written down too, so turning the feature back on returns you to where you were.

---

## 8. Recurring transactions

Rent, salary, subscriptions, insurance, instalments: things that come back.

### Creating one

1. While adding an expense or an income, switch on **Recurring**.
2. Choose the frequency: daily, weekly (with the day of the week), monthly (first day, last day, or a specific day) or yearly.
3. Save.

### Scheduling a one-time payment

A recurring entry is not only for things that come back: it also handles a single payment on a future date, such as the car tax.

1. While adding an expense or an income, switch on **Recurring or scheduled expense** (**Recurring or scheduled income** for an income).
2. In the frequency window choose **One-time**. The **Payment date** field appears.
3. Pick today or a later date, then save. Budgee confirms with "Payment scheduled for ...".

Until that day the entry does not touch the balance or the totals. In the **Recurring** list you find it labelled **Scheduled for** with the date. From the due date on, Budgee asks you to confirm it with the same window used for recurring items. Confirming creates the transaction, with the scheduled date and not the confirmation date, and the request does not come back. If it is no longer needed, choose **Cancel payment**: the entry closes without creating anything.

To change the date of a scheduled payment, delete it and create it again.

### They ask before they land

A recurring transaction is not written into your records by itself. When one is due, Budgee asks you to confirm it. You can adjust the amount, the description and the payment method before confirming, and you can refuse a single occurrence without cancelling the whole series.

This is deliberate: an amount that appears in your accounts without you agreeing is an amount you no longer trust.

### Managing them

The **Recurring** button, in the action row of the Expenses section, lists everything you have set up. From there you can edit a series, delete one occurrence or every future one, and go through the history of what has been confirmed.

---

## 9. Budgets

1. Open the **Budget** tab.
2. Pick a category and set a monthly limit.
3. Repeat for the categories you actually want to watch. Budgeting everything is the fastest way to stop reading any of it.

Budgee then shows, for each category, how much you have spent against the limit, a progress bar, and a projection of where the month is heading.

Budgets work on two levels: the macro-category, and the subcategories beneath it. You decide how far down to go.

**Copy last month.** The **Copy Budget from Previous Month** button brings last month's limits forward, so you do not retype them every time. You choose which ones to copy.

![Budget with progress bars per category](./docs/media/features/en/budget.gif)

---

## 10. Savings, liquidity and goals

The **Savings** tab answers a different question from the Expenses tab: not where the money went, but what is left.

### The savings view

- Monthly savings and the cumulative line
- Your saving rate, the share of income you actually keep
- Best and worst months
- Short observations on the patterns Budgee finds

The savings charts share one panel with a switcher: **Month by month**, **Cumulative** and **Savings rate**. One chart shows at a time, and each keeps its own show/hide choice in **Customize**.

![Savings trend](./docs/screenshots/en/09-savings-trend.png)

### Available liquidity

The liquidity card is a ladder rather than a single number:

```
total liquidity
  - what is sunk into investments
  = adjusted balance
  - what is already allocated to goals
  = really available
  + recurring income still to come this month
  - recurring expenses still to confirm
  - scheduled investments
  = available after everything already scheduled
```

The last line is the one worth reading before deciding you can afford something.

If you have meal vouchers, their balance sits below the ladder but not inside it: it is not liquidity and should not be spent mentally as if it were. See [chapter 7](#7-payment-methods).

### Goals

Click the **Available liquidity** card to open your goals.

1. Press to create a goal: a name, a target amount, a deadline (or "ongoing"), a priority and a colour.
2. Budgee works out how much you would need to set aside each month to arrive on time.
3. Use the **Add savings** button on a goal to allocate money to it. Money allocated to a goal stops counting as freely spendable, which is the entire point.
4. Completed goals get a visual confirmation; past ones move to the archive.

---

## 11. Investments

### Adding one

1. Open the **Investments** tab and add an investment.
2. Choose the type: bond, deposit account, share, mutual fund, ETF, cryptocurrency, property, and so on.
3. Enter the amount invested, the subscription date, the interest rate, the maturity date if there is one, and the gross and net expected return.
4. Say where the money came from: outside your tracked accounts, entirely from your liquidity, or partly.

### The movements of an investment

Each investment carries its own history:

- **Add capital** for a top-up
- **Release capital** for a partial or total withdrawal
- **Add return** for a coupon, a dividend, an interest payment or rent collected
- **Recurring returns** for what pays out on a schedule

Every movement can be edited or deleted afterwards. Returns can be linked to an income entry, and top-ups to an expense entry, so the same money is never counted twice.

### What the portfolio tells you

Invested capital, expected returns, actual returns, average interest rate, the next maturity, and a progress bar per investment showing how much of the term has passed.

![Investment portfolio](./docs/media/features/en/investimenti.gif)

### The card wallet

In the Investments section, active investments are cards peeking out of a wallet, with a count at the top. Liquidated ones stay lower down, in a list.

![The investment wallet](./docs/screenshots/en/31-investment-wallet.png)

1. Tap a card: a popup opens with the full investment sheet, with the same data and the same buttons as ever (add capital, withdraw, add return).
2. After an edit the popup stays open with the updated data.
3. Close it to go back to the wallet.

The card shows the invested capital, never the market value. The total invested sits in the pocket of the wallet, with its detail rows. The **average rate** is shown in two versions: **Active investments** and **Overall**, which includes the liquidated ones.

### Management fees

When you link an expense to an investment, a **Link type** field asks whether it is a **Capital contribution** or a **Management fee**. A fee does not add to the invested capital: it lowers the net return. The same choice is available when you edit the expense and on recurring expenses, and fees are labelled in the expense list.

On the investment card, the actual return is labelled gross, the **Management Fees** are shown on their own and a **Net Actual Return** sits beside them. The transactions window lists the fees along with the other movements.

![An investment card with management fees and net return](./docs/screenshots/en/15-management-fees.png)

### Cryptocurrency

A cryptocurrency investment is a register of purchases, not a single amount. Choose the cryptocurrency, then record each purchase with its **Quantity purchased**, **Purchase price (per unit)** and date. The invested amount is worked out from those and stays the cost you paid: it never follows the market, so your invested capital does not swing with the price.

The card shows the quantity held and the average purchase price. The price comes from CoinGecko. The **Current value** has four possible states:

- **Reading the price**, while it loads
- the value, with the **24h change** on its own line and the **Unrealised gain/loss** (the difference between today's value and what you paid, not yet cashed in)
- the same figures with "Price read on" and the date, when the last reading is older than ten minutes
- **Price unavailable**, with a refresh button, when no price was ever read

The refresh button (**Refresh the price**) asks for a new reading. Under it a chart, **Position over time**, sets the value of the position against its cost.

![A cryptocurrency position](./docs/screenshots/en/14-crypto.png)

**Record a sale** on the card takes the quantity sold, the sale price and the date. Selling more than you hold is refused, and a sale that empties the position points you to the investment liquidation. The **Realised gain/loss** is then shown per year under two criteria side by side, **LIFO** (the units bought last count as sold first) and **Average cost** (the average price of all your purchases), because on a partial sale they can differ and even have opposite signs. A notice states that the figure is indicative and not a tax return. Gains, realised or not, never enter the totals of the app. The investments CSV export adds four columns for each position: the asset, the quantity held, the average cost and the quantity sold.

---

## 12. Loans and financing

1. Open the **Financing** tab and add a loan: mortgage, car loan, personal loan, student loan, phone instalments, and so on.
2. Enter the amount, the start and end dates, the number of instalments, the instalment amount and the interest rate.
3. Record what you have already paid, either instalment by instalment or as a cumulative figure.

From then on, an expense linked to that loan reduces the balance by itself. The detail view shows the payment history and the amortisation schedule (the table of instalments, with the principal and interest part of each), and the section totals tell you how much you owe in total, how much of it is interest, and what you pay per month across every loan.

![Loans with payment progress](./docs/screenshots/en/16-financings.png)

### Paying an instalment

Every active financing has a **Pay installment** button.

1. Open the **Financing** section and find the financing.
2. Press **Pay installment**. The expense form opens already filled in: amount equal to the instalment, the financing's currency, the financing linked and direct debit as the method.
3. Check the fields, change them if needed (for example the amount of a different instalment) and save.

The remaining balance goes down by the instalment on its own. The button is there in both modes. For extra repayments and consumer loans there are the categories **Extra Loan Payment** and **Consumer Loan**.

---

## 13. Open accounts

For money that moves between people rather than between accounts: what you lent your brother, what the dentist has not invoiced yet, what a customer still owes you.

1. Open the **Open accounts** tab and create an account: a name, whether it is a debt or a credit, the initial amount, the opening date and notes.
2. Use **Pay** or **Collect** to record a movement. Budgee creates the matching expense or income for you.
3. Use **Add amount** when the same person adds another invoice to the same account.
4. When the balance reaches zero the account closes on its own.

The section totals separate credits from debts and show the net figure. Everything can be exported to CSV.

![Open accounts](./docs/screenshots/en/17-open-accounts.png)

---

## 14. Deductible expenses

Two terms that often get mixed up. A **deduction** is subtracted from the income you pay tax on, so it lowers your taxable income. A **tax credit** is subtracted directly from the tax already calculated, as a percentage of the expense (for example 19%). The **Tax-deductible** flag in the form covers both: in this chapter "tax-deductible" means the feature in general, while each tax type uses the right term.

1. While recording an expense, switch on **Tax-deductible**.
2. Open the deductible box in the Expenses tab to see the running total for the current year and the one before.
3. Drill into any past year.
4. Add a deductible amount that has no matching expense with the "extra" entries.
5. Read the breakdown by category to see what actually contributes.

Recurring tax-deductible expenses are flagged by themselves. Deductible capital contributions on investments are counted too. You can remove the flag from an expense without deleting the expense.

Everything here feeds [chapter 18](#18-documents-for-your-accountant).

### The tax type

Every tax-deductible entry can have a **Tax type** chosen from a list of eighteen, for example supplementary pension, health expenses, mortgage interest, education or donations, with **Other** at the end. Each type is either a deduction or a tax credit: supplementary pension, mandatory social security contributions and periodic allowances to a spouse are deductions; health expenses, mortgage interest, education and donations are tax credits.

![The tax types of deductible expenses](./docs/screenshots/en/33-tax-types.png)

**Setting it**

1. Record the expense and switch on **Tax-deductible**. The **Tax type** field appears.
2. If Budgee has an idea, the type is already chosen and carries the **suggested** label: this happens for an expense linked to a pension-fund investment and for the health and veterinary categories. It is a suggestion, not data: change it if it is wrong.
3. Save. From then on the type is data stored on the entry, and it never changes by itself.

You can also pick the type in the expense edit popup, on extra entries and on a recurring deductible one. If an entry stops being deductible it loses its type.

**Reading the summary.** In the year's deductible expenses popup, the **By tax type** section adds up the entries per type, with a filter by type and, for supplementary pensions, the breakdown by fund. Next to every type that has a limit you find the year's **Cap** and how much of it is left.

Two things to keep in mind. The numbers are indicative and are not a tax return: Budgee does not know your income, so it does not calculate the tax. And the pension headroom is overstated if you do not record the contributions from your employer and other funds: the summary says so and offers **Add an unrecorded contribution**, which opens the form with the type already chosen. If some entries are left out because an exchange rate is missing, the summary tells you.

---

## 15. Reading your numbers

### Category analysis

The **Categories** tab ranks your spending by macro-category, lets you drill into the subcategories, and shows what share each one takes. You can pick categories freely, compare income against expenses, and click any category to see the transactions behind the number.

![Category analysis](./docs/screenshots/en/12-categories.png)

### Year on year

Further down the same tab, Budgee compares two whole years, category by category, with the difference and the percentage change.

![Year-on-year comparison](./docs/screenshots/en/10-year-comparison.png)

The **Period** selector chooses between **Whole year** and **Same period, up to today**. The second compares the current year so far with the same stretch of the other year, which is the fair comparison in March. The chart beside the table shows the five categories that weigh most.

Click an amount cell and Budgee opens the expenses behind it. You can edit or delete them from there, and the comparison updates.

![The expenses behind one amount of the comparison](./docs/screenshots/en/11-year-comparison-detail.png)

Two things to know while reading it:

- A category present in one year only stays in the table, with the other year at zero. That row is usually the interesting one.
- One currency at a time. Adding up amounts in different currencies would produce a number that means nothing.

### Geographic distribution

In the Expenses tab, the **Geographic Distribution** section shows where you spent, on a world map and in a table ranked from the highest country to the lowest, with each country's share, total and number of expenses. It counts only expenses that have a location ([chapter 4](#4-recording-an-expense)).

![Spending by country on the map](./docs/screenshots/en/03-country-map.png)

The **Year** selector narrows it to one year or **All years**, and the **Continent** selector zooms the map, with **Whole world** as the widest view. It opens on the continent where you have the most expenses, counted by number of expenses and not by amount, so one large transfer abroad does not move the starting view. This section follows its own selectors and not the period filter of the tab.

The gear in the corner, **Manage expenses without a country**, carries a badge with the number of expenses without a country over your whole history. The window lists them: pick a country, tick the expenses you made there, and save once.

### Exploring a chart by dragging

Line charts with time on the horizontal axis are explored with a finger or a mouse: the expense and income trend, cumulative expenses and income, savings, the charts of the month, income and outflows in the report and the value of a crypto position.

![The slider on a chart](./docs/screenshots/en/32-chart-slider.png)

1. Drag your finger (or the mouse) across the chart. The cursor snaps from one real point to the next.
2. The part already covered takes the colour of the series.
3. Under the chart the values of the chosen point appear: the period and the figures.
4. When the chart opens, the cursor starts at the most recent point.

Where a point has a detail view, a button under the chart opens it. The cursor can also be moved from the keyboard, and a screen reader reads the values of the point.

### Cumulative expenses and income

In the Expenses and Income sections a chart shows how much you have spent or earned up to a given day, adding up as it goes. The **Period** menu picks the range: **This year**, **Last year**, **Year by year** or **All time**. This chart too is explored by dragging.

### The month's budget on the trend chart

The expense trend chart draws the **Monthly budget** as a line, so you see the month approach its limit.

### Cash outflows

In the Expenses tab, Budgee charts how much of your spending goes through cash, month by month and category by category.

![Cash share](./docs/screenshots/en/04-cash-share.png)

The share is measured on amounts, not on the number of entries, and the total it is measured against only counts what has a known payment method. Whatever is still missing is stated explicitly rather than quietly lowering the percentage.

### Insights

- A calendar heatmap of the month, day by day: the color of each day is more intense where you spent more
- A Sankey diagram of where the money flows (the wider the band, the larger the amount)
- Cumulative trends for expenses, income and savings
- Patterns and anomalies, with short suggestions
- The current period against the previous ones
- Custom reports over any range, with budgets recalculated proportionally

---

## 16. Documents on Google Drive

Budgee does not store your documents. It organises them on your Drive and links to them.

1. Open the **Documents** tab.
2. Connect your Google account. Budgee asks for permission through Google's own screen: your password is never shared with it.
3. Budgee creates a **Budgee Documents** folder with 32 subfolders, from payslips to invoices, medical reports, insurance, contracts, tax documents and so on, organised by year.
4. Choose which folders you want to see. The rest stays out of your way.
5. Each folder has a direct link that opens it in Drive.

Folder names follow your language. Budgee only sees the files it created on your Drive: the rest of your Drive stays invisible to it.

![The Documents tab](./docs/screenshots/en/22-documents.png)

The **Documents for your accountant** box sits at the top of this tab, above the Drive backup notice. [Chapter 18](#18-documents-for-your-accountant) describes it.

---

## 17. The weekly backup

Once Drive is connected, Budgee writes a copy of your data into a **Budgee Backup** folder every seven days, and keeps the last eight copies.

One thing is worth being precise about: there is no server behind Budgee doing this at 3 a.m. The backup starts when you open the app. If you do not open it for two weeks, the copy waits for you. The app says exactly this on screen, and tells you when the last one actually ran, so nobody assumes a safety net that is not there.

---

## 18. Documents for your accountant

At tax time the hard part is not the arithmetic, it is remembering what to hand over.

![The wizard asking which return you file](./docs/screenshots/en/23-tax-wizard.png)

A notice stays at the top of the wizard for its whole length: the amounts are estimates, they are worked out from the data you entered, and an accountant should check them. Budgee organises documents, it does not give tax advice.

1. Open the **Documents** tab and press **Prepare the documents** in the **Documents for your accountant** box, above the Drive notice.
2. Say which return you are filing. There are seven profiles, from an employee filing a 730 to a self-employed professional, a partner in a company, or a business on simplified or ordinary accounting.
3. Pick the tax year.
4. Tick the situations that apply to you: property, family, medical expenses, education, and so on. Only the chapters you tick become screens, so an employee renting a flat with no children does not walk through twelve pages that do not concern them.
5. Go through the sections one at a time. Each one asks a question, names the Drive folder where that paperwork usually lives, and lets you pick the files straight from there.
6. Generate the archive.

**What comes out**

A single ZIP holding the documents you picked, plus what Budgee already knows:

- Your tax-deductible expenses for the year (deductions and tax credits), grouped by category, with totals, and your income
- A list of what is missing, keeping the mandatory items apart from the optional ones
- A note on the deductible expenses you paid in cash. Since 2020 the 19% tax credit generally requires a traceable payment, with medicines and public health providers as the exceptions. Budgee does not know who provided a service, so this is a list to check with your accountant, not a verdict.
- A list of the things that are not files at all: your IBAN, your dependants' tax codes, your withholding agent's details. Budgee names them without including them, because a ZIP travelling by email is no place for that.

The wizard follows Italian tax rules for the year you choose. If you file somewhere else, the list will not match what you need.

---

## 19. Importing and exporting

**Bringing data in.** The **Import** button, in the Expenses and Income action rows next to **Scan**, reads an `.xlsx` file and loads the transactions in bulk. It is the fastest way to move a spreadsheet you have been keeping for years.

**Taking data out.** Every section exports to CSV: expenses, income, investments, loans, open accounts. There is also a period export that only covers the range you are looking at.

For a full copy of everything at once, see the next chapter.

---

## 20. Your data and your privacy

Everything in this chapter lives in **My profile**, in the Profile menu.

### Export everything

One button downloads the whole account as a ZIP: a complete JSON, plus one CSV per section. It is read from the database rather than from what the app happens to have in memory, so nothing is left behind. The only thing deliberately excluded is your Gemini API key, which has no business sitting in a file you might forward.

![The profile screen](./docs/screenshots/en/21-profile-privacy.png)

### Delete the account

Deletion walks through every part of the account, not just the main record, and asks for your password to confirm. If it is interrupted halfway, the next sign-in picks it up where it stopped instead of leaving data behind with nobody to claim it.

This cannot be undone. Export first if there is any doubt.

### The privacy notice

The [privacy notice](https://financial-management-by-bonn.web.app/src/pages/privacy.html) is written in Italian and English and reachable from inside the app. It says what is collected, why, and who else sees it.

![The privacy notice](./docs/screenshots/en/24-privacy-notice.png)

### AI consent

Receipt scanning asks for a consent of its own and can be withdrawn from the same screen at any time. If the notice changes in substance, Budgee asks again rather than assuming the old answer still covers the new situation.

---

## 21. Working offline

Budgee keeps working without a connection. Anything you add is stored locally and sent up as soon as you are back online; the indicator in the header tells you where things stand.

Two habits make offline use painless:

- Open the app at least once while online before a trip, so the data is fresh locally.
- Wait for the indicator to say everything is synced before closing the app on a flaky connection.

If you use Budgee on more than one device, changes made on one show up on the others without a reload.

---

## 22. When something does not add up

**I registered but I cannot get in.** The account has to be verified. Look for the email, spam folder included, and click the link.

**The verification email never arrived.** Ask for another one from the sign-in screen. If nothing comes, the address may have a typo: registering again with the correct one is the quickest route.

**My month looks empty.** Check the period filter. It is easy to leave it on a previous month or a custom range and conclude the data is gone.

**An expense will not save.** The amount, the category and, when you fill the form by hand, the payment method are required. The form says which field is holding things up.

**The AI scan says there is no key.** Add a Gemini key in My profile. Without one the feature stays off by design.

**The scan read the wrong figures.** It is a proposal, not a verdict. Correct the fields before saving; a crumpled or badly lit receipt is hard to read for anyone.

**The cash chart says a chunk is unmeasured.** Those are the transactions with no payment method. The assisted completion, behind the gear on the Cash outflows section, fixes them in bulk.

**I cannot find "Meal Voucher" among the payment methods.** It has to be turned on first: My profile, tick **I have meal vouchers**. While it is off the option appears nowhere, on purpose.

**The meal voucher button shows no figure.** The opening balance is missing. Click the button and state what to start from and on which date.

**My meal voucher balance is negative.** Either the opening balance is lower than the truth, or a credit is missing. Correct the starting figure from the same panel, or record the income that is missing.

**Meal vouchers do not show up in my available liquidity.** That is deliberate: they sit on a line of their own because they cannot be spent everywhere. They are there in the totals, the budgets and the savings.

**The backup has not run.** It starts when you open the app, not on a schedule. Open Budgee with Drive connected and it catches up.

**A recurring transaction has not appeared.** It waits for your confirmation. Look at **Recurring**.

---

## 23. Budgee and AI assistants (MCP)

### What it is

Budgee MCP is a small program that runs on your computer and lets an MCP-compatible AI assistant (Claude Code, Claude Desktop and others) answer questions about your Budgee data. MCP is the protocol an assistant uses to call external tools.

There is no web API and no Budgee server in between. The program signs in to Firebase with your account, reads only that account's data and goes through the same security rules as the app. You download it, configure it once and register it in your assistant.

It is an option for people who want to ask an AI assistant about their own accounts. If you do not use it, you lose nothing of the app.

### What it does and does not do

- **Read-only.** It never writes anything: it does not add, edit or delete.
- **No market prices.** An investment is reported at cost basis, never at market value.
- **No currency conversion.** Every amount is given per currency, for example 120.50 in EUR and 30 in USD, never added together.
- **Only accounts in the monthly format.** Your account migrates by itself the first time you open the app after 22 September 2026. If the tools answer `NOT_MIGRATED`, open Budgee once and try again.

Seven tools, which the assistant picks by itself according to the question:

| Tool | What it returns |
|---|---|
| `month_summary` | Income, expenses and balance for a month, expenses by category and budgets with limit and spent |
| `list_transactions` | The list of expenses and income, filterable by dates, category and type |
| `spending_by_category` | Expenses by category over a range, highest first |
| `list_recurring` | Recurring items, expense and income, with frequency and status |
| `list_financings` | Financings: instalment, instalments paid and total, remaining balance |
| `list_investments` | Investments at cost basis, with the declared expected returns |
| `monthly_totals` | Income, expenses, balance and number of entries for every month of a range, up to 36 months, per currency. A month with no entries is listed with zeros |

### Requirements

- **Node.js 20 or later** (tested on 20, 22 and 24). You download it from [nodejs.org](https://nodejs.org); `node --version` tells you which version is installed.
- **Linux or macOS.** On Windows the program refuses to start: use it inside WSL.
- A Budgee account (you create one at [financial-management-by-bonn.web.app](https://financial-management-by-bonn.web.app), see [chapter 2](#2-your-account)) that has been opened at least once after 22 September 2026.
- An MCP-compatible assistant, for example Claude Code or Claude Desktop.

### Install and verify

The commands go in the Terminal: on macOS it is in Applications > Utilities > Terminal. Download the file from the latest release and check that it is the published one:

```bash
mkdir -p ~/.local/share/budgee-mcp && cd ~/.local/share/budgee-mcp
curl -LO https://github.com/AndreaBonn/BudgeeByBonn/releases/latest/download/budgee-mcp.mjs
curl -LO https://github.com/AndreaBonn/BudgeeByBonn/releases/latest/download/budgee-mcp.mjs.sha256
# Linux
sha256sum -c budgee-mcp.mjs.sha256
# macOS (instead of the Linux line)
shasum -a 256 -c budgee-mcp.mjs.sha256
```

Use the line for your system: the check must answer `OK`. If it does not, delete the file and download it again: do not use it. To see the version: `node budgee-mcp.mjs --version`. The `--help` command lists the commands.

### Set up the credentials with `init`

```bash
node budgee-mcp.mjs init
```

The command asks for your Budgee email and password. The password is not shown as you type it. Then:

1. It tries the sign-in. If the email or password is wrong it writes nothing.
2. It writes the credentials file to `~/.config/budgee-mcp/credentials.json`, readable only by you. If the file already exists, it replaces it only if you answer `s`.
3. It prints the exact command to register it in Claude Code, with the real paths of your computer, and the three values (command, argument, variable) to set up another assistant.

Ctrl-C cancels.

### Connect it to Claude Code

Copy the command that `init` printed. It has this shape, with your computer's paths in place of the placeholders:

```bash
claude mcp add budgee \
  --env BUDGEE_CREDENTIALS_PATH=/absolute/path/credentials.json \
  -- node /absolute/path/budgee-mcp.mjs
```

The program must be registered with no other arguments: an unknown argument makes it exit with an error.

### Connect it to Claude Desktop

Claude Desktop reads MCP servers from a configuration file, `claude_desktop_config.json`. You open it from Claude Desktop with **Settings > Developer > Edit Config**. On disk it lives at:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Linux: `~/.config/Claude/claude_desktop_config.json`

Add a `budgee` entry to the MCP servers. If the file already has an `"mcpServers"` block, the entry goes inside that one, separated from the others by a comma, without creating a second block. The values are the three that `init` printed at the end: command (`node`), argument (the path of `budgee-mcp.mjs`) and variable (`BUDGEE_CREDENTIALS_PATH`, the path of the credentials file).

Paths must be written in full: inside the JSON the tilde `~` is not expanded. Example on macOS, with your user name in place of `<your-name>` (the command `echo $HOME` in the Terminal prints the `/Users/<your-name>` part already filled in):

```json
{
  "mcpServers": {
    "budgee": {
      "command": "node",
      "args": ["/Users/<your-name>/.local/share/budgee-mcp/budgee-mcp.mjs"],
      "env": {
        "BUDGEE_CREDENTIALS_PATH": "/Users/<your-name>/.config/budgee-mcp/credentials.json"
      }
    }
  }
}
```

Save the file, then quit Claude Desktop completely and reopen it. On macOS closing the window is not enough: use Cmd+Q.

If Claude Desktop cannot find `node` (this happens when Node is installed with a version manager), write the full path printed by `which node` in the terminal in place of `"node"`.

If after the restart Claude Desktop does not list budgee among its tools, check three things: that the file is valid JSON (one comma too many or too few is enough to break it), that the paths are complete and without `~`, and that you quit the app with Cmd+Q before reopening it.

### Check that it works

- In Claude Code, `claude mcp list` must show `budgee` as connected.
- In any assistant, ask one of the "Questions to try" below. If it answers with your own numbers, it works.

### Questions to try

- "How did November go? Income, expenses and balance." (`month_summary`)
- "How much did I spend per category since the start of the year?" (`spending_by_category`)
- "Show me last month's grocery expenses." (`list_transactions`)
- "Which recurring items do I have active?" (`list_recurring`)
- "How many instalments are left on my mortgage?" (`list_financings`)
- "How much have I invested, at cost basis?" (`list_investments`)
- "How did 2025 go month by month? Income, expenses and balance." (`monthly_totals`)

Without a date range the program reads every month of the account, and each month is one database read: on an account with many months it is better to name a period. `monthly_totals` always works on a range of at most 36 months and reads it in one go.

### Updating it

Download the new release over the old file with the same `curl` commands and repeat the fingerprint check. The credentials file and the registration in the assistant stay as they are. After replacing the file, restart the assistant.

To know when a new version is out, check the [Releases](https://github.com/AndreaBonn/BudgeeByBonn/releases) page of the repository. On GitHub you can follow it with **Watch > Custom > Releases**.

### If you change your Budgee password

The credentials file holds the old password. Run `node budgee-mcp.mjs init` again and answer `s` when it asks to replace the file.

### When something does not work

Errors have a code. The program's messages are in Italian.

| Code | What it means | What to do |
|---|---|---|
| `AUTH_FAILED` | Budgee did not let you in: the email and password do not match | Run `node budgee-mcp.mjs init` again with the right details, then close and reopen the assistant (if you do not, the program that is already running waits 5 minutes before trying again) |
| `UNAVAILABLE` | Network or Firebase not reachable | Check your connection and try again |
| `NOT_MIGRATED` | The account is still in the old format | Open the Budgee app once, then try again |
| `SCHEMA_UNSUPPORTED` | The account is newer than the program knows | Download the latest release |
| `PERMISSION_DENIED` | The security rules deny the read | Try `init` again; if it persists, report it with the [feedback guide](./FEEDBACK.md) |
| `VALIDATION_ERROR` | A value in the request is not valid, for example a badly written date, a range whose start comes after its end, or more than 36 months | Rephrase the question with dates as year-month-day and ranges of at most 36 months |
| `CREDENTIALS_MISSING` | The path of the credentials file is not set | Register it again with `--env BUDGEE_CREDENTIALS_PATH=...` |
| `CREDENTIALS_NOT_FOUND` | The file does not exist | Run `init` again |
| `CREDENTIALS_INSECURE` | The file or its folder has permissions that are too open, another owner, or the file is a symbolic link | The message says which: usually `chmod 600` on the file and `chmod 700` on the folder |
| `CREDENTIALS_INVALID` | The file is not valid JSON or a field is missing | Run `init` again |
| `INTERNAL` | Unexpected error | Try again; if it persists, report it |

A tool error does not close the program: the next question gets an answer. The `CREDENTIALS_*` errors are different: the file is read at startup, so the program writes the code and stops. For every question the program writes one log line to stderr (the channel programs use for diagnostic messages), with no amounts, descriptions or emails, for example `tool=month_summary outcome=ok`.

### What to know before using it

These are the points that matter most, and they are worth reading.

- **The password is on disk, in plain text.** The credentials file holds your Budgee password. The only protection is that it is readable only by you.
- **The read-only limit is in the program, not in the database.** The access the program gets could also write. That it does not is guaranteed by its code, which uses no write function, and by the tests that check it. The database rules do not prevent it.
- **An assistant that reads your finances can leak them.** If the same assistant can also send email or browse the web, a malicious page or email could ask it to send out what it has read. Use Budgee only in conversations you trust and keep confirmation on for the tools that send something outside.
- **The data goes to the assistant.** What the program reads is shown to the model of the assistant you use, under its terms.

The path of the data and the program's protections are described in [SECURITY](./SECURITY.md).

### License

Budgee MCP can be used for personal, non-commercial purposes, in unmodified copies: section 9 of the [LICENSE](./LICENSE) applies. Third-party components are listed in `THIRD_PARTY_LICENSES.txt`, attached to every release.

---

## Still stuck?

Read the [feedback guide](./FEEDBACK.md) for how to report a bug in a way that can actually be fixed, or write to andreabonacci95@protonmail.com.

<div align="center">

[Back to the README](./README.md) · [Read in Italian](./USER_GUIDE_IT.md)

**© 2025-2026 Andrea Bonacci**

</div>

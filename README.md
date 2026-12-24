**English** | [Italiano](./README_IT.md)

```
 ____            _
| __ ) _   _  __| | __ _  ___  ___
|  _ \| | | |/ _` |/ _` |/ _ \/ _ \
| |_) | |_| | (_| | (_| |  __/  __/
|____/ \__,_|\__,_|\__, |\___|\___|
                   |___/
```

# Budgee - Personal Finance Manager

A free web app to track expenses, income, budgets, investments and loans, installable on any device and synced across them.

![License: proprietary](https://img.shields.io/badge/license-proprietary-lightgrey)
![JavaScript](https://img.shields.io/badge/javascript-ES2022%2C%20no%20framework-f7df1e)
![Firebase](https://img.shields.io/badge/backend-Firebase-ffca28)
![Installable app](https://img.shields.io/badge/app-installable-5a0fc8)
![Languages](https://img.shields.io/badge/languages-IT%20%7C%20EN-009246)

[Open the app](https://financial-management-by-bonn.web.app) · [Try the demo](https://financial-management-by-bonn.web.app) · [Read the user guide](./USER_GUIDE.md)

Budgee is a personal finance app that opens in your browser and installs on a phone or a computer like any other app, without going through a store. You record expenses and income, set monthly budgets, follow investments, crypto and loans, keep financial documents on Google Drive and set savings goals, from a phone or a computer, with the same data on every device.

It was built for people who keep their finances in a notebook or a messy spreadsheet and want something easier without giving up detail. There is no subscription, no premium tier and no advertising. It works offline and syncs when the connection comes back, and, if you connect Google Drive, it saves a copy of your data there every week when you open the app. It is the project of one person, Andrea Bonacci.

## Get started in 3 steps

1. Open [financial-management-by-bonn.web.app](https://financial-management-by-bonn.web.app).
2. Register with an email and a password, or click **Try the demo** on the sign-in screen to look around with sample data, without registering.
3. Add your first expense: amount, category, date and payment method.

To install it on a phone or a computer see [Installation](#installation); every section is explained in the [user guide](./USER_GUIDE.md).

## In practice

A walkthrough on sample data: the expenses dashboard down to the spending map, a new expense, a search with its statistics, the year-on-year comparison opened on one cell, the crypto position and the budget.

![Budgee demo](./docs/media/budgee-demo.gif)

[Watch it as a video](./docs/media/budgee-demo.mp4)

To try it without registering, open [financial-management-by-bonn.web.app](https://financial-management-by-bonn.web.app) and click **Try the demo** on the sign-in screen. The whole app opens with sample data that you can browse and edit. Nothing reaches the cloud: the demo lives in that browser tab and disappears when you close it. The features that need real external services (Google Drive, receipt scanning, account export and deletion, password reset) say so instead of running.

![The sign-in screen with the demo entry](./docs/screenshots/en/28-sign-in-demo.png)

## Table of contents

- [Get started in 3 steps](#get-started-in-3-steps)
- [Installation](#installation)
- [Features](#features)
  - [Finding your way around](#finding-your-way-around)
  - [The Home tab](#the-home-tab)
  - [Simple mode](#simple-mode)
  - [Expenses and income](#expenses-and-income)
  - [Searching, with statistics](#searching-with-statistics)
  - [Scanning a receipt instead of typing it](#scanning-a-receipt-instead-of-typing-it)
  - [Spending by country](#spending-by-country)
  - [Cash outflows](#cash-outflows)
  - [Meal vouchers](#meal-vouchers)
  - [Budget](#budget)
  - [Savings](#savings)
  - [Investments](#investments)
  - [The investment wallet](#the-investment-wallet)
  - [Crypto portfolio](#crypto-portfolio)
  - [Loans and financing](#loans-and-financing)
  - [Open accounts](#open-accounts)
  - [Savings goals](#savings-goals)
  - [Recurring transactions](#recurring-transactions)
  - [Insights and the year-on-year comparison](#insights-and-the-year-on-year-comparison)
  - [Exploring charts by dragging](#exploring-charts-by-dragging)
  - [Tax-deductible expenses](#tax-deductible-expenses)
  - [Documents and the weekly backup](#documents-and-the-weekly-backup)
  - [Documents for your accountant](#documents-for-your-accountant)
  - [Your data and your privacy](#your-data-and-your-privacy)
  - [Languages, theme and mobile](#languages-theme-and-mobile)
  - [When a new version ships](#when-a-new-version-ships)
  - [Budgee for AI assistants (MCP)](#budgee-for-ai-assistants-mcp)
- [For the technically inclined](#for-the-technically-inclined)
  - [Tech stack](#tech-stack)
  - [Architecture](#architecture)
- [Contributing](#contributing)
- [Team and maintainers](#team-and-maintainers)
- [Security](#security)
- [License](#license)
- [Support the project](#support-the-project)

## Installation

Budgee is a hosted web app: there is nothing to download from this repository. The [three steps at the top](#get-started-in-3-steps) are enough to begin; this is the detail.

1. Open [financial-management-by-bonn.web.app](https://financial-management-by-bonn.web.app) in Chrome, Safari, Firefox or Edge.
2. Tap **Register**, enter an email and a password, and accept the terms of use. Click the link in the verification email to activate the account.
3. Optional: install it. On mobile the browser offers "Add to Home Screen"; on desktop, look for the install icon in the address bar. Budgee then opens like a native app.
4. Add a few expenses and income entries from the current month. Each one needs an amount, a category, a date and a payment method.
5. Open **Budget** and set limits for the categories you want to watch.

The [user guide](./USER_GUIDE.md) walks through every section step by step.

## Features

![Budgee expenses dashboard](./docs/screenshots/en/01-expenses.png)

*The Expenses tab: the action bar on top, the period selector, and the month's balance with income, spending and how much of the income you kept.*

### Finding your way around

The tabs along the top lead to the sections: Expenses, Income, Savings, Categories, Investments, Loans, Open accounts, Budget and Documents. Every section opens with the same action bar: add, scan, import, search, customize which blocks you see, and manage recurring entries.

The **Profile** menu in the header gathers your profile, the home country, the currency, the language, light or dark theme, the guide and sign out. The meal voucher balance sits next to it, for those who use them.

![The profile menu](./docs/screenshots/en/20-profile-menu.png)

Once signed in you stay signed in until you sign out from the Profile menu: there is no sign-out for inactivity.

### The Home tab

The app opens on the Home tab, which answers two questions: how much you can still spend this month and what is due in the coming days. From top to bottom:

- the month overview, with what is left of the budget and how much you can spend per day to stay within it
- comparison cards, for example against the same month last year and against the start of the year; a tap on a card opens the entries behind it, split by category
- upcoming due dates: recurring entries and loan instalments
- categories at risk, meaning those that already used more than 80% of their budget
- the latest expenses and, at the bottom, the period report
- quick buttons to add an expense or an income

The shortcuts of the installed app (long-press the icon) open the expense or income form directly, with the cursor on the amount. Each block can be hidden or reordered from **Customize**.

![The Home tab](./docs/screenshots/en/29-home.png)

### Simple mode

On first start, before the tutorial, Budgee asks how you want to use it. Simple mode shows Home, Expenses, Income and Loans, and forms without the optional fields; payment methods become buttons you tap. The data is the same as in full mode: only what you see changes, and you can switch between the two from the Profile menu at any time.

When you switch to full mode, the Home tab lists under **To complete** the entries recorded in simple mode that miss details (the country, or a subcategory), so you can fill them in at your own pace.

![Simple mode](./docs/screenshots/en/30-simple-mode.png)

### Expenses and income

For every transaction you can set:

- Amount and currency (EUR, USD, GBP, PLN)
- Category and subcategory, from a hierarchy you can customize
- A free-text description and a date
- The payment method: cash, card or app, cheque, bank transfer, crypto, direct debit for expenses, voucher for income, meal voucher for both. It is required when you fill the form by hand and comes pre-selected with the method you normally use for that category
- The country where you spent the money, if different from home
- A link to a loan instalment or to an investment, behind a toggle so the form stays short when you do not need it
- The tax-deductible flag and a recurring frequency

Other things you can do:

- Import transactions in bulk from an `.xlsx` file, and export to CSV or Excel
- Find the currency you used last time already selected: every form keeps its own memory
- Read live statistics: daily average, projected month-end total, highest-spending day
- Follow the month on a daily calendar and on a cumulative trend that draws the month's budget as a line, so you see the day you are going to cross it
- See expenses and income accumulated over time, with a menu to choose the period
- Find the last three countries you used at the top of the country field, so you do not search for them each time

![Expense calendar heatmap and monthly trend](./docs/media/features/en/spese.gif)

*The calendar marks the days with higher spending; the trend below builds up day by day against the budget.*

### Searching, with statistics

The search button opens a search across expenses, income, investments, loans and open accounts, with filters on category, period, amount, payment method, linked item and country. On expenses and income a bar above the results gives the count, the total and the average of what was found, and **Stats** opens the breakdown by category, a month-by-month chart and the highlights.

![Search results with the statistics panel](./docs/screenshots/en/06-search-stats.png)

*Searching "cena" across two years of data: 45 expenses, their total and average, and how they spread over the months.*

A result opens in place with its details and the edit and delete buttons. After an edit the search comes back to the same spot in the list instead of starting over.

### Scanning a receipt instead of typing it

**Scan** opens the AI scan: upload a photo or a PDF, and the amount, date, description and category land in the form already filled in. You check them and save, so nothing is written without you seeing it.

![AI scan of a receipt](./docs/screenshots/en/05-ai-scan.png)

Three things are worth knowing:

- The scan runs on Google Gemini with an API key you enter in your profile. Without a key the feature stays off.
- The image leaves Budgee, so it asks for a separate consent the first time, and you can withdraw it from the same screen.
- If you scan an invoice that looks like income while the expense form is open, Budgee stops and asks which of the two it is.

On a phone you can also share a photo straight from the gallery or the camera: Budgee shows up among the apps you can share to and opens on the scan with the image loaded.

### Spending by country

Set your home country in the profile menu and every expense records where it was made. Past expenses take the home country silently the first time you choose it; a trip abroad is a field in the form, and foreign expenses carry a flag in the list, and the search filters by country. Recurring expenses, CSV and Excel carry the country too.

The Expenses tab then maps where your money went, with a year selector and a continent selector that opens on the continent you travelled to most.

![Spending by country](./docs/screenshots/en/03-country-map.png)

*The darker the country, the more you spent there. The table under the map gives totals and counts.*

The gear on the section counts the expenses that still have no country and lists them: you pick a country, tick the expenses it applies to and save once.

### Cash outflows

Cash is the part of a budget that is easiest to lose track of. The Expenses tab charts how much of your spending goes through it, month by month and category by category, and says how much of the total is still unmeasured because the payment method is missing.

![Cash share by month and by category](./docs/screenshots/en/04-cash-share.png)

*The share is measured on amounts, not on the number of entries: ten coffees do not weigh as much as a rent payment.*

If your history predates the payment method field, the gear on this section shows the coverage and fills the gaps in bulk, one category at a time, suggesting the method you use most often for each.

### Meal vouchers

If you get them, you carry a second currency around: real money, spendable only in certain places. The "meal voucher" method works on income as well as on expenses, because a voucher is first received and then spent. You declare that you have them in your profile, set an opening balance with its date, and from there every movement paid in vouchers moves the counter.

![The meal voucher balance panel](./docs/screenshots/en/19-meal-vouchers.png)

*The balance is derived from your movements starting at the figure you declared. Until that figure exists the panel says so, rather than showing a zero that would look like data.*

An expense can be paid partly with vouchers and partly with another method: after choosing the meal voucher you say whether you paid everything or only a part, enter the voucher share, and record the rest with the method you used. One entry, and the voucher balance drops only by the share you entered.

The meal voucher section also shows how vouchers come in and go out over time, and for how many months they last at the pace you spend them. Averages and runway appear after two full months of records.

Meal vouchers stay out of your liquidity: adding them in would claim that money is available for the rent. In period totals, budgets and savings they count like any other movement. Turning the feature off hides it without erasing anything.

### Budget

Set a monthly spending limit for each category. Budgee shows how much you spent against the limit with progress bars, how much you can still spend per day to stay inside it, and lets you copy last month's limits in one click. Budgets follow the category hierarchy: macro-category first, then subcategories.

![Budget overview with progress bars per category](./docs/media/features/en/budget.gif)

### Savings

The Savings tab derives what you kept from income minus expenses: the current balance and the invested capital, the total saved, the average saving rate, the best and worst months. One chart switches between three views: month by month, cumulative, and saving rate.

![Savings trend](./docs/screenshots/en/09-savings-trend.png)

### Investments

Your portfolio in one place:

- Bonds, deposit accounts, stocks, funds, ETFs, crypto, real estate and more
- Invested amount, subscription date, interest rate, maturity, expected gross and net return, actual return, notes
- Dividends, interest and rent linked to the investment that produced them; extra contributions linked from an expense
- A movement history per investment, each movement editable or removable after the fact, and recurring returns for what pays on a schedule
- Portfolio totals: invested capital, expected and actual returns, average rate (for active investments and for all of them), next maturity

Management fees have their own place. When you link an expense to an investment you say whether it is new capital or a fee: fees stay out of the invested capital, the card shows them next to the net return, and the actual return is labelled gross with the net figure beside it.

![An ETF card with management fees and net return](./docs/screenshots/en/15-management-fees.png)

![Investments portfolio with progress and expected returns](./docs/media/features/en/investimenti.gif)

### The investment wallet

Active investments are cards sticking out of a wallet; settled ones stay in a separate list. A tap on a card opens a popup with the full card, with the same data and the same buttons as before. The total invested sits in the wallet pocket. The card shows the invested capital, never the market value.

![The investment wallet](./docs/screenshots/en/31-investment-wallet.png)

### Crypto portfolio

A crypto investment is a register of purchases, not a single amount. Each lot has its quantity, unit price and date; the card shows the quantity held, the average cost, the lots and the sales.

![A Bitcoin position with lots, market value and the position chart](./docs/screenshots/en/14-crypto.png)

*Market value, daily change and unrealized gain come from the current price; the chart compares the position with what it cost.*

- The price comes from CoinGecko and always carries the time it was read. A price older than ten minutes is shown with its date, and a price that could not be read is never replaced by a guess. A button asks for a fresh one.
- A partial sale is recorded from the card. The realized gain is shown per year under two calculation methods side by side: LIFO, which treats the most recently bought units as sold first, and average cost, which uses the average price of all purchases. On a partial sale the two results can differ and even have opposite signs. The page states that the figure is indicative and not a tax return.
- What the app counts as invested is what you paid, never the market value, and gains do not enter any total: your net worth does not move with the price of bitcoin.
- The position travels in the CSV export.

### Loans and financing

Mortgages, car loans, personal and student loans, phone financing and more: amount, dates, instalments, rate, paid and remaining, with progress bars, a detail view with the payment history and amortization schedule, and expenses linked to the instalments they pay.

On every active loan the **Pay instalment** button opens the expense form already filled in with the instalment. For loans there are also expense categories for an extra instalment payment and for a consumer loan.

![Loan tracking](./docs/screenshots/en/16-financings.png)

### Open accounts

Money you owe and money owed to you, per person or supplier: amounts, payment history, accounts that close themselves when the balance reaches zero, totals for credits, debts and net balance, search and CSV export.

### Savings goals

One-off goals with a deadline or ongoing ones, with target, saved amount, the monthly amount needed to hit the deadline, color-coded progress, priority, and an archive for completed goals. The liquidity card shows how much of your balance is set aside for goals.

### Recurring transactions

Rent, salary, subscriptions, utilities: daily, weekly, monthly (first, last or a given day) or yearly. Besides a frequency, you can schedule a **one-time** payment, which happens once on the date you choose. Each occurrence asks to be confirmed before it lands in your records, so nothing is added behind your back. Amount, description and method stay editable, and a single occurrence or all future ones can be deleted.

### Insights and the year-on-year comparison

The Categories tab ranks spending by macro-category with drill-down to subcategories, compares income and expense categories, and adds pattern detection with short suggestions.

![Category analysis](./docs/screenshots/en/12-categories.png)

It also compares two whole years, one category at a time, or the same stretch of both years up to today's date. A category present in one year only stays in the table with the other year at zero, because a line that disappears is usually the one worth looking at.

![Year-on-year comparison by category](./docs/screenshots/en/10-year-comparison.png)

Every amount in the table opens the expenses behind it, and each one can be edited or deleted from there.

![The expenses behind one cell of the comparison](./docs/screenshots/en/11-year-comparison-detail.png)

### Exploring charts by dragging

On line charts with time along the horizontal axis (expense and income trends, cumulative charts, savings, the crypto position) you drag a finger or the mouse along the chart: a cursor stops on the real data points and the values of that point appear below the chart. It starts from the most recent point. On charts that have a detail view, a button below the chart opens the detail of the selected point.

![The slider on a chart](./docs/screenshots/en/32-chart-slider.png)

### Tax-deductible expenses

Flag expenses as tax-deductible as you record them, see them per tax year with the breakdown by category, add items that have no matching expense, and get recurring ones flagged automatically.

The two kinds are not the same thing. A **deduction** lowers the income your tax is calculated on (for example pension contributions); a **tax credit** lowers the tax you owe directly (for example 19% of health expenses). Each item can carry a **tax type**, chosen from a list (health expenses, pension contributions and others), and each type is either a deduction or a tax credit. Budgee proposes one when it recognizes a health category or a linked pension fund, and you confirm or change it. The yearly summary groups items by type and shows the annual caps and, where there is no cap, the deduction or credit percentage. It is an indication: it is not a tax return, and Budgee does not know your income, so it does not calculate your taxes or how much deductions and credits lower them.

![The summary by tax type](./docs/screenshots/en/33-tax-types.png)

### Documents and the weekly backup

The Documents tab connects Google Drive: 32 predefined folders (payslips, invoices, medical reports, contracts, insurance, taxes, vehicles and more), organized per year, translated in your language, opened with one click. Sign-in goes through your Google account, and Budgee only sees the files it created itself.

![The Documents tab](./docs/screenshots/en/22-documents.png)

Once Drive is connected, Budgee writes a copy of your data into a **Budgee Backup** folder every seven days and keeps the last eight. There is no server, so the backup runs when you open the app: if you do not open it for two weeks, the copy waits for you, and the app tells you when the last one actually ran.

### Documents for your accountant

At tax time the hard part is remembering what to hand over. The **Documents for your accountant** wizard, in the Documents tab, asks which return you file, which year and which situations apply to you, then walks you through the relevant sections and points at the Drive folder where each paper normally lives.

![The tax wizard](./docs/screenshots/en/23-tax-wizard.png)

What comes out is a single ZIP with the documents you picked, your deductible and tax-credit expenses for the year with totals, the list of what is missing (mandatory apart from optional), a note about deductible and tax-credit expenses paid in cash, and the list of things that do not belong in a folder, such as your IBAN, named without being included. The wizard follows the Italian rules for the tax year you pick, and a notice at the top says the amounts are estimates for an accountant to check.

### Your data and your privacy

![The profile screen](./docs/screenshots/en/21-profile-privacy.png)

- **Where the data lives.** On Google Firebase (Firestore), in the europe-west3 region, that is Frankfurt, Germany. It is encrypted on Google's servers but not end-to-end: end-to-end encryption is the kind where only you can read the data.
- **Take everything with you.** One button downloads the whole account as a ZIP: a full JSON plus a CSV per section, read from the database rather than from memory. The Gemini API key is left out on purpose.
- **Delete the account for good.** Deletion goes through every part of the account and asks for your password. If it is interrupted, the next login picks it up where it stopped.
- **Read what is collected.** The [privacy notice](https://financial-management-by-bonn.web.app/src/pages/privacy.html), in Italian and English, is reachable from the sign-in screen, because collection starts when you register.
- **Know what you agree to.** Registration asks you to accept the [terms of use](https://financial-management-by-bonn.web.app/src/pages/terms.html), with the box never pre-ticked. The acceptance is recorded with the version of the text and a server timestamp, and nobody can rewrite it afterwards.
- **Say no to the AI.** Receipt scanning is off until you turn it on and asks for a consent of its own.

Each user can only access their own data, enforced by the database rules (whoever runs the Firebase project can technically reach it from the console: see [Security](./SECURITY.md)); there is no tracking and no advertising.

### Languages, theme and mobile

Italian and English, chosen from the profile menu. Interface, categories, charts and folder names follow the language. The privacy notice and the terms appear only in languages where a person has read the text: an interface can fall back to another language, a binding document cannot.

Light or dark theme, saved and synced:

<div align="center">
<table>
<tr>
<td><img src="./docs/screenshots/en/01-expenses.png" alt="Light mode" width="420"></td>
<td><img src="./docs/screenshots/en/25-dark-mode.png" alt="Dark mode" width="420"></td>
</tr>
<tr>
<td align="center"><em>Light mode</em></td>
<td align="center"><em>Dark mode</em></td>
</tr>
</table>
</div>

On a phone the sections move to a tab bar at the bottom: Expenses, Income, Savings and Budget at hand, the rest under **More**. First-time users get a guided tour of the main features.

<div align="center">
<img src="./docs/screenshots/en/26-mobile-expenses.png" alt="Mobile expenses view with the bottom tab bar" width="280">
&nbsp;&nbsp;&nbsp;
<img src="./docs/screenshots/en/27-mobile-calendar.png" alt="Mobile spending calendar" width="280">
</div>

### When a new version ships

On open, Budgee checks whether a new version has been published and asks: update now, or later. Until you accept you keep the version you opened, so the app does not change under your hands while you are entering an expense.

### Budgee for AI assistants (MCP)

An advanced feature. A small program running on your computer lets an MCP-compatible AI assistant (Claude Code, Claude Desktop and others) answer questions about your Budgee data. There is no Budgee server in between: the program signs in to Firebase with your account, reads only that account's data and follows the same security rules as the app. It is read-only: it never writes, does not read market prices, does not convert currencies (amounts stay per currency) and reports investments at cost basis, never at market value.

Seven tools:

- `month_summary`: income, expenses, balance, spending by category and budgets for a month
- `list_transactions`: the list of expenses and income, filterable by dates, category and type
- `spending_by_category`: spending by category over a period
- `list_recurring`: recurring expenses and income
- `list_financings`: loans, with paid instalments and remaining amount
- `list_investments`: investments, with their cost basis
- `monthly_totals`: income, expenses, balance and number of entries for every month of a range of up to 36 months, in one call

Example questions: how much did I spend in October and in which categories? Which expenses did I record in the Groceries category in November? How much do I still owe on the mortgage? Which recurring entries are active? How much have I invested in total? How did my spending go month by month in 2025?

You need Node.js 20 or later and Linux or macOS (on Windows, inside WSL). The account must use the monthly format: it converts by itself the first time you open the app, otherwise the tools answer `NOT_MIGRATED` and opening the app once fixes it.

```bash
mkdir -p ~/.local/share/budgee-mcp && cd ~/.local/share/budgee-mcp
curl -LO https://github.com/AndreaBonn/BudgeeByBonn/releases/latest/download/budgee-mcp.mjs
curl -LO https://github.com/AndreaBonn/BudgeeByBonn/releases/latest/download/budgee-mcp.mjs.sha256
sha256sum -c budgee-mcp.mjs.sha256      # macOS: shasum -a 256 -c budgee-mcp.mjs.sha256
node budgee-mcp.mjs init
```

`init` asks for your Budgee email and password (the password is not shown while you type), tests the sign-in, saves the credentials file readable only by you and prints the `claude mcp add` command to copy; for any other MCP assistant, such as Claude Desktop, it prints the three values to enter: command, argument and variable. The messages the program prints are in Italian.

Worth knowing before you use it:

- the credentials file holds your Budgee password in plain text on disk, protected only by the file permissions
- the access it grants could also write: the read-only limit lives in the program's code and tests, not in the database
- an assistant that reads your finances and can also send email or browse could leak them if a malicious page or email asks it to: use Budgee only in conversations you trust and keep confirmation on for tools that send anything out
- after a failed sign-in (`AUTH_FAILED`) run `init` again with the right details and restart the assistant: the running program does not retry for 5 minutes

Step-by-step installation, updating, error codes and usage are in the [user guide, chapter "Budgee and AI assistants (MCP)"](./USER_GUIDE.md#23-budgee-and-ai-assistants-mcp).

## For the technically inclined

This part describes how Budgee is built and is not needed to use it. The source code is private: what follows covers the choices, not the code.

### Tech stack

| Layer | Technology |
|-------|-----------|
| Frontend | Vanilla JavaScript (ES modules, no framework), HTML5, CSS3 with custom properties |
| Charts | Chart.js, served from the app's own domain |
| Data | Firestore in the europe-west3 region (Frankfurt, Germany) |
| Backend | Firebase Authentication, Firestore and Hosting. No server-side code of its own: the logic runs in the browser and the Firestore security rules are the only trust boundary |
| Offline | Service Worker with Network-First caching, plus the Firestore SDK's local cache |
| Storage | Transactions split into monthly documents, so an account keeps growing past the size limit of a single record |
| Documents and backup | Google Drive API with OAuth 2.0 |
| Receipt scanning | Google Gemini, with an API key the user supplies |
| Market data | Exchange rates from exchangerate-api.com, crypto prices from CoinGecko |
| Import and export | SheetJS for Excel, fflate for ZIP archives |

### Architecture

```mermaid
flowchart LR
    user(["You, on phone or desktop"])
    subgraph device["Your browser"]
        app["Budgee PWA<br/>all the logic"]
        sw["Service Worker<br/>and local cache"]
    end
    subgraph firebase["Firebase"]
        auth["Authentication"]
        db[("Firestore<br/>one space per user")]
        rules{{"Security rules"}}
    end
    drive["Your Google Drive<br/>documents and backup"]
    services["Gemini, CoinGecko,<br/>exchange rates"]

    user --> app
    app <--> sw
    app --> auth
    app --> rules --> db
    app -. "only if you connect it" .-> drive
    app -. "on demand" .-> services

    classDef client fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef cloud fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef guard fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef external fill:#f3f4f6,stroke:#6b7280,color:#1f2937
    class app,sw client
    class auth,db cloud
    class rules guard
    class drive,services external
```

Everything you see is computed in the browser. Firestore holds your data and its rules decide who can read it; the dashed services are called only for the feature that needs them: Drive when you connect it, Gemini when you scan a receipt with your own key, CoinGecko when you hold crypto, the exchange rates when you use more than one currency.

## Contributing

The source code is private, so contributions come as feedback. The [feedback guide](./FEEDBACK.md) explains how to report a bug in a way that can be acted on, request a feature or ask for support. Quick contact: andreabonacci95@protonmail.com

## Team and maintainers

Budgee is a solo project: one person builds and maintains it, Andrea Bonacci - [github.com/AndreaBonn](https://github.com/AndreaBonn)

## Security

The detailed inventory of security measures, and how to report a vulnerability, is in [SECURITY.md](./SECURITY.md).

## License

Proprietary. The web app is free for personal use; the source code is not distributed. See [LICENSE](./LICENSE). The MCP server file follows section 9 of the LICENSE: personal, non-commercial use of unmodified copies. The third-party components it contains are listed in `THIRD_PARTY_LICENSES.txt`, attached to every release.

## Support the project

If Budgee turned out to be useful, a star on this repository helps others find it.

Budgee is free to use. If you want to give something back, you can leave a tip via PayPal; the amount is up to you and entirely optional.

<div align="center">

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?logo=paypal&logoColor=white&style=for-the-badge)](https://paypal.me/AndreaBonacci19)

**© 2025-2026 Andrea Bonacci**

</div>

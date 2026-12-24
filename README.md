# Khata

A simple money manager that runs offline on your phone. No account, no ads, no server. Your records stay on your device.

**Open the app:** https://YOUR-USERNAME.github.io/khata/

| Records | Add an expense | Calendar |
|:---:|:---:|:---:|
| <img src="screenshots/records.png" width="240" alt="Daily list of records with income, spent and kept for the month"> | <img src="screenshots/entry.png" width="240" alt="Entry screen with the amount, category icons and a keypad"> | <img src="screenshots/calendar.png" width="240" alt="Month calendar with the total for each day"> |
| **Stats** | **Budget** | **Accounts** |
| <img src="screenshots/stats.png" width="240" alt="Ring chart and ranked list of spending by category"> | <img src="screenshots/budget.png" width="240" alt="Monthly limits with the amount left in each category"> | <img src="screenshots/accounts.png" width="240" alt="Account balances, net worth and the amount free to use"> |

The screenshots use made-up example data.

## Contents

- [What it does](#what-it-does)
- [Install](#install)
- [First setup](#first-setup)
- [Everyday use](#everyday-use)
- [Going further](#going-further)
- [Back up your records](#back-up-your-records)
- [Privacy](#privacy)
- [Troubleshooting](#troubleshooting)
- [Host your own copy](#host-your-own-copy)
- [For developers](#for-developers)
- [Credits](#credits)

## What it does

- **Fast entry:** type an amount, tap a category, tap Save. The keypad also adds up, so `120+45` saves as 165.
- **Records:** by day, on a calendar, or month by month, with search across every month.
- **Budgets:** a monthly limit for each category, with optional rollover of what is left.
- **Accounts:** cash, bank, mobile wallets, cards, loans, deposits, investments, gold, property and money owed to you.
- **Savings goals:** set money aside without moving it out of your account.
- **Plans:** separate budgets for trips, gifts, events and large purchases.
- **Scheduled items:** salary, rent, bills and instalments.
- **Household view:** tag each record as yours, your spouse's or joint.
- **Several currencies:** 18 to choose from, with exchange rates you type in yourself. Large numbers can be grouped as 12,34,567 or 1,234,567.

## Install

Khata is a web app. You open its address once, add it to your Home Screen, and it then works with no connection.

### iPhone

Needs iOS 15.4 or later.

1. Open the app address in **Safari**. It ends in `github.io`. The page you are reading now, on `github.com`, only shows the files.
2. Wait for the line **The offline copy is ready.**
3. Tap the **Share** button. On newer versions of iOS, tap the page menu button first, then **Share**.
4. Tap **Add to Home Screen**. If you see **Open as Web App**, keep it on. Tap **Add**.
5. Open Khata from its new icon and set it up there.

Install before you enter anything. Records typed in Safari stay in Safari and do not appear in the installed app.

### Android or computer

Open the same address in Chrome. You can use it right there, or install it from the browser's menu. Khata is designed and tested for the iPhone, so expect a phone-sized layout.

## First setup

1. Tap **Set up my money**.
2. Choose your currency. It is fixed once you have accounts, so pick it now.
3. Type what you have today in cash, bank and mobile wallet. Rough figures are fine, and you can leave any of them blank.
4. Tap **Start using Khata**.

To look around first, tap **Explore with example data**. Tap **Start fresh** when you are ready to use your own.

Worth doing in the first week:

| Task | Where |
|---|---|
| Add other accounts, cards, loans or deposits | **Accounts > Add an account** |
| Schedule your salary, rent and bills | **More > Scheduled** |
| Set monthly limits | **Stats > Budget** |
| Change the names used in the household view | **More > Settings > Names** |
| Start the budget month on your payday | **More > Settings > Starts on** |

## Everyday use

### Add a record

1. Tap the **plus** button at the bottom of any screen.
2. Type the amount.
3. Tap a category.
4. Tap **Save**.

The three buttons above the keypad change the account, the date and the details, such as who it was for or which plan it belongs to. A note is optional.

| Kind | Use it for |
|---|---|
| **Expense** | Money you spend |
| **Income** | Money you receive |
| **Transfer** | Money moving between your own accounts: a cash withdrawal, a wallet top-up, a deposit, a card or loan payment |

Transfers stay out of your income and spending totals.

### Save time

- **Repeated records:** anything you enter three times in 60 days appears above the categories, ready to fill in with one tap.
- **Notes:** a note you have used before picks its category for you.
- **Clear the amount:** hold the delete key.
- **Change the month:** swipe sideways on Records or Stats.
- **Hide amounts:** tap the eye at the top.

### Fix a mistake

Tap **Undo** in the message that appears after each change. For an older record, tap it to edit it, or tap the bin to delete it.

### Once a week

1. Compare each balance under **Accounts** with your bank or wallet.
2. If one differs, open the account and tap **Set actual balance**.
3. Save a backup.

## Going further

**Free to use** (on the Accounts screen) is the cash, bank and wallet money you can spend, after savings, bills due before the budget month ends and card balances.

**Savings goals** mark part of the money you already hold. Your account balance stays the same, and the amount leaves Free to use. Find them under **More > Savings**.

**Plans** hold the budget for a trip, gifts, an event or a large purchase, under **More > Plans**. Spending tagged to a plan stays outside your monthly limits unless you change that in the plan. During a trip, its name appears on the entry screen: tap it once and later expenses join the trip until you turn it off.

**Rollover** carries unspent money into next month's limit, and takes overspending away from it.

**Other currencies** need a rate first, under **More > Settings > Add a currency**. Then tap the currency sign on the entry screen to switch. Each record keeps the rate it was saved with.

The same guidance is inside the app under **More > Help**.

## Back up your records

**Your records exist only on your device. Deleting the Home Screen icon deletes them too.** Save a backup every week, and always before you update the app, change phones or remove the icon.

| Task | Where |
|---|---|
| Save a backup | **More > Backup > Save backup** |
| Save an encrypted backup | **More > Backup > With a password** |
| Restore, or move to a new phone | **More > Backup > Choose a file** |
| Go back to an earlier day | **More > Backup > Automatic copies** |
| Open your records in a spreadsheet | **More > Backup > Export records as CSV** |

Khata keeps one automatic copy a day for the last seven days you used it. These copies live inside the app, so they do not replace a backup file. A forgotten backup password cannot be recovered.

## Privacy

- Records are stored in the browser's storage on your device.
- There is no account, tracking or advertising.
- The app's security policy blocks it from contacting any site other than its own address, which it uses to load the app and check for updates.
- A 6-digit passcode is available under **More > Settings**. It keeps casual eyes out. Your phone's own passcode is what protects the device.

## Troubleshooting

| Problem | What to do |
|---|---|
| The icon opens GitHub | The icon was made from the `github.com` page. Remove it, open the `github.io` address in Safari and add it again. |
| The installed app is empty, but Safari shows my records | They are stored separately. In Safari, save a backup, then open that file in the installed app. |
| The new version does not appear | Allow up to 10 minutes after an update is published, then close and reopen Khata. Tap **Update** when it is offered. |
| A balance is wrong | Open the account and tap **Set actual balance**. |
| I forgot the passcode | It cannot be recovered. Tap **Forgot?** on the passcode screen, erase the app, then open your latest backup. |

Khata sends no reminders while it is closed, does not sync between devices, and does not import bank statements.

## Host your own copy

You need a free GitHub account. On the free plan, the repository has to be public.

1. Create a repository named `khata`.
2. Upload these files to its main folder: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-180.png` and `icon-512.png`.
3. Open **Settings > Pages**. Under **Source**, choose **Deploy from a branch**, then `main` and `/ (root)`, and tap **Save**.
4. Wait up to 10 minutes and refresh that page. It shows your app address, such as `https://YOUR-USERNAME.github.io/khata/`.

**To update,** save a backup in the app, then upload the new `index.html` and `sw.js` together over the old ones.

**Keep the address the same.** Records belong to the web address they were entered on, so renaming the repository or your account opens an empty app.

**Never upload a backup file.** Anyone can read a public repository.

## For developers

Plain HTML, CSS and JavaScript, with no framework, libraries or build step needed to run it.

| File | Purpose |
|---|---|
| `index.html` | The whole app: styles, code, fonts and icons |
| `sw.js` | Keeps an offline copy and delivers updates |
| `manifest.webmanifest` | Name, colours and icons for the installed app |
| `icon-180.png`, `icon-512.png` | App icons |
| `screenshots/` | Pictures for this page |

To try it on a computer, run this in the folder, then open `http://localhost:8000`:

```
python3 -m http.server 8000
```

If you change `index.html`, also change the version on the `const V` line in `sw.js`. Installed copies look for a changed `sw.js` to know there is an update.

## Credits

- Icons: [Lucide](https://lucide.dev), ISC License. Some are derived from Feather, MIT License.
- Figures and headings: Anek by Ek Type, SIL Open Font License 1.1.

# Chief Wealth Management — Personal Investment Office

A single-page, mobile-friendly personal wealth dashboard inspired by institutional investment-policy frameworks.

## Features
- Executive financial dashboard and net worth calculation
- Cash-flow tracking and liquidity runway
- Debt management with avalanche and snowball payoff simulations
- Financial goals, funding progress, and personal vision
- Manually priced investments across multiple accounts
- Strategic asset allocation and drift comparison
- Risk-tolerance questionnaire and illustrative stress tests
- Editable investment policy statement (IPS)
- Investment decision journal and monthly balance-sheet snapshots
- Local JSON backup export and import

## Run
Open `index.html` in a modern browser, or deploy the repository to Vercel as a static site. No build command or environment variables required.

## Deploy with Vercel
1. Go to https://vercel.com/new
2. Import `Jhanser21/Chiewf-Wealth-Management` from GitHub.
3. Choose **Other** as the framework preset (static HTML).
4. No build command; root directory `./`.
5. Deploy.

## Security and limitations — read first
- **This is NOT an owner-only or authenticated website.** The static page itself is publicly accessible wherever published.
- **Financial entries are saved in your browser's localStorage** and are not uploaded to GitHub or Vercel by this app. Local storage is **not encrypted**; other people using the same browser profile or device may access it.
- Do **not** enter passwords, account numbers, login credentials, or financial data on shared devices.
- If you require a truly private, cross-device personal finance application, add server-side authentication, user-isolated encrypted data storage, authorization rules and security testing **before** using it for sensitive data.
- Prices are manually entered, not live quotes. No broker connections or trades are implemented.
- Historical balances, assumptions and risk scores are illustrative and should be verified before relying on them.
- The GitHub repository is currently public; change it to **private** in repository Settings if you want private source code.

This software is educational and is not financial or investment advice.

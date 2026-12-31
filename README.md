# FinanceFlow

Track income and expenses, set a monthly limit for each category, and see how much you have left. FinanceFlow also keeps track of account balances, savings goals, and money you owe friends or expect back.

**[Open the live demo](https://finance-flow-frontend-o34t.onrender.com/)** · [Try a budget](#try-a-transport-budget) · [Run locally](#run-locally) · [Architecture](#how-an-expense-changes-a-budget)

![A tour of the FinanceFlow dashboard, account manager, and income tracker](docs/preview.webp)

**Screenshots** · [Dashboard](public/screenshots/dashboard/Screenshot%202025-07-13%20012510.png) · [Expenses](public/screenshots/expenses/Screenshot%202025-07-13%20012652.png) · [Budget goals](public/screenshots/budget/Screenshot%202025-07-13%20012826.png) · [Analytics](public/screenshots/analytics/Screenshot%202025-07-13%20012733.png)

## Try a transport budget

Use a fresh account and fictional data. These numbers assume the default currency of USD.

1. Under **Budget Goals → Set Budget**, choose **Transport** and enter `100`.
2. Under **Expenses → Add Expense**, record a `Train pass` for `25`. Choose **Transport** and a date in the middle of this month.
3. Return to **Budget Goals**. The card should show **25.0%** and **$75.00 left**.
4. Edit the expense to `110` and return to the budget. The warning should say **Over budget by $10.00**. Refresh the page to check that the edit persisted.

To inspect the underlying entries, choose **Settings → Export Data** and download JSON or CSV.

## How an expense changes a budget

```mermaid
flowchart LR
    expenses["Expense form"] --> data["React data hook"]
    data <-->|JSON| api["Express API"]
    api <-->|Prisma| db[(PostgreSQL)]
    data -->|Expenses and goals| budget["Monthly budget cards"]
    data --> charts["Spending charts"]
```

The [React app](src/App.tsx) sends the expense to `POST /expenses` through a [TypeScript client](src/lib/api.ts). [Express](backend/index.mjs) checks the bearer token and saves the entry with the user’s ID. The [Prisma schema](backend/prisma/schema.prisma) stores expenses and budget goals separately.

**Keeping totals current.** After an expense changes, [useFinanceData](src/hooks/useFinanceData.ts) fetches the expense list again. [Budget Goals](src/components/BudgetGoals.tsx) sums the entries matching each goal’s category, month, and year. If you move a train pass to another category, both totals reflect the edit. This costs an extra request, and the browser scans the expense history once per goal.

**Currency previews.** [Settings](src/pages/Settings.tsx) saves currency preferences in the browser. Under **Currency & Conversion**, enable conversion and hover over an amount to preview USD in INR or vice versa. The [Money component](src/components/Money.tsx) changes only the symbol for other pairs or when the rate is unavailable. Stored amounts stay the same.

## Run locally

Use Git, Node.js 22 with npm, and a running [PostgreSQL](https://www.postgresql.org/download/) server (14 or later).

```bash
git clone --depth 1 https://github.com/kudala-bharani/finance-flow.git
cd finance-flow
npm ci
cd backend
npm ci
```

Create an empty local database owned by your development role. If you need both, run these commands as a PostgreSQL administrator.

```bash
createuser --pwprompt financeflow
createdb --owner=financeflow financeflow
```

Create `backend/.env` with the following values. Replace `PASSWORD` with the URL-encoded database password and `RANDOM_SECRET` with a private random string. Only the contact form needs `CONTACT_EMAIL_USER` and `CONTACT_EMAIL_PASS`.

```dotenv
DATABASE_URL="postgresql://financeflow:PASSWORD@localhost:5432/financeflow"
JWT_SECRET="RANDOM_SECRET"
```

From `backend/`, generate the Prisma client, apply the schema to the empty database, and start the API.

```bash
npm run build
npm run db:push
npm run dev
```

Check the terminal for a successful database connection. The [API status page](http://localhost:4000/) can respond even when PostgreSQL is unavailable.

In a second terminal at the repository root, run `npm run dev`. Open [http://localhost:5173](http://localhost:5173) or the URL Vite prints and sign up. If the API runs elsewhere, set `VITE_API_URL` in a root `.env.local` using [.env.example](.env.example) and restart Vite.

### Optional sample history

> [!WARNING]
> The [seed script](backend/seed-iron-man-data.js) **deletes and replaces financial records for user ID 1**. Use it only with a disposable local database. It expects that account to exist already.

For historical charts, sign up as the first user in a fresh database. Run `npm run db:seed` in `backend/` and refresh. The sample transactions cover February through July 2025, so current-month cards may be empty.

## Development and deployment

| Directory | Command | What it does |
| --- | --- | --- |
| Project root | `npm run lint` | Run ESLint |
| Project root | `npm run build` | Build the frontend into `dist/` |
| Project root | `npm run preview` | Serve the frontend build locally |
| `backend/` | `npx prisma studio` | Inspect local records |
| `backend/` | `npm start` | Start the Express server |

Deploy the API with PostgreSQL and the server environment variables above. Set `VITE_API_URL` to the public API URL **before** building the frontend. Serve `dist/` with a fallback to `index.html` for client-side routes.

[GitHub Pages guide](DEPLOYMENT.md) · [DigitalOcean guide](DIGITAL_OCEAN_DEPLOYMENT.md) · [Render configuration](render.yaml)

## Contributing

[Search the issues](https://github.com/kudala-bharani/finance-flow/issues) or [report a bug](https://github.com/kudala-bharani/finance-flow/issues/new) with steps and sample values. Omit private financial details. For a code change, fork the project, work on a branch, and open a pull request describing what you checked.

Built with [Vite](https://vitejs.dev/), [shadcn/ui](https://ui.shadcn.com/), [Tailwind CSS](https://tailwindcss.com/), and [Prisma](https://www.prisma.io/).

## License

The original README listed MIT. The repository has no top-level license file, and [the backend package](backend/package.json) lists ISC.

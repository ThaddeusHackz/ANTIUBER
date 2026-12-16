![ANTIUBER](https://img.shields.io/badge/ANTIUBER-Ghana_UI-F5C342?style=for-the-badge)

# ANTIUBER · A ride interface study for Ghana

An independent TypeScript recreation of the Uber Ghana website and rider experience. This is a design study, **not an official Uber service**. It cannot be relied on to arrange transport. Do not enter real Uber credentials, payment details or travel information.

[Project guide](../README.md) · [Web source](../web) · [Design notes](../docs) · [MIT](../LICENSE)

## Walk through the interface

| Screen | What to compare |
|---|---|
| `/` and `/gh/en` | Content hierarchy and the first call to action |
| `/ride` and `/reserve` | How the interface distinguishes now from later |
| `/activity` and `/help` | Whether someone can find a previous journey and support |

## Run locally

```sh
cd web
cp .env.example .env.local
# Use an isolated development project with fictional test data.
npm install
npm run dev
```

Open [localhost:3000](http://localhost:3000). Next.js App Router and Tailwind CSS render the interface; the [database notes](../README.md#database) describe Supabase and Postgres. For layout feedback, include the route, viewport and a screenshot with no personal details.

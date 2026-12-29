# Brain
GrimBank is a demo banking website built with Next.js. It uses simulated money only and is not a licensed bank. Live at https://grimbank.vercel.app.

## Read first
- [Roadmap](ROADMAP.md): what is next
- [Project log](PROJECT-LOG.md): what was decided and why. Read the last entries

## Where things are
- [Development status](docs/development-status.md): features table. It is out of date: it says login is not started
- [Security notes](docs/security.md): password rules and terms. Its last section is also out of date
- [lib/auth](lib/auth) and [app/actions/auth.ts](app/actions/auth.ts): sign-up, login and sign-out (Better Auth)
- [lib/sample-data.ts](lib/sample-data.ts): the made-up accounts and transactions
- [prisma/schema.prisma](prisma/schema.prisma): the database, which holds only users and logins so far
- [tests](tests): `npm test` for unit tests, `npm run test:e2e` for browser tests

## Before you finish
Add an entry to the project log and update the roadmap. Never write passwords, keys or personal details here.

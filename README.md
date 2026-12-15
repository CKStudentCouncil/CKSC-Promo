# CKSC Promo

建北特約商店平台（CKSC Promo）提供建國中學與北一女中師生查詢特約商店資訊，包含店家位置、分類與相關優惠內容。

## Features

- Browse stores near CKHS, Taipei Main Station, Ximen, and other areas.
- View store details and available partner information.
- Responsive web interface for desktop and mobile devices.
- Firebase Hosting deployment with SPA history fallback.
- Store content managed as JSON files in [`src/content/stores`](./src/content/stores).
- Read the partner book (特約本) page by page in [`src/pages/BookPage.vue`](./src/pages/BookPage.vue); page images live in [`public/book-pages`](./public/book-pages).

The map page is currently a placeholder and will be completed in a future release.

## Tech stack

- [Quasar](https://quasar.dev/) 2
- [Vue](https://vuejs.org/) 3
- TypeScript
- Vite
- Firebase Hosting
- Cloudflare Worker for the optional CMS OAuth service in [`cms-worker`](./cms-worker)

## Requirements

- Node.js 20 or newer
- Yarn

The repository pins Yarn 4.13.0 through `package.json`. Using Corepack is recommended:

```bash
corepack enable
```

## Getting started

Clone the repository and install dependencies:

```bash
git clone https://github.com/CKStudentCouncil/CKSC-Promo.git
cd CKSC-Promo
yarn install
```

Start the development server:

```bash
yarn dev
```

The Quasar development server opens the app automatically. To choose a different port or host, use the corresponding [Quasar CLI options](https://quasar.dev/quasar-cli-vite/cli-documentation).

## Available scripts

Run these commands from the repository root:

| Command | Description |
| --- | --- |
| `yarn dev` | Start the development server with hot module replacement. |
| `yarn lint` | Check source files with ESLint. |
| `yarn format` | Format supported source and documentation files with Prettier. |
| `yarn build` | Create a production build in `dist/spa`. |
| `yarn test` | Run the configured test command. Tests are not currently defined. |

## Updating store data

Store records are grouped by area in [`src/content/stores`](./src/content/stores):

- `ckhs.json`
- `station.json`
- `ximen.json`
- `other.json`

When adding or editing a store, preserve the existing JSON structure and validate the file before building the application. Store-specific rendering is implemented in [`src/pages/item`](./src/pages/item).

## Production deployment

Build the SPA and deploy the generated `dist/spa` directory to the configured Firebase Hosting project:

```bash
yarn build
npx firebase-tools deploy --only hosting
```

The active Firebase project is configured in [`.firebaserc`](./.firebaserc), and the Hosting configuration is defined in [`firebase.json`](./firebase.json). The SPA rewrite sends unknown routes to `index.html`, which keeps Vue Router history-mode URLs working after deployment.

To deploy with an already-installed Firebase CLI, use:

```bash
firebase deploy --only hosting
```

## CMS OAuth worker

The [`cms-worker`](./cms-worker) directory contains a separate Cloudflare Worker used by the CMS OAuth flow. It has its own dependencies and deployment lifecycle:

```bash
cd cms-worker
npm install
npm run dev
```

Deploy the worker with:

```bash
npm run deploy
```

Configure the worker's environment and secrets through Wrangler before deploying. Do not commit credentials or other secrets to the repository.

## Project structure

```text
src/
├── content/stores/   Store data
├── components/       Reusable Vue components
├── layouts/          Shared page layouts
├── pages/            Application pages and store views
├── router/           Vue Router configuration
└── css/              Global and page-specific styles
cms-worker/           Cloudflare Worker for CMS OAuth
public/               Static assets
```

## Contributing

Before opening a pull request:

```bash
yarn lint
yarn build
```

Keep store data changes focused, avoid committing generated build output, and update this README when development or deployment workflows change.

## License

No license has been specified for this repository. Contact the repository maintainers before redistributing or reusing the project.

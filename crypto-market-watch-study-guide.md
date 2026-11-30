# Crypto Market Watch (`coingecko_api_client`) — Complete Architecture Study Guide

> **What this is:** a line-by-line dissection of the Next.js application in `coingecko_api_client.zip`: how it works, how it is designed, how every module connects, why each decision was made, and where the weak spots are.
>
> **How it was produced:** every file in the zip was read (all 1,477 lines of application code and CSS, every config file, the `.git` history, and the `.next` dev output). Then the app was **rebuilt with the exact versions from its lockfile (Next.js 16.3.2, React 19.2.4)**, the API route was run against simulated CoinGecko responses (success, rate limiting, outages, network failure, disk errors), the UI was driven in headless Chrome, and the lint setup was executed. Anything tagged **Verified** was observed in those runs. The full record is in [Appendix A](#appendix-a-verification-log).
>
> **Rendering tip:** the diagrams are Mermaid. They render on GitHub, GitLab, VS Code (with a Mermaid preview extension), Obsidian and Notion.

**Conventions used below**

- `file:line` points at exact lines in the zip snapshot.
- **Gotcha** marks behavior that surprises people (often interview material).
- **Verified** marks behavior observed by building and running the code, not just reading it.
- **Say it like this** gives a sentence you can speak in an interview.
- *(inference)* marks my deduction from evidence, not something a file states.

---

## Table of contents

1. [The 2-minute mental model](#1-the-2-minute-mental-model)
2. [Repository map: every file and directory](#2-repository-map-every-file-and-directory)
3. [Next.js Pages Router primer (only what this app uses)](#3-nextjs-pages-router-primer-only-what-this-app-uses)
4. [Configuration and tooling files](#4-configuration-and-tooling-files)
5. [The boot layer: `_document.js` and `_app.js`](#5-the-boot-layer-_documentjs-and-_appjs)
6. [The home page: `pages/index.js`](#6-the-home-page-pagesindexjs)
7. [The ad component: `components/AdUnit.js`](#7-the-ad-component-componentsadunitjs)
8. [The core UI: `pages/coingeckodatatable.js`](#8-the-core-ui-pagescoingeckodatatablejs)
9. [The backend: `pages/api/coingecko/index.js`](#9-the-backend-pagesapicoingeckoindexjs)
10. [The static pages: About and Privacy](#10-the-static-pages-about-and-privacy)
11. [The styling system: `styles/globals.css`](#11-the-styling-system-stylesglobalscss)
12. [End-to-end flows](#12-end-to-end-flows)
13. [Vercel runtime realities](#13-vercel-runtime-realities)
14. [Design decision ledger](#14-design-decision-ledger)
15. [Known issues and how to fix them](#15-known-issues-and-how-to-fix-them)
16. [Repository history and provenance](#16-repository-history-and-provenance)
17. [Self-test questions](#17-self-test-questions)
- [Appendix A: Verification log](#appendix-a-verification-log)
- [Appendix B: References](#appendix-b-references)

---

## 1. The 2-minute mental model

### 1.1 What the app is

A **live cryptocurrency price dashboard**. A visitor opens one page and sees a sortable, searchable, paginated table of the top 250 coins by market cap (icon, symbol, name, price, 24-hour high, 24-hour low, 24-hour % change). The table refreshes itself every 60 seconds, with a countdown ring showing when the next refresh happens. The site carries one Google AdSense banner and has About and Privacy pages.

### 1.2 The architecture in one paragraph

It is a **Next.js Pages Router** application deployed on **Vercel**. The pages are **pre-rendered to static HTML at build time** and served from Vercel's CDN. In the browser, React **hydrates** the page and a client component (`CoinGeckoDataTable`) calls **one same-origin endpoint**, `/api/coingecko`. That endpoint is a **serverless function** acting as a **backend-for-frontend (BFF) proxy**: it calls the public CoinGecko API and, if CoinGecko answers with an error status or rate-limits the request (HTTP 429), it tries to fall back to a **JSON snapshot cached in the function's `/tmp` directory**. All sorting, filtering and pagination happen **in the browser** on the 250 rows already downloaded. Styling is **hand-written CSS** driven by design tokens (CSS custom properties). There is no database, no authentication, no state library, no data-fetching library, no UI framework, and no automated tests.

> **Say it like this:** "It's a Next.js Pages Router app on Vercel. The shell is statically pre-rendered; a React client component polls a serverless proxy route every 60 seconds; the proxy calls CoinGecko and falls back to a `/tmp` snapshot when CoinGecko errors or rate-limits. Sort, search and pagination are client-side over a 250-row array, derived with `useMemo`. Styling is hand-written CSS driven by design tokens."

### 1.3 Technology stack

| Layer | Technology | Declared in `package.json` | Actually installed (lockfile) | Role in this app |
|---|---|---|---|---|
| Framework | **Next.js** (Turbopack bundler) | `^16.2.4` | **16.3.2** | Routing, static pre-rendering, API routes, build, dev server |
| UI library | **React** / **React DOM** | `19.2.4` (exact) | 19.2.4 | Components, hooks, hydration |
| Runtime | **Node.js** | `engines: 24.x` | — | Vercel uses it for the build and the function |
| Language | JavaScript (ES modules + JSX) | — | — | All source is `.js`; there is no `.ts` file |
| Types (tooling only) | **TypeScript**, `@types/node`, `@types/react` | `6.0.2`, `^24`, `19.2.14` | 6.0.2, 24.13.3, 19.2.14 | Editor IntelliSense and a type-check step during `next build` |
| Lint | **ESLint** + `eslint-config-next` | `^8.57.0`, `16.2.2` | 8.57.1, 16.2.2 | Configured but **non-functional** on this toolchain (section 4.6) |
| Hosting | **Vercel** | — | — | CDN for static output, Vercel Functions for `/api/*` |
| Data | **CoinGecko API v3**, keyless | — | — | `/ping` and `/coins/markets` |
| Third parties | Google Fonts, Google AdSense, CoinGecko image CDN | — | — | Fonts in `_document.js`, ads via `AdUnit`, coin icons loaded by the browser |

**Verified:** the build banner reads `Next.js 16.3.2 (Turbopack)`, and the developer's own dev-server trace inside the zip (`.next/dev/trace`) records version `16.3.2` too.

**Notably absent (each one is a design statement):** no `axios`/`swr`/`react-query` (plain `fetch`), no Redux/Zustand (component-local `useState`), no Tailwind/Bootstrap/MUI (custom CSS), no jQuery/DataTables (the README says the table was first built with jQuery DataTables and later rewritten in plain React), no database, no tests.

### 1.4 System architecture diagram

```mermaid
flowchart LR
    subgraph Client["Visitor's browser"]
        HTML["Pre-rendered HTML + JS bundles"]
        React["React app<br/>hydrated pages"]
        Table["CoinGeckoDataTable<br/>state, timer, sort, search, paging"]
        HTML --> React --> Table
    end

    subgraph Vercel["Vercel platform"]
        CDN["CDN<br/>static HTML, JS, CSS, public files"]
        Fn["Vercel Function<br/>/api/coingecko"]
        Tmp[("/tmp/markets.json<br/>ephemeral, per instance")]
        Fn <-->|"write on success<br/>read on fallback"| Tmp
    end

    subgraph External["Third-party services"]
        CG["CoinGecko API v3<br/>/ping and /coins/markets"]
        GF["Google Fonts"]
        AS["Google AdSense"]
        CGI["CoinGecko image CDN<br/>coin icons"]
    end

    Dev["Developer"] -->|"vercel --prod, or git push<br/>if Git integration is connected"| Vercel

    Client -->|"1. GET page, JS, CSS"| CDN
    Client -->|"2. fetch /api/coingecko every 60 s"| Fn
    Fn -->|"3. ping, then markets"| CG
    Client -.->|"fonts"| GF
    Client -.->|"ad script and ad requests"| AS
    Client -.->|"img src per visible row"| CGI
```

---

## 2. Repository map: every file and directory

### 2.1 Directory tree

```text
coingecko_api_client/
├── .eslintrc.json              Legacy ESLint config (cannot load on this toolchain, see 4.6)
├── .git/                       Git repository: 3 commits on main, remote = GitHub
│   └── gk/config               GitKraken client bookkeeping (not part of Git itself)
├── .gitignore                  Paths Git must never track
├── .next/                      Generated output (gitignored, safe to delete)
│   └── dev/                    Written by `next dev` (Next 16 keeps dev and build output apart)
│       ├── logs/next-development.log   Dev-server and browser console log (see 7.5)
│       ├── trace               Turbopack performance trace (records Next 16.3.2, macOS)
│       ├── types/routes.d.ts   Generated route list (includes /coingeckodatatable)
│       └── server/, static/    Compiled chunks and manifests
├── .npmrc                      legacy-peer-deps=true (see 4.3)
├── .vercel/                    Vercel CLI link to the deployed project (gitignored)
│   ├── README.txt              Vercel's explanation of the folder
│   └── project.json            projectId, orgId, projectName
├── README.md                   Setup guide, Mermaid workflow, tutorial link
├── components/
│   └── AdUnit.js               Reusable, defensive Google AdSense slot
├── jsconfig.json               @/* path alias, inactive because tsconfig.json wins (4.5)
├── next-env.d.ts               Generated type references (do not edit)
├── next.config.js              Build-time title constant + dev-origin allow-list
├── package.json                Dependencies, scripts, Node version, overrides
├── package-lock.json           In Git but not in the zip: the exact dependency tree
├── pages/                      Routes (Pages Router: file path = URL)
│   ├── _app.js                 Wraps every page: global CSS, viewport, default <title>
│   ├── _document.js            Server-only HTML shell: <html lang>, fonts, AdSense loader
│   ├── about.js                /about
│   ├── api/
│   │   └── coingecko/
│   │       └── index.js        /api/coingecko: serverless proxy + /tmp fallback cache
│   ├── coingeckodatatable.js   The market table component (also an accidental route, 2.3)
│   ├── index.js                /: navbar, ad, table, footer
│   └── privacy.js              /privacy
├── public/                     Files served from the site root
│   ├── favicon.ico             In Git but not in the zip: tab icon AND navbar logo (548 KB)
│   └── images/
│       └── ai.jpg              In Git but not in the zip: fixed page background (438 KB)
├── screen.png, wf.png          In Git but not in the zip: README images
├── styles/
│   └── globals.css             The entire stylesheet (768 lines)
└── tsconfig.json               TypeScript/editor config (allowJs, noEmit)
```

Also in the zip only because of how it was created: `__MACOSX/` and `.DS_Store` files (macOS Finder metadata, no role in the app; `.DS_Store` is gitignored). `node_modules/` is absent, which is normal: `npm install` recreates it.

**Gotcha (Verified):** `git status` on the extracted folder reports `package-lock.json`, `public/favicon.ico`, `public/images/ai.jpg`, `screen.png` and `wf.png` as *deleted*. They are tracked in Git (the "first commit" added them) but were left out of the zip. They still exist in your repository and on Vercel.

### 2.2 Role of every file

| Path | Runs where | Role | Why it matters in an interview |
|---|---|---|---|
| `pages/index.js` | Build (pre-render) + browser | Home page composition; owns the mobile-nav state | Static shell + client-side data pattern |
| `pages/coingeckodatatable.js` | Build (pre-renders the loading state) + browser | Fetch, timer, normalization, filter, sort, paginate, render | The heart of the app |
| `pages/api/coingecko/index.js` | Vercel Function (Node.js) | Proxy to CoinGecko + `/tmp` fallback cache | The only backend code |
| `pages/_app.js` | Build + browser | Global CSS import; default `<title>` and viewport | Why global CSS must be imported here |
| `pages/_document.js` | Build only (server) | `<html lang>`, Google Fonts, AdSense loader | Why the AdSense tag lives here, and what Next does to it |
| `pages/about.js`, `pages/privacy.js` | Build + browser | Static content pages (ad-network and legal hygiene) | Per-page `<Head>`, `next/link` |
| `components/AdUnit.js` | Browser | Safe, idempotent AdSense slot | Ref guards, effect safety, layout-shift control |
| `styles/globals.css` | Browser | Design tokens, layout, every component style | Token-driven design, responsive nav, motion and accessibility |
| `next.config.js` | Build | Inlines `process.env.title`; allows a LAN dev origin | Build-time constants |
| `package.json` / `package-lock.json` | Install | Scripts, dependency ranges, `engines`, `overrides`; exact versions | Reproducible installs, Vercel's Node version |
| `.npmrc` | Install | `legacy-peer-deps=true` | It hides a real peer conflict (4.3) |
| `tsconfig.json` / `jsconfig.json` / `next-env.d.ts` | Editor + build tooling | Type-checking and IntelliSense plumbing | Why TypeScript is installed in a JS project |
| `.eslintrc.json` | Lint tooling | Lint rules | Shows the Next 16 lint migration that never happened |
| `.gitignore` | Git | Keeps `.next`, `.env*`, `.vercel`, `node_modules` out | Secret and artifact hygiene |
| `.vercel/project.json` | Vercel CLI | Links the folder to the Vercel project | What `vercel link` does |
| `.next/` | Generated | Compiled output, manifests, logs, traces | Never edited or committed |
| `README.md` | Docs | Setup, workflow diagram, tutorial | States intent and history |
| `.git/` | Git | History (section 16) | Provenance questions |

### 2.3 Gotcha: a component living inside `pages/`

`pages/coingeckodatatable.js` is **not** only a component. In the Pages Router, **every file in `pages/` becomes a route** (except `_app`, `_document`, `_error` and anything under `api/`). So the table is also published at **`/coingeckodatatable`**, where it renders alone, without the navbar or footer.

**Verified** three ways: the production build lists `○ /coingeckodatatable` as a static route; `GET /coingeckodatatable` returns 200; and the generated `.next/dev/types/routes.d.ts` lists it in `PageRoutes`. (The `.next/dev/server/pages-manifest.json` captured in the zip lists only `/`, `/_app`, `/_document` and `/api/coingecko`, because the dev server compiles routes on demand and the developer had not visited the others yet.)

The clean fix is to move the file to `components/CoinGeckoDataTable.js` (section 15).

### 2.4 Module dependency graph

```mermaid
flowchart TD
    CFG["next.config.js<br/>env.title"]
    CSS["styles/globals.css"]
    DOC["pages/_document.js<br/>Html, Head, Main, NextScript<br/>fonts and AdSense script"]
    APP["pages/_app.js<br/>global CSS import, default Head"]
    IDX["pages/index.js<br/>Home"]
    TBL["pages/coingeckodatatable.js<br/>CoinGeckoDataTable"]
    AD["components/AdUnit.js"]
    ABT["pages/about.js"]
    PRV["pages/privacy.js"]
    API["pages/api/coingecko/index.js<br/>handler"]
    NL["next/link"]
    NH["next/head"]
    NS["next/script"]

    CFG -. "process.env.title inlined at build" .-> APP
    CFG -. "process.env.title inlined at build" .-> TBL
    APP -->|"import"| CSS
    APP --> NH
    DOC --> NS
    IDX -->|"import"| TBL
    IDX -->|"import"| AD
    ABT --> NH
    ABT --> NL
    PRV --> NH
    PRV --> NL
    TBL -->|"fetch GET /api/coingecko (runtime, HTTP)"| API
    APP -->|"wraps every page"| IDX
    APP -->|"wraps every page"| ABT
    APP -->|"wraps every page"| PRV
    DOC -->|"HTML shell around everything"| APP
```

Key point: **the only runtime coupling between front end and back end is an HTTP `fetch` to `/api/coingecko`.** No module is shared between them. The JSON shape CoinGecko returns is the implicit contract.

### 2.5 URL-to-file routing map

```mermaid
flowchart LR
    U1["GET /"] --> F1["pages/index.js"]
    U2["GET /about"] --> F2["pages/about.js"]
    U3["GET /privacy"] --> F3["pages/privacy.js"]
    U4["GET /coingeckodatatable"] --> F4["pages/coingeckodatatable.js<br/>(unintended route)"]
    U5["GET /api/coingecko"] --> F5["pages/api/coingecko/index.js<br/>(Vercel Function)"]
    U6["GET /favicon.ico, /images/ai.jpg"] --> F6["public/ (static files)"]
    U7["GET /about/ with trailing slash"] --> R["308 redirect to /about"]
    U8["GET /anything-else"] --> F8["Built-in 404 page"]
```

**Verified:** `/about/` answers `308` with `Location: /about` (the rule is in `routes-manifest.json`), and an unknown path answers `404`.

---

## 3. Next.js Pages Router primer (only what this app uses)

You should be able to explain these ideas fluently. Each one is tied to a file in this repo.

### 3.1 File-system routing

The path of a file under `pages/` is its URL: `pages/about.js` becomes `/about`. A folder with an `index.js` represents the folder's URL, so `pages/api/coingecko/index.js` becomes `/api/coingecko`. Anything under `pages/api/` is an **API route** (server code), not a page.

### 3.2 The two special files

| File | Executes | Purpose | Can use hooks or event handlers? |
|---|---|---|---|
| `_app.js` | Server (pre-render) **and** browser | Wraps *every* page: persistent layout, global CSS, `<Head>` defaults | Yes |
| `_document.js` | **Server only**, once per HTML response | The `<html>`/`<head>`/`<body>` skeleton | No |

**Gotcha:** in the Pages Router, **global CSS can only be imported from `_app.js`**. That is why `import "../styles/globals.css"` is line 1 of `_app.js`. Importing a global stylesheet from a page or component is a build error; CSS Modules (`*.module.css`) are the per-component alternative.

### 3.3 Rendering modes: why every page here is static

A page that exports **no** `getServerSideProps` or `getInitialProps` (and whose `_app` has no `getInitialProps`) gets **Automatic Static Optimization**: Next pre-renders it to plain HTML at build time and the CDN serves that file. Every page in this app qualifies.

**Verified** (production build output):

```text
Route (pages)
┌ ○ /
├   /_app
├ ○ /404
├ ○ /about
├ ƒ /api/coingecko
├ ○ /coingeckodatatable
└ ○ /privacy

○  (Static)   prerendered as static content
ƒ  (Dynamic)  server-rendered on demand
```

The pre-rendered `index.html` also carries `"autoExport":true` in its `__NEXT_DATA__` script, which is Next's marker for an automatically static page.

Consequences:

- The HTML that a crawler (or a visitor with JavaScript off) receives for `/` contains the navbar, the ad `<ins>` element, **the table's "Loading live market data" panel** (initial state is `coins = null`, `isLoading = true`) and the footer. **It contains no coin data and no `<h1>`**, because the heading only renders once data arrives. **Verified** with JavaScript disabled in Chrome: loading panel present, 0 table rows, 0 `<h1>` elements.
- Prices appear only after the browser runs JavaScript and calls the API. This is **client-side data fetching (CSR) layered on a static shell**.

### 3.4 API routes are serverless functions

On Vercel, each file under `pages/api/` is deployed as a **Vercel Function** (Node.js runtime here). It is not a long-running server: instances start on demand, are reused while warm, and are discarded when idle. With **Fluid compute** (Vercel's default for new projects since April 2025) one instance can also serve **several requests at the same time**, sharing memory and `/tmp`. That is why the `/tmp` cache in section 9 is best-effort and why its write strategy matters. Section 13 covers the platform details.

### 3.5 Hydration

The static HTML is displayed immediately. Then the JavaScript bundles download and React **hydrates** the HTML: it attaches state and event handlers to the DOM that is already there. Only **after hydration** do `useEffect` callbacks run, which is when the first `fetch("/api/coingecko")` fires. `useEffect` never runs on the server or during the build. If anything changes the DOM before hydration (a browser extension, an early third-party script), React reports a **hydration mismatch**; the developer's own log contains exactly that (section 7.5).

### 3.6 Build-time environment inlining

`next.config.js` defines `env: { title: "..." }`. At build time, Next replaces every `process.env.title` in server and client code with that literal string. The Next docs put it plainly: values declared this way are always included in the JavaScript bundle. It is **not** a secret and **not** read at runtime; changing it requires a rebuild.

### 3.7 Build time vs request time

```mermaid
flowchart TD
    subgraph BuildTime["next build (on Vercel)"]
        B1["Compile pages + components"] --> B2["Inline process.env.title"]
        B2 --> B3["Pre-render /, /about, /privacy, /404, /coingeckodatatable to HTML"]
        B3 --> B4["Bundle client JS and CSS"]
        B2 --> B5["Package pages/api/coingecko as a Function"]
    end

    subgraph RequestTime["A visitor requests /"]
        R1["CDN returns static index.html"] --> R2["Browser parses HTML<br/>fonts and AdSense script in head"]
        R2 --> R3["Browser downloads JS bundles"]
        R3 --> R4["React hydrates"]
        R4 --> R5["useEffect runs: fetch /api/coingecko"]
        R5 --> R6["Function runs on demand"]
        R6 --> R7["setCoins triggers table render"]
    end

    BuildTime --> RequestTime
```

---

## 4. Configuration and tooling files

Config files decide how the project is installed, built, type-checked, linted and deployed. None of them holds business logic, but interviewers like them because they show whether you understand your own toolchain.

```mermaid
flowchart TD
    A["npm install<br/>(your laptop or Vercel)"] -->|reads| PJ["package.json"]
    A -->|reads| LOCK["package-lock.json"]
    A -->|reads| NPMRC[".npmrc"]
    B["next dev / next build"] -->|reads| NC["next.config.js"]
    B -->|reads| TS["tsconfig.json<br/>(takes precedence over jsconfig.json)"]
    B -->|writes| NE["next-env.d.ts"]
    B -->|writes| DOTNEXT[".next/ for build, .next/dev/ for dev"]
    C["Editor (VS Code)"] -->|reads| TS
    C -->|reads| JS["jsconfig.json"]
    D["npm run lint"] -->|"runs next lint, removed in Next 16"| X["fails"]
    E["npx eslint ."] -->|reads| ES[".eslintrc.json"]
    ES --> Y["crashes: config package is flat-config only"]
    F["vercel or vercel --prod"] -->|reads| VC[".vercel/project.json"]
    G["git add / commit"] -->|reads| GI[".gitignore"]
```

### 4.1 `package.json`

```json
{
  "name": "coingecko_api_client",
  "version": "0.1.0",
  "private": true,
  "engines": { "node": "24.x" },
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  "dependencies": {
    "eslint": "^8.57.0",
    "eslint-config-next": "16.2.2",
    "next": "^16.2.4",
    "react": "19.2.4",
    "react-dom": "19.2.4"
  },
  "devDependencies": {
    "@types/node": "^24.0.0",
    "@types/react": "19.2.14",
    "typescript": "6.0.2"
  },
  "overrides": {
    "@types/react": "19.2.14",
    "postcss": "^8.5.10"
  }
}
```

| Field | What it does | Notes |
|---|---|---|
| `name`, `version` | Package identity | The version is never bumped; deployments are not versioned through it |
| `private: true` | npm refuses to publish the package | Standard for applications |
| `engines.node: "24.x"` | Vercel uses it to choose Node.js 24 for the build and the function | Locally, npm only warns on a mismatch. Next 16.3.2 itself requires Node ≥ 20.9 (from the lockfile) |
| `scripts.dev` | Dev server with Turbopack and Fast Refresh, output in `.next/dev` | |
| `scripts.build` | Production build: type-check step, compile, pre-render | What Vercel runs |
| `scripts.start` | Serves a production build locally | Vercel does not use it |
| `scripts.lint` | Was the lint entry point | **Broken:** `next lint` was removed in Next 16 (4.6) |
| `dependencies` | Next, React, React DOM, plus ESLint tooling | ESLint packages conventionally go in `devDependencies`. Harmless here: Vercel installs both lists for the build, and Next's output file tracing (the `*.nft.json` files, **Verified** in the build output) ships only what server code imports |
| `devDependencies` | TypeScript and type packages | Power IntelliSense and the build's type-check step |
| `overrides` | Forces one version of `@types/react` and a minimum `postcss` everywhere in the tree | The lockfile holds a single `postcss` 8.5.26 at the root and no copy nested under `next`, so the override took effect. Forcing a minimum version of a transitive dependency is the usual way to clear an `npm audit` advisory *(inference about the motive)* |

**Version ranges.** `^16.2.4` means "at least 16.2.4, below 17.0.0", so a fresh install without the lockfile could pull any newer 16.x; the lockfile pins 16.3.2. React and React DOM are pinned exactly because they must match (React DOM declares a peer dependency on `react ^19.2.4`).

### 4.2 `package-lock.json` (tracked in Git, missing from the zip)

| Package | Resolved version | Why it matters |
|---|---|---|
| `next` | 16.3.2 | What actually builds and runs (requires Node ≥ 20.9) |
| `react`, `react-dom` | 19.2.4 | Matching pair |
| `eslint` | 8.57.1 | ESLint 8, the legacy-config generation |
| `eslint-config-next` | 16.2.2 | Declares a peer dependency on **ESLint ≥ 9**: the conflict behind `.npmrc` |
| `typescript` | 6.0.2 | Type-check step |
| `postcss` | 8.5.26 | One copy, thanks to `overrides` |
| `sharp` | 0.35.3 | Next's optional dependency for `next/image`; unused by this app |

The lockfile (format version 3) holds 407 package entries. Vercel installs from it, which is what makes builds reproducible.

### 4.3 `.npmrc`: `legacy-peer-deps=true`

Since npm 7, `npm install` refuses to install when a package's declared peer dependency is not satisfied. Here `eslint-config-next@16.2.2` requires `eslint >= 9.0.0`, but `package.json` asks for `eslint ^8.57.0`.

**Verified** (install without the flag):

```text
npm error code ERESOLVE
npm error ERESOLVE unable to resolve dependency tree
npm error Could not resolve dependency:
npm error peer eslint@">=9.0.0" from eslint-config-next@16.2.2
```

`legacy-peer-deps=true` tells npm to skip peer-dependency resolution, so the install succeeds (locally and on Vercel, which honors a project `.npmrc`). The trade-off: it **silences the symptom of a real incompatibility**. The two packages cannot work together, which is exactly why linting is broken (4.6). The proper fix is to upgrade to ESLint 9, after which the flag can be deleted.

### 4.4 `next.config.js`

```js
const nextConfig = {
  env: {
    title: "Nishaaj's Crypto Market Watch using CoinGecko API",
  },
  allowedDevOrigins: ['192.168.1.172']
};

module.exports = nextConfig;
```

- **`env.title`** is a build-time constant inlined into server and client bundles (3.6). It is used twice: as the default `<title>` in `_app.js` and as the table's `<h1>`. One place to rename the site. **Verified** in the built HTML. Trade-off: it is not environment-specific at all, so a plain `export const SITE_TITLE = "..."` module would be clearer; `NEXT_PUBLIC_*` variables are the modern route for values that genuinely vary by environment.
- **`allowedDevOrigins`**: Next blocks cross-origin requests to dev-only assets and endpoints by default, allowing only the host the dev server started with (`localhost`). Adding `192.168.1.172` lets the dev server be opened via that LAN address, typically to test on a phone on the same Wi-Fi *(inference: it is most likely the development Mac's local IP)*. It has no effect in production.
- **CommonJS export.** `module.exports` is fine; `next.config.mjs` or `.ts` are alternatives.

What is **not** configured, and what that means:

| Option | Effect of leaving it unset |
|---|---|
| `reactStrictMode` | **Strict Mode is off.** For the Pages Router the default is off (on only for the App Router). **Verified** in Next's source: `'process.env.__NEXT_STRICT_MODE': config.reactStrictMode === null ? false : config.reactStrictMode`. The Next docs strongly suggest enabling it. Relevant to sections 7 and 8. |
| `images.remotePatterns` | `next/image` cannot load CoinGecko icons until the domain is allowed |
| `headers()` | No custom headers (security headers, `Cache-Control` for the API) |
| `crossOrigin` | No document-wide `crossorigin` attribute; this is why the AdSense tag loses its `crossOrigin` prop (5.2) |

### 4.5 TypeScript plumbing in a JavaScript project

**`tsconfig.json`**

| Option | Value | Meaning here |
|---|---|---|
| `lib` | `dom`, `dom.iterable`, `esnext` | Browser and modern-JS type definitions |
| `allowJs` | `true` | TypeScript may load `.js` files |
| `skipLibCheck` | `true` | Skip checking `.d.ts` files in `node_modules` (speed) |
| `strict` | `false` | Loose checking |
| `noEmit` | `true` | TypeScript never writes JavaScript; Turbopack compiles |
| `incremental` | `true` | Caches type information between runs |
| `esModuleInterop` | `true` | Default-import CommonJS modules |
| `module` / `moduleResolution` | `esnext` / `bundler` | Resolve imports the way a bundler does |
| `resolveJsonModule` | `true` | Allows importing `.json` |
| `isolatedModules` | `true` | Every file must compile on its own, because Turbopack/SWC compile file by file |
| `jsx` | `react-jsx` | Automatic JSX runtime (no `import React` needed) |
| `target` | `ES2017` | Type-level target only (nothing is emitted) |
| `include` | `next-env.d.ts`, `**/*.ts`, `**/*.tsx`, **`pages/coingeckodatatable.js`** | The last entry is unusual: it pulls one JS file into the TypeScript program, probably via an editor quick-fix *(inference)*. Without `checkJs` it changes nothing in the build |

**Verified:** `next build` printed `Running TypeScript … Finished TypeScript` and did not modify `tsconfig.json`. With no `.ts` files and no `checkJs`, the step checks essentially nothing; it exists because `tsconfig.json` and `typescript` are present.

**`jsconfig.json` is inactive.** It defines a `@/*` path alias and `jsx: "react"` (the classic runtime, contradicting `tsconfig.json`). **Verified** in Next's source (`build/load-jsconfig.js`): Next uses `tsconfig.json` whenever TypeScript is installed and that file exists, and reads `jsconfig.json` only otherwise. Nothing imports with `@/` anyway; every import is relative (`../components/AdUnit`). Keep one config file; if you want the alias, add `paths` to `tsconfig.json`.

**`next-env.d.ts`** is generated by Next and says "should not be edited". It references Next's global types (so `import img from "./x.png"` and similar type-check) and imports the generated route types:

```ts
/// <reference types="next" />
/// <reference types="next/image-types/global" />
import "./.next/dev/types/routes.d.ts";
import "./.next/dev/types/root-params.d.ts";
```

**Verified gotcha:** the committed file points at `.next/dev/types/…` because `next dev` generated it last. After `next build`, Next rewrites it to `./.next/types/…`. The file therefore flips between dev and build and creates noisy diffs; many projects gitignore it and let Next regenerate it.

### 4.6 Linting: `.eslintrc.json`, and why linting is broken

```json
{ "extends": "next/core-web-vitals" }
```

This is a **legacy "eslintrc"** config extending Next's Core Web Vitals rule set. On this toolchain it cannot run in any of the three obvious ways. All three were **Verified**:

| What you run | Result | Cause |
|---|---|---|
| `npm run lint` (`next lint`) | `Invalid project directory provided, no such directory: …/lint` | Next 16 removed the `next lint` command. The Next 16 upgrade guide: *"The `next lint` command has been removed. Use Biome or ESLint directly. `next build` no longer runs linting."* Next now reads `lint` as a directory argument. |
| `npx eslint pages components` (ESLint 8.57.1) | `TypeError: Converting circular structure to JSON … Referenced from: .eslintrc.json` | `eslint-config-next` 16 exports a **flat config array** (Verified: an array of 4 config objects). ESLint 8's legacy loader cannot interpret it. |
| `npm install` without `.npmrc` | `ERESOLVE … peer eslint@">=9.0.0"` | The peer conflict from 4.3 |

So the project has had **no working linter** since it moved to Next 16. Because `next build` no longer lints either, nothing catches the issues below.

**What a working linter reports (Verified with ESLint 9.39.5 and the flat config the Next docs prescribe):**

| Location | Rule | Severity | Meaning |
|---|---|---|---|
| `pages/coingeckodatatable.js:73` | `react-hooks/set-state-in-effect` | error | `getMarkets()` calls `setLoading(true)` synchronously inside the effect, which triggers an extra render pass (8.4) |
| `pages/index.js:62` | `@next/next/no-html-link-for-pages` | error | `<a href="/privacy">` forces a full page load; use `next/link`. The `NAV_LINKS` anchors have the same problem but are not flagged, because the rule only inspects literal `href` values |
| `pages/about.js:41` | `react/no-unescaped-entities` | error | A raw `'` in "Nishaaj's application", introduced by the rebrand commit; the rest of the file uses `&apos;` |
| `pages/index.js:23` | `@next/next/no-img-element` | warning | Plain `<img>` for the logo |
| `pages/coingeckodatatable.js:253` | `@next/next/no-img-element` | warning | Plain `<img>` for coin icons |

**The fix** (the setup that produced the table above):

```js
// eslint.config.mjs  (replaces .eslintrc.json)
import { defineConfig, globalIgnores } from "eslint/config"
import nextVitals from "eslint-config-next/core-web-vitals"

export default defineConfig([
  ...nextVitals,
  globalIgnores([".next/**", "node_modules/**"]),
])
```

```json
"scripts": { "lint": "eslint ." },
"devDependencies": { "eslint": "^9", "eslint-config-next": "16.2.2" }
```

Then delete `.eslintrc.json` and `.npmrc`.

### 4.7 `.gitignore`

It is the standard `create-next-app` list (`/node_modules`, `/.next/`, `/out/`, `/build`, `/coverage`, `*.pem`, debug logs, `.env*.local`) plus additions:

- `.vercel` appears **three times** and `.env*` **twice**: tools such as `vercel link` append lines without checking for duplicates. Harmless.
- `.env*` is broader than the template's `.env*.local`. It also ignores `.env.example`, which teams usually commit as documentation. The app uses no environment variables at all today, since the CoinGecko keyless API needs no key.
- `.DS_Store` is ignored, so those files are in the zip only because the zip was made from the folder rather than from Git.
- `next-env.d.ts` is **not** ignored (see 4.5).

### 4.8 `.vercel/` (`project.json`, `README.txt`)

Created by the Vercel CLI (`vercel link`, or the first `vercel` run) on 1 September 2026, about two weeks before the first Git commit. `project.json` holds `projectId`, `orgId` and `projectName: "coingecko-api-client"`, which lets `vercel --prod` deploy to the right project without prompting. These are identifiers, not credentials (the auth token lives in the CLI's global config), but Vercel's own README says not to share the folder, and it is gitignored. That the folder predates Git suggests the first deployments came from the CLI *(inference)*.

### 4.9 `.next/` (generated output)

Next 16 writes `next dev` output to `.next/dev/` and `next build` output to `.next/`, so both can run at once (with a lock file preventing two copies of the same command). The upgrade guide: *"`next dev` and `next build` now use separate output directories, enabling concurrent execution."* The zip contains only dev output, and some of it is informative:

| File | What it tells you |
|---|---|
| `.next/dev/trace` | The dev server ran Next **16.3.2** on macOS (10 CPUs, 16 GB RAM) |
| `.next/dev/logs/next-development.log` | Browser and server console messages from that session, including AdSense warnings and a hydration error (analyzed in 7.5) and the API's "Loading from CoinGecko and saving to cache ..." line |
| `.next/dev/routes-manifest.json` | The built-in permanent redirect that strips trailing slashes |
| `.next/dev/server/pages-manifest.json` | Only routes compiled so far (`/`, `/_app`, `/_document`, `/api/coingecko`) |
| `.next/dev/types/routes.d.ts` | All page routes, including `/coingeckodatatable` |
| `.next/dev/prerender-manifest.json` | Randomly generated preview-mode signing and encryption keys |

**Hygiene point:** `.next` is gitignored for good reason. It is large, machine-specific and regenerated on every run, and it can contain generated secrets (the preview-mode keys above; dev-only and unused here, but secrets nonetheless). Leave it out of zips you share; deleting the whole folder is always safe.

### 4.10 `README.md`

It documents setup (install Node and VS Code, clone, `npm install`, `npm run dev`), contains a Mermaid workflow diagram plus a `wf.png` image (tracked in Git, missing from the zip), lists "What's inside", explains `vercel --prod` deployment, and links a tutorial video of the **original jQuery DataTables version**, noting that the table has since been rebuilt in plain React.

Two loose ends: the "Checkout this code" link points to `github.com/lalumastan/coingecko_api_client.git`, while this repository's remote (in `.git/config`) is `github.com/nishaajislam/coingecko_api_client.git`. And the README says the cache is used when CoinGecko is "unreachable", which is only partly true (section 9 shows a real network failure returns 500).

### 4.11 `public/` and the repository-root images

Files in `public/` are served from the site root and cached by the CDN.

- **`public/favicon.ico`** is the browser-tab icon (fetched by convention from `/favicon.ico`; there is no `<link rel="icon">` in the head) **and** the navbar logo (`<img src="/favicon.ico">`, displayed at 30×30). The "updated images" commit grew it from **21,060 to 548,202 bytes**. **Verified:** React 19 emits `<link rel="preload" as="image" href="/favicon.ico"/>` at the top of `<body>` in the static HTML, so roughly half a megabyte is fetched early, at high priority, to draw a 30-pixel logo. A small PNG or SVG for the logo and a compact multi-size `.ico` would fix it.
- **`public/images/ai.jpg`** (438 KB) is the fixed full-page background set in `globals.css`.
- **`screen.png`** (837 KB) and **`wf.png`** (68 KB) at the repository root are README images.

---

## 5. The boot layer: `_document.js` and `_app.js`

These two files wrap every page. `_document.js` owns the raw HTML skeleton (server only); `_app.js` owns the React tree around each page (server and browser).

### 5.1 How a Pages Router page becomes HTML

```mermaid
flowchart TD
    subgraph DOC["pages/_document.js: server only, once per HTML response"]
        HTMLT["Html lang=en"]
        HEADT["next/document Head<br/>Google Fonts links + AdSense script"]
        BODYT["body"]
        MAINT["Main<br/>React root: div id=__next"]
        NST["NextScript<br/>__NEXT_DATA__ + page chunks"]
        HTMLT --> HEADT
        HTMLT --> BODYT
        BODYT --> MAINT
        BODYT --> NST
    end
    subgraph APPS["pages/_app.js: server and browser"]
        GCSS["import globals.css"]
        NHEAD["next/head: viewport + default title"]
        COMP["Component with pageProps"]
    end
    subgraph PAGE["Active page"]
        P1["pages/index.js, about.js or privacy.js"]
    end
    MAINT --> APPS
    COMP --> PAGE
    NHEAD -. "tags hoisted into" .-> HEADT
```

### 5.2 `pages/_document.js`, line by line

```jsx
import { Html, Head, Main, NextScript } from "next/document"   // 1: document-only components
import Script from "next/script"                                 // 2

export default function Document() {
  return (
    <Html lang="en">                                             // 6: language for screen readers and search engines
      <Head>                                                     // 7: next/document's Head, NOT next/head
        <link rel="preconnect" href="https://fonts.googleapis.com" />                        // 12
        <link rel="preconnect" href="https://fonts.gstatic.com" crossOrigin="anonymous" />  // 13
        <link
          href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500;600&display=swap"
          rel="stylesheet"
        />                                                       // 14-17
        <Script
          async
          src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-1521514346848136"
          crossOrigin="anonymous"
          strategy="beforeInteractive"
        />                                                       // 31-36
      </Head>
      <body>
        <Main />                                                 // 39: where _app + the page render
        <NextScript />                                           // 40: Next's runtime scripts + __NEXT_DATA__
      </body>
    </Html>
  )
}
```

**Fonts (lines 12–17).**
- Two `preconnect` hints open TCP/TLS connections early: one to `fonts.googleapis.com` (the CSS) and one to `fonts.gstatic.com` (the font files). The second carries `crossOrigin` because font files are fetched in CORS mode, and a connection opened without it could not be reused for them.
- One stylesheet requests three families with only the weights the CSS uses: **Space Grotesk** (headings), **Inter** (body and UI) and **JetBrains Mono** (numbers).
- `display=swap` shows text immediately in a fallback font and swaps when the web font arrives: no invisible text, at the cost of a small visual shift.
- Why `_document` rather than `next/head` in `_app`: the file's own comment says it, and it is correct. `_document` renders once into the initial HTML, so the stylesheet is never duplicated or dropped during client-side navigation.
- The modern alternative is **`next/font/google`**, which downloads the fonts at build time and serves them from your own domain: no request to Google at runtime (privacy and speed) and automatic fallback-font metric matching to reduce layout shift.

**AdSense loader (lines 19–36).** The long comment in the file explains the intent:
1. AdSense's site-verification checker reads the **raw server HTML**, so the tag must be present before any JavaScript runs.
2. `strategy="beforeInteractive"` is the `next/script` strategy that injects a script into the server-rendered `<head>`, and the Next docs say such scripts *must be placed inside `pages/_document.js`*. The docs also note these scripts are fetched before Next's own code but do **not block hydration**.
3. `onError` is omitted because Next does not support it with `beforeInteractive` (also in the docs).

**What actually ships (Verified in the built `index.html`):**

```html
<script async="" src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-1521514346848136"
        defer="" data-nscript="beforeInteractive"></script>
```

Three things differ from the source, and each is a good interview detail:

| Difference | Why it happens (Verified in `next/dist/pages/_document.js`) | Consequence |
|---|---|---|
| `defer=""` was added | `defer: scriptProps.defer ?? !disableOptimizedLoading` | Harmless: when `async` is present, browsers ignore `defer` |
| `data-nscript="beforeInteractive"` was added | Next tags the scripts it manages | AdSense complains. The developer's dev log contains *"AdSense head tag doesn't support data-nscript attribute."* |
| `crossorigin="anonymous"` **disappeared** | `crossOrigin: props.crossOrigin \|\| crossOrigin`: Next overwrites the script's own prop with the document-level setting, which is unset here | AdSense's official snippet includes `crossorigin="anonymous"`; the intent of line 34 is silently lost |

**A simpler tag that meets every goal.** `_document` is never hydrated, so a plain script tag is safe there. It is still in the raw HTML for the verification checker, carries no `data-nscript`, and keeps `crossorigin`:

```jsx
<script
  async
  src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-1521514346848136"
  crossOrigin="anonymous"
/>
```

**Body (lines 38–41).** `<Main />` is the mount point (`<div id="__next">`) where `_app` and the page render. `<NextScript />` emits the `__NEXT_DATA__` JSON (page name, props, build ID, `autoExport` flag) and the deferred page chunks.

### 5.3 `pages/_app.js`, line by line

```jsx
import "../styles/globals.css"                    // 1: the only place global CSS may be imported
import Head from "next/head"                      // 3: next/head (works in pages and _app)

export default function App({ Component, pageProps }) {
  return (
    <>
      <Head className="site-navbar" role="banner">  // 8: these props are ignored by next/head
        <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=yes" />
        <title>{process.env.title}</title>         // 10: build-time constant from next.config.js
      </Head>
      <Component {...pageProps} />                 // 15: renders the current page
    </>
  )
}
```

- **Line 1, global CSS:** must live here in the Pages Router (3.2).
- **Line 8, `className`/`role` on `<Head>`:** `next/head` only renders its children into the document head and ignores other props. These attributes look like leftovers from a Bootstrap-era navbar and do nothing.
- **Line 9, viewport:** Next already emits a default `<meta name="viewport" content="width=device-width">`. `next/head` de-duplicates meta tags by `name`, keeping the last one rendered, so only the custom tag survives. **Verified:** the built HTML has exactly one viewport tag. The viewport belongs in `_app` rather than `_document` (Next warns about viewport tags in `_document`). `shrink-to-fit` was a Safari 9 workaround and can be dropped.
- **Line 10, default title:** every page gets the site title unless it renders its own `<title>`; About and Privacy do (section 10).
- **Line 15:** `Component` is whichever page matched the URL. `pageProps` is always `{}` here, because no page uses data-fetching functions.
- **No `getInitialProps` in `_app`:** keeping it out preserves Automatic Static Optimization for every page. Adding one would make every page server-rendered on each request.

**How head tags merge.** `next/head` collects tags from every `<Head>` in the tree in render order, then keeps the **last** tag for each unique key (title, meta `name`, meta `charSet`, explicit `key` props):

```mermaid
flowchart LR
    D["Next default head<br/>meta charset<br/>meta viewport width=device-width"] --> M
    A["_app.js next/head<br/>custom meta viewport<br/>title = site title"] --> M
    P["about.js next/head<br/>title About | Nishaaj<br/>meta description"] --> M
    M{"Merge in render order,<br/>keep the LAST tag<br/>for each unique key"} --> O["Final head on /about<br/>charset, custom viewport,<br/>title About | Nishaaj, description"]
```

**Verified:** `index.html` carries the site title from `next.config.js`; `about.html` carries `About | Nishaaj` plus its meta description.

---

## 6. The home page: `pages/index.js`

`Home` is a **composition component**: it lays out the navbar, one ad slot, the market table and the footer, and it owns exactly one piece of state, whether the mobile menu is open.

### 6.1 Component tree

```mermaid
flowchart TD
    App["App (_app.js)"] --> Home["Home (pages/index.js)<br/>state: navOpen"]
    Home --> Header["header > nav.topbar"]
    Header --> Brand["a.brand: logo img + pulsing dot + name"]
    Header --> Toggle["button.nav-toggle<br/>aria-expanded = navOpen"]
    Header --> Links["div.nav-links, plus .open when navOpen<br/>6 links mapped from NAV_LINKS"]
    Home --> AdWrap["div.container"] --> Ad["AdUnit slot 9453353142"]
    Home --> Table["CoinGeckoDataTable<br/>(renders the main landmark)"]
    Home --> Footer["footer.site-footer<br/>copyright + Privacy link"]
```

### 6.2 The code, annotated

```jsx
import { useState } from "react"
import CoinGeckoDataTable from "./coingeckodatatable"   // 2: imports a module from pages/ (see 2.3)
import AdUnit from "../components/AdUnit"

const NAV_LINKS = [                                      // 5-12: navigation as data
  { href: "https://www.youtube.com/@nishaaj1slam", label: "Nishaaj's Channel" },
  { href: "https://github.com/nishaajislam", label: "Github" },
  { href: "https://www.linkedin.com/in/nishaaj-islam/", label: "Linkedin" },
  { href: "mailto:lalumastan@gmail.com", label: "Contact" },
  { href: "/about", label: "About" },
  { href: "/privacy", label: "Privacy" },
]

export default function Home() {
  const [navOpen, setNavOpen] = useState(false)          // 15: the only state on this page
  // ...
  <button
    className="nav-toggle" type="button"
    aria-expanded={navOpen}                              // 30: tells assistive tech if the menu is open
    aria-controls="primary-nav-links"                    // 31: points at the element it toggles
    aria-label="Toggle navigation menu"                  // 32: the button has no visible text
    onClick={() => setNavOpen((open) => !open)}          // 33: functional update, always flips the latest value
  >
  <div className={`nav-links${navOpen ? " open" : ""}`} id="primary-nav-links">   // 37
    {NAV_LINKS.map((link) => (
      <a key={link.label} href={link.href}
         target={link.href.startsWith("http") ? "_new" : undefined}              // 42
         onClick={() => setNavOpen(false)}>                                      // 43: close menu after a tap
        {link.label}
      </a>
    ))}
  </div>
  // ...
  <AdUnit slot="9453353142" format="auto" fullWidthResponsive />                 // 54
  <CoinGeckoDataTable />                                                         // 57
  <footer className="site-footer"> ... <a href="/privacy">Privacy Policy</a> ... // 59-64
}
```

**Design decisions**

- **Navigation as data (`NAV_LINKS`).** One `map` renders every link, so adding a link is a one-line change and the markup stays uniform.
- **State lives where it is used.** Only `Home` has a navbar, so `navOpen` lives in `Home`. The cost: About and Privacy have no navbar or footer at all, because there is no shared layout component (section 10).
- **CSS controls visibility.** React only toggles an `open` class; the media query in `globals.css` decides whether the links are hidden (6.4).
- **Semantics.** `<header>`, `<nav aria-label="Primary">` and `<footer>` are landmarks; the table component supplies `<main>`.
- **Sticky footer.** `.page-shell` is a full-height flex column and the footer has `margin-top: auto`, so the footer sits at the bottom even when content is short.

### 6.3 Every link, and how it navigates

| Label | `href` | `target` | `rel` | Behavior |
|---|---|---|---|---|
| Nishaaj's Channel | YouTube | `_new` | none | Opens in a reusable named tab (see Gotcha) |
| Github | GitHub profile | `_new` | none | Same |
| Linkedin | LinkedIn profile | `_new` | none | Same |
| Contact | `mailto:lalumastan@gmail.com` | none | — | Opens the mail client |
| About | `/about` | none | — | **Full page load** (plain `<a>`) |
| Privacy | `/privacy` | none | — | **Full page load** |
| Privacy Policy (footer) | `/privacy` | none | — | **Full page load** |

**Gotchas**

1. **`_new` is not a keyword.** The reserved targets are `_blank`, `_self`, `_parent` and `_top`; anything else is a *window name*. The first click opens a tab called `_new` and later clicks reuse that same tab.
2. **No `rel="noopener noreferrer"`.** Browsers apply `noopener` automatically only to `target="_blank"`. With a named target, the opened page can reach back through `window.opener`. Low risk with YouTube, GitHub and LinkedIn, but the fix is free: `target="_blank" rel="noopener noreferrer"`, as the About and Privacy pages already do.
3. **Internal links use plain `<a>`.** **Verified** in Chrome: clicking About on the home page made a new *document* request (`/about`), while the About page's `next/link` back to `/` made none. Plain anchors throw away the client-side router, re-download HTML, re-run the AdSense loader and remount everything. The fixed version is in section 15.
4. **The brand link is `href="#"`.** Clicking it adds `#` to the URL and scrolls to the top; `href="/"` is more meaningful.

### 6.4 The mobile menu

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: tap hamburger
    Open --> Closed: tap hamburger
    Open --> Closed: tap any link
    note right of Open
        Only matters below 760px wide.
        Wider screens always show the links
        and CSS hides the button.
    end note
```

**Verified** at a 390-pixel viewport: the hamburger is visible and the links hidden with `aria-expanded="false"`; after a tap the links show and `aria-expanded="true"`. The pre-rendered HTML ships `aria-expanded="false"`, so server and client agree at hydration.

---

## 7. The ad component: `components/AdUnit.js`

`AdUnit` wraps one Google AdSense ad slot so that third-party code **can never break the page**. It is the most defensive file in the project.

### 7.1 Props

| Prop | Default | Becomes | Purpose |
|---|---|---|---|
| `slot` | required | `data-ad-slot` | Which ad unit in the AdSense account |
| `format` | `"auto"` | `data-ad-format` | Responsive sizing |
| `fullWidthResponsive` | `true` | `data-full-width-responsive="true"` or `"false"` | Let mobile ads expand to full width |
| `layout` | none | `data-ad-layout`, only when set | In-feed or in-article layouts |
| `style` | `{ display: "block" }` | Inline style on `<ins>` | Responsive units need block display |
| `label` | `"Advertisement"` | `<span class="ad-slot-label">` | Discloses that it is an ad; pass a falsy value to omit |
| `className` | `""` | Appended to the wrapper | Caller styling; `.trim()` avoids a trailing space |

The publisher ID is a module constant: `const AD_CLIENT = "ca-pub-1521514346848136"`. The same ID is hard-coded again in `_document.js`, so changing accounts means editing two files; one shared constant would remove the duplication.

**Verified** markup in the static HTML:

```html
<div class="ad-slot"><span class="ad-slot-label">Advertisement</span>
  <ins class="adsbygoogle" style="display:block" data-ad-client="ca-pub-1521514346848136"
       data-ad-slot="9453353142" data-ad-format="auto" data-full-width-responsive="true"></ins>
</div>
```

The `{...(layout ? { "data-ad-layout": layout } : {})}` spread is a neat trick: when there is no layout, the attribute is **absent** rather than present-but-empty.

### 7.2 The effect, step by step

```jsx
const insRef = useRef(null)          // the <ins> DOM node
const requested = useRef(false)      // has THIS component instance asked for an ad?

useEffect(() => {
  if (requested.current) return                       // 33: idempotency guard
  if (typeof window === "undefined") return           // 34: redundant (effects never run on the server)

  const el = insRef.current
  if (el && el.getAttribute("data-adsbygoogle-status")) {   // 39: AdSense marks slots it processed
    requested.current = true
    return
  }

  try {
    window.adsbygoogle = window.adsbygoogle || []     // 45: create the queue if the library isn't there yet
    window.adsbygoogle.push({})                       // 46: "please fill the next empty slot"
    requested.current = true
  } catch (err) {
    console.warn("AdSense: ad request failed", err)   // 50: never let an ad error escape
  }
}, [])                                                // 52: run once, after mount
```

- **Why refs, not state:** neither flag should trigger a re-render. A ref is a mutable box that survives re-renders without causing them.
- **Two guards:** `requested` protects one component instance; the `data-adsbygoogle-status` check protects a DOM node AdSense already filled (for example, when Fast Refresh re-runs effects in development).
- **The Strict Mode comment** in the file says React's Strict Mode runs effects twice in development. That is true in general, but **Strict Mode is off in this app** (4.4). If it is turned on later, the `requested` ref still prevents a double push, because React keeps the same instance (and its refs) when it simulates the unmount and remount.

### 7.3 The command-queue pattern

`window.adsbygoogle` starts life as a **plain array used as a queue**. Before `adsbygoogle.js` arrives, `push({})` just stores a request. When the library loads, it processes the queued entries and replaces `push` with its own function, which fills slots immediately. Google Tag Manager's `dataLayer` works the same way. This is why the order of "script loaded" and "component mounted" does not matter.

```mermaid
sequenceDiagram
    autonumber
    participant HTML as Server HTML
    participant AS as adsbygoogle.js
    participant R as React hydration
    participant AU as AdUnit effect
    participant Q as window.adsbygoogle
    HTML->>AS: script tag in head starts downloading (async)
    HTML->>R: page JS downloads, React hydrates
    R->>AU: useEffect runs once after mount
    AU->>AU: return early if requested.current is true
    AU->>AU: return early if ins has data-adsbygoogle-status
    AU->>Q: create the array if missing
    AU->>Q: push an empty request object
    alt library already loaded
        Q->>AS: request handled immediately
        AS-->>AU: may throw a TagError, caught and logged
    else library not loaded yet, or blocked
        Q->>Q: request waits in the plain array
        AS->>Q: on load, drains the queue and fills the slot
    end
```

**Verified, with a correction to the file's comment.** With the AdSense script blocked, `window.adsbygoogle` was still a plain `Array` of length 1 after the effect ran, and nothing threw. The comment says ad blockers, network failures or an unloaded script "all throw synchronously from `.push()`", but in that state `push` is just `Array.prototype.push`, which cannot fail. The `try/catch` is still worth having: once the **real** library is loaded, its `push` throws `TagError`s synchronously, as the developer's own log shows (7.5).

### 7.4 Design decisions

- **Isolate third-party code** behind one component with a small prop API.
- **Fail safe:** catch everything and warn; an ad must never take down the dashboard.
- **Reserve space:** the wrapper's `min-height: 100px` keeps the table from jumping when (or if) the ad fills, which protects the Cumulative Layout Shift (CLS) metric. **Verified** in a screenshot: a 100-pixel band labelled "ADVERTISEMENT" sits above the table even with ads blocked.
- **Label the ad** for users and for ad-policy clarity.

Missing pieces around the component: no `public/ads.txt` (AdSense recommends one at the domain root), the duplicated publisher ID, and no consent banner (Google requires a certified consent-management platform for personalized ads to EEA and UK visitors).

### 7.5 What the developer's own dev log reveals

`.next/dev/logs/next-development.log` (inside the zip) recorded one page load during development. In order:

1. `AdSense head tag doesn't support data-nscript attribute.`: the side effect of `next/script` described in 5.2.
2. A **React hydration error**: *"A tree hydrated but some attributes of the server rendered HTML didn't match the client properties. This won't be patched up."* The diff points at the ad's container:

   ```text
   <div
     className="container"
   -   hidden=""
   -   style={{display:"none",min-height:"0px",height:"0px"}}
   >
     <AdUnit slot="9453353142" ...>
   ```

   Lines marked `-` were in the DOM but not in React's render: something hid the container **before React hydrated**.
3. `AdSense: ad request failed TagError: adsbygoogle.push() error: No slot size for availableWidth=0`, logged by `AdUnit`'s `catch` with the stack pointing at `components/AdUnit.js:46`.
4. `Loading from CoinGecko and saving to cache ...`: the API route succeeded.

```mermaid
flowchart TD
    A["Ad container hidden before hydration<br/>hidden attribute + display none + height 0"] --> B["React 19 hydration error:<br/>attribute mismatch, not patched up"]
    B --> C["Container stays hidden,<br/>so the slot is 0 pixels wide"]
    C --> D["AdUnit effect calls push"]
    D --> E["AdSense throws TagError:<br/>No slot size for availableWidth=0"]
    E --> F["try/catch logs a warning<br/>page keeps working, no ad appears"]
```

**Who hid the container?** The log does not say. The two plausible culprits are an ad-blocking browser extension and the AdSense loader itself, which runs early because of `beforeInteractive`. The timing is a clue: the change happened before hydration, so before `push({})` was ever called, which points at something that scans the whole page on load rather than at slot-filling logic *(inference)*.

**Lessons worth saying out loud:**
- Anything that edits server-rendered DOM before hydration causes a mismatch, and React 19 does not repair attribute mismatches.
- The defensive `try/catch` worked as designed: an ad failure degraded to a console warning.
- Robust options: render the ad slot **only on the client** (after mount), so there is no server HTML for that subtree to mismatch; and test in a clean browser profile without extensions.

---

## 8. The core UI: `pages/coingeckodatatable.js`

This 290-line component does everything the user actually comes for: it fetches data, normalizes it, keeps a refresh timer, filters, sorts, paginates and renders. Read it in this order:

| Lines | Part |
|---|---|
| 1 | Imports `useEffect`, `useMemo`, `useState` |
| 3–15 | Constants: `PULSE`, page sizes, `COLUMNS` |
| 17–33 | Number formatters |
| 35–44 | Component and its nine `useState` hooks |
| 46–69 | `getMarkets`: fetch + normalize |
| 71–84 | The refresh-loop effect |
| 86–89 | `handleManualRefresh` |
| 91–99 | `handleSort` |
| 101–119 | `filteredSorted` (memoized filter + sort) |
| 121–123 | Pagination math |
| 125–127 | Countdown-ring geometry |
| 129–290 | JSX: error panel (132–143), loading panel (145–155), main view (157–286) |

### 8.1 Module-level constants and helpers

```js
const PULSE = 60                                  // seconds between automatic refreshes
const PAGE_SIZE_OPTIONS = [10, 25, 50, 100]
const DEFAULT_PAGE_SIZE = 25

const COLUMNS = [                                 // header rendering is data-driven
  { key: "icon", label: "Icon", sortable: false },
  { key: "symbol", label: "Symbol", sortable: true },
  { key: "name", label: "Name", sortable: true },
  { key: "price", label: "Price ($)", sortable: true, numeric: true },
  { key: "high", label: "High ($)", sortable: true, numeric: true },
  { key: "low", label: "Low ($)", sortable: true, numeric: true },
  { key: "changePct", label: "Day Chg %", sortable: true, numeric: true },
]

const priceFormatter = new Intl.NumberFormat("en-US", {
  style: "currency", currency: "USD",
  minimumFractionDigits: 2, maximumFractionDigits: 6,
})

const formatPrice = (value) => {
  if (value === null || value === undefined || Number.isNaN(value)) return "—"
  return priceFormatter.format(value)
}

const formatChange = (value) => {
  if (value === null || value === undefined || Number.isNaN(value)) return "—"
  const sign = value > 0 ? "+" : ""
  return `${sign}${value.toFixed(2)}%`
}
```

- **Outside the component on purpose:** these never change, so they are created once per page load instead of on every render. That matters because the component re-renders every second (8.10), and constructing an `Intl.NumberFormat` is far costlier than calling one.
- **`COLUMNS` drives the `<thead>`**: labels, which headers are clickable, and which key to sort by. The `numeric` flag is declared but **never read**; body cells hard-code `className="num"`.
- **Missing values render as an em dash**, consistently, for `null`, `undefined` and `NaN`.
- **Currency and locale are fixed** to `en-US` and USD, matching the API's `vs_currency=usd`.

**Verified formatting** (headless Chrome, synthetic data):

| Value | Rendered | Comment |
|---|---|---|
| BTC price `97123.45` | `$97,123.45` | Grouping and two decimals |
| BTC 24h high `100037.1535` | `$100,037.1535` | Up to six decimals are kept |
| SHIB price `0.00002341` | `$0.000023` | **Precision loss**: six decimals keep only two significant digits |
| DAI change `0` | `0.00%` | Grey "flat" pill, no arrow |
| KAS change `null` | `—` | Missing-value path |
| change `8.57` | `▲ +8.57%` | Explicit plus sign, green pill |

For meme coins priced at fractions of a cent, a formatter based on `maximumSignificantDigits` for small values would keep meaningful precision.

### 8.2 The state model

| State | Initial | Changed by | Meaning |
|---|---|---|---|
| `counter` | `60` | Interval tick, manual refresh | Seconds until the next refresh (text + ring) |
| `coins` | `null` | `getMarkets` | Normalized rows; `null` means "never loaded" |
| `error` | `null` | `getMarkets` | The last fetch failure (an `Error` object) |
| `isLoading` | `true` | `getMarkets` | A request is in flight |
| `search` | `""` | Search input | Filter text |
| `sortKey` | `"symbol"` | `handleSort` | Active sort column |
| `sortDir` | `"asc"` | `handleSort` | Sort direction |
| `page` | `1` | Pager buttons; reset by search, sort and page-size changes | Current page (1-based) |
| `pageSize` | `25` | Rows-per-page select | Rows per page |

**Derived, never stored:** `filteredSorted`, `totalPages`, `safePage`, `pageRows`, `ringCircumference`, `ringOffset`. Storing the minimum and computing the rest means nothing can drift out of sync, which is a strong principle to state in an interview.

**Why nine `useState` calls instead of `useReducer`?** The states are mostly independent with trivial transitions, so separate hooks are readable. The one repeated rule, "reset to page 1 when the view changes", appears in three places (search, page size, sort); a reducer would centralize it.

### 8.3 Fetching and normalizing (`getMarkets`, lines 46–69)

```js
const getMarkets = async () => {
  try {
    setLoading(true)
    const response = await fetch("/api/coingecko")          // same origin: no CORS
    const result = await response.json()                    // no response.ok check
    const rows = Object.keys(result).map((i) => ({          // iterates array indices "0".."249"
      id: result[i].id ?? result[i].symbol + i,             // stable React key, with a fallback
      icon: result[i].image,
      symbol: (result[i].symbol || "").toUpperCase(),       // upper-cased once, not on every render
      name: result[i].name,
      price: result[i].current_price,
      high: result[i].high_24h,
      low: result[i].low_24h,
      changePct: result[i].price_change_percentage_24h,
    }))
    setCoins(rows)
    setError(null)
  } catch (e) {
    console.log(e)
    setError(e)
  } finally {
    setLoading(false)
  }
}
```

```mermaid
classDiagram
    class CoinGeckoMarket {
        +string id
        +string symbol
        +string name
        +string image
        +number current_price
        +number high_24h
        +number low_24h
        +number price_change_percentage_24h
        +number market_cap
        +number market_cap_rank
        +number total_volume
        +number ath
        +string last_updated
    }
    class TableRow {
        +string id
        +string icon
        +string symbol
        +string name
        +number price
        +number high
        +number low
        +number changePct
    }
    CoinGeckoMarket ..> TableRow : mapped by getMarkets
    note for CoinGeckoMarket "About two dozen fields arrive; only 8 survive"
    note for TableRow "symbol upper-cased; id falls back to symbol + index"
```

**Design decisions**

- **A view model / anti-corruption layer.** The UI never touches CoinGecko field names; if the API renames `current_price`, only this mapping changes. Keeping 8 of roughly two dozen fields also keeps state small. The full payload still crosses the network, though; trimming on the server (9.7) saves that bandwidth too.
- **Same-origin call.** The browser only talks to `/api/coingecko`. CoinGecko's own docs advise routing requests through your backend because their API does not return CORS headers.

**Gotchas (all Verified in headless Chrome)**

| What the API returned | What the user saw |
|---|---|
| 400 with body `{}` | No error panel; subtitle "0 coins tracked"; table says *No coins match ""* (misleading: there was no search) |
| 401 with body `{"message":"API key missing"}` | One **junk row** of dashes and "1 coins tracked": `Object.keys` iterated the object's single key |
| 500 with plain-text "Internal Server Error" | Error panel showing the raw parser message *Unexpected token 'I', "Internal S"... is not valid JSON* |

The root causes: the code never checks `response.ok`, never checks that the body is an array, and shows `error.message` verbatim. The hardened client code is in 15.2.

### 8.4 The refresh loop (lines 71–84)

```js
useEffect(() => {
  getMarkets()                              // 73: load immediately
  const tick = setInterval(() => {
    setCounter((c) => {                     // functional update: always sees the latest counter
      if (c <= 1) {
        getMarkets()                        // side effect INSIDE a state updater
        return PULSE
      }
      return c - 1
    })
  }, 1000)
  return () => clearInterval(tick)          // cleanup on unmount: no leaked timers
}, [])                                      // empty deps: set up once
```

```mermaid
sequenceDiagram
    autonumber
    participant E as useEffect on mount
    participant I as setInterval, 1 s
    participant U as counter updater
    participant G as getMarkets
    participant API as /api/coingecko
    E->>G: initial load
    G->>API: fetch
    E->>I: start ticking
    loop every second
        I->>U: setCounter with an updater function
        alt counter above 1
            U-->>I: return counter minus 1
        else counter reached 1
            U->>G: side effect inside the updater
            G->>API: fetch
            U-->>I: return 60
        end
    end
    Note over E,I: on unmount, clearInterval stops the loop
```

**What is good here**

- **The functional updater avoids a stale closure.** The interval callback is created once, when `counter` was 60. Reading `counter` inside it would always see 60; `setCounter(c => ...)` receives the current value from React.
- **Cleanup** clears the interval when the component unmounts.
- **Stale-while-revalidate UX:** after the first load, the table stays on screen during refreshes; only the ring and status text change.

**What to critique (these make strong interview answers)**

1. **A side effect inside a state updater.** React treats updater functions as pure and may call them during rendering; in Strict Mode development it deliberately calls them **twice** to expose impurity. Strict Mode is off here (4.4), but turning it on would double-fetch every 60 seconds in development. ESLint flags line 73 with `react-hooks/set-state-in-effect`, because `getMarkets()` calls `setLoading(true)` synchronously inside the effect body (4.6).
2. **Overlapping requests can race.** The automatic refresh does not check `isLoading`, and nothing cancels an in-flight request, so a slow response can land after a newer one and overwrite fresher data. An `AbortController` (or a request counter) fixes it.
3. **Ticks are counted instead of timed.** Browsers throttle timers in background tabs, and Chrome can limit a tab hidden for five minutes or more to about one timer wake-up per minute. Because the code counts 60 ticks instead of comparing against the clock, a long-hidden tab can wait far longer than 60 seconds per refresh. Scheduling against `Date.now()` and pausing on `visibilitychange` fixes both problems.
4. **Every open tab polls separately**, which multiplies upstream calls (13.5).
5. **The whole table re-renders every second** because `counter` lives in the same component (8.10).

**Verified:** exactly one `/api/coingecko` request on page load in the production build, and the status text went from "next update in 58s" to "next update in 55s" over three seconds.

### 8.5 Manual refresh (lines 86–89)

`handleManualRefresh` resets `counter` to 60 and calls `getMarkets()`. The "Refresh now" button is `disabled={isLoading}` (**Verified**: disabled during a refresh), and the error panel's "Try again" button reuses the same handler.

### 8.6 Search, sort and pagination

All three run **in memory in the browser**, with no network traffic, over at most 250 rows.

```mermaid
flowchart LR
    A["coins in state<br/>up to 250 rows"] --> B{"search term?"}
    B -- "yes" --> C["filter: symbol or name<br/>contains the term, case-insensitive"]
    B -- "no" --> D["all rows"]
    C --> E["copy, then sort by sortKey<br/>strings: localeCompare<br/>numbers: a - b, null as 0"]
    D --> E
    E --> F{"sortDir is desc?"}
    F -- "yes" --> G["reverse"]
    F -- "no" --> H["filteredSorted<br/>memoized"]
    G --> H
    H --> I["totalPages and safePage"]
    I --> J["slice into pageRows<br/>10, 25, 50 or 100"]
    J --> K["render tbody"]
```

```js
const handleSort = (key) => {
  if (sortKey === key) {
    setSortDir((d) => (d === "asc" ? "desc" : "asc"))   // same column: flip direction
  } else {
    setSortKey(key)                                      // new column: start ascending
    setSortDir("asc")
  }
  setPage(1)
}

const filteredSorted = useMemo(() => {
  if (!coins) return []
  const term = search.trim().toLowerCase()
  const filtered = term
    ? coins.filter((c) => c.symbol.toLowerCase().includes(term) || (c.name || "").toLowerCase().includes(term))
    : coins
  const sorted = [...filtered].sort((a, b) => {          // copy first: sort() mutates in place
    const av = a[sortKey]
    const bv = b[sortKey]
    if (typeof av === "string" || typeof bv === "string") {
      return String(av ?? "").localeCompare(String(bv ?? ""))
    }
    return (av ?? 0) - (bv ?? 0)                         // missing numbers sort as zero
  })
  if (sortDir === "desc") sorted.reverse()
  return sorted
}, [coins, search, sortKey, sortDir])

const totalPages = Math.max(1, Math.ceil(filteredSorted.length / pageSize))
const safePage = Math.min(page, totalPages)              // clamp instead of syncing state
const pageRows = filteredSorted.slice((safePage - 1) * pageSize, safePage * pageSize)
```

**Points to explain**

- **Copy before sorting.** `Array.prototype.sort` mutates in place; sorting `filtered` directly would mutate the `coins` state array when there is no search term, which React would never notice. (`toSorted()` is the modern non-mutating alternative.)
- **Mixed-type comparator.** Strings use `localeCompare`; numbers use subtraction; missing values become `""` or `0`. **Verified:** sorting by Day Chg % placed the `null` row (KAS) right next to the `0.00%` row (DAI), between the negatives and the positives.
- **Descending is "sort ascending, then reverse".** Simple, and it also reverses the order of ties.
- **The default sort is Symbol A→Z.** CoinGecko returns coins ranked by market cap, and the code throws that order away. **Verified:** the first rows were ADA, APT, AVAX, BCH, BNB. For a market dashboard, rank order is arguably the better default (it needs `market_cap_rank` kept during normalization).
- **`useMemo` matters here** because the component re-renders every second for the countdown; without it, the 250 rows would be re-filtered and re-sorted every second for nothing.
- **Clamping instead of syncing.** If a refresh or a search shrinks the list, `safePage` is computed down to the last valid page; no effect, no extra render.
- **Page resets.** Changing the search, the page size or the sort sends you to page 1.

**Verified behavior:** searching "bit" returned Bitcoin, Wrapped Bitcoin, Bitcoin Cash and Bittensor (name matches count); "zzz" showed *No coins match "zzz"*, "Showing 0–0 of 0" and "of 1"; 10 rows per page showed "Showing 1–10 of 30" over 3 pages and the last page "Showing 21–30 of 30"; Price ascending started with PEPE and descending with BTC.

### 8.7 The countdown ring

```js
const ringRadius = 14
const ringCircumference = 2 * Math.PI * ringRadius        // ≈ 87.96
const ringOffset = ringCircumference * (1 - counter / PULSE)
```

The SVG circle draws one dash exactly as long as the circumference (`strokeDasharray`), then shifts it by `strokeDashoffset`. At 60 seconds the offset is 0 (full ring); as `counter` falls, the offset grows and the visible arc shrinks. The CSS rotates the SVG by -90° so the arc starts at 12 o'clock, and a one-second linear transition on `stroke-dashoffset` turns per-second jumps into smooth motion.

**Verified:** `stroke-dasharray` was `87.96459430051421`; at 55 seconds `stroke-dashoffset` was `7.33`, which is 87.96 × (1 − 55/60).

**Bug (Verified): the refresh spinner orbits off-center.** While loading, the offset is set to 0 (a full ring) and the `.spinning` class rotates the circle. But CSS transforms on SVG elements default to `transform-origin: 0 0` with `transform-box: view-box` (both confirmed via `getComputedStyle`), so the circle rotates around the SVG's **top-left corner**, not its center. Measured: the SVG box sat at y = 231 while the circle's box had moved to y = 269. Screenshots show the gold arc swinging out of its 34-pixel box and getting clipped, so users see a blank grey track or a stray arc instead of a spinner. Rotating a complete, gap-free circle would look static even if centered. The CSS fix is in 15.6.

The ring has `role="img"` and an `aria-label` such as "Refreshing in 42 seconds", a reasonable text alternative for a purely visual element.

### 8.8 Render states

```mermaid
stateDiagram-v2
    [*] --> InitialLoading: mount, coins null, isLoading true
    InitialLoading --> Ready: response parsed as JSON
    InitialLoading --> ErrorPanel: fetch threw or body was not JSON
    Ready --> Refreshing: countdown hits 0 or Refresh now
    Refreshing --> Ready: response parsed as JSON
    Refreshing --> ErrorPanel: fetch threw or body was not JSON
    ErrorPanel --> Ready: a later refresh succeeds
    ErrorPanel --> ErrorPanel: a later refresh fails
    note right of Ready
        HTTP error statuses with a JSON body
        never reach ErrorPanel. They render
        as an empty table or junk rows.
    end note
```

| Condition in JSX | What renders |
|---|---|
| `error` is set | Error panel only, with "Try again". The table is hidden **even if older data exists** (a design choice: clarity over stale-but-useful data) |
| no error, `coins === null`, `isLoading` | "Loading live market data" panel (this is also what the static HTML contains) |
| no error, `coins` set | Header with title and live status, toolbar, table, pagination |
| refreshing (`coins` set and `isLoading`) | Same view; ring gets `.spinning`, text says "Refreshing", button disabled |

The error text promises that it "clears itself automatically on the next refresh". That is true: the interval keeps running in the error state, and a success calls `setError(null)`.

### 8.9 Markup and accessibility details

- **Sortable headers are real `<button type="button">`s** inside `<th>`, so they are keyboard-focusable and announced as buttons. The caret shows ▲ or ▼ in gold for the active column and a dimmed ▲ elsewhere. Missing: `aria-sort` on the active `<th>`, so screen readers cannot tell which column is sorted.
- **Stable keys:** rows are keyed by `coin.id`, so React reuses each row's DOM across refreshes and re-sorts.
- **Coin icons:** `<img alt="" loading="lazy">`. Empty alt text is correct because the symbol and name sit next to the icon (the image is decorative), and lazy loading defers off-screen icons. The browser downloads them straight from CoinGecko's image CDN.
- **Color is not the only signal:** gain/loss pills combine color with ▲/▼ glyphs and an explicit sign.
- **User input is escaped:** *No coins match "{search}"* renders through React, which escapes text, so a typed `<script>` is harmless.
- **`<main>` lives inside this component**, which is why `/coingeckodatatable` alone still has a main landmark.
- **Leftovers:** `className="container my-3"` uses Bootstrap's `my-3` utility, which no longer exists in the CSS. The subtitle reads "1 coins tracked" for one row (no pluralization).

### 8.10 Performance profile

| Concern | Today | Comment |
|---|---|---|
| Re-renders | The whole component re-renders **every second** (countdown) | Fine at this size. Moving the countdown into its own small component would leave the table idle between refreshes |
| Filtering and sorting | Memoized; reruns only when data, search or sort changes | Correct use of `useMemo` |
| DOM size | At most 100 rows (25 by default) | Pagination doubles as a cheap alternative to list virtualization |
| Formatting | Shared `Intl.NumberFormat` | Constructed once per page load |
| Images | `loading="lazy"`, no resizing | `next/image` would resize them, but needs `images.remotePatterns` and uses Vercel's image optimization quota |
| Payload | Full CoinGecko objects for 250 coins on every refresh | Trim fields on the server (9.7) |

---

## 9. The backend: `pages/api/coingecko/index.js`

This 74-line file is the entire server side of the application.

### 9.1 Why a proxy at all (the BFF pattern)

The browser could call CoinGecko directly. Routing through `/api/coingecko` instead buys:

1. **No CORS problems.** CoinGecko's error documentation says that when the server returns no CORS headers you should route requests through your backend instead of calling the API from the browser.
2. **One origin for the browser** and one place to change upstream details (URL, parameters, and later an API key kept in a server-side environment variable, never shipped to the client).
3. **Resilience:** the proxy can fall back to cached data when CoinGecko misbehaves.
4. **A place to add caching and trimming**, which is where most of the improvement potential lies (9.7).

> **Say it like this:** "The API route is a backend-for-frontend: the browser only ever talks to my own origin, and the proxy owns the upstream call, the error handling and the cache."

### 9.2 The code, annotated

```js
import { promises as fs } from 'fs'                                    // 1: promise-based fs API
import os from 'os'                                                    // 2
import path from 'path'                                                // 3

const marketJsonFIle = os.tmpdir() + path.sep + 'markets.json'         // 5: module scope: once per instance

export default async function handler(req, res) {                      // 7: Node req/res plus Next helpers
  let result = null
  const PING = "ping"                                                  // 10
  const MARKETS = "coins/markets?vs_currency=usd&per_page=250&page=1"  // 11: top 250 by market cap, in USD

  let response = await callCoinGeckoApi(PING)                          // 13: upstream call #1

  if (response.status !== 200) {                                       // 15: ping answered with an error status
    let error = await response.json()                                  // 16: assumes the error body is JSON
    console.log('CoinGecko ping error:', error)
    console.log("Loading from cache because unable to ping the server ...")
    res.statusCode = 200                                               // 20: overwritten later (line 46)
    result = await getMarkets()                                        // 21: reads /tmp, throws if missing
  }
  else {
    response = await callCoinGeckoApi(MARKETS)                         // 24: upstream call #2

    if (response.status == 429) {                                      // 26: rate limited
      console.log("Loading from cache because of too many request error ...")
      res.statusCode = 200                                             // 28: overwritten later (line 46)
      result = await getMarkets()
    }
    else if (response.status == 200) {                                 // 31: success
      console.log("Loading from CoinGecko and saving to cache ...")
      result = JSON.stringify(await response.json())                   // 33: parse, then re-serialize

      fs.writeFile(marketJsonFIle, result, (err) => {                  // 35: not awaited; callback never runs
        if (err) console.log('Error writing file:', err)
      })
    }
    else {                                                             // 39: any other status
      let error = await response.json()
      res.status(response.status).json({ message: error.detail })      // 41: CoinGecko errors rarely have "detail"
      return
    }
  }

  res.status(response.status).send(result)                             // 46: status of the LAST upstream response
}

export const config = {                                                // 49-56: per-route Next settings
  api: {
    responseLimit: '10mb',
    bodyParser: { sizeLimit: '10mb' },
  },
}

async function callCoinGeckoApi(endpoint) {                            // 58-68 (condensed here)
  const COINGECKO_API_URL = "https://api.coingecko.com/api/v3/"
  const HEADERS = { "Content-Type": "application/json" }               // a GET sends no body; header is pointless
  return await fetch(COINGECKO_API_URL + endpoint, { method: "GET", headers: HEADERS })
}

async function getMarkets() {                                          // 70-74
  const file = await fs.readFile(marketJsonFIle)                       // no encoding: resolves to a Buffer
  return file
}
```

**The happy path in words:** ping CoinGecko; if it answers 200, request the top 250 coins; if that answers 200, parse the JSON, re-serialize it to a string, start writing it to `/tmp/markets.json`, and send the string to the browser.

**The intended fallback:** if the ping fails or the markets call is rate-limited, send the last snapshot from `/tmp` instead, with status 200.

### 9.3 What it actually does: the decision tree

```mermaid
flowchart TD
    S["GET /api/coingecko"] --> P["fetch /ping"]
    P -->|"network error"| X1["fetch throws, nothing catches it<br/>500 Internal Server Error"]
    P -->|"status not 200"| PJ{"error body is JSON?"}
    PJ -->|"no"| X2["response.json throws<br/>500"]
    PJ -->|"yes"| C1{"cache file exists?"}
    C1 -->|"no"| X3["readFile throws ENOENT<br/>500"]
    C1 -->|"yes"| R1["cached bytes sent with the PING status<br/>for example 503, application/octet-stream"]
    P -->|"200"| M["fetch /coins/markets"]
    M -->|"429"| C2{"cache file exists?"}
    C2 -->|"no"| X4["readFile throws ENOENT<br/>500"]
    C2 -->|"yes"| R2["cached bytes sent with status 429"]
    M -->|"200"| OK["JSON re-serialized, cache write started<br/>200 with no Content-Type header"]
    M -->|"other status"| E["status passed through<br/>body: message = error.detail"]
```

### 9.4 Verified behavior under simulated CoinGecko responses

The route was run with `next start` against a test double that intercepts only `api.coingecko.com` requests and replays scripted responses.

| # | Simulated CoinGecko | `/tmp` cache | Response from `/api/coingecko` | What the dashboard shows |
|---|---|---|---|---|
| S1 | ping 200, markets 200 | any | **200**, JSON text, **no `Content-Type`**, ETag | Normal table |
| S1b | same, with `If-None-Match` | warm | **304 Not Modified** (Next generates ETags for API responses) | Unchanged |
| S2 | ping 200, markets 429 | warm | **429** + cached JSON as `application/octet-stream` | Normal table (the client never checks the status) |
| S3 | ping 503 with a JSON body | warm | **503** + cached JSON | Normal table, same reason |
| S0 | ping 200, markets 429 | **cold** | **500** "Internal Server Error" (`ENOENT`) | Error panel with a JSON parse message |
| S4 | ping 502 with an HTML body | warm | **500** (`Unexpected token '<'`) | Error panel |
| S5 | network error on ping | warm | **500** (`TypeError: fetch failed`) | Error panel |
| S6 | markets 400 `{"error":"invalid vs_currency"}` | warm | **400** with body `{}` | "0 coins tracked" and *No coins match ""* |
| S7 | markets 401 `{"detail":"API key missing"}` | warm | **401** `{"message":"API key missing"}` | One junk row of dashes |
| S8 | success, but the cache path is not writable | — | **200**, data correct; server logs `unhandledRejection: EISDIR`; the code's own "Error writing file" message never appears | Normal table |

Every upstream call carried a `Content-Type: application/json` header and no API key, and every request that got past the ping made **two** upstream calls.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant F as /api/coingecko
    participant CG as CoinGecko
    participant T as /tmp/markets.json
    B->>F: GET /api/coingecko
    F->>CG: GET /api/v3/ping
    CG-->>F: 200
    F->>CG: GET /api/v3/coins/markets, 250 coins in USD
    CG-->>F: 200, JSON array
    F->>F: parse, then JSON.stringify
    F-)T: writeFile started, never awaited
    F-->>B: 200, JSON text, no Content-Type
```

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant F as /api/coingecko
    participant CG as CoinGecko
    participant T as /tmp/markets.json
    B->>F: GET /api/coingecko
    F->>CG: GET /ping
    CG-->>F: 200
    F->>CG: GET /coins/markets
    CG-->>F: 429 Too Many Requests
    F->>T: readFile
    alt this instance cached data earlier
        T-->>F: Buffer with the last good JSON
        F-->>B: status 429, cached JSON, application/octet-stream
        Note over B: the client ignores the status and renders the data
    else new instance, empty /tmp
        T-->>F: ENOENT thrown
        F-->>B: 500 Internal Server Error
        Note over B: error panel with a JSON parse message
    end
```

### 9.5 The defects, one by one

1. **`res.statusCode = 200` is dead code (S2, S3).** Line 46 calls `res.status(response.status)` *after* it, and `response` still holds the failed upstream response. The fallback therefore ships good data with a 429 or 503 status. The dashboard works only because the client never looks at the status. Anything that does (uptime monitors, CDNs, a future `if (!response.ok)`) sees a failure.
2. **The fallback misses the failures that matter most (S4, S5).** A real outage often means a network error or an HTML error page from a proxy, and both throw before the cache is consulted. The README's "falls back if CoinGecko is unreachable" is only true for HTTP-level errors.
3. **A cold cache means a 500 (S0).** Every new function instance (each deployment, each scale-out, each recycle) starts with an empty `/tmp`, so the first rate-limited request on a fresh instance fails outright.
4. **The write callback is silently ignored (S8).** `fs.promises.writeFile(path, data, options)` takes an *options* argument in third position, and Node treats a function there as "no options". The callback never runs, the returned promise is never awaited, and a failed write becomes an **unhandled promise rejection**. On Vercel with Fluid compute, an unhandled rejection is logged and the instance is stopped once its in-flight requests finish, which also throws away the cache you were trying to build. Separately, work that continues after the response is sent is only guaranteed with Vercel's `waitUntil`.
5. **The write is not atomic.** With Fluid compute, several requests can run in the same instance at once. A fallback read that overlaps a write can see a half-written file and ship truncated JSON *(analysis; a race like this is hard to trigger on demand)*. Writing to a temporary file and renaming it is atomic on POSIX file systems.
6. **Two upstream calls per request.** CoinGecko counts every request toward the rate limit, including failed ones. The ping halves the effective budget and adds a round trip, and it is redundant: the markets call itself proves the service is up.
7. **Inconsistent headers.** The success path sends a string, so Next sets no `Content-Type`; the fallback sends a `Buffer`, so Next labels it `application/octet-stream`. Next even computed **different ETags for byte-identical data** in the two paths (`"zl1mk3wsci8f6"` vs `"4lev35uzrssu5"`), so a browser holding the fresh ETag never gets a cheap 304 for the cached copy. `res.json(data)` or an explicit `Content-Type: application/json` fixes it.
8. **No `Cache-Control`.** Every poll from every open tab runs the function and calls CoinGecko. This is the single biggest lever (13.4).
9. **`config.api` does not do what it looks like.** The Next docs describe `responseLimit` as the response size above which a **warning** is shown (default 4 MB). It cannot raise Vercel's hard **4.5 MB** response-body limit. `bodyParser.sizeLimit` governs incoming request bodies, and a GET has none. The real payload is far below both: the 30-coin synthetic sample was 10.9 KB, so 250 real coins (which carry more fields) should land somewhere around 150–250 KB *(estimate)*.
10. **No timeout.** `fetch` has none by default, so a hung CoinGecko connection holds the function until its maximum duration (300 seconds by default on Vercel).
11. **Every HTTP method triggers upstream calls.** A POST or DELETE costs two CoinGecko requests too.
12. **Small things:** the typo in `marketJsonFIle`, string concatenation instead of `path.join`, a server-side `getMarkets` that shares its name with the client function, the unused `req`, the pointless `Content-Type` on a GET, and `JSON.parse` followed by `JSON.stringify` with no validation in between.

**The keyless API itself.** CoinGecko's keyless documentation describes a limit of **about 5 calls per minute**, pooled by IP address and varying with load, says keyless access is **not recommended for production**, advises exponential backoff on 429s, and requires attribution when you display the data. A single open tab already makes 2 calls per minute here. Vercel Functions do not get a dedicated outbound IP unless you buy Vercel's Static IPs option, so other projects' keyless traffic may land in the same pool *(inference from CoinGecko's IP-based pooling)*. A free Demo key (100 calls per minute according to CoinGecko's error-code page) sent as the `x-cg-demo-api-key` header is the cheap upgrade.

### 9.6 One cache per instance

```mermaid
flowchart LR
    B1["Visitor A"] --> CDN["Vercel CDN"]
    B2["Visitor B"] --> CDN
    B3["Visitor C"] --> CDN
    CDN -->|"no Cache-Control, so every poll passes through"| I1
    CDN --> I2
    subgraph I1["Function instance 1, warm"]
        T1[("/tmp/markets.json<br/>written 40 s ago")]
    end
    subgraph I2["Function instance 2, new"]
        T2[("/tmp is empty")]
    end
    I1 --> CG["CoinGecko"]
    I2 --> CG
```

`/tmp` is private to one instance and disappears with it. Two visitors can therefore get different answers during an outage, depending on which instance serves them.

### 9.7 A hardened version (Verified)

This version keeps the same URL and response shape (a JSON array) so the existing client keeps working. It was built and run through the same harness.

```js
// pages/api/coingecko/index.js (hardened)
import { promises as fs } from "fs"
import os from "os"
import path from "path"

const UPSTREAM =
  "https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&per_page=250&page=1"
const CACHE_FILE = path.join(os.tmpdir(), "markets.json")
const FRESH_MS = 60_000 // reuse data younger than one refresh cycle
const TIMEOUT_MS = 8_000 // never let a hung upstream hold the function open

let memo = null // { at, body } survives warm invocations of this instance

const FIELDS = ["id", "symbol", "name", "image", "current_price", "high_24h",
  "low_24h", "price_change_percentage_24h", "market_cap_rank"]
const trim = (coins) =>
  coins.map((c) => Object.fromEntries(FIELDS.map((k) => [k, c[k] ?? null])))

async function readCache() {
  if (memo) return memo
  try {
    const [body, stat] = await Promise.all([
      fs.readFile(CACHE_FILE, "utf8"),
      fs.stat(CACHE_FILE),
    ])
    JSON.parse(body) // reject a corrupt or half-written file
    return (memo = { at: stat.mtimeMs, body })
  } catch {
    return null
  }
}

async function writeCache(body) {
  memo = { at: Date.now(), body }
  const tmp = `${CACHE_FILE}.${process.pid}.${Date.now()}.tmp`
  try {
    await fs.writeFile(tmp, body)
    await fs.rename(tmp, CACHE_FILE) // atomic swap: readers never see half a file
  } catch (err) {
    console.error("cache write failed:", err.message)
  }
}

function sendJson(res, status, body, source, cacheControl) {
  res.setHeader("Content-Type", "application/json; charset=utf-8")
  res.setHeader("Cache-Control", cacheControl)
  res.setHeader("X-Data-Source", source)
  res.status(status).send(body)
}

export default async function handler(req, res) {
  if (req.method !== "GET") {
    res.setHeader("Allow", "GET")
    return res.status(405).json({ message: "Method not allowed" })
  }

  const shared = "public, s-maxage=60, stale-while-revalidate=300"
  const cached = await readCache()
  if (cached && Date.now() - cached.at < FRESH_MS) {
    return sendJson(res, 200, cached.body, "cache", shared)
  }

  try {
    const headers = { Accept: "application/json" }
    if (process.env.COINGECKO_DEMO_API_KEY) {
      headers["x-cg-demo-api-key"] = process.env.COINGECKO_DEMO_API_KEY
    }
    const upstream = await fetch(UPSTREAM, {
      headers,
      signal: AbortSignal.timeout(TIMEOUT_MS),
    })
    if (!upstream.ok) throw new Error(`CoinGecko responded ${upstream.status}`)
    const data = await upstream.json()
    if (!Array.isArray(data)) throw new Error("Unexpected payload from CoinGecko")
    const body = JSON.stringify(trim(data))
    await writeCache(body)
    return sendJson(res, 200, body, "coingecko", shared)
  } catch (err) {
    console.error("CoinGecko request failed:", err.message)
    if (cached) {
      return sendJson(res, 200, cached.body, "stale-cache", "public, s-maxage=15")
    }
    res.setHeader("Cache-Control", "no-store")
    return res
      .status(503)
      .json({ message: "Market data is temporarily unavailable. Retrying shortly." })
  }
}
```

| # | Scenario | Result | Upstream calls |
|---|---|---|---|
| H1 | Cold cache, CoinGecko 429 | **503** JSON message, `Cache-Control: no-store` (an honest error, not a crash) | 1 |
| H2 | CoinGecko 200 | **200**, `application/json`, `X-Data-Source: coingecko`, `s-maxage=60, stale-while-revalidate=300` | 1 |
| H3 | Same request again immediately | **200** from the in-memory copy, `X-Data-Source: cache` | **0** |
| H4 | `POST` | **405** with `Allow: GET` | 0 |
| H5 | New instance, 2-minute-old file, CoinGecko 429 | **200**, `X-Data-Source: stale-cache` | 1 |
| H6 | New instance, stale file, network error | **200** stale-cache | 1 |
| H7 | New instance, stale file, CoinGecko hangs 9 s | **200** stale-cache after the 8 s timeout | 1 |
| H8 | Cache path not writable | **200**; `cache write failed: EISDIR …` logged; no unhandled rejection | 1 |

The response also shrank: each coin now carries the 9 fields the UI can use instead of the full CoinGecko object.

**What changed, and why:**
- **One upstream call**, no ping.
- **Every failure goes through one `catch`:** network errors, timeouts, bad statuses, bad JSON, wrong shape.
- **Honest status codes:** 200 for good or stale data (with `X-Data-Source` saying which), 503 when nothing is available.
- **Two cache layers:** module memory for warm invocations, `/tmp` across cold starts within the same instance, written atomically.
- **`Cache-Control: s-maxage=60, stale-while-revalidate=300`** lets Vercel's CDN answer most polls without running the function at all (13.4).
- **Timeout, method check, payload trimming, and an optional Demo API key** read from the environment on the server only.

Pair it with the client-side checks in 15.2 so the browser also treats non-OK responses as errors.

---

## 10. The static pages: About and Privacy

### 10.1 Shared structure

Both files follow the same pattern and render no navbar, footer or ad:

```jsx
import Head from "next/head"
import Link from "next/link"

export default function About() {
  return (
    <div className="page-shell">
      <Head>
        <title>About | Nishaaj</title>                          {/* overrides the _app title */}
        <meta name="description" content="About Nishaaj's Crypto Market Watch, ..." />
      </Head>
      <div className="container doc-page">
        <Link className="back-link" href="/">&larr; Back to the dashboard</Link>
        <h1>About Nishaaj</h1>
        {/* headings and paragraphs */}
      </div>
    </div>
  )
}
```

- **Per-page metadata:** each page sets its own `<title>` and `<meta name="description">`, which win over the `_app` defaults (5.3). **Verified** in `about.html`. The home page has **no** meta description, which is the page that matters most for search.
- **`next/link` for the way back:** client-side navigation without a document request (**Verified**). The reverse direction from the home page uses plain `<a>` tags (6.3).
- **External links** use `target="_new"` with `rel="noopener noreferrer"`.
- **No shared layout.** Because there is no layout component, these pages simply have no site navigation. A `Layout` component rendered from `_app` (navbar, footer, one place for links) would remove the duplication and the dead end.

### 10.2 `pages/about.js`

Sections: *What this site does*, *Data source* (credits CoinGecko with a link and states the project is not affiliated with or endorsed by CoinGecko), *Not financial advice*, *Contact* (`mailto:lalumastan@gmail.com`).

**Accuracy problems worth fixing before an interviewer clicks around:**
- It says the dashboard shows "pricing, market capitalization, and trading volume" and lets you "sort by price, 24-hour change, market cap, and volume". The table has **no market-cap or volume columns**.
- It says the dashboard "refreshes market data on demand". It refreshes **automatically every 60 seconds** and on demand.
- Line 41 has the unescaped apostrophe that ESLint reports (4.6).

### 10.3 `pages/privacy.js`

Sections: *Overview* (no accounts, no payment information, no selling of personal data), *Data this site does not collect*, *Cookies and advertising* (AdSense cookies with opt-out links to Google's Ads Settings and aboutads.info), *Third-party links*, *Changes*, *Contact*. Dated "Last updated: August 2026".

This page exists largely because **ad networks expect a privacy policy that discloses third-party advertising cookies**. Two data flows it does not mention:
- **Google Fonts:** each visitor's browser requests the fonts from Google's servers, which see the visitor's IP address. Self-hosting through `next/font` removes this.
- **Coin icons:** the browser loads them directly from CoinGecko's image CDN. The policy's statement that market-data requests are made "anonymously on your behalf" is true for the JSON (the server makes that call), not for the images.

### 10.4 Navigation map

```mermaid
flowchart LR
    Home["/ (Home)"] -->|"plain a: full page load"| About["/about"]
    Home -->|"plain a: full page load"| Privacy["/privacy"]
    About -->|"next/link: client-side"| Home
    Privacy -->|"next/link: client-side"| Home
    Home -->|"target _new, no rel"| Ext["YouTube, GitHub, LinkedIn"]
    About -->|"target _new + noopener"| CGS["coingecko.com"]
    Privacy -->|"target _new + noopener"| GA["Google Ads Settings, aboutads.info"]
    Home -->|"mailto"| Mail["Email client"]
```

---

## 11. The styling system: `styles/globals.css`

One global stylesheet (768 lines), imported once in `_app.js` and emitted by Next as a single CSS file that the HTML preloads and links (**Verified** in the built head). No CSS Modules, no preprocessor, no Tailwind, no component library. Class names are descriptive and component-scoped by convention (`.market-panel-header`, `.market-toolbar`, `.pagination-bar`) rather than by tooling.

### 11.1 Design tokens

The file opens with its design philosophy: a deep navy-slate base instead of pure black, as trading terminals use for long sessions, with color reserved for gains and losses ("the one place this UI is allowed to shout").

```mermaid
flowchart TD
    T[":root design tokens"] --> S["Surfaces<br/>--bg-panel, --bg-panel-raised, --bg-row-hover"]
    T --> TX["Text<br/>--text-primary, --text-secondary, --text-muted"]
    T --> SIG["Signals<br/>--gain, --loss, --accent-gold, plus soft variants"]
    T --> SH["Shape<br/>--radius-sm, --radius-md, --radius-lg, --shadow-panel"]
    T --> F["Type<br/>--font-display, --font-body, --font-mono"]
    S --> C1["panels, navbar menu, inputs, buttons"]
    TX --> C2["table cells, labels, subtitles"]
    SIG --> C3["change pills, focus ring, countdown ring, active page"]
    F --> C4["headings: Space Grotesk<br/>UI: Inter<br/>numbers: JetBrains Mono + tabular-nums"]
```

| Token | Value | Used for |
|---|---|---|
| `--bg-base` | `#0a111e` | **Never used.** The navbar hard-codes the same color at 78% opacity: `rgba(10, 17, 30, 0.78)` |
| `--bg-panel` | `#101a2c` | Panels, table header background, mobile menu |
| `--bg-panel-raised` | `#16223a` | Inputs, buttons, hover states |
| `--bg-row-hover` | `#182642` | Table row hover |
| `--border`, `--border-soft` | `#22314d`, `#1a2740` | Outlines and dividers |
| `--text-primary` / `--text-secondary` / `--text-muted` | `#e7ecf5` / `#a9b4c9` / `#6e7a94` | A three-step text hierarchy |
| `--accent-gold` (+ `-soft`) | `#e8b34c` | Focus ring, active sort caret, countdown ring, active page, text selection |
| `--gain` / `--loss` (+ `-soft`) | `#34d399` / `#fb7185` | Change pills, the pulsing "live" dot |
| `--radius-sm` / `-md` / `-lg` | 6 / 10 / 16 px | Corner radii |
| `--shadow-panel` | Inset highlight + soft drop shadow | Panel depth |
| `--font-display` / `-body` / `-mono` | Space Grotesk / Inter / JetBrains Mono, each with system fallbacks | Typography roles |

**Why tokens:** one place to change the palette, semantic names that say *what a color means* rather than what it looks like, and a straightforward path to a light theme later (redefine the tokens under a media query).

### 11.2 Section by section

| Lines | Section | Techniques worth naming |
|---|---|---|
| 1–37 | Tokens | CSS custom properties on `:root` |
| 39–85 | Base | `box-sizing: border-box` reset; full-page background image (`fixed`, `cover`, centered) with a fallback color `#033761` that is not a token; links inherit color; styled `::selection`; a gold `:focus-visible` ring that shows for keyboard focus only |
| 87–99 | Layout | `.page-shell` full-height flex column (sticky footer); `.container` max 1180 px with 20 px side padding |
| 101–231 | Navbar | `position: sticky` + `backdrop-filter: blur(10px)` (frosted glass, with the `-webkit-` prefix for Safari); a hamburger icon drawn from one `<span>` plus `::before`/`::after`; a pulsing dot via `@keyframes`; the only media query (760 px) |
| 233–278 | Doc pages | Typography for About and Privacy |
| 280–302 | Ad slot | `min-height: 100px` to reserve space |
| 304–330 | Footer | `margin-top: auto` pushes it to the bottom |
| 332–364 | Panel | Card surface, rounded corners, shadow, `overflow: hidden` |
| 366–425 | Live status | SVG ring rotated -90°, `stroke-dashoffset` transition, pill-shaped refresh button |
| 427–487 | Toolbar | Search field with an absolutely positioned icon (`pointer-events: none` so clicks reach the input), rows-per-page select |
| 489–618 | Table | Horizontal-scroll wrapper, sticky header (which fails, see 11.4), uppercase micro-labels, row hover, monospace `tabular-nums` for numbers so digits line up, gain/loss/flat pills |
| 620–631 | Skeleton | Shimmer gradient animation |
| 633–671 | States | Loading and error panels |
| 673–721 | Pagination | Disabled and active button states |
| 723–754 | Motion | `pulse-dot`, `spin-ring`, `shimmer` keyframes |
| 756–768 | Reduced motion | `prefers-reduced-motion: reduce` turns animations and transitions off |

### 11.3 Responsive behavior and accessibility

- **One breakpoint (760 px)** for the navbar. Everything else adapts without media queries: the panel header, toolbar and pagination bar use `flex-wrap: wrap`, and the search field flexes between 240 and 320 px.
- **Phones scroll the table sideways.** **Verified** at 390 px: the scroll wrapper is 348 px wide while the table needs 806 px. A card layout per coin is the usual mobile alternative.
- **Keyboard and motion:** `:focus-visible` rings and the reduced-motion block are both deliberate accessibility choices.
- **Color contrast (computed against WCAG):**

| Text / background | Ratio | AA for normal text (4.5:1) |
|---|---|---|
| `--text-primary` on panel | 14.69:1 | Pass |
| `--text-secondary` on panel | 8.34:1 | Pass |
| `--accent-gold` on panel | 9.11:1 | Pass |
| `--gain` on its pill | 7.23:1 | Pass |
| `--loss` on its pill | 5.52:1 | Pass |
| `--text-muted` on panel | **4.04:1** | **Fail** (column headers at 11 px, subtitles, pagination text) |
| `--text-muted` on raised surface (search placeholder) | **3.68:1** | **Fail** |

Lightening `--text-muted` slightly fixes both failures at once, which is precisely the benefit of tokens.

### 11.4 CSS bugs and dead code

1. **The sticky table header never sticks (Verified).** After scrolling the page 700 px, the header's top edge was at -344 px, off screen. `position: sticky` sticks within the nearest *scroll container*, and `.table-scroll { overflow-x: auto }` makes that wrapper a scroll container (once one overflow axis is not `visible`, the other computes to `auto` too). The wrapper never scrolls vertically, so the header has nothing to stick to; `.market-panel { overflow: hidden }` would block it as well. Fix in 15.6.
2. **The spinner rotates around the wrong point (Verified, 8.7).** SVG elements default to `transform-origin: 0 0` and `transform-box: view-box`.
3. **The hamburger never becomes an "X".** Its bars declare `transition: transform …` but no rule transforms them when the menu is open.
4. **Unused:** `.skeleton-row` (from an earlier skeleton-table loading state) and the `--bg-base` token.
5. **Undefined:** `my-3`, a Bootstrap utility still used in the table component's JSX.
6. **`background-attachment: fixed`** is ignored by iOS Safari and can make scrolling more expensive elsewhere.
7. **Dark only.** There is no `prefers-color-scheme` light theme, a deliberate fit with the terminal look.

---

## 12. End-to-end flows

### 12.1 A first visit, from URL to rendered prices

```mermaid
sequenceDiagram
    autonumber
    actor U as Visitor
    participant B as Browser
    participant CDN as Vercel CDN
    participant GF as Google Fonts
    participant AS as AdSense
    participant F as Function /api/coingecko
    participant CG as CoinGecko API
    participant IMG as CoinGecko image CDN
    U->>B: open the site
    B->>CDN: GET /
    CDN-->>B: static index.html with navbar, ad slot, loading panel
    par resources referenced in the head
        B->>GF: font stylesheet, then font files
    and
        B->>AS: adsbygoogle.js, async
    and
        B->>CDN: CSS file and JS chunks
    end
    B->>B: React hydrates the existing HTML
    B->>B: AdUnit effect pushes an ad request
    B->>F: GET /api/coingecko from the table effect
    F->>CG: GET /ping
    CG-->>F: 200
    F->>CG: GET /coins/markets, 250 coins
    CG-->>F: 200, JSON array
    F-->>B: 200, JSON text
    B->>B: normalize rows, setCoins, render 25 rows
    B->>IMG: lazy-load the visible coin icons
    loop every 60 seconds
        B->>F: GET /api/coingecko
    end
```

### 12.2 What happens, and when

| Trigger | Network traffic | State that changes | Re-render? |
|---|---|---|---|
| Every second | None | `counter` decreases | Yes, the whole table component |
| Countdown reaches zero | 1 request to `/api/coingecko` (2 upstream calls) | `isLoading`, then `coins` or `error`, then `isLoading`; `counter` back to 60 | Yes |
| "Refresh now" | Same | Same | Yes |
| Typing in search | None | `search`, `page` → 1 | Yes; filter and sort recompute |
| Clicking a header | None | `sortKey`/`sortDir`, `page` → 1 | Yes; sort recomputes |
| Changing rows per page | None | `pageSize`, `page` → 1 | Yes; memoized list reused |
| Pager buttons | None | `page` | Yes; memoized list reused |
| Scrolling icons into view | Image requests to CoinGecko's CDN | None | No |

```mermaid
flowchart LR
    UI["User types, clicks a header,<br/>or changes the page size"] --> SET["setSearch, setSortKey and setSortDir,<br/>or setPageSize, plus setPage(1)"]
    SET --> RR["React re-renders"]
    RR --> MEMO{"coins, search, sortKey<br/>or sortDir changed?"}
    MEMO -- "yes" --> RE["recompute filteredSorted"]
    MEMO -- "no" --> CACHED["reuse the memoized array"]
    RE --> SL["slice the current page"]
    CACHED --> SL
    SL --> DOM["React patches only rows that changed<br/>(keyed by coin id)"]
```

### 12.3 Failure matrix, from the user's point of view

| Failure | Server result | What the user sees | Recovers when |
|---|---|---|---|
| CoinGecko rate-limits; this instance has a cache | 429 + cached data | A normal-looking table. **Nothing says the data may be stale** | The next successful refresh |
| CoinGecko rate-limits; fresh instance | 500 | Error panel with a raw JSON-parse message | The next successful refresh |
| CoinGecko unreachable (network error) | 500 | Error panel | The next successful refresh |
| CoinGecko returns a 4xx with a JSON body | Same status, JSON body | Empty table or a junk row, no error shown | The next successful refresh |
| Visitor goes offline | `fetch` throws in the browser | Error panel ("Failed to fetch" in Chrome) | First refresh after reconnecting |
| AdSense blocked | — | An empty, labelled 100 px ad band | — |
| Google Fonts blocked | — | System fallback fonts | — |
| CoinGecko image CDN blocked | — | Empty icon cells (the images have empty `alt`) | — |

The last three rows were observed directly: the test browser blocked every external host, and the page still worked with fallback fonts, an empty ad band and missing icons.

---

## 13. Vercel runtime realities

### 13.1 From commit to production

```mermaid
flowchart LR
    Dev["Developer"] -->|"vercel --prod, per the README"| VB
    Dev -->|"git push, if Git integration is connected"| GH["GitHub repo"] --> VB
    subgraph VB["Vercel build"]
        I1["npm install<br/>.npmrc + lockfile, Node 24.x"] --> I2["next build with Turbopack"]
        I2 --> O1["Static HTML, CSS and JS<br/>/, /about, /privacy, /404, /coingeckodatatable"]
        I2 --> O2["Function bundle<br/>/api/coingecko plus traced files"]
    end
    O1 --> CDN["Global CDN"]
    O2 --> FN["Vercel Functions<br/>default region iad1"]
```

### 13.2 What runs where

| Path | Served by | Cached? | Notes |
|---|---|---|---|
| `/`, `/about`, `/privacy`, `/404`, `/coingeckodatatable` | CDN | Yes, until the next deployment | Static HTML from the build |
| `/_next/static/*` | CDN | Long-lived | File names contain content hashes, so they never change in place |
| `/favicon.ico`, `/images/ai.jpg` | CDN | Yes | From `public/` |
| `/api/coingecko` | Vercel Function (Node.js 24.x) | **No** (no `Cache-Control`) | Runs on every request |

### 13.3 How the function actually lives (Fluid compute)

From Vercel's documentation, for projects using **Fluid compute**, which Vercel enables by default for new projects since **23 April 2025**:

- **Instances are reused, and one instance can serve several requests at the same time.** Module-level variables and `/tmp` are shared by those concurrent requests.
- **Unhandled errors and rejections are logged, in-flight requests are allowed to finish, and then the process stops.** (This is what defect 4 in 9.5 can trigger.)
- **`waitUntil`** lets work continue after the response has been sent.
- **Defaults:** 300-second maximum duration on Hobby and Pro, 2 GB of memory with 1 vCPU, a single region (`iad1`, Washington, D.C.) unless configured otherwise.
- **Limits:** response bodies up to **4.5 MB** (except streamed responses); 1,024 file descriptors shared across concurrent executions.

What that means for this code:
- A module-level in-memory cache (like `memo` in the hardened version) pays off, because a warm instance answers many requests.
- Concurrent requests share `/tmp`, so writes must be atomic (9.5, item 5).
- Each instance has its own cache; two visitors can see different data during an outage (9.6).

Whether *this* Vercel project uses Fluid compute depends on its creation date and settings, which are not in the zip.

### 13.4 Let the CDN absorb the polling

```mermaid
flowchart TB
    subgraph Now["Today: no Cache-Control"]
        N1["10 open tabs"] -->|"10 requests per minute"| N2["Function"]
        N2 -->|"20 upstream calls per minute<br/>(ping + markets each time)"| N3["CoinGecko keyless<br/>about 5 calls per minute"]
    end
    subgraph Better["With s-maxage=60 and stale-while-revalidate"]
        B1["10 open tabs"] -->|"10 requests per minute"| B2["Vercel CDN cache"]
        B2 -->|"about 1 request per minute<br/>per CDN region"| B3["Function"]
        B3 -->|"1 upstream call"| B4["CoinGecko"]
    end
```

- `s-maxage=60` lets **shared caches** (the CDN) serve the response for 60 seconds without calling the function; browsers ignore `s-maxage`.
- `stale-while-revalidate=300` lets the CDN keep serving the old copy for up to five more minutes **while it fetches a fresh one in the background**, so visitors never wait on CoinGecko.
- Error responses must not be cached; the hardened handler sends `no-store` with its 503.

> **Say it like this:** "With a shared-cache header, upstream load scales with time instead of with visitors: one CoinGecko call per minute per region, however many people are watching."

### 13.5 The rate-limit budget

| Setup | Function requests per minute | CoinGecko calls per minute | Against the keyless limit (about 5 per minute, shared by IP) |
|---|---|---|---|
| 1 open tab, current code | 1 | 2 | Within it |
| 3 open tabs, current code | 3 | 6 | **Over** |
| 10 open tabs, current code | 10 | 20 | **About 4× over** |
| 10 open tabs, hardened handler + CDN caching | 10 (mostly answered by the CDN) | About 1 per CDN region | Within it |

Manual "Refresh now" clicks add to the totals, and because CoinGecko pools keyless traffic by IP address, other traffic from the same egress IP counts too.

### 13.6 Observability

The function's only telemetry is four `console.log` messages, which appear in Vercel's runtime logs:

- `Loading from CoinGecko and saving to cache ...`
- `Loading from cache because of too many request error ...`
- `CoinGecko ping error: …` followed by `Loading from cache because unable to ping the server ...`

There are no metrics and no alerts. Because of defect 1 (9.5), **successful fallbacks are recorded as 429 or 503 responses**, so any dashboard of error rates would count good answers as failures.

---

## 14. Design decision ledger

Every significant decision in the project, what it buys, what it costs, and the alternative you can name if asked.

| # | Decision | Where | What it buys | What it costs | Alternative to mention |
|---|---|---|---|---|---|
| 1 | Next.js **Pages Router** | Whole app | File routing, API routes and static pre-rendering in one framework; a simple mental model | New Next features (Server Components, streaming) target the App Router | App Router with a server component that fetches and revalidates |
| 2 | JavaScript, not TypeScript | All source | Speed of writing | No compile-time check of the CoinGecko contract | `.ts` files with a typed `CoinGeckoMarket` interface |
| 3 | Static shell + client-side data | `index.js`, table | Instant HTML from the CDN; cheap hosting; live data | No prices in the initial HTML (SEO, no-JS users); a loading state on every visit | `getStaticProps` with `revalidate: 60` (ISR) to bake data into the HTML |
| 4 | Backend-for-frontend proxy | `api/coingecko` | No CORS issues; one origin; central error handling | A function invocation per poll | Direct browser calls (blocked by CORS) |
| 5 | Keyless CoinGecko API | API route | Zero setup, no secrets | About 5 calls per minute, shared by IP; CoinGecko says it is not for production | A free Demo key in a server-side environment variable |
| 6 | Ping before fetching | API route | Detects outages up front | Doubles upstream calls and still misses network errors | One call wrapped in `try/catch` |
| 7 | `/tmp` file cache | API route | Survives some failures within one instance | Per-instance, ephemeral, empty when cold, non-atomic | CDN caching + in-memory memo; a durable store (Redis-style KV) for a cross-instance last-known-good copy |
| 8 | 250 coins in one request | `MARKETS` constant | One call covers the whole dataset; enables client-side search and sort | Hundreds of KB per poll | Trim fields on the server; server-side paging |
| 9 | Client-side filter, sort and paging | Table | Instant interactions, zero network | Everything in memory: fine for 250 rows, not for 10,000 | Server-side query parameters; list virtualization |
| 10 | Plain `fetch` + `useEffect` polling | Table | No dependencies; explicit control | Races, no deduplication, no tab-visibility handling, an impure updater | SWR or TanStack Query |
| 11 | 60-second polling | `PULSE` | Simple; respects rate limits | Not real-time; keeps polling in hidden tabs | WebSocket or SSE from a streaming feed; visibility-aware polling |
| 12 | Countdown by counting ticks | Effect | Drives the visible countdown | Drifts when the browser throttles timers | Schedule against timestamps |
| 13 | Visible countdown ring | Table header | Shows the data is live and when it updates | Re-renders the table every second; spinner bug | A separate countdown component |
| 14 | Keep the table visible during refresh | Render branches | No flicker; stale-while-revalidate feel | — | — |
| 15 | Error panel **replaces** the table | Render branches | An unmistakable failure signal | Hides still-useful older data | A warning banner above the stale table |
| 16 | Normalize into row objects | `getMarkets` | UI decoupled from API names; smaller state | The full payload is still transferred | Trim on the server |
| 17 | Module-scope `Intl.NumberFormat` | Table file | Built once, not per render | Locale fixed to `en-US` | A memoized formatter per locale |
| 18 | Data-driven `COLUMNS` and `NAV_LINKS` | Table, home | DRY markup; one-line changes | A little indirection | — |
| 19 | `useMemo` for the filtered and sorted list | Table | No re-sorting every second | — | Memo plus isolating the countdown |
| 20 | Derive instead of store (`safePage` clamp) | Table | No synchronization bugs, no extra renders | — | An effect that syncs `page` (worse) |
| 21 | Component file inside `pages/` | `coingeckodatatable.js` | Easy import at the time | Publishes an accidental `/coingeckodatatable` route | A `components/` file |
| 22 | Strict Mode left off (framework default) | `next.config.js` | No double-invoked effects in development | Misses dev-time detection of impure updaters | `reactStrictMode: true` |
| 23 | Plain global CSS with design tokens | `globals.css` | Full control, no framework weight, consistent theme | Global namespace; no automatic dead-code removal | CSS Modules or Tailwind |
| 24 | Dark terminal look + monospace tabular numbers | `globals.css` | Easy number scanning; a distinct identity | No light mode; muted text fails contrast | Light-theme tokens; a lighter `--text-muted` |
| 25 | Google Fonts `<link>` in `_document` | `_document.js` | Three purposeful families; `preconnect`; `display=swap` | Third-party request (privacy); font swap flash | `next/font` self-hosting |
| 26 | Plain `<img>` for logo and icons | Home, table | No configuration, no image-optimization usage | No resizing; a 548 KB logo | `next/image` with `remotePatterns` |
| 27 | AdSense via `beforeInteractive` in `_document` | `_document.js` | Tag present in the raw HTML for site verification | `data-nscript` warning, lost `crossorigin`, early DOM interference | A plain `<script async>` tag; a client-only ad slot |
| 28 | Defensive `AdUnit` | `components/` | Ads can never break the page; idempotent | A redundant guard or two | — |
| 29 | Reserved ad space | `.ad-slot` CSS | No layout shift when the ad loads | 100 px of empty space when no ad fills | Collapse the slot when AdSense marks it unfilled |
| 30 | About and Privacy pages | `pages/` | Ad-network expectations, trust, disclaimers | Content drift (it describes columns that do not exist) | — |
| 31 | Site title in `next.config.js` `env` | `next.config.js` | One place to rename the site | A build-time constant dressed as an env var | A constants module |
| 32 | `legacy-peer-deps` | `.npmrc` | Unblocks the install | Hides that the lint stack cannot work | Upgrade to ESLint 9 and drop the flag |
| 33 | `overrides` for `postcss` and `@types/react` | `package.json` | Forces consistent, patched transitive versions | Must be revisited at each upgrade | — |
| 34 | `engines.node: 24.x` | `package.json` | Pins Vercel's runtime | Needs deliberate bumps | — |
| 35 | Vercel hosting | Deployment | Zero-config Next.js deploys; CDN + functions | Platform-specific behavior (`/tmp`, Fluid compute) | Any Node host or container |
| 36 | No automated tests | — | Speed on a solo project | The API's error paths were broken without anyone noticing | Unit tests for normalization and sorting; handler tests with a mocked `fetch` (Appendix A shows the method) |

---

## 15. Known issues and how to fix them

### 15.1 Prioritized list

| Priority | Issue | Evidence | Fix |
|---|---|---|---|
| High | The API serves fallback data with 429/503 statuses, and returns 500 on a cold cache, a network error or a non-JSON error body | 9.4 (S0–S5) | Hardened handler, 9.7 |
| High | No caching headers: a few open tabs exceed CoinGecko's keyless limit | 13.5 | `s-maxage` + `stale-while-revalidate` (in 9.7); a Demo API key |
| High | The client treats HTTP errors as data (empty table, junk rows) | 8.3 | 15.2 |
| Medium | Polling: a side effect inside a state updater, request races, tick counting | 8.4, lint error | 15.3 |
| Medium | Linting cannot run at all | 4.6 | ESLint 9 flat config (4.6) |
| Medium | Accidental `/coingeckodatatable` route | 2.3 | 15.4 |
| Medium | AdSense tag: `data-nscript` warning, `crossorigin` dropped, DOM changed before hydration | 5.2, 7.5 | Plain `<script async>` tag (5.2); client-only ad slot |
| Medium | About page describes columns and behavior that do not exist | 10.2 | Edit the copy |
| Low | Sticky header, off-center spinner, hamburger never becomes an "X" | 11.4 | 15.6 |
| Low | Internal links as plain `<a>`; `_new` without `rel` | 6.3 | 15.5 |
| Low | 548 KB favicon preloaded as a 30-pixel logo | 4.11 | A small PNG or SVG logo |
| Low | Muted text below WCAG AA contrast | 11.3 | 15.6 |
| Low | Micro-cap prices lose precision | 8.1 | 15.7 |
| Low | No `aria-sort`; "1 coins tracked"; no meta description on `/` | 8.9, 10.1 | Small edits |
| Low | Google Fonts loaded from Google at runtime | 5.2, 10.3 | `next/font` |
| Housekeeping | README clone URL; AdSense ID in two files; no `ads.txt`; `next-env.d.ts` committed; both `jsconfig.json` and `tsconfig.json`; odd `tsconfig` `include`; duplicate `.gitignore` lines; `my-3`, `.skeleton-row`, `--bg-base` | Various | Tidy up |

### 15.2 Treat non-OK responses as errors (client)

```js
const getMarkets = async () => {
  try {
    setLoading(true)
    const response = await fetch("/api/coingecko")
    if (!response.ok) {
      throw new Error(`Market data is unavailable right now (HTTP ${response.status}).`)
    }
    const result = await response.json()
    if (!Array.isArray(result)) {
      throw new Error("Received an unexpected response from the server.")
    }
    setCoins(result.map((coin, i) => ({
      id: coin.id ?? `${coin.symbol}-${i}`,
      icon: coin.image,
      symbol: (coin.symbol || "").toUpperCase(),
      name: coin.name,
      price: coin.current_price,
      high: coin.high_24h,
      low: coin.low_24h,
      changePct: coin.price_change_percentage_24h,
    })))
    setError(null)
  } catch (e) {
    console.error(e)
    setError(e)
  } finally {
    setLoading(false)
  }
}
```

The `response.ok` check means a plain-text 500 never reaches `response.json()`, so users see a readable message instead of a JSON parser error, and `Array.isArray` plus `result.map` replaces `Object.keys`, so an error object can never become a junk row.

### 15.3 Polling done right

**The library route (recommended).** SWR already implements what the hand-written loop is missing: request deduplication, no polling while the tab is hidden (its default), refresh when the visitor returns to the tab, and stale data kept on screen during revalidation. A sketch:

```jsx
// npm install swr
import useSWR from "swr"

async function fetchMarkets(url) {
  const res = await fetch(url)
  if (!res.ok) throw new Error(`Market data is unavailable right now (HTTP ${res.status}).`)
  const data = await res.json()
  if (!Array.isArray(data)) throw new Error("Received an unexpected response from the server.")
  return data.map(toRow) // today's normalization, extracted into a named function
}

export function useMarkets() {
  return useSWR("/api/coingecko", fetchMarkets, {
    refreshInterval: 60_000, // poll every minute (SWR skips this while the tab is hidden)
    revalidateOnFocus: true, // refresh when the visitor comes back to the tab
  })
}

// In the component:
// const { data: coins, error, isValidating, mutate } = useMarkets()
// isValidating drives the spinner, and mutate() is "Refresh now".
```

The countdown can then be derived from the time of the last successful response (SWR's `onSuccess` option can record it), shown by a tiny component of its own so the table does not re-render every second.

**If you must hand-roll it**, these are the rules to state:
1. Keep state updaters **pure**; trigger fetches from event handlers or effects, never from inside `setX(fn)`.
2. Schedule against a **timestamp** (`nextRefreshAt`), not a tick count.
3. **Abort** the previous request (`AbortController`) or ignore responses older than the latest one.
4. Pause while `document.visibilityState === "hidden"` and refresh on `visibilitychange`.
5. Check `response.ok` and the payload shape (15.2).
6. Keep the per-second countdown in its own component.

### 15.4 Move the table out of `pages/`

```bash
git mv pages/coingeckodatatable.js components/CoinGeckoDataTable.js
```

```js
// pages/index.js
import CoinGeckoDataTable from "../components/CoinGeckoDataTable"
```

Then delete `"pages/coingeckodatatable.js"` from the `include` list in `tsconfig.json`. The `/coingeckodatatable` route disappears from the next build.

### 15.5 Links

```jsx
import Link from "next/link"

{NAV_LINKS.map((link) =>
  link.href.startsWith("/") ? (
    <Link key={link.label} href={link.href} onClick={() => setNavOpen(false)}>
      {link.label}
    </Link>
  ) : (
    <a
      key={link.label}
      href={link.href}
      {...(link.href.startsWith("http") ? { target: "_blank", rel: "noopener noreferrer" } : {})}
      onClick={() => setNavOpen(false)}
    >
      {link.label}
    </a>
  )
)}
```

Do the same for the footer's Privacy link (`<Link href="/privacy">`) and point the brand link at `/`.

### 15.6 CSS fixes

```css
/* 1. Spinner: rotate around the circle's own center, and leave a gap so rotation is visible */
.countdown-ring.spinning circle.progress {
  transform-box: fill-box;
  transform-origin: center;
  stroke-dasharray: 60 28;  /* CSS beats the SVG presentation attribute */
}

/* 2. Sticky header: let the table scroll inside its panel so the header has something to stick to */
.table-scroll {
  max-height: 70vh;
  overflow: auto;
}

/* 3. Hamburger: turn the three bars into an X when the menu is open */
.nav-toggle[aria-expanded="true"] span { background: transparent; }
.nav-toggle[aria-expanded="true"] span::before { transform: translateY(6px) rotate(45deg); }
.nav-toggle[aria-expanded="true"] span::after { transform: translateY(-6px) rotate(-45deg); }

/* 4. Contrast: a lighter muted tone that passes 4.5:1 on every surface it sits on */
:root { --text-muted: #8590a8; }
```

Computed for item 4: `#8590a8` gives 5.43:1 on the panel, 4.95:1 on raised surfaces and 4.70:1 on a hovered row (the current `#6e7a94` gives 4.04, 3.68 and 3.49). Item 3 uses `aria-expanded` as the styling hook, so the icon and the accessibility state can never disagree.

### 15.7 Keep precision on tiny prices

```js
const priceFormatter = new Intl.NumberFormat("en-US", {
  style: "currency", currency: "USD", minimumFractionDigits: 2, maximumFractionDigits: 6,
})
const smallPriceFormatter = new Intl.NumberFormat("en-US", {
  style: "currency", currency: "USD", maximumSignificantDigits: 4,
})

const formatPrice = (value) => {
  if (value === null || value === undefined || Number.isNaN(value)) return "—"
  return value !== 0 && Math.abs(value) < 1
    ? smallPriceFormatter.format(value)
    : priceFormatter.format(value)
}
```

**Verified** in Node: `0.00002341` now renders as `$0.00002341` (previously `$0.000023`), while `0.3812`, `0.9999`, `0`, `1.0002` and `97123.45` render exactly as before.

### 15.8 Housekeeping

- Point the README's clone link at `github.com/nishaajislam/coingecko_api_client`.
- Keep the AdSense publisher ID in one shared constant; add `public/ads.txt`.
- Delete `jsconfig.json` (or move its alias into `tsconfig.json`); consider gitignoring `next-env.d.ts`.
- Remove duplicate `.gitignore` lines; narrow `.env*` to `.env*.local` if you ever commit an `.env.example`.
- Delete `.skeleton-row`, the `--bg-base` token (or use it in the navbar), and `my-3`.
- Move `eslint` and `eslint-config-next` to `devDependencies` during the ESLint 9 upgrade, then delete `.npmrc`.
- Add tests: normalization and sorting (including `null` values), pagination clamping, and the API handler's error paths with a mocked `fetch` (the approach in Appendix A).

---

## 16. Repository history and provenance

### 16.1 Commits

```mermaid
gitGraph
    commit id: "8f90692 first commit"
    commit id: "019a772 updated ownership"
    commit id: "b8030e8 updated images"
```

| Commit | Date | Message | What changed |
|---|---|---|---|
| `8f90692` | 2026-09-18 | first commit | 23 files: the entire working app (pages, component, CSS, configs, lockfile, images) with "iCS Discover" branding |
| `019a772` | 2026-09-19 | updated ownership | 15 lines across `next.config.js` (site title), `index.js` (nav links, brand, footer), `about.js` and `privacy.js`: "iCS Discover" became "Nishaaj", with links to your YouTube, GitHub and LinkedIn |
| `b8030e8` | 2026-09-19 | updated images | `favicon.ico` grew from 21 KB to 548 KB |

### 16.2 Timeline

```mermaid
timeline
    title Project timeline from file metadata and Git
    2026-09-01 : Dev server run with Next.js 16.3.2 on macOS : Folder linked to Vercel with the CLI
    2026-09-18 : Git repository created : First commit with the whole app
    2026-09-19 : Ownership rebrand commit : Favicon replaced
    2026-11-17 : Repository opened in GitKraken
    2026-11-30 : Zip created without binary assets or the lockfile
```

### 16.3 What this means for your interview

- The history begins with **one commit that already contains the complete, working app**, so it does not show how the app was built step by step. Expect questions like "walk me through how you built this" or "what was the hardest bug?". This guide gives you a line-level understanding plus real, reproduced bugs you can discuss credibly (the status-code overwrite, the ignored write callback, the sticky header, the spinner origin).
- The README states that the first version used jQuery DataTables and was later rebuilt in plain React with a custom UI. Be ready to discuss that migration: why drop jQuery (no direct DOM manipulation fighting React, smaller bundle, sorting and paging as derived state).
- A few identifiers still come from the earlier branding and are visible to anyone who clicks around: the Contact address `lalumastan@gmail.com` (home, About and Privacy), the README's clone URL and tutorial links, and the AdSense publisher ID. Make sure each one points where you intend.

---

## 17. Self-test questions

### 17.1 Numbers to remember

| Fact | Value |
|---|---|
| Refresh interval / timer tick | 60 s / 1 s |
| Coins per request | 250 (`per_page=250`, page 1) |
| Rows per page | 25 by default; 10, 25, 50, 100 |
| Upstream calls per refresh | 2 (ping + markets) |
| CoinGecko keyless limit | About 5 calls per minute, pooled by IP (Demo key: 100 per minute) |
| Vercel response-body limit | 4.5 MB (Next's `responseLimit` only warns, default 4 MB) |
| Vercel function defaults | 300 s maximum duration, 2 GB memory, region `iad1` |
| Versions | Next.js 16.3.2 (declared `^16.2.4`), React 19.2.4, Node 24.x, TypeScript 6.0.2, ESLint 8.57.1 |
| CSS | 760 px nav breakpoint, 1180 px container, 100 px reserved ad height |
| Countdown ring | r = 14, circumference ≈ 87.96 |
| Repository | 3 commits; 548 KB favicon (was 21 KB) |

### 17.2 Questions with model answers

Try answering aloud before opening each one.

**Architecture and Next.js**

<details><summary>1. Describe the architecture in under a minute.</summary>

A Next.js Pages Router app on Vercel. Pages are pre-rendered to static HTML and served from the CDN. After hydration, a client component polls `/api/coingecko` every 60 seconds; that route is a serverless backend-for-frontend that calls CoinGecko and falls back to a `/tmp` snapshot when CoinGecko errors or rate-limits. Search, sort and pagination run in the browser over 250 rows using derived, memoized state. Styling is plain CSS with design tokens.
</details>

<details><summary>2. The home page shows live prices. Why is it still a static page?</summary>

It exports no `getServerSideProps` or `getInitialProps`, so Next applies Automatic Static Optimization and pre-renders it at build time (the build marks it ○). The live data is fetched in the browser after hydration, so the HTML only contains the loading state.
</details>

<details><summary>3. What does a search-engine crawler see on the home page?</summary>

The navbar, the ad slot, the "Loading live market data" panel and the footer: no prices and no `<h1>` (it renders only after data arrives), and no meta description. Verified with JavaScript disabled. To put prices in the HTML you would fetch at build time with `getStaticProps` and `revalidate`, or render on the server.
</details>

<details><summary>4. What is the difference between <code>_app.js</code> and <code>_document.js</code>?</summary>

`_app` wraps every page and runs on the server and in the browser; it can use hooks and holds global CSS and shared `<Head>` defaults. `_document` runs only on the server, once per HTML response, and controls the `<html>`, `<head>` and `<body>` skeleton; it cannot use hooks or event handlers. That is why fonts and the AdSense loader live in `_document` and the viewport and default title live in `_app`.
</details>

<details><summary>5. Why can the table be opened at <code>/coingeckodatatable</code>?</summary>

In the Pages Router every file under `pages/` (except `_app`, `_document`, `_error` and `api/`) is a route. The component file lives in `pages/`, so Next publishes it; the build lists it as a static route. Moving it to `components/` removes the route.
</details>

<details><summary>6. How does About get its own title when <code>_app</code> already sets one?</summary>

`next/head` collects head tags from every `<Head>` in the tree and keeps the last tag for each unique key. About's `<Head>` renders after `_app`'s, so "About | Nishaaj" wins, and its meta description is added. Verified in the built HTML.
</details>

<details><summary>7. What does <code>process.env.title</code> become in the browser bundle?</summary>

A string literal. `env` values in `next.config.js` are inlined at build time into server and client code, so changing the title requires a rebuild, and nothing secret should ever go there.
</details>

<details><summary>8. Clicking About on the home page and clicking "Back to the dashboard" on About behave differently. Why?</summary>

The home page uses plain `<a href="/about">`, which triggers a full document request. About uses `next/link`, which performs a client-side transition with no new document. Verified by watching document requests in Chrome. The fix is `Link` for internal routes.
</details>

**React**

<details><summary>9. Why does the interval call <code>setCounter(c => ...)</code> instead of <code>setCounter(counter - 1)</code>?</summary>

The interval callback is created once, when `counter` was 60. Reading `counter` inside it would always see that stale 60 (a stale closure). The functional updater receives the current value from React on every tick.
</details>

<details><summary>10. What is wrong with calling <code>getMarkets()</code> inside that updater?</summary>

Updaters must be pure: React may call them during rendering, and Strict Mode calls them twice in development to expose side effects. A fetch inside one could fire twice. It also mixes timing logic with data loading. ESLint 9 flags the related synchronous `setState` in the effect. Fix: keep the updater pure and trigger fetches elsewhere, or use SWR's `refreshInterval`.
</details>

<details><summary>11. Why <code>useMemo</code>, and why is <code>counter</code> not in its dependency list?</summary>

The component re-renders every second for the countdown. Without memoization, 250 rows would be filtered and sorted every second for nothing. The memo depends only on what affects the list (`coins`, `search`, `sortKey`, `sortDir`); `counter` does not affect it.
</details>

<details><summary>12. Why <code>[...filtered].sort(...)</code> instead of <code>filtered.sort(...)</code>?</summary>

`Array.prototype.sort` mutates in place. With no search term, `filtered` *is* the `coins` state array, so sorting it directly would mutate React state behind React's back. Copy first, or use `toSorted()`.
</details>

<details><summary>13. Why is <code>safePage</code> computed instead of stored?</summary>

If a refresh or a search shrinks the list, the stored `page` might exceed the number of pages. Clamping during render (`Math.min(page, totalPages)`) fixes it with no effect and no extra render. Derive what you can; store only what you must.
</details>

<details><summary>14. Why does <code>AdUnit</code> use refs instead of state for its guards?</summary>

The flags must survive re-renders but must not cause them. A ref is a mutable container that persists across renders without triggering one, which is exactly what an idempotency flag needs.
</details>

<details><summary>15. What is hydration, and what does the hydration error in the developer log mean?</summary>

Hydration is React attaching state and event handlers to server-rendered HTML. The log shows the ad's container had `hidden` and an inline `display:none` in the DOM that React did not render, so something changed the DOM before hydration (an ad blocker or the early-loading AdSense script). React 19 does not repair attribute mismatches, so the container stayed hidden, the ad slot measured 0 px wide, and AdSense threw `No slot size for availableWidth=0`, which `AdUnit` caught.
</details>

<details><summary>16. Strict Mode is off. Why does it still matter for this code?</summary>

The Pages Router leaves Strict Mode off unless `reactStrictMode: true` is set (verified in Next's source). Turning it on, as the Next docs recommend, would double-invoke the impure updater in development (double fetches). `AdUnit` would cope, because its ref guard survives the simulated remount.
</details>

**Backend and platform**

<details><summary>17. Why proxy through an API route instead of calling CoinGecko from the browser?</summary>

CoinGecko does not send CORS headers and its docs say to route through your backend. The proxy also keeps one origin for the browser, centralizes error handling and caching, and is where an API key would live without being exposed to the client.
</details>

<details><summary>18. Walk through the API route's fallback logic and its main bug.</summary>

Ping CoinGecko; if the ping fails, read `/tmp/markets.json`; otherwise call `/coins/markets`; on 429 read the cache; on 200 save and return the data; on any other status return `{ message: error.detail }`. The main bug: the code sets `res.statusCode = 200` before falling back, but the final line `res.status(response.status)` overwrites it with the failed upstream status, so cached data goes out as 429 or 503. Verified.
</details>

<details><summary>19. Which failures does the fallback not cover?</summary>

Network errors (`fetch` throws), error pages that are not JSON (`response.json()` throws), and a cold instance with an empty `/tmp` (`readFile` throws ENOENT). All three produce a 500. Verified.
</details>

<details><summary>20. Why did "Error writing file" never appear, even when the write failed?</summary>

`fs.promises.writeFile` takes an options argument in third position, and Node treats a function there as "no options", so the callback is ignored. The promise is not awaited either, so a failed write surfaces as an unhandled rejection (verified: `unhandledRejection: EISDIR`). On Vercel's Fluid compute that stops the instance after in-flight requests finish.
</details>

<details><summary>21. Is the <code>/tmp</code> cache shared by all users?</summary>

Only by users served by the same function instance. `/tmp` is private to an instance and vanishes with it; new instances start empty. With Fluid compute, concurrent requests on one instance do share it, which is why writes should be atomic (write a temp file, then rename).
</details>

<details><summary>22. How would you stop hitting CoinGecko's rate limit?</summary>

Send `Cache-Control: public, s-maxage=60, stale-while-revalidate=300` so Vercel's CDN answers most polls; drop the redundant ping; keep an in-memory copy per warm instance; use a free Demo API key from a server-side environment variable; trim the payload. Upstream calls then scale with time rather than with visitors.
</details>

<details><summary>23. What do <code>s-maxage</code> and <code>stale-while-revalidate</code> do?</summary>

`s-maxage=60` lets shared caches (the CDN) reuse the response for 60 seconds; browsers ignore it. `stale-while-revalidate=300` lets the cache serve the expired copy for up to 300 more seconds while it fetches a fresh one in the background, so users never wait on the origin.
</details>

<details><summary>24. Does <code>responseLimit: '10mb'</code> let the route send 10 MB?</summary>

No. In Next it only moves the size above which a warning is logged (default 4 MB). Vercel caps function response bodies at 4.5 MB regardless. The real payload is a few hundred KB at most, so the setting does nothing useful; `bodyParser.sizeLimit` only applies to request bodies, which a GET does not have.
</details>

<details><summary>25. What is Fluid compute and how does it change your assumptions?</summary>

Vercel's default execution model for new projects since April 2025: instances are reused and can serve several requests concurrently, sharing memory and `/tmp`; unhandled errors are logged, current requests finish, then the process stops; `waitUntil` allows work after the response. So module-level caches pay off, shared files need atomic writes, and unhandled rejections are expensive.
</details>

**Tooling**

<details><summary>26. Why does <code>.npmrc</code> contain <code>legacy-peer-deps=true</code>?</summary>

`eslint-config-next@16.2.2` requires ESLint 9 or newer, but the project pins ESLint 8, so a normal install fails with `ERESOLVE`. The flag skips peer checks so the install succeeds, but it hides the fact that the two packages cannot work together.
</details>

<details><summary>27. Why does <code>npm run lint</code> fail, and how do you fix it?</summary>

Next 16 removed `next lint` (and `next build` no longer lints). Running ESLint directly also fails: ESLint 8 reads `.eslintrc.json`, but `eslint-config-next` 16 only exports flat config. Upgrade to ESLint 9, add `eslint.config.mjs` spreading `eslint-config-next/core-web-vitals`, change the script to `eslint .`, delete `.eslintrc.json` and `.npmrc`. A working setup reports 3 errors and 2 warnings.
</details>

<details><summary>28. Why is TypeScript installed in a JavaScript project?</summary>

`tsconfig.json` exists, so Next runs a type-check step during `next build` and editors use it for IntelliSense. With `allowJs` and no `checkJs`, JavaScript is not actually type-checked. Because `tsconfig.json` exists, Next ignores `jsconfig.json` entirely.
</details>

**UI and CSS**

<details><summary>29. How does the countdown ring work, and what is wrong with the refresh spinner?</summary>

The circle's dash length equals its circumference (2π × 14 ≈ 87.96); the dash offset grows from 0 to almost the full circumference as the counter falls, so the arc shrinks. During refresh, CSS rotates the circle, but SVG elements default to `transform-origin: 0 0` with `transform-box: view-box`, so it orbits the SVG's corner and gets clipped. Fix: `transform-box: fill-box; transform-origin: center`, plus a dash gap so rotation is visible.
</details>

<details><summary>30. Why does the sticky table header not stick?</summary>

`position: sticky` sticks inside the nearest scroll container. `.table-scroll { overflow-x: auto }` makes the wrapper one (the other axis computes to `auto` as well), and that wrapper never scrolls vertically, so there is nothing to stick to. Verified: the header was at -344 px after scrolling. Let the wrapper scroll vertically (`max-height` + `overflow: auto`).
</details>

<details><summary>31. Which accessibility decisions were made, and what is missing?</summary>

Present: `lang="en"`, landmarks, real buttons for sortable headers, an accessible hamburger (`aria-expanded`, `aria-controls`, `aria-label`), `:focus-visible` rings, reduced-motion support, empty `alt` on decorative icons, and gain/loss shown with glyphs as well as color. Missing: `aria-sort` on the sorted column, enough contrast for muted text (4.04:1), and an accessible spinner state.
</details>

**Trade-offs**

<details><summary>32. Traffic grows a thousandfold. What breaks first, and what do you change?</summary>

The CoinGecko rate limit breaks first, because every tab drives two upstream calls a minute. Add CDN caching on the API route, a paid or Demo key, a durable last-known-good copy (for example a key-value store refreshed on a schedule) instead of per-instance `/tmp`, and SWR on the client to deduplicate and pause hidden tabs. Consider ISR so the HTML itself carries recent prices.
</details>

<details><summary>33. Why polling instead of WebSockets?</summary>

The source is a REST API with tight rate limits, so there is nothing to stream from; a 60-second cadence matches what the free tier can sustain. Real-time updates would need a streaming data provider and a long-lived server connection, which short-lived serverless functions are not designed for.
</details>

<details><summary>34. What would you test first?</summary>

The API handler's error paths with a mocked `fetch` (that is where the real bugs were), then the normalization and sorting logic (including `null` values), then pagination clamping. Appendix A shows the mocking approach used for this guide.
</details>

<details><summary>35. Explain the app to a non-technical interviewer.</summary>

"It's a live price board for the 250 biggest cryptocurrencies. Every minute my server asks a public data provider for fresh prices and hands them to your browser, which lets you search, sort and page through them instantly. If the provider is busy, my server can reuse its last good copy so the page keeps working."
</details>

---

## Appendix A: Verification log

**Environment.** A Linux sandbox with Node.js 22 (production uses 24.x via `engines`). Next.js 16.3.2, React 19.2.4, TypeScript 6.0.2 and the type packages were installed fresh from npm at the lockfile's versions. Headless Chrome was driven with Playwright. ESLint 8.57.1 and 9.39.5 ran in separate folders.

**Method.**
1. The application files (`pages/`, `components/`, `styles/`, `next.config.js`, `tsconfig.json`, `jsconfig.json`) were copied into a clean project and built with `next build`. The generated HTML was inspected.
2. `next start` ran with a test double for `fetch` that intercepts only `api.coingecko.com` and replays scripted responses for 30 synthetic coins. Real CoinGecko was never contacted.
3. The UI was exercised in headless Chrome with every third-party host blocked.
4. `next lint`, ESLint 8 with `.eslintrc.json`, ESLint 9 with a flat config, and `npm install` without `.npmrc` were each run.
5. The hardened handler from 9.7 was built and run through the same harness.

**Browser tests**

| # | Test | Result |
|---|---|---|
| T1 | JavaScript disabled | Loading panel present; 0 table rows; 0 `<h1>` |
| T2 | First load | 1 request to `/api/coingecko`; 25 rows; "30 coins tracked"; "Showing 1–25 of 30"; first rows ADA, APT, AVAX, BCH, BNB |
| T2b | AdSense blocked | `window.adsbygoogle` is a plain `Array` of length 1; no exception |
| T3 | Sorting | Price ascending starts with PEPE, descending with BTC; a `null` change sorts next to 0.00% |
| T4 | Search | "bit" → 4 matches; "zzz" → empty state, "Showing 0–0 of 0", "of 1" |
| T5 | Page size 10 | "Showing 1–10 of 30" over 3 pages; last page "Showing 21–30 of 30" |
| T6 | Countdown | 58 s → 55 s in three seconds; dasharray 87.96; dashoffset 7.33 at 55 s |
| T7 | API answers 400 `{}` | No error panel; "0 coins tracked"; *No coins match ""* |
| T7b | API answers 401 `{"message":…}` | One junk row; "1 coins tracked" |
| T8 | API answers 500 plain text | Error panel showing the raw JSON-parse message; "Try again" recovers |
| T9 | Sticky header | Header top at -344 px after scrolling 700 px |
| T10 | 390 px viewport | Hamburger toggles `aria-expanded`; table 806 px wide inside a 348 px scroller |
| T11 | Spinner | Circle's box displaced from the SVG's box; `transform-origin: 0px 0px`, `transform-box: view-box` |
| T12 | Navigation | `next/link`: no document request; plain `<a>`: a document request |

**API scenarios:** S0–S8 in 9.4. **Hardened handler:** H1–H8 in 9.7. **Lint:** 4.6. **Build output and HTML:** 3.3 and 5.2.

**Not verified** (outside what the zip and a sandbox can show): the live Vercel deployment and its settings (Fluid compute, region, Git integration), real CoinGecko payloads and their exact size, AdSense behavior in production, other browsers (Safari, Firefox), and Node 24 specifically.

---

## Appendix B: References

- Next.js 16 upgrade guide (removal of `next lint`, separate `.next/dev` output): https://nextjs.org/docs/app/guides/upgrading/version-16
- Next.js `Script` component and loading strategies: https://nextjs.org/docs/app/api-reference/components/script
- Next.js API Routes (`responseLimit`, `bodyParser`): https://nextjs.org/docs/pages/building-your-application/routing/api-routes
- `next.config.js` options: [`env`](https://nextjs.org/docs/pages/api-reference/config/next-config-js/env), [`reactStrictMode`](https://nextjs.org/docs/pages/api-reference/config/next-config-js/reactStrictMode), [`allowedDevOrigins`](https://nextjs.org/docs/pages/api-reference/config/next-config-js/allowedDevOrigins)
- ESLint configuration for Next.js (flat config): https://nextjs.org/docs/app/api-reference/config/eslint
- CoinGecko keyless public API: https://docs.coingecko.com/docs/keyless-public-api
- CoinGecko error codes and rate limits: https://docs.coingecko.com/docs/common-errors-rate-limit
- Vercel Functions limits: https://vercel.com/docs/functions/limitations
- Vercel Fluid compute: https://vercel.com/docs/fluid-compute
- React hydration mismatches: https://react.dev/link/hydration-mismatch
- React, "You Might Not Need an Effect": https://react.dev/learn/you-might-not-need-an-effect

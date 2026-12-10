# MIT Course Lab

**An open, interactive, self-study companion to MIT OpenCourseWare — machine learning to deep learning, with everything running in your browser.**

MIT Course Lab is a full-featured learning platform (not a prototype) built around MIT's OCW curriculum. It bundles four courses, executable Python notebooks powered by Pyodide, twenty interactive SVG visualizations, an auto-graded quiz engine, a three-tab SQL lab, a math gym, and data projects — with progress persisted to a local database.

## What's inside

| | |
| --- | --- |
| **Courses** | 4 courses · **70 lessons** |
| **Quizzes** | **348 auto-graded questions** (every question graded in-app, results persisted) |
| **Expert track** | 15 deep-dive packs appended to core lessons (full proofs, by-hand numeric backprop, Adam bias-correction, ELBO, VAE/diffusion derivations) |
| **SQL lab** | **SQL Academy**: 16 step-by-step concept lessons (79 queries, all executed and verified against real SQLite) + a **66-question interview bank** organized by 13 topics and 3 difficulty levels |
| **Math gym** | 15 worked problems (PCA by hand, SVD by hand, regression with standard errors, …) |
| **Visualizations** | 20 interactive SVG visualizations (gradient descent, decision trees, ROC curves, bias–variance, ensembles, attention, CNN convolution, EM/GMM, …) |
| **Python** | Real in-browser Python via Pyodide — every code cell in every lesson is executable and editable |
| **Projects** | 3 data projects with step tracking |
| **Persistence** | Prisma + SQLite: lesson progress, quiz attempts, SQL attempts, notes, and a marks dashboard |

### The courses

| Course | Aligned with | Lessons |
| --- | --- | --- |
| **Mathematics for Machine Learning** | MIT [18.06](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/), [18.065](https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-science-and-machine-learning-spring-2018/), [18.05](https://ocw.mit.edu/courses/18-05-introduction-to-probability-and-statistics-spring-2022/), [18.02](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/) | 17 |
| **6.390 — Introduction to Machine Learning** | MIT [6.390](https://ocw.mit.edu/courses/6-390-introduction-to-machine-learning-fall-2023/) | 27 (incl. trees, ensembles, evaluation) |
| **6.7960 — Deep Learning** | MIT [6.7960](https://ocw.mit.edu/courses/6-7960-deep-learning-fall-2023/) | 14 |
| **15.773 — Hands-On Deep Learning** | MIT Sloan hands-on DL curriculum | 12 |

Every lesson is written for **two audiences at once**: newcomers get every concept built from zero (complete derivations, hand-computed numerical examples, from-scratch NumPy builds), and experts get concise review material plus deep-dive proofs.

### How the SQL lab is organized

1. **Learn the concepts** — 16 academy lessons in 4 tracks (Foundations → Aggregation & Joins → Analyst Toolkit → Interview Patterns & ML SQL), each step a runnable, editable query with a "what to notice" note.
2. **Interview problems** — 66 real interview-style problems (LeetCode-style nth-highest, gaps-and-islands, sessionization, retention, funnels, confusion matrix / precision / recall / F1 / AUC in SQL, threshold sweeps, two-proportion z-tests) as collapsible toggles with instant grading, filterable by topic and difficulty.
3. **Playground & schema** — a free SQL scratchpad plus a browser for the 12-table practice schema.

## Quick start

### GitHub Codespaces (recommended)

Click the green **Code → Codespaces → Create codespace** button on this repo. The devcontainer installs Bun, dependencies, and the database automatically, then:

```bash
bun run dev
```

### Run locally

Prerequisites: [Bun](https://bun.sh) (or Node 18+ with npm — swap `bun`/`bunx` for `npm`/`npx`).

```bash
bun install               # install dependencies
cp .env.example .env      # point Prisma at a local SQLite file
bun run db:generate       # generate the Prisma client
bun run db:push           # create the SQLite schema
bun run dev               # start the dev server on http://localhost:3000
```

Production build (self-hosted Node server):

```bash
bun run build
bun run start
```

### Scripts

| Command | What it does |
| --- | --- |
| `bun run dev` | Start the dev server on port 3000 |
| `bun run build` | Production build (`output: "standalone"`) |
| `bun run start` | Serve the standalone production build |
| `bun run lint` | ESLint |
| `bun run db:generate` | Generate the Prisma client |
| `bun run db:push` | Push `prisma/schema.prisma` to the SQLite file |
| `bun run db:migrate` | Create/apply a dev migration |
| `bun run db:reset` | Reset the database |

## Project structure

```
src/
  app/                    # Next.js App Router: layout, page, /api routes
    api/                  # progress · quiz · notes · stats · sql (Prisma persistence)
  components/
    views/                # home · course · lesson · notebook · math · sql · projects · progress
    viz/                  # 20 interactive SVG visualizations
    python/               # Pyodide provider, code cells, CodeMirror editor
    course/               # quiz runner
    ui/                   # shadcn/ui + Radix component library
  hooks/                  # use-toast, use-mobile
  lib/
    courses/              # ALL course content: 4 courses, 70 lessons, deep dives,
                          # SQL Academy, interview bank, math gym
    db.ts                 # Prisma client singleton
    learner.ts            # learner bootstrap
    python-runtime.ts     # Pyodide integration
    router.ts             # hash-router
    types.ts              # shared content types
prisma/schema.prisma     # learner, progress, quiz attempts, notes, SQL attempts
scripts/                 # content generation + verification (see below)
.devcontainer/           # Codespaces config (Bun, env, DB bootstrap)
.github/workflows/ci.yml  # install → prisma → build
```

## Content is verified, not just written

The `scripts/` directory contains the toolchain used to build and check the course content:

- `sqlbank_data1.py` / `sqlbank_data2.py` — the 8-table practice schema with hand-designed seed data (login streaks, funnel drop-offs, A/B arms, confusion-matrix-clean model scores).
- `build_sqlbank2.py` — runs **every** SQL solution against real SQLite, captures verified result sets, and generates the question bank. All 66 interview questions + 79 academy queries pass against the actual data.
- `verify_sqlacademy.py`, `verify_c6390g_math.py`, `verify_c6390g_code.py` — regression checks: every lesson query executes, and every by-hand number in the derivations (entropy gains, bootstrap tables, ROC/AUC, backprop gradients) is recomputed programmatically.

## Tech stack

Open-source UI technologies throughout: [Next.js 16](https://nextjs.org) (App Router, Turbopack) · [React 19](https://react.dev) · [Tailwind CSS v4](https://tailwindcss.com) · [shadcn/ui](https://ui.shadcn.com) + [Radix UI](https://www.radix-ui.com) · [Pyodide](https://pyodide.org) (CPython in WebAssembly) · [sql.js](https://sql.js.org) (SQLite in WebAssembly) · [CodeMirror 6](https://codemirror.net) · [KaTeX](https://katex.org) · [Prisma 6](https://www.prisma.io) · [Recharts](https://recharts.org).

## Deployment

- **Self-hosted / Docker / VPS** — best fit. The production build is a `standalone` Node server: `bun run build && bun run start` (default port 3000).
- **Codespaces** — the included devcontainer gives you a full dev environment in one click.
- **Vercel** — works for the UI, but SQLite lives on the filesystem: use a persistent volume or swap the Prisma datasource to a hosted database.
- **GitHub Pages** — *not* suitable: this is a server-rendered app with API routes and a database, not a static site.

## Attribution & license

- Course structure and topics follow MIT OpenCourseWare — [6.390](https://ocw.mit.edu/courses/6-390-introduction-to-machine-learning-fall-2023/), [6.7960](https://ocw.mit.edu/courses/6-7960-deep-learning-fall-2023/), [18.06](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/), [18.065](https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-science-and-machine-learning-spring-2018/), [18.05](https://ocw.mit.edu/courses/18-05-introduction-to-probability-and-statistics-spring-2022/). MIT OCW materials are licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/); this project is an independent study companion and is not affiliated with or endorsed by MIT.
- All lesson text, examples, derivations, questions, and code in this repository were written for this project.

Code is released under the [MIT License](LICENSE).

> Note: `bun.lock` is intentionally not committed to keep the initial push lean — `bun install` resolves dependencies from `package.json`.

# dbadmin

An admin panel UI starter built with React 19 and TypeScript. It sets up the layout, routing, state and error handling, so you can start with your own screens.

## What is included

- Collapsible sidebar layout with team switcher and user menu
- Sign-in and forgot-password screens, with Zod validation on sign-in
- Error pages for 401, 403, 404, 500 and 503
- Type-safe, file-based routes with automatic code splitting
- Shared handling for API errors, with toasts and redirects
- Redux Toolkit store with an auth slice

## Tech stack

React 19, TypeScript, Vite, TanStack Router, TanStack Query, Redux Toolkit, React Hook Form, Zod, Tailwind CSS v4 and shadcn/ui.

## Run locally

Requires Node.js 20.19+ or 22.12+.

```bash
git clone https://github.com/itsumeshp/dbadmin.git
cd dbadmin
npm install
npm run dev
```

Vite prints the local URL when it starts.

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Type check and build |
| `npm run preview` | Preview the build |
| `npm run lint` | Run ESLint |

## Project structure

```text
src/
  app/          Redux store and typed hooks
  components/   Layout and UI components
  features/     Auth, dashboard and error screens
  routes/       File-based routes
  utils/        Error helpers
```

## Current limits

This is a UI starter, not a finished product:

- The sign-in form is not connected to a backend.
- Routes under `_authenticated` do not check for a login yet. Add a guard before using real data.
- The dashboard is a placeholder and the sidebar uses sample data.

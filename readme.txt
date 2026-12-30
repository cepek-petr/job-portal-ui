Job Portal UI
=============

A single-page job portal built with React 19, Vite 7, Tailwind CSS 4 and
React Router 7. There is no backend: data comes from mock data and is kept
in localStorage.


Getting started
---------------

  npm install
  npm run dev


Commands
--------

  npm run dev       Start the Vite dev server
  npm run build     Create a production build
  npm run lint      Run ESLint
  npm run preview   Preview the production build


Project layout
--------------

  public/           Static assets
  src/components/   Reusable UI components
  src/context/      Auth, job and theme state
  src/contexts/     Data-fetching contexts (jobs, companies)
  src/data/         Mock data
  src/pages/        Route-level pages
  src/services/     Simulated API services
  src/utils/        Shared utilities

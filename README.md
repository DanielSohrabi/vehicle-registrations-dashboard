# Vehicle Registrations Dashboard

An interactive data visualization web application built with **React**, **Vite**, and **i18next** for exploring new vehicle registration trends across time and categories, complete with **English (`en`)** and **French (`fr`)** localization.

## Key Features

- **Interactive Data Visualizations:** Explore vehicle registration data through dynamic bar and line charts (`BarGraph.jsx`, `LineGraph.jsx`) powered by structured dataset records (`newVehicleRegistrations.json`).
- **Bilingual Support (EN / FR):** Switch seamlessly between English and French UI copy via `i18next` and locale translation files (`public/locales/en/translation.json`, `public/locales/fr/translation.json`).
- **Multi-View Navigation:** Navigate cleanly across the home overview, introduction, charts, and navigation bar components (`Home.jsx`, `Introduction.jsx`, `NavigationBar.jsx`).

## Tech Stack

- **Frontend:** React, Vite, HTML/CSS
- **Internationalization:** `i18next` (`en` & `fr` locale resources)
- **Tooling:** ESLint (`eslint.config.js`), npm

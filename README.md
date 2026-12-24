# Datheon Full Stack Web Development Internship

Four web projects built by **Alicia** during the Datheon Full Stack Web Development Internship (Batch 01).

| # | Project | Live demo |
|---|---------|-----------|
| 1 | [Developer Portfolio](#1-developer-portfolio) | [Visit](https://alicia-virreira-portfolio.vercel.app/) |
| 2 | [TaskSprout](#2-tasksprout) | [Visit](https://tasksprout-xi.vercel.app/) |
| 3 | [Nimbus](#3-nimbus) | [Visit](https://nimbus-weather-app-rho.vercel.app/) |
| 4 | [Glacier](#4-glacier) | [Visit](https://glacier-store-lime.vercel.app/) |

---

## 1. Developer Portfolio

![Developer Portfolio](./screenshots/portfolio.png)

🔗 **[Live demo](https://alicia-virreira-portfolio.vercel.app/)**

A responsive personal website that presents my profile, skills and projects.

📁 [`01-personal-developer-portfolio`](./01-personal-developer-portfolio)

## 2. TaskSprout

![TaskSprout](./screenshots/tasksprout.png)

🔗 **[Live demo](https://tasksprout-xi.vercel.app/)**

A task manager where every task grows as a plant in your garden.

- Create, edit, complete and delete tasks, with categories, due dates and notes
- Search and All / Active / Completed filters
- Overdue tasks show wilted plants and move to the top
- Data saved in the browser with localStorage
- Sounds, animations and a lofi music player

📁 [`02-task-manager-productivity-tracker`](./02-task-manager-productivity-tracker)

## 3. Nimbus

![Nimbus](./screenshots/nimbus.png)

🔗 **[Live demo](https://nimbus-weather-app-rho.vercel.app/)**

A real-time weather app powered by the OpenWeatherMap API.

- City search with suggestions and recent searches
- Current conditions, next 24 hours and 5-day forecast
- Time-travel slider and daily advice
- Backgrounds that change with the weather and time of day
- Loading states and error handling

📁 [`03-weather-climate-telemetry-app`](./03-weather-climate-telemetry-app)

## 4. Glacier

![Glacier](./screenshots/glacier.png)

🔗 **[Live demo](https://glacier-store-lime.vercel.app/)**

An e-commerce catalog with products from FakeStoreAPI.

- Search and category filters
- Slide-out cart with quantity controls, taxes and shipping
- Cart saved between visits
- Simulated checkout

📁 [`04-ecommerce-product-catalog-cart`](./04-ecommerce-product-catalog-cart)

---

## Run a project locally

```bash
cd PROJECT_FOLDER   # the subfolder that contains package.json
npm install
npm run dev
```

Nimbus also needs your own OpenWeatherMap API key in a `.env` file.

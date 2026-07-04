# WeekKitchen

[ภาษาไทย](README.th.md)

WeekKitchen is a mobile-first weekly meal-planning prototype for Thai household cooking. Plan lunch and dinner for the week, choose dishes from a sample catalog, and the app combines every ingredient into one grouped shopping list with estimated cost.

> Internal idea key: Weekly Menu. The shipped product name is WeekKitchen.

## What Works

- Home summary for the seeded week, including planned meals, estimated budget, today's menu, repeat warning, and LINE connection card.
- Weekly menu calendar with lunch and dinner slots.
- Dish selection screen with category filters, search, cost labels, cooking time, and already-used tags.
- Random fill action that fills empty slots from the sample dish catalog.
- Shopping list aggregation by ingredient group, with quantities, estimated cost, source dish count, check-off state, and progress.
- Household size prop that scales ingredient quantities and budget from the default four-person baseline.
- Plan mode prop for both lunch and dinner or dinner only.
- Thai and English UI toggle saved to `localStorage`.
- Mock LINE connection flow with timeout error state and retry path.
- Mock export action that shows a toast, without creating a downloadable file.
- Main visual direction plus an Ember alternate direction.

## Data Model

The app uses a built-in sample dish catalog, ingredient list, market-price estimates, and seeded weekly plan. Planning state, language, and checked shopping items are saved in `localStorage` under `wk_state`.

## Screenshots

![WeekKitchen design overview](screenshots/week-kitchen-design-overview.png)

| Home | Shopping list | Directions |
| --- | --- | --- |
| ![WeekKitchen home](screenshots/week-kitchen-home.png) | ![WeekKitchen shopping list](screenshots/week-kitchen-shopping.png) | ![WeekKitchen design directions](screenshots/week-kitchen-design-directions.png) |

## Files

- `WeekKitchen.dc.html` contains the working prototype.
- `WeekKitchen Ember.dc.html` contains an alternate visual direction with the same core app flow.
- `WeekKitchen Overview.dc.html` shows the multi-screen overview.
- `WeekKitchen Directions.dc.html` compares the design directions.
- `support.js` is the Design Component runtime.
- `screenshots/` contains app-prefixed screenshots for documentation.

## Run Locally

Open `WeekKitchen.dc.html` in a modern browser. No build step is required.

## Handoff Notes

- Replace the sample dish catalog and prices with a real recipe and market-data source if production accuracy is required.
- Replace the mock LINE flow with a real LINE Messaging API connection.
- Replace the export toast with a real share, copy, or downloadable shopping-list output.
- Add a manifest and service worker if packaging as an installable PWA.

## Limitations

- Dishes, ingredients, prices, and the seeded week are sample data.
- Budget is an estimate, not live pricing.
- LINE connection is a simulated timeout flow.
- Export is a toast-only mock.

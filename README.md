# BayBoard — Workshop Planner

A small React and TypeScript portfolio app for organizing workshop work orders. The demo focuses on a practical frontend workflow: create an order, search and filter the list, update job status, and review simple daily and monthly summaries.

## Features

- Responsive workshop overview with daily order, job status and estimate summaries
- Create work orders with customer, vehicle, service, date and estimate
- Search by order number, customer, vehicle or service
- Filter by work order status
- Change the status of an order or remove it
- Persist demo data in browser `localStorage`
- Typed React components and strict TypeScript configuration

## Tech stack

React, TypeScript, Vite, CSS, browser `localStorage`.

## Run locally

Requirements: Node.js 20+ and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. Create a production build with `npm run build`.

## Project scope

BayBoard is intentionally a small frontend project. It uses fictional sample work orders and stores changes in the current browser only. It has no backend, login, or shared database.

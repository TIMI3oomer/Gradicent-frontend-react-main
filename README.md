# 📒 Binder — Gradicent Frontend

![React](https://img.shields.io/badge/React_18-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?logo=reactquery&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

A modern frontend application built for **Gradicent** as part of a real-world production product. The project was initially developed using **JavaScript** and was later refactored to **React** with **TypeScript** to improve maintainability, scalability, and developer experience.

> **Note:** This repository contains only the frontend implementation. The backend was developed separately and is not included.

---

## About

Binder is a production-ready web application that communicates with an existing backend through REST APIs. During development, the frontend was migrated from vanilla JavaScript to React with TypeScript, resulting in a cleaner architecture, improved type safety, and a more maintainable codebase.

---

## Features

* Responsive and modern user interface
* Built with React and TypeScript
* REST API integration with reusable data utilities
* Business and medical dashboard experiences
* Authentication-aware routes and protected pages
* Charting, tables, forms, modals, and notifications
* Theme and layout support for multiple app areas
* Component-based and scalable project structure

---

## Tech Stack

| Area | Tools |
|------|-------|
| UI | React 18, TypeScript, Vite, Framer Motion, Lucide / Phosphor icons |
| Data | TanStack Query, TanStack Virtual, Axios (REST APIs) |
| State | Zustand, React Context |
| Forms | React Hook Form + Zod validation |
| Charts & dates | Recharts, date-fns, React Day Picker |
| Deploy | Vercel |

---

## My Contributions

As the Frontend Developer, I was responsible for:

* Developing and maintaining frontend features
* Refactoring the application from JavaScript to React
* Migrating the codebase to TypeScript
* Integrating frontend components with backend APIs
* Improving code organization and maintainability
* Fixing bugs and enhancing the user experience

---

## Project Structure

```text
src/
├── assets/
├── components/
│   ├── business/
│   ├── medical/
│   └── shared/
├── context/
├── data/
├── hooks/
├── layouts/
│   ├── BusinessLayout/
│   ├── MedicalLayout/
│   └── PublicLayout/
├── lib/
├── pages/
│   ├── business/
│   ├── medical/
│   ├── public/
│   └── shared/
├── styles/
├── types/
├── App.tsx
├── main.tsx
└── index.css
```

---

## Installation

```bash
git clone https://github.com/TIMI3oomer/Gradicent-frontend-react-main.git

cd Gradicent-frontend-react-main

npm install

npm run dev
```

---

## Build

```bash
npm run build
```

---

## License

This repository is shared for portfolio purposes only. All rights to the original product belong to **Gradicent**.

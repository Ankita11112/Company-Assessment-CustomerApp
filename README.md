# Customer Management App

> A full-stack CRUD app for managing customers and their memberships.

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB&style=for-the-badge) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white&style=for-the-badge) ![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?logo=redux&logoColor=white&style=for-the-badge) ![Material UI](https://img.shields.io/badge/Material_UI-007FFF?logo=mui&logoColor=white&style=for-the-badge) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?logo=tailwindcss&logoColor=38BDF8&style=for-the-badge) ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white&style=for-the-badge) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white&style=for-the-badge) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white&style=for-the-badge)

## Overview

A customer management application built as a company assessment. The React frontend lists customers in a table and lets you add, edit and delete them through a validated form. The Express API stores customers in MongoDB and links each one to a membership plan.

## Features

- Create, read, update and delete customers
- Customer form and data table built with Material UI
- Global state and async requests with Redux Toolkit
- Membership plans (Gold, Diamond) stored as a separate collection and referenced by customers
- Request validation and central error handling on the server

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React, Vite, Redux Toolkit, Material UI, Tailwind CSS, Axios |
| Backend | Node.js, Express |
| Database | MongoDB with Mongoose |

## Getting started

```bash
git clone https://github.com/Ankita11112/Company-Assessment-CustomerApp.git
cd Company-Assessment-CustomerApp
```

**Backend**

```bash
cd Backend
npm install
```

Create `Backend/.env`:

```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
```

```bash
npm run dev
```

**Frontend**

```bash
cd frontend
npm install
npm run dev
```

## API reference

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/getcustomers` | List customers |
| `POST` | `/createcustomer` | Create a customer |
| `PUT` | `/updatecustomer/:id` | Update a customer |
| `DELETE` | `/deletecustomer/:id` | Delete a customer |
| `GET` | `/getmemberships` | List membership plans |
| `POST` | `/createmembership` | Create a membership plan |

## Project structure

```text
Backend/
  controllers/   Customer and membership logic
  models/        Mongoose schemas
  routes/        API routes
  validators/    Request validation
frontend/
  src/components/   CustomerForm, CustomerTable
  src/features/     Redux slice
  src/pages/        Customers page
  src/services/     Axios API client
```

## Notes

- Endpoint paths are shown relative to the route prefix set in `Backend/server.js`.

## Author

**Ankita** · MERN Stack Developer  
[GitHub](https://github.com/Ankita11112) · [LinkedIn](https://www.linkedin.com/in/ankita-5a405a218/)

If you found this project useful, consider giving it a star.

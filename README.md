# SydSystem

**Free, open-source invoicing for small businesses in Costa Rica — built with pulperías in mind.**

Pulperías, the neighborhood corner stores found all over Costa Rica, usually have two options for invoicing: pay a monthly fee for a commercial tool, or keep things on paper and spreadsheets. SydSystem is a free, self-hostable alternative: a web app where a small business can manage its clients, products and invoices, and generate PDF invoices, without a subscription.

> **Status:** early stage, actively developed. Feedback and contributions are welcome.

## Features

- **Invoices:** create, edit, delete and mark invoices as paid; export them to PDF.
- **Clients and products:** catalogs with search, reused when creating invoices.
- **Dashboard:** overview of invoices and sales with charts.
- **Multi-company:** several businesses can share one deployment; each company only sees its own data.
- **Roles:** company admins manage their users; a superadmin can see and manage all registered companies.
- **Local defaults:** Costa Rican colones (CRC) and 13% VAT (IVA) out of the box. The interface is in Spanish.

## Tech stack

| Layer    | Technology |
|----------|------------|
| Frontend | React 19, Vite, React Router, TanStack Query, Ant Design, Tailwind CSS, React Hook Form + Zod, Recharts, jsPDF |
| Backend  | Node.js, Express, Mongoose |
| Database | MongoDB (e.g. MongoDB Atlas) |
| Auth     | JWT + bcrypt |

## Project structure

```
SydSystem/
├── src/                  # React frontend
│   ├── components/       # UI components (invoices, clients, products, users, admin)
│   ├── context/          # Auth and company configuration contexts
│   ├── hooks/            # Custom hooks (API, toasts, local storage)
│   ├── services/api.js   # HTTP client for the backend
│   └── utils/            # PDF generation, currency formatting, invoice helpers
└── server/               # Express API
    ├── src/
    │   ├── config/       # Database connection
    │   ├── middleware/   # JWT authentication
    │   ├── models/       # Company, User, Client, Product, Invoice
    │   └── routes/       # /api/auth, /api/invoices, /api/clients, /api/products, /api/admin
    └── make-superadmin.js
```

## Getting started

### Requirements

- Node.js 20 or newer
- A MongoDB database (local or MongoDB Atlas)

### 1. Backend

```bash
cd server
npm install
cp .env.example .env   # then fill in MONGODB_URI and JWT_SECRET
npm run dev            # http://localhost:3000
```

Check that it is running at `http://localhost:3000/api/health`.

### 2. Frontend

From the project root:

```bash
npm install
npm run dev            # http://localhost:5173
```

By default the frontend calls `http://localhost:3000/api`. To point it to another backend, create a `.env.local` file in the root:

```
VITE_API_URL=https://your-backend.example.com/api
```

### 3. First use

1. Open the app and register your company. The first user becomes its admin.
2. Optional: to manage every company in the deployment, promote a user to superadmin:

   ```bash
   cd server
   node make-superadmin.js
   ```

   Note: this script promotes the **first user** in the database.

## Deployment

The frontend includes a `vercel.json` with SPA rewrites, so it can be deployed to Vercel as is (set `VITE_API_URL` in the project's environment variables). The backend can run on any Node.js host.

## Roadmap

- [ ] Automated tests for the API and the main components
- [ ] Contributor guide
- [ ] Inventory tracking
- [ ] Sales reports for store owners
- [ ] Support for Costa Rica's electronic invoicing (Hacienda)

## Contributing

Issues and pull requests are welcome. For larger changes, please open an issue first to discuss what you would like to change.

## License

[MIT](LICENSE) © 2026 Daniel Fonseca Kilby

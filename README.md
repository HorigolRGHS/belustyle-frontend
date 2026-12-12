# BeluStyle - E-Commerce Fashion Frontend

<p align="center">
  <strong>A responsive fashion e-commerce storefront and management dashboard for the BeluStyle retail platform, built with React 18 and Create React App.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18.3.1-61DAFB?style=flat-square&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Create%20React%20App-5.0.1-09D3AC?style=flat-square&logo=create-react-app" alt="Create React App" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-3.4.13-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Material%20UI-6.1.4-007FFF?style=flat-square&logo=mui&logoColor=white" alt="Material UI" />
  <img src="https://img.shields.io/badge/React%20Router-6.26.2-CA4245?style=flat-square&logo=react-router&logoColor=white" alt="React Router" />
  <img src="https://img.shields.io/badge/Axios-1.7.7-5A29E4?style=flat-square&logo=axios&logoColor=white" alt="Axios" />
</p>

---

## Features

- **Customer Storefront**
  - Browse the home page, product catalog, categories, brands, and product details.
  - Search and filter products, view variant-specific information, and manage a shopping cart.
  - Apply discount codes and place orders through checkout.
- **Authentication**
  - Customer registration with email confirmation.
  - Email/password login and Google OAuth2 login.
  - Forgot-password and password-reset flows.
  - JWT-backed sessions with role-aware route protection.
- **Customer Account**
  - Update profile and account image.
  - Change password and manage account settings.
  - View order history, order details, and available discounts.
- **Checkout & Payments**
  - Address and province/district/ward selection.
  - Cash on delivery, PayOS, VNPay, and bank-transfer checkout options.
  - Dedicated success, failure, and bank-transfer confirmation screens.
- **Staff & Admin Dashboard**
  - Manage products, variants, categories, brands, sales, discounts, notifications, accounts, and stock.
  - Track stock transactions and warehouse records.
  - View and update customer orders.
  - Display brand distribution and revenue/best-selling product charts.
- **UI & Experience**
  - Responsive layouts built with Tailwind CSS and Material UI.
  - Toast notifications, loading states, animated illustrations, and React Query/Axios integrations.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Framework** | React 18, Create React App 5 |
| **Routing** | React Router 6 |
| **UI Styling** | Tailwind CSS, Material UI, Emotion, SCSS |
| **Authentication** | react-auth-kit, JWT, Google OAuth2 |
| **Data Fetching** | Axios, React Query |
| **Forms & Validation** | Formik, React Hook Form, Yup |
| **Cart & Notifications** | react-use-cart, React Toastify |
| **Charts & Animation** | amCharts 4, MUI X Charts, Lottie React |

---

## Application Areas

| Area | Routes | Key Capabilities |
| --- | --- | --- |
| **Storefront** | `/`, `/shop`, `/shop/product/:id`, `/about` | Home collection, catalog browsing, product details |
| **Authentication** | `/login`, `/register`, `/forgotPassword`, `/reset-password` | Login, registration, Google SSO, OTP/password recovery |
| **Customer Account** | `/user/information`, `/user/changePassword`, `/user/orders`, `/user/discounts` | Profile, security, order history, discounts |
| **Cart & Checkout** | `/checkout`, `/orders/success`, `/orders/error`, `/orders/bankTransfer` | Cart checkout, payment, order result screens |
| **Admin/Staff Dashboard** | `/Dashboard/*` | Catalog, inventory, users, sales, discounts, notifications, orders |

Staff and admin routes are protected under `/Dashboard` and require an `ADMIN` or `STAFF` JWT role. Customer routes require an authenticated `CUSTOMER` role.

---

## Project Structure

```text
belustyle-frontend/
├── public/                 # Public HTML and static assets
├── src/
│   ├── assets/             # Images, logos, and Lottie animations
│   ├── components/
│   │   ├── buttons/        # Shared action buttons
│   │   ├── chart/          # Dashboard chart components
│   │   ├── drawer/         # Dashboard drawers
│   │   ├── filters/        # Product filtering controls
│   │   ├── forms/          # Authentication forms
│   │   ├── inputs/         # Reusable form inputs
│   │   ├── navbars/        # Storefront navigation
│   │   └── sidebars/       # Dashboard navigation
│   ├── core/
│   │   ├── api.js          # Shared Axios client
│   │   └── hooks.js        # Shared React hooks
│   ├── layouts/            # Storefront and dashboard layouts
│   ├── pages/
│   │   ├── CartAndPay/     # Cart and checkout pages
│   │   ├── Dashboard/      # Staff and admin management pages
│   │   ├── Home/           # Home, shop, about, and product detail
│   │   ├── Order/          # Order history and payment result pages
│   │   └── User/           # Customer account pages
│   ├── routes/             # Route configuration and role guards
│   ├── service/            # Authentication, product, order, and location APIs
│   ├── App.jsx             # Application shell
│   └── index.jsx           # React, auth, router, and cart providers
├── package.json
└── tailwind.config.js
```

---

## Quick Start

### Prerequisites

- **Node.js**: 18 or newer is recommended
- **npm**: Included with Node.js
- **Backend API**: BeluStyle Spring Boot API running on `http://localhost:8080`

### 1. Install dependencies

```bash
npm install
```

### 2. Start the backend

Start the BeluStyle backend API on port `8080`. The frontend uses `http://localhost:8080` for REST requests and also configures the Create React App development proxy to the same address.

### 3. Configure the application

The shared API base URL is defined in `src/core/api.js`:

```js
baseURL: "http://localhost:8080"
```

For deployments or a backend running on another host, update this value.

Google OAuth and image-upload integrations are currently initialized in the source. Before deploying, replace the development integration values with your own Google OAuth client ID and image-hosting configuration.

### 4. Run the frontend

```bash
npm start
```

Open `http://localhost:3000`.

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the Create React App development server |
| `npm run build` | Create an optimized production build in `build/` |
| `npm test` | Launch the interactive test runner |

---

## API Integration

The frontend communicates with the backend through the shared Axios client in `src/core/api.js`. Most authenticated calls use a Bearer token from `react-auth-kit`.

Main integration groups include:

- `/api/auth` - login, registration, Google callback, OTP, and password reset
- `/api/products`, `/api/categories`, `/api/brands` - storefront catalog
- `/api/orders` - checkout, customer orders, and order callbacks
- `/api/account/me` - current customer profile
- `/api/discounts` - customer and administrative discount operations
- `/api/notifications` - notifications
- `/api/statistics` - dashboard chart data
- `/api/stocks`, `/api/stock-transactions` - inventory and stock history

---

## Build for Production

```bash
npm run build
```

The optimized static application will be generated in `build/`. Deploy this directory to a static host and configure SPA routing so unmatched routes fall back to `index.html`.

The backend origin must allow the deployed frontend origin through CORS, and the API base URL must match the deployed backend address.

---

## License

This project is developed for the BeluStyle fashion retail platform by The EMC Team. All rights reserved.

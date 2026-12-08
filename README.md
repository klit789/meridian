
<div align="center">

# MERIDIAN

### Find your direction.

A global marketplace built for discovery, connection, and opportunity.

**Discover · Buy · Sell · Connect**

[Overview](#-overview) · [Features](#-core-features) · [Technology](#-technology-stack) · [Installation](#-getting-started)

</div>

---

## 🌐 Overview

**Meridian** is an international multi-category marketplace designed to bring buyers and sellers together in one unified platform.

From electronics and fashion to vehicles, furniture, collectibles, and everyday essentials, Meridian gives users a place to discover products and explore opportunities worldwide.

The platform focuses on a clean experience, powerful discovery tools, and a structured environment where anyone can list and manage their products.

### Our Vision

To create a marketplace without boundaries.

Meridian aims to make buying and selling simple, accessible, and organized, regardless of category or location.

---

## 🎨 Brand Identity

Meridian's visual identity combines warm gold, deep slate, and refreshing ice teal.

| Color | Hex | Purpose |
|---|---|---|
| Gold | `#D4AF37` | Primary brand accent |
| Slate | `#202B38` | Secondary brand color |
| Ice Teal | `#A6E3DC` | Highlight color |
| Deep Slate | `#141C26` | Background |
| Frost White | `#F4F7F8` | Light surfaces |

### Design Principles

- Premium, modern visual language
- Clear typography and hierarchy
- Consistent spacing and layouts
- Responsive across devices
- Subtle animations and transitions
- Accessible contrast and readable content

---

## ✨ Core Features

### Marketplace

- International product listings
- Multiple product categories
- Detailed product pages
- Product images and descriptions
- Search and category filtering
- Sorting by price and date
- Featured and recently added listings

### User Accounts

- User registration and login
- Personal profiles
- Seller information
- Account settings
- User product collections

### Seller Dashboard

- Create new listings
- Edit existing products
- Remove listings
- Manage product availability
- View listing statistics

### Discovery

- Advanced product search
- Category exploration
- Featured products
- Recommended listings
- Recently viewed products

### Shopping Experience

- Shopping cart
- Saved products and favorites
- Order overview interface
- Checkout interface
- Demo payment flow

> Meridian will not process real payments. Checkout and payment functionality are intended for demonstration purposes.

---

## 🧩 Categories

Meridian is designed to support a wide range of product categories.

| Category | Examples |
|---|---|
| Electronics | Phones, laptops, accessories |
| Fashion | Clothing, shoes, accessories |
| Vehicles | Cars, motorcycles, parts |
| Home & Living | Furniture, decorations |
| Sports | Equipment, clothing |
| Gaming | Consoles, games, peripherals |
| Collectibles | Cards, antiques, memorabilia |
| Other | Everything else |

---

## ⚙️ Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend application |
| JavaScript | Application logic |
| Tailwind CSS | Styling and responsive design |
| PHP | Backend development |
| MySQL | Database management |
| REST API | Frontend and backend communication |
| LocalStorage | Local persistence and preferences |
| Git & GitHub | Version control |

---

## 🏗️ Architecture

Meridian follows a modular architecture that separates the frontend, backend, and database.

```text
MERIDIAN
│
├── frontend/
│   ├── components/
│   ├── pages/
│   ├── layouts/
│   ├── hooks/
│   ├── context/
│   ├── services/
│   ├── assets/
│   └── styles/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── utils/
│
├── database/
│   ├── schema.sql
│   └── seed.sql
│
└── README.md
```

### Architecture Principles

- Reusable React components
- Organized backend controllers
- Centralized API communication
- Structured database relationships
- Clear separation of responsibilities
- Scalable project organization

---

## 🗄️ Database Overview

The database is designed around the following core entities:

| Table | Description |
|---|---|
| users | Account information |
| products | Marketplace listings |
| categories | Product categories |
| favorites | Saved products |
| cart_items | Shopping cart entries |
| orders | Demo order records |
| reviews | Product feedback |

Relationships will connect users to their listings, favorites, and orders.

---

## 🚀 Getting Started

### Requirements

- Node.js
- npm
- PHP
- MySQL
- XAMPP or another local PHP environment
- Git

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/your-username/meridian.git
cd meridian
```

**2. Install frontend dependencies**

```bash
cd frontend
npm install
```

**3. Start the frontend**

```bash
npm run dev
```

**4. Configure the backend**

Place the backend directory inside your local PHP server environment and configure the database connection.

**5. Import the database**

Import `schema.sql` into MySQL using phpMyAdmin or another database management tool.

**6. Launch Meridian**

Open the local frontend development URL and start exploring.

---

## 🛣️ Development Roadmap

- [ ] Project foundation and setup
- [ ] Design system and reusable components
- [ ] Responsive landing page
- [ ] User authentication
- [ ] Marketplace browsing
- [ ] Category navigation
- [ ] Product details
- [ ] Search and filtering
- [ ] Seller dashboard
- [ ] Product management
- [ ] Favorites system
- [ ] Shopping cart
- [ ] Demo checkout
- [ ] User profiles
- [ ] Database integration
- [ ] REST API integration
- [ ] Testing and optimization
- [ ] Final responsive polish

---

## 🔒 Security & Reliability

Meridian's development will prioritize:

- Server-side input validation
- Secure password hashing
- Prepared SQL statements
- Authentication checks
- Authorization for seller actions
- Safe handling of user-generated content
- Consistent API error handling

---

## 📱 Responsive Experience

Meridian is intended to work across:

- Desktop computers
- Laptops
- Tablets
- Mobile devices

Every major page should maintain a consistent experience across screen sizes.

---

## 🎯 Project Goals

Meridian is built around three central goals:

**01. Accessibility**

Make buying and selling straightforward for everyone.

**02. Discovery**

Help users find products across a wide range of categories.

**03. Scalability**

Build a foundation that can support future features and growth.

---

## 📄 License

This project is currently developed for educational and portfolio purposes.

All rights reserved unless otherwise specified.

---

<div align="center">

### MERIDIAN

**Find your direction.**

*One marketplace. Endless possibilities.*

</div>

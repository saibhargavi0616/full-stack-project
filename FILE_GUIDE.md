# 📂 SmartStore File Guide

## 📁 Project Files & Directories Structure

```
c:\Users\BHARGAVI\Desktop\smartstore-web/
│
├── 📄 README.md                          # Main project documentation
├── 📄 QUICKSTART.md                      # Quick start guide (5 mins)
├── 📄 API_EXAMPLES.md                    # API endpoint examples with cURL
│
├── 📁 docs/
│   └── 📄 SETUP.md                       # Comprehensive setup guide
│
├── 📁 smartstore-backend/                # ⚙️ NODE.JS + EXPRESS API
│   ├── 📄 package.json                   # Backend dependencies & scripts
│   ├── 📄 .env.example                   # Environment variables template
│   ├── 📄 .gitignore                     # Git ignore rules
│   │
│   └── 📁 src/
│       ├── 📄 server.js                  # 🚀 Main Express server entry point
│       ├── 📄 seedDatabase.js            # 🌱 Database seeding script
│       │
│       ├── 📁 config/
│       │   └── 📄 database.js            # MongoDB connection configuration
│       │
│       ├── 📁 middleware/
│       │   └── 📄 auth.js                # 🔐 JWT authentication middleware
│       │
│       ├── 📁 models/
│       │   └── 📄 index.js               # 📊 Mongoose schemas (User, Product, Order, Interaction)
│       │
│       ├── 📁 controllers/
│       │   ├── 📄 authController.js      # Auth logic (register, login)
│       │   ├── 📄 productController.js   # Product management logic
│       │   ├── 📄 orderController.js     # Order management logic
│       │   ├── 📄 adminController.js     # Admin panel logic
│       │   └── 📄 recommendationController.js # ML recommendations
│       │
│       └── 📁 routes/
│           ├── 📄 auth.js                # Auth endpoints
│           ├── 📄 products.js            # Product endpoints
│           ├── 📄 cart.js                # Cart endpoints (placeholder)
│           ├── 📄 orders.js              # Order endpoints
│           ├── 📄 admin.js               # Admin endpoints
│           └── 📄 recommendations.js     # ML recommendation endpoints
│
├── 📁 smartstore-frontend/               # ⚛️ REACT SPA
│   ├── 📄 package.json                   # Frontend dependencies & scripts
│   ├── 📄 .gitignore                     # Git ignore rules
│   │
│   ├── 📁 public/
│   │   └── 📄 index.html                 # HTML template
│   │
│   └── 📁 src/
│       ├── 📄 index.js                   # 🎯 React entry point
│       ├── 📄 index.css                  # 🎨 Global styles
│       ├── 📄 App.js                     # 🔀 Main App with routing
│       │
│       ├── 📁 pages/                     # 📄 Page components
│       │   ├── 📄 HomePage.js              # Home page with recommendations
│       │   ├── 📄 ProductPage.js           # Products listing page
│       │   ├── 📄 ProductDetailPage.js     # Product detail with reviews
│       │   ├── 📄 CartPage.js              # Shopping cart page
│       │   ├── 📄 CheckoutPage.js          # Checkout & payment
│       │   ├── 📄 LoginPage.js             # User login
│       │   ├── 📄 RegisterPage.js          # User registration
│       │   ├── 📄 OrdersPage.js            # User orders history
│       │   ├── 📄 AdminDashboard.js        # Admin management panel
│       │   └── 📄 NotFoundPage.js          # 404 error page
│       │
│       ├── 📁 components/                # 🧩 Reusable components
│       │   ├── 📄 Navigation.js            # Top navigation bar
│       │   ├── 📄 Footer.js                # Footer component
│       │   └── 📄 ProductCard.js           # Product card component
│       │
│       ├── 📁 context/                  # 🌍 React Context (Global State)
│       │   ├── 📄 AuthContext.js          # Authentication context
│       │   └── 📄 CartContext.js          # Shopping cart context
│       │
│       ├── 📁 services/                 # 🔌 API Services
│       │   └── 📄 apiService.js          # Axios API client with interceptors
│       │
│       └── 📁 styles/                   # 🎨 CSS Stylesheets
│           └── 📄 Navigation.css         # Navigation component styles
│
├── 📁 smartstore-ml/                    # 🤖 MACHINE LEARNING SYSTEM
│   ├── 📄 README.md                     # ML system documentation
│   └── 📁 src/
│       └── 📄 recommendationEngine.js   # 🧠 ML algorithms & recommendation logic
│
└── 📄 FILE_GUIDE.md                     # This file
```

## 📋 File Descriptions

### Root Level Files
| File | Purpose |
|------|---------|
| `README.md` | Main documentation with features, setup, and overview |
| `QUICKSTART.md` | Quick 5-minute setup guide |
| `API_EXAMPLES.md` | API endpoint examples with cURL commands |
| `FILE_GUIDE.md` | This file - directory structure reference |

### Backend (Node.js + Express)

#### Server Configuration
| File | Purpose |
|------|---------|
| `src/server.js` | Main Express server setup with routes and middleware |
| `src/config/database.js` | MongoDB connection using Mongoose |
| `package.json` | Dependencies: express, mongoose, jwt, bcryptjs, etc. |
| `.env.example` | Template for environment variables |

#### Authentication & Security
| File | Purpose |
|------|---------|
| `src/middleware/auth.js` | JWT verification middleware and admin checks |
| `src/controllers/authController.js` | Register, login, and user profile retrieval |

#### Data Models
| File | Purpose |
|------|---------|
| `src/models/index.js` | 4 Mongoose schemas: User, Product, Order, Interaction |

#### Business Logic (Controllers)
| File | Purpose |
|------|---------|
| `src/controllers/authController.js` | User authentication logic |
| `src/controllers/productController.js` | Product CRUD and review management |
| `src/controllers/orderController.js` | Order creation and management |
| `src/controllers/adminController.js` | Admin product and stats management |
| `src/controllers/recommendationController.js` | ML-based recommendations |

#### API Routes
| File | Purpose |
|------|---------|
| `src/routes/auth.js` | Auth endpoints (register, login, profile) |
| `src/routes/products.js` | Product endpoints (list, detail, search, review) |
| `src/routes/cart.js` | Cart endpoints (placeholder for future) |
| `src/routes/orders.js` | Order endpoints (create, list, detail, update) |
| `src/routes/admin.js` | Admin endpoints (product CRUD, stats) |
| `src/routes/recommendations.js` | ML recommendations endpoints |

#### Database Setup
| File | Purpose |
|------|---------|
| `src/seedDatabase.js` | Seeds DB with sample products and users |

### Frontend (React)

#### Entry Point
| File | Purpose |
|------|---------|
| `src/index.js` | React app initialization with providers |
| `src/App.js` | Main app component with routing setup |
| `public/index.html` | HTML template |

#### Styling
| File | Purpose |
|------|---------|
| `src/index.css` | Global CSS styles for all components |
| `src/styles/Navigation.css` | Navigation bar specific styles |

#### Pages (Full page components)
| File | Purpose |
|------|---------|
| `src/pages/HomePage.js` | Landing page with featured products and recommendations |
| `src/pages/ProductPage.js` | Browse products with search and filters |
| `src/pages/ProductDetailPage.js` | Single product page with details, reviews, similar products |
| `src/pages/CartPage.js` | Shopping cart management |
| `src/pages/CheckoutPage.js` | Order checkout and shipping |
| `src/pages/LoginPage.js` | User login form |
| `src/pages/RegisterPage.js` | User registration form |
| `src/pages/OrdersPage.js` | View user's order history |
| `src/pages/AdminDashboard.js` | Admin product management and stats |
| `src/pages/NotFoundPage.js` | 404 error page |

#### Reusable Components
| File | Purpose |
|------|---------|
| `src/components/Navigation.js` | Top navbar with links and cart counter |
| `src/components/Footer.js` | Footer with links |
| `src/components/ProductCard.js` | Reusable product card for grids |

#### State Management (Context API)
| File | Purpose |
|------|---------|
| `src/context/AuthContext.js` | Global authentication state (user, token, login/logout) |
| `src/context/CartContext.js` | Global shopping cart state (items, totals) |

#### API Client
| File | Purpose |
|------|---------|
| `src/services/apiService.js` | Axios instance with interceptors for API calls |

### Machine Learning System

| File | Purpose |
|------|---------|
| `smartstore-ml/src/recommendationEngine.js` | Content-based & collaborative filtering algorithms |
| `smartstore-ml/README.md` | ML system documentation and examples |

### Documentation

| File | Purpose |
|------|---------|
| `docs/SETUP.md` | Comprehensive setup guide with troubleshooting |
| `README.md` | Main project overview |
| `QUICKSTART.md` | Quick setup (5 minutes) |
| `API_EXAMPLES.md` | API endpoint examples |
| `FILE_GUIDE.md` | File structure reference (this file) |

## 🔑 Key Connections

### Frontend → Backend Flow
```
React Component
    ↓
API Service (Axios)
    ↓
Express Route
    ↓
Controller (Business Logic)
    ↓
Model (Database Query)
    ↓
MongoDB
    ↓
Response back to React
```

### Example: Add Product Review
```
ProductDetailPage.js (UI)
    ↓
productService.addReview() [apiService.js]
    ↓
POST /api/products/:id/reviews
    ↓
authMiddleware checks JWT
    ↓
productController.addReview()
    ↓
Product.findById() + update reviews
    ↓
Interaction.create() [for ML]
    ↓
Product returned to frontend
    ↓
Review displays on page
```

## 🚀 File Importance Levels

### Critical Files (Must not delete)
- ✅ `src/server.js` - Backend won't start without it
- ✅ `src/App.js` - Frontend won't render without it
- ✅ `src/models/index.js` - Database schemas needed
- ✅ Database connection files

### Important Files (Functionality breaks if deleted)
- ⚠️ Controller files
- ⚠️ Route files
- ⚠️ Context files
- ⚠️ Page components

### Supporting Files (Can be rebuilt but important)
- 📋 Config files
- 📋 Middleware files
- 📋 Package.json files

### Reference Files (Documentation)
- 📖 README.md
- 📖 SETUP.md
- 📖 API_EXAMPLES.md

## 📝 Common File Operations

### To run backend:
```bash
cd smartstore-backend
npm install
npm run seed
npm run dev
```

### To run frontend:
```bash
cd smartstore-frontend
npm install
npm start
```

### To understand database:
Check: `src/models/index.js` (all 4 schemas)

### To understand API:
Check: `src/routes/` (all route definitions)

### To add new feature:
1. Create controller in `src/controllers/`
2. Create route in `src/routes/`
3. Add page/component in `src/pages/` or `src/components/`
4. Connect via API service in `src/services/apiService.js`

---

**Happy coding! 🚀**

For detailed setup, see [QUICKSTART.md](./QUICKSTART.md) or [docs/SETUP.md](./docs/SETUP.md)

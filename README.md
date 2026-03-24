# 🏪 SmartStore - AI-Powered E-Commerce Platform

> A complete full-stack e-commerce application with intelligent product recommendations, built with React, Node.js, Express, and MongoDB.

![Status](https://img.shields.io/badge/status-complete-brightgreen?style=flat-square)
![React](https://img.shields.io/badge/react-18.2-blue?style=flat-square)
![Node.js](https://img.shields.io/badge/node-14+-green?style=flat-square)
![MongoDB](https://img.shields.io/badge/mongodb-latest-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

## 🎯 Features

### Core Features
- ✅ **User Authentication** - JWT-based secure login/register
- ✅ **Product Catalog** - Browse, search, and filter products by category and price
- ✅ **Shopping Cart** - Add/remove items, manage quantities
- ✅ **Order Management** - Place orders, track status, view order history
- ✅ **Admin Dashboard** - Manage products, view statistics
- ✅ **Product Reviews** - Rate and review purchased products
- ✅ **Responsive Design** - Mobile-friendly interface

### AI & Recommendations
- 🤖 **Personalized Recommendations** - ML-powered product suggestions
- 🔄 **Similar Products** - Content-based product similarity
- 📊 **Collaborative Filtering** - Learn from similar users
- 👁️ **Recently Viewed** - Track browsing history
- 🔥 **Trending Products** - Popular items based on interactions

## 🏗️ Architecture

### Technology Stack

**Backend:**
```
Node.js + Express.js + MongoDB + Mongoose + JWT + bcryptjs
```

**Frontend:**
```
React 18 + React Router + Axios + Context API
```

**ML/Recommendations:**
```
Pure JavaScript implementation + Node.js
```

**Database:**
```
MongoDB with Mongoose ODM
```

### Project Structure

```
smartstore-web/
├── 📁 smartstore-backend/           # Node.js + Express API
│   ├── src/
│   │   ├── config/     # DB & app configuration
│   │   ├── controllers/ # Business logic (Auth, Products, Orders)
│   │   ├── middleware/  # Auth & error handling
│   │   ├── models/     # MongoDB schemas (User, Product, Order, Interaction)
│   │   ├── routes/     # API endpoints
│   │   ├── server.js   # Main Express server
│   │   └── seedDatabase.js  # Sample data
│   ├── package.json
│   └── .env.example
│
├── 📁 smartstore-frontend/          # React SPA
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── pages/      # Page components (Home, Products, Checkout, etc.)
│   │   ├── components/ # Reusable components (Navigation, ProductCard, Footer)
│   │   ├── context/    # React Context (Auth, Cart state)
│   │   ├── services/   # API client service
│   │   ├── styles/     # CSS stylesheets
│   │   ├── App.js      # Main app with routing
│   │   └── index.js    # React entry point
│   ├── package.json
│   └── .gitignore
│
├── 📁 smartstore-ml/               # ML Recommendation System
│   └── src/
│       ├── recommendationEngine.js  # ML algorithms
│       └── README.md
│
├── 📁 docs/
│   └── SETUP.md         # Detailed setup guide
│
├── QUICKSTART.md        # Quick start (5 minutes)
└── README.md           # This file
```

## 🚀 Quick Start

### Prerequisites
- Node.js v14+
- MongoDB (local or Atlas)
- npm or yarn

### Get Started in 5 Minutes

```bash
# 1. Backend Setup
cd smartstore-backend
npm install
npm run seed
npm run dev

# 2. Frontend Setup (new terminal)
cd smartstore-frontend
npm install
npm start
```

Visit http://localhost:3000 🎉

**Test Credentials:**
- Admin: `admin@smartstore.com` / `Admin@123`
- User: `john@example.com` / `User@123`

👉 **See [QUICKSTART.md](./QUICKSTART.md) for detailed setup**

## 📖 Documentation

- **[QUICKSTART.md](./QUICKSTART.md)** - Get running in 5 minutes
- **[docs/SETUP.md](./docs/SETUP.md)** - Complete setup guide with troubleshooting
- **[smartstore-ml/README.md](./smartstore-ml/README.md)** - ML recommendation system details
- **[API Endpoints](#-api-endpoints)** - Full API reference below

## 🔌 API Endpoints

### Authentication
```
POST   /api/auth/register     - Register new user
POST   /api/auth/login        - Login user
GET    /api/auth/me           - Get current user (auth required)
```

### Products
```
GET    /api/products                    - List products (with filters)
GET    /api/products/:id                - Get product details
GET    /api/products/categories         - Get all categories
POST   /api/products/:id/reviews        - Add review (auth required)
```

### Cart
```
# Managed client-side with localStorage
```

### Orders
```
POST   /api/orders              - Create order (auth required)
GET    /api/orders              - Get user's orders (auth required)
GET    /api/orders/:id          - Get order details (auth required)
PATCH  /api/orders/:id/status   - Update status (admin only)
```

### Admin
```
GET    /api/admin/products      - Get all products (admin only)
POST   /api/admin/products      - Create product (admin only)
PUT    /api/admin/products/:id  - Update product (admin only)
DELETE /api/admin/products/:id  - Delete product (admin only)
GET    /api/admin/stats         - Dashboard statistics (admin only)
```

### Recommendations
```
GET    /api/recommendations                  - Get personalized recommendations
GET    /api/recommendations/similar/:id      - Get similar products
GET    /api/recommendations/recently-viewed  - Get recently viewed (auth required)
```

## 🤖 Machine Learning System

### Algorithms
1. **Content-Based Filtering** - Recommends similar products based on attributes
2. **Collaborative Filtering** - Learns from similar users' preferences
3. **Category Preference Learning** - Identifies user's favorite categories
4. **Interaction Weighting** - Purchase (5) > Cart (3) > Review (2) > View (1)

### Features
- Personalized recommendations
- Similar products
- Trending products
- Recently viewed tracking
- Smart fallback to popular products

👉 **See [smartstore-ml/README.md](./smartstore-ml/README.md) for details**

## 📊 Database Schema

### User Collection
```javascript
{
  _id: ObjectId,
  name: String,
  email: String (unique),
  password: String (hashed with bcryptjs),
  role: String ('user' | 'admin'),
  purchaseHistory: Array,
  viewedProducts: Array,
  createdAt: Date,
  updatedAt: Date
}
```

### Product Collection
```javascript
{
  _id: ObjectId,
  title: String,
  description: String,
  price: Number,
  category: String,
  image: String,
  stock: Number,
  rating: Number (0-5),
  reviews: Array,
  tags: Array,
  createdAt: Date,
  updatedAt: Date
}
```

### Order Collection
```javascript
{
  _id: ObjectId,
  userId: ObjectId (ref),
  items: Array,
  totalPrice: Number,
  status: String ('pending' | 'processing' | 'shipped' | 'delivered' | 'cancelled'),
  shippingAddress: Object,
  paymentMethod: String,
  createdAt: Date,
  updatedAt: Date
}
```

### Interaction Collection (for ML)
```javascript
{
  _id: ObjectId,
  userId: ObjectId (ref),
  productId: ObjectId (ref),
  interactionType: String ('view' | 'add_to_cart' | 'purchase' | 'review'),
  weight: Number,
  createdAt: Date,
  updatedAt: Date
}
```

## 🎨 UI/UX Features

### Pages
- **Home** - Featured products + recommendations
- **Products** - Browse with search/filter
- **Product Detail** - Full details + reviews + similar products
- **Cart** - Manage items + checkout
- **Checkout** - Shipping + payment info
- **Orders** - Track purchase history
- **Admin Dashboard** - Manage products + view stats
- **Login/Register** - User authentication

### Components
- Navigation bar with cart counter
- Product cards with quick add-to-cart
- Responsive grid layout
- Form validation
- Alert messages
- Loading states
- Pagination
- Filters & search

## 🔐 Security Features

- ✅ JWT token-based authentication
- ✅ Password hashing with bcryptjs (10 salt rounds)
- ✅ Protected routes with middleware
- ✅ Admin role-based access control
- ✅ CORS enabled
- ✅ Environment variables for sensitive data

## 📱 Responsive Design

- Mobile-first approach
- Breakpoints for tablet and desktop
- Flexible grid layouts
- Touch-friendly buttons
- Responsive tables

## 🧪 Testing & Sample Data

### Seed Database
```bash
npm run seed
```

Creates:
- 10 sample products across 8 categories
- 3 sample users (1 admin, 2 regular)
- Product ratings and reviews

### Test Credentials
```
Admin: admin@smartstore.com / Admin@123
User:  john@example.com / User@123
```

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| `Error: connect ECONNREFUSED 127.0.0.1:27017` | MongoDB not running. Start mongod process |
| `Error: listen EADDRINUSE: address already in use :::5000` | Port 5000 in use. Change PORT in .env |
| `CORS error in network tab` | Check CLIENT_URL in backend .env matches frontend URL |
| `npm install fails` | Run `npm cache clean --force` then retry |
| `Blank page on frontend` | Check browser console for errors, verify backend is running |

For more troubleshooting, see [docs/SETUP.md](./docs/SETUP.md#-troubleshooting)

## 📦 Dependencies

### Backend
```json
{
  "express": "^4.18.2",
  "mongoose": "^7.0.0",
  "bcryptjs": "^2.4.3",
  "jsonwebtoken": "^9.0.0",
  "dotenv": "^16.0.3",
  "cors": "^2.8.5",
  "express-validator": "^7.0.0"
}
```

### Frontend
```json
{
  "react": "^18.2.0",
  "react-dom": "^18.2.0",
  "react-router-dom": "^6.8.0",
  "axios": "^1.3.0"
}
```

## 🚀 Deployment

### Backend (Heroku)
```bash
# Create Heroku app
heroku create smartstore-api

# Set environment variables
heroku config:set JWT_SECRET=your_secret
heroku config:set MONGODB_URI=your_mongodb_url

# Deploy
git push heroku main
```

### Frontend (Vercel)
```bash
# Connect GitHub repo to Vercel
# Set REACT_APP_API_URL environment variable
# Deploy on push
```

## 📈 Performance Optimizations

- Pagination for product lists
- Caching on database queries
- Lazy loading images
- Efficient database indexes
- Minified CSS/JS in production
- Gzipped responses

## 🔄 Future Enhancements

- [ ] Payment gateway integration (Stripe)
- [ ] Email notifications
- [ ] Advanced filters (brand, color, size)
- [ ] Wishlist functionality
- [ ] Product inventory management
- [ ] Social sharing capabilities
- [ ] Analytics dashboard
- [ ] Push notifications
- [ ] Mobile app (React Native)
- [ ] GraphQL API

## 📄 Environment Variables

### Backend (.env)
```
MONGODB_URI=mongodb://localhost:27017/smartstore
PORT=5000
NODE_ENV=development
JWT_SECRET=your_super_secret_key
JWT_EXPIRY=7d
CLIENT_URL=http://localhost:3000
```

### Frontend (.env)
```
REACT_APP_API_URL=http://localhost:5000/api
```

## 📞 Support & Contact

- 📧 Email: support@smartstore.com
- 🐛 Issues: GitHub Issues
- 💬 Discussions: GitHub Discussions

## 📄 License

This project is licensed under the **MIT License** - see [LICENSE](./LICENSE) file for details.

## 👨‍💻 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 🙏 Acknowledgments

- React documentation and community
- Express.js and Node.js communities
- MongoDB documentation
- Icons and design inspiration from various sources

---

## 📊 Project Statistics

| Metric | Value |
|--------|-------|
| Lines of Code | 5000+ |
| Components | 15+ |
| API Endpoints | 20+ |
| Database Collections | 4 |
| Features | 15+ |

## ⭐ Show Your Support

If you found this project helpful, please give it a star! ⭐

---

<div align="center">

### Made with ❤️ for smart shopping

**[Quick Start](./QUICKSTART.md) • [Full Setup](./docs/SETUP.md) • [ML System](./smartstore-ml/README.md)**

</div>

# SmartStore - Quick Start Guide

## ⚡ Quick Setup (5 minutes)

### Terminal 1: Backend

```bash
# Navigate to backend
cd smartstore-backend

# Install dependencies
npm install

# Create .env file
copy .env.example .env

# Seed database with sample data
npm run seed

# Start server (runs on port 5000)
npm run dev
```

### Terminal 2: Frontend

```bash
# Navigate to frontend
cd smartstore-frontend

# Install dependencies  
npm install

# Start development server (runs on port 3000)
npm start
```

## ✅ Verification

1. **Backend**: http://localhost:5000/api/health (should show running status)
2. **Frontend**: http://localhost:3000 (opens in browser)
3. **MongoDB**: Check that database "smartstore" exists with data

## 🔐 Test Login

Use these credentials after seeding:

**Admin Account**
- Email: admin@smartstore.com  
- Password: Admin@123

**User Account**
- Email: john@example.com
- Password: User@123

## 📝 Common Commands

```bash
# Backend
npm run dev          # Start development server
npm run start        # Start production server
npm run seed         # Seed database

# Frontend  
npm start            # Start development
npm build            # Build for production
npm test             # Run tests
```

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| Port 5000 in use | Change PORT in .env |
| MongoDB connection fail | Ensure mongod is running |
| npm install fails | Delete node_modules, run `npm cache clean --force` |
| CORS error | Check CLIENT_URL in backend .env |

## 📂 Key Files

- **Backend**: `smartstore-backend/src/server.js`
- **Frontend**: `smartstore-frontend/src/App.js`
- **Documentation**: `docs/SETUP.md`
- **ML System**: `smartstore-ml/src/recommendationEngine.js`

## 🎯 Next Steps

1. ✅ Start both servers
2. ✅ Visit http://localhost:3000
3. ✅ Login with test credentials
4. ✅ Browse products
5. ✅ Add to cart
6. ✅ Complete checkout
7. ✅ Check recommendations!

---

**Need help?** See [SETUP.md](./docs/SETUP.md) for detailed documentation.

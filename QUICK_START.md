# 🚀 Quick Start Guide - Advanced E-Commerce Platform

## ✅ Current Server Status

### 🟢 Backend Server
- **Status:** Running
- **URL:** http://localhost:5001
- **Port:** 5001
- **Database:** MongoDB (Connected to localhost)
- **Process:** nodemon (auto-restart enabled)

### 🟢 Frontend Server
- **Status:** Running
- **URL:** http://localhost:3001
- **Port:** 3001 (Note: Changed from 3000 as it was in use)
- **Network:** http://192.168.10.77:3001
- **Build:** Development (optimized build available with `npm run build`)

### 🟢 MongoDB
- **Status:** Running
- **Connection:** mongodb://localhost:27017/hypertonic
- **Version:** 7.0.28

---

## 🎯 Access Points

### Customer Website
- **Homepage:** http://localhost:3001
- **Products:** http://localhost:3001/products
- **Cart:** http://localhost:3001/cart
- **Login:** http://localhost:3001/login
- **Signup:** http://localhost:3001/signup
- **Blog:** http://localhost:3001/blog
- **About:** http://localhost:3001/about
- **Contact:** http://localhost:3001/contact

### Admin Panel
- **Login:** http://localhost:3001/admin/login
- **Dashboard:** http://localhost:3001/admin/dashboard
- **Products:** http://localhost:3001/admin/products
- **Orders:** http://localhost:3001/admin/orders
- **Inventory:** http://localhost:3001/admin/inventory
- **Coupons:** http://localhost:3001/admin/coupons
- **Reviews:** http://localhost:3001/admin/reviews
- **Reports:** http://localhost:3001/admin/reports
- **Settings:** http://localhost:3001/admin/settings

### API Endpoints
- **Base URL:** http://localhost:5001/api
- **Health Check:** http://localhost:5001
- **Products API:** http://localhost:5001/api/products
- **Auth API:** http://localhost:5001/api/auth
- **Orders API:** http://localhost:5001/api/orders
- **Inventory API:** http://localhost:5001/api/inventory

---

## 🔐 Default Credentials

### Admin Access
To create an admin user, run:
```bash
cd backend
node createAdmin.js
```

Or use the simple admin script:
```bash
node createSimpleAdmin.js
```

### Test User
You can create a test user through the signup page or use the seed script.

---

## 📦 Database Information

### Current Database: `hypertonic`

### Collections:
1. **users** - Customer and admin accounts
2. **products** - Product catalog
3. **productinventories** - Stock tracking
4. **cartreservations** - Temporary cart holds
5. **orders** - Order records
6. **categories** - Product categories
7. **coupons** - Discount coupons
8. **reviews** - Product reviews
9. **blogs** - Blog posts
10. **addresses** - User addresses
11. **otps** - OTP verification codes
12. **siteconfigs** - Site settings

---

## 🛠️ Common Commands

### Start Servers

#### Backend
```bash
cd backend
npm start
```

#### Frontend
```bash
npm start
```

### Stop Servers
- Press `Ctrl + C` in the terminal running the server

### Restart Backend (if running with nodemon)
- Type `rs` in the backend terminal and press Enter

### Install Dependencies

#### Backend
```bash
cd backend
npm install
```

#### Frontend
```bash
npm install
```

---

## 🔧 Utility Scripts

### Create Admin User
```bash
cd backend
node createAdmin.js
```

### Seed Products
```bash
node seed.js
```

### Seed Blogs
```bash
node seedBlogs.js
```

### Seed Coupons
```bash
node seedCoupons.js
```

### Reset Admin Password
```bash
node reset_admin_password.js
```

### Check Database Data
```bash
node checkData.js
```

### Test Email
```bash
node test_email_real.js
```

---

## 🎨 Features Overview

### Customer Features ✅
- ✅ Product browsing with filters
- ✅ Shopping cart with 15-min reservation
- ✅ Wishlist management
- ✅ User authentication (Email + Google OAuth)
- ✅ Order placement and tracking
- ✅ Product reviews
- ✅ Coupon codes
- ✅ Blog reading
- ✅ Profile management
- ✅ Address management

### Admin Features ✅
- ✅ Dashboard with analytics
- ✅ Product management (CRUD)
- ✅ Category management
- ✅ Order management
- ✅ Inventory tracking (Advanced)
- ✅ Coupon management
- ✅ Review moderation
- ✅ Blog management
- ✅ User management
- ✅ Sales reports
- ✅ Site settings

---

## 🔄 Automated Tasks

### Cron Jobs Running:
- **Inventory Cleanup:** Every 5 minutes
  - Cleans up expired cart reservations
  - Releases reserved stock automatically

---

## 📊 Current Warnings (Non-Critical)

### Backend Warnings:
- Duplicate schema index warnings (Mongoose) - Safe to ignore
- These are due to index declarations in models

### Frontend Warnings:
- Some deprecated npm packages - Safe to ignore for now
- 38 vulnerabilities found - Run `npm audit fix` if needed

---

## 🐛 Troubleshooting

### Backend won't start
```bash
# Check if port 5001 is in use
lsof -i :5001

# Kill the process if needed
kill -9 <PID>

# Restart backend
cd backend
npm start
```

### Frontend won't start
```bash
# Check if port 3001 is in use
lsof -i :3001

# Kill the process if needed
kill -9 <PID>

# Restart frontend
npm start
```

### MongoDB not connecting
```bash
# Check if MongoDB is running
mongosh

# If not running, start it
mongod --dbpath ~/data/db
```

### Clear all data (Reset database)
```bash
# Connect to MongoDB
mongosh

# Switch to database
use hypertonic

# Drop all collections
db.dropDatabase()

# Reseed data
cd backend
node seed.js
node seedBlogs.js
node seedCoupons.js
```

---

## 📝 Environment Variables

Located in: `/backend/.env`

```env
PORT=5001
MONGO_URI=mongodb://localhost:27017/hypertonic
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=krishanvarshney01818@gmail.com
SMTP_PASS=vuvipxnifofkrsml
SMTP_FROM="Hypertonic Premium" <krishanvarshney01818@gmail.com>
JWT_SECRET=your_super_secret_jwt_key_2026
OTP_EXPIRY=600000
```

---

## 🎯 Next Steps

### For Development:
1. ✅ Servers are running
2. ✅ Database is connected
3. 🔲 Create admin user (run `createAdmin.js`)
4. 🔲 Seed sample data (run seed scripts)
5. 🔲 Access admin panel and configure settings
6. 🔲 Test customer flow (signup, browse, cart, checkout)

### For Testing:
1. Test user registration and login
2. Test product browsing and filtering
3. Test cart and checkout flow
4. Test admin panel features
5. Test inventory reservation system
6. Test coupon codes
7. Test order management

### For Production:
1. Update environment variables
2. Set up production MongoDB
3. Configure production email service
4. Build frontend: `npm run build`
5. Set up reverse proxy (nginx)
6. Enable HTTPS
7. Set up monitoring

---

## 📞 Support

**Email:** krishanvarshney01818@gmail.com
**Project:** Hypertonic Premium E-Commerce Platform

---

## 📚 Documentation

- **PROJECT_OVERVIEW.md** - Complete project documentation
- **FILE_STRUCTURE.md** - Directory structure
- **INVENTORY_SYSTEM_SUMMARY.md** - Inventory system guide
- **INVENTORY_QUICK_REFERENCE.md** - Quick inventory reference
- **REVIEWS_IMPLEMENTATION.md** - Review system guide
- **backend/INVENTORY_BACKEND_GUIDE.md** - Backend inventory guide

---

**Status:** 🟢 All Systems Running  
**Last Updated:** February 6, 2026, 12:38 PM IST  
**Ready for Development!** 🚀

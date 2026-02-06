# 🛍️ Advanced E-Commerce Platform - Project Overview

## 📋 Project Information

**Project Name:** Hypertonic Premium E-Commerce Platform  
**Type:** Full-Stack MERN E-Commerce Application  
**Version:** 1.0.0  
**Database:** MongoDB (Local: mongodb://localhost:27017/hypertonic)  
**Backend Port:** 5001  
**Frontend Port:** 3000  

---

## 🏗️ Architecture

### Technology Stack

#### Frontend
- **Framework:** React 18.3.1
- **Routing:** React Router DOM v6.23.0
- **Styling:** Vanilla CSS + Bootstrap 5.3.3
- **State Management:** Context API (ShopContext, AuthContext, AdminAuthContext, CurrencyContext)
- **UI Libraries:** 
  - React Icons 5.5.0
  - Framer Motion 12.25.0 (Animations)
  - React Helmet 6.1.0 (SEO)
  - Recharts 3.7.0 (Analytics)
  - React Select 5.10.2
- **HTTP Client:** Axios 1.13.4
- **Authentication:** JWT + Google OAuth (@react-oauth/google)
- **Security:** DOMPurify 3.3.1

#### Backend
- **Runtime:** Node.js
- **Framework:** Express 5.2.1
- **Database:** MongoDB with Mongoose 9.1.3
- **Authentication:** JWT (jsonwebtoken 9.0.3)
- **Email:** Nodemailer 7.0.12
- **File Upload:** Multer 2.0.2
- **Security:**
  - Helmet 8.1.0
  - CORS 2.8.5
  - Express Rate Limit 8.2.1
  - Express Mongo Sanitize 2.2.0
  - XSS Clean 0.1.4
- **Automation:** Node-cron 4.2.1
- **Dev Tools:** Nodemon 3.1.11

---

## 📁 Project Structure

```
advance-ecommerce/
├── backend/                          # Backend API Server
│   ├── src/
│   │   ├── config/
│   │   │   └── db.js                # MongoDB connection
│   │   ├── controllers/             # Business logic (11 controllers)
│   │   │   ├── AuthController.js
│   │   │   ├── ProductController.js
│   │   │   ├── OrderController.js
│   │   │   ├── InventoryController.js
│   │   │   ├── CouponController.js
│   │   │   ├── ReviewController.js
│   │   │   ├── BlogController.js
│   │   │   └── ... (8 more)
│   │   ├── models/                  # Database schemas (12 models)
│   │   │   ├── User.js
│   │   │   ├── Product.js
│   │   │   ├── Order.js
│   │   │   ├── ProductInventory.js
│   │   │   ├── CartReservation.js
│   │   │   ├── Coupon.js
│   │   │   ├── Review.js
│   │   │   ├── Blog.js
│   │   │   └── ... (4 more)
│   │   ├── routes/                  # API routes (14 route files)
│   │   ├── middleware/              # Auth & validation
│   │   ├── services/                # Email service
│   │   └── app.js                   # Express app setup
│   ├── uploads/                     # Static file storage
│   ├── server.js                    # Server entry point
│   ├── .env                         # Environment variables
│   └── package.json
│
├── src/                             # Frontend React App
│   ├── modules/
│   │   ├── website/                 # Customer-facing pages (105 files)
│   │   │   ├── pages/
│   │   │   │   ├── Home/
│   │   │   │   ├── Products/
│   │   │   │   ├── ProductDetail/
│   │   │   │   ├── Cart/
│   │   │   │   ├── Checkout/
│   │   │   │   ├── Orders/
│   │   │   │   ├── Profile/
│   │   │   │   ├── Auth/
│   │   │   │   ├── Blog/
│   │   │   │   ├── About/
│   │   │   │   ├── Contact/
│   │   │   │   └── Static/
│   │   │   └── components/
│   │   │
│   │   └── admin/                   # Admin panel (38 files)
│   │       ├── pages/
│   │       │   ├── Dashboard/
│   │       │   ├── Products/
│   │       │   ├── Categories/
│   │       │   ├── Orders/
│   │       │   ├── Users/
│   │       │   ├── Inventory/
│   │       │   ├── Coupons/
│   │       │   ├── Reviews/
│   │       │   ├── Reports/
│   │       │   ├── Blogs/
│   │       │   └── Settings/
│   │       ├── layouts/
│   │       └── components/
│   │
│   ├── context/                     # React Context (4 contexts)
│   ├── services/                    # API services
│   ├── utils/                       # Helper functions
│   ├── App.js                       # Main app component
│   └── index.js                     # React entry point
│
├── public/                          # Static assets (21 files)
├── package.json
└── Documentation files (.md)
```

---

## 🎯 Core Features

### 🛒 Customer Features
1. **Product Browsing**
   - Product listing with filters
   - Category-based navigation
   - Product search
   - Product detail pages with variants (color, size)
   - Product reviews & ratings

2. **Shopping Experience**
   - Shopping cart with reservation system (15-min hold)
   - Wishlist management
   - Real-time stock availability
   - Coupon code application
   - Multiple payment methods

3. **User Account**
   - Registration & Login (Email + Google OAuth)
   - OTP-based password recovery
   - Profile management
   - Address management
   - Order history & tracking

4. **Content Pages**
   - Blog listing & individual posts
   - About Us
   - Contact Us
   - Careers
   - Privacy Policy
   - Terms & Conditions
   - Shipping & Returns

### 🔧 Admin Features
1. **Dashboard**
   - Sales analytics with Recharts
   - Order statistics
   - Revenue tracking
   - Quick stats overview

2. **Product Management**
   - CRUD operations for products
   - Variant management (color, size)
   - Image upload
   - Category assignment
   - Pricing & discounts
   - Stock status indicators

3. **Inventory System** ⭐ (Advanced)
   - Real-time stock tracking
   - Variant-level inventory
   - Cart reservation system (15-min TTL)
   - Low stock alerts
   - Out-of-stock monitoring
   - Complete audit trail
   - Automatic cleanup (cron job every 5 min)
   - Overselling prevention

4. **Order Management**
   - Order listing with filters
   - Order details view
   - Status updates
   - Order tracking

5. **Category Management**
   - CRUD operations
   - Category images
   - SEO fields (slug, description)

6. **User Management**
   - Customer list
   - Staff management (super admin only)
   - Role-based access control

7. **Coupon System**
   - Create discount coupons
   - Multiple types (percentage, fixed, free shipping)
   - Usage limits
   - Expiry dates
   - Minimum order requirements

8. **Review Management**
   - Approve/reject reviews
   - Status toggle
   - Expandable view

9. **Blog Management**
   - Create/edit blog posts
   - Rich content support
   - Category & tags
   - Image upload
   - Status management

10. **Reports & Analytics**
    - Sales reports
    - Order reports
    - Product performance
    - Customer analytics
    - Inventory reports

11. **Settings**
    - Site configuration
    - Email templates
    - General settings

---

## 🔐 Security Features

### Backend Security
- ✅ Helmet.js (HTTP headers)
- ✅ CORS protection
- ✅ Rate limiting (500 req/15min per IP)
- ✅ MongoDB sanitization (prevents NoSQL injection)
- ✅ XSS protection
- ✅ JWT authentication
- ✅ Password hashing
- ✅ OTP expiry (10 minutes)

### Frontend Security
- ✅ DOMPurify (sanitizes HTML)
- ✅ Protected routes
- ✅ Role-based access control
- ✅ Secure token storage

---

## 🗄️ Database Models

1. **User** - Customer & admin accounts
2. **Product** - Product catalog
3. **ProductInventory** - Stock tracking with variants
4. **CartReservation** - Temporary stock holds
5. **Order** - Order records
6. **Category** - Product categories
7. **Coupon** - Discount coupons
8. **Review** - Product reviews
9. **Blog** - Blog posts
10. **Address** - User addresses
11. **Otp** - OTP verification
12. **SiteConfig** - Site settings

---

## 🔄 Key Workflows

### Cart to Order Flow
```
1. User adds product → Reserve stock (15 min)
2. User proceeds to checkout → Address selection
3. User completes payment → Deduct stock, create order
4. Cart abandoned → Auto-release stock (cron job)
5. Order cancelled → Restore stock
```

### Inventory Management
```
1. Admin views inventory → See all products with stock levels
2. Low stock alert → Visual indicators (🟢🟠🔴)
3. Manual update → Log history with reason
4. View history → Complete audit trail
```

---

## 🚀 How to Run

### Prerequisites
- Node.js (v14+)
- MongoDB (v7.0.28 installed)
- npm or yarn

### Backend Setup
```bash
cd backend
npm install
npm start
# Server runs on http://localhost:5001
```

### Frontend Setup
```bash
npm install
npm start
# App runs on http://localhost:3000
```

### Environment Variables (.env)
```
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

## 📊 API Endpoints

### Authentication
- POST `/api/auth/signup` - Register user
- POST `/api/auth/login` - Login
- POST `/api/auth/forgot-password` - Request OTP
- POST `/api/auth/verify-otp` - Verify OTP
- POST `/api/auth/reset-password` - Reset password

### Products
- GET `/api/products` - List products
- GET `/api/products/:id` - Get product details
- POST `/api/products` - Create product (admin)
- PUT `/api/products/:id` - Update product (admin)
- DELETE `/api/products/:id` - Delete product (admin)

### Inventory
- GET `/api/inventory` - Get all inventory (admin)
- GET `/api/inventory/check/:productId/variant/:variantId` - Check availability
- POST `/api/inventory/reserve` - Reserve stock
- POST `/api/inventory/release` - Release stock
- POST `/api/inventory/deduct` - Deduct stock (order)
- POST `/api/inventory/restore` - Restore stock (cancel)
- PUT `/api/inventory/product/:id/variant/:id` - Update stock (admin)

### Orders
- GET `/api/orders` - List orders
- POST `/api/orders` - Create order
- GET `/api/orders/:id` - Get order details
- PUT `/api/orders/:id` - Update order status

### Coupons
- GET `/api/coupons` - List coupons
- POST `/api/coupons/validate` - Validate coupon
- POST `/api/coupons` - Create coupon (admin)

### Reviews
- GET `/api/reviews/product/:id` - Get product reviews
- POST `/api/reviews` - Submit review
- PUT `/api/reviews/:id` - Update review status (admin)

### Blogs
- GET `/api/blogs` - List blogs
- GET `/api/blogs/:id` - Get blog post
- POST `/api/blogs` - Create blog (admin)

*(14 route files total - see backend/src/routes/)*

---

## 🎨 UI/UX Features

### Customer Site
- Responsive design
- Splash screen on first visit
- Smooth animations (Framer Motion)
- Product image galleries
- Filter & sort options
- Track order drawer
- SEO optimization (React Helmet)

### Admin Panel
- Modern dashboard layout
- Sidebar navigation
- Data tables with pagination
- Search & filters
- Modal forms
- Expandable rows
- Visual status indicators
- Charts & analytics

---

## 🔧 Utility Scripts

Located in `backend/`:
- `createAdmin.js` - Create admin user
- `createSimpleAdmin.js` - Create simple admin
- `fixAdminRole.js` - Fix admin roles
- `reset_admin_password.js` - Reset admin password
- `seed.js` - Seed products
- `seedBlogs.js` - Seed blog posts
- `seedCoupons.js` - Seed coupons
- `seedProImages.js` - Seed product images
- `update-products-discount.js` - Update product discounts
- `checkData.js` - Check database data
- `check_users.js` - Check users
- `test_email_real.js` - Test email
- `test_otp.js` - Test OTP

---

## 📝 Documentation Files

- `INVENTORY_SYSTEM_SUMMARY.md` - Complete inventory system guide
- `INVENTORY_QUICK_REFERENCE.md` - Quick reference
- `REVIEWS_IMPLEMENTATION.md` - Review system guide
- `backend/INVENTORY_BACKEND_GUIDE.md` - Backend inventory guide

---

## 🎯 Currency Support

- Default: Indian Rupees (₹)
- Currency context provider for future multi-currency support

---

## 🔄 Automated Tasks

### Cron Jobs
- **Inventory Cleanup**: Runs every 5 minutes
  - Cleans up expired cart reservations
  - Releases reserved stock
  - Logs cleanup actions

---

## 🎓 Best Practices

✅ Component-based architecture  
✅ Context API for state management  
✅ Protected routes  
✅ Role-based access control  
✅ Error handling  
✅ Input validation  
✅ Responsive design  
✅ SEO optimization  
✅ Security best practices  
✅ Code documentation  
✅ Atomic database operations  
✅ Complete audit trails  

---

## 📞 Support

**Email:** krishanvarshney01818@gmail.com  
**Project:** Hypertonic Premium E-Commerce Platform  

---

## 📈 Status

**Status:** 🟢 **PRODUCTION READY**  
**Last Updated:** February 2026  
**Total Files:** 200+ files  
**Total Lines:** 10,000+ lines of code  

---

**Built with ❤️ for Advanced E-Commerce**

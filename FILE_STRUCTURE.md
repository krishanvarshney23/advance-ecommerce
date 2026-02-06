# 📂 Complete File Structure - Advanced E-Commerce Platform

## 🌳 Directory Tree

```
advance-ecommerce/
│
├── 📄 package.json                          # Frontend dependencies
├── 📄 package-lock.json                     # Frontend lock file
├── 📄 PROJECT_OVERVIEW.md                   # Complete project documentation
├── 📄 FILE_STRUCTURE.md                     # This file
├── 📄 INVENTORY_SYSTEM_SUMMARY.md          # Inventory system guide
├── 📄 INVENTORY_QUICK_REFERENCE.md         # Quick inventory reference
├── 📄 REVIEWS_IMPLEMENTATION.md            # Review system guide
│
├── 📁 public/                               # Static assets (21 files)
│   ├── index.html
│   ├── favicon.ico
│   ├── manifest.json
│   └── images/                              # Product images, logos, etc.
│
├── 📁 src/                                  # Frontend React application
│   ├── 📄 index.js                          # React entry point
│   ├── 📄 App.js                            # Main app component with routing
│   ├── 📄 App.css                           # Global app styles
│   ├── 📄 index.css                         # Global CSS
│   │
│   ├── 📁 components/                       # Shared components (2 files)
│   │
│   ├── 📁 context/                          # React Context providers (4 files)
│   │   ├── ShopContext.js                   # Shopping cart & wishlist
│   │   ├── AuthContext.js                   # User authentication
│   │   ├── AdminAuthContext.js              # Admin authentication
│   │   └── CurrencyContext.js               # Currency management
│   │
│   ├── 📁 services/                         # API services (3 files)
│   │   ├── api.js                           # Axios configuration
│   │   ├── authService.js                   # Auth API calls
│   │   └── productService.js                # Product API calls
│   │
│   ├── 📁 utils/                            # Helper functions (1 file)
│   │
│   ├── 📁 lib/                              # Libraries (1 file)
│   │
│   ├── 📁 fonts/                            # Custom fonts (1 file)
│   │
│   ├── 📁 data/                             # Static data (1 file)
│   │
│   ├── 📁 templates/                        # Email templates (1 file)
│   │
│   └── 📁 modules/                          # Main application modules
│       │
│       ├── 📁 website/                      # Customer-facing website (105 files)
│       │   │
│       │   ├── 📁 pages/                    # Website pages
│       │   │   ├── 📁 Home/
│       │   │   │   ├── Home.js
│       │   │   │   └── Home.css
│       │   │   │
│       │   │   ├── 📁 Products/
│       │   │   │   ├── Products.js          # Product listing page
│       │   │   │   └── Products.css
│       │   │   │
│       │   │   ├── 📁 ProductDetail/
│       │   │   │   ├── ProductDetail.js     # Single product page
│       │   │   │   └── ProductDetail.css
│       │   │   │
│       │   │   ├── 📁 Cart/
│       │   │   │   ├── Cart.js              # Shopping cart
│       │   │   │   └── Cart.css
│       │   │   │
│       │   │   ├── 📁 Wishlist/
│       │   │   │   ├── Wishlist.js
│       │   │   │   └── Wishlist.css
│       │   │   │
│       │   │   ├── 📁 Checkout/
│       │   │   │   ├── AddressPage.js       # Address selection
│       │   │   │   ├── PaymentPage.js       # Payment processing
│       │   │   │   ├── OrderSuccessPage.js  # Order confirmation
│       │   │   │   └── Checkout.css
│       │   │   │
│       │   │   ├── 📁 Orders/
│       │   │   │   ├── OrdersPage.js        # Order history
│       │   │   │   └── Orders.css
│       │   │   │
│       │   │   ├── 📁 Profile/
│       │   │   │   ├── ProfilePage.js       # User profile
│       │   │   │   └── Profile.css
│       │   │   │
│       │   │   ├── 📁 Auth/
│       │   │   │   ├── Login.js             # Login page
│       │   │   │   ├── Signup.js            # Registration
│       │   │   │   ├── ForgotPassword.js    # Password recovery
│       │   │   │   └── Auth.css
│       │   │   │
│       │   │   ├── 📁 Blog/
│       │   │   │   ├── BlogList.js          # Blog listing
│       │   │   │   ├── BlogPost.js          # Single blog post
│       │   │   │   └── Blog.css
│       │   │   │
│       │   │   ├── 📁 About/
│       │   │   │   ├── AboutUs.js
│       │   │   │   └── About.css
│       │   │   │
│       │   │   ├── 📁 Contact/
│       │   │   │   ├── ContactUs.js
│       │   │   │   └── Contact.css
│       │   │   │
│       │   │   ├── 📁 ShippingReturns/
│       │   │   │   ├── ShippingReturns.js
│       │   │   │   └── ShippingReturns.css
│       │   │   │
│       │   │   └── 📁 Static/
│       │   │       ├── Careers.js
│       │   │       ├── PrivacyPolicy.js
│       │   │       └── TermsConditions.js
│       │   │
│       │   └── 📁 components/               # Website components
│       │       ├── Header/
│       │       ├── Footer/
│       │       ├── ProductCard/
│       │       ├── ProductSlider/
│       │       ├── TrackOrder/
│       │       ├── ProtectedRoute.js
│       │       ├── ScrollToTop.js
│       │       ├── SplashScreen/
│       │       └── ... (more components)
│       │
│       └── 📁 admin/                        # Admin panel (38 files)
│           │
│           ├── 📄 admin.css                 # Global admin styles
│           │
│           ├── 📁 layouts/
│           │   └── AdminLayout.js           # Admin panel layout
│           │
│           ├── 📁 components/
│           │   ├── AdminRoute.js            # Protected admin routes
│           │   ├── AdminPlaceholder.js      # Placeholder pages
│           │   ├── AdminPagination.js       # Pagination component
│           │   └── Sidebar.js               # Admin sidebar
│           │
│           └── 📁 pages/
│               │
│               ├── 📁 Auth/
│               │   └── AdminLogin.js        # Admin login
│               │
│               ├── 📁 Dashboard/
│               │   ├── Dashboard.js         # Main dashboard
│               │   └── Dashboard.css
│               │
│               ├── 📁 Products/
│               │   ├── ProductList.js       # Product management
│               │   ├── ProductAddEdit.js    # Add/Edit product
│               │   └── Products.css
│               │
│               ├── 📁 Categories/
│               │   ├── CategoryList.js      # Category management
│               │   ├── CategoryAddEdit.js   # Add/Edit category
│               │   └── Categories.css
│               │
│               ├── 📁 Orders/
│               │   ├── OrderList.js         # Order management
│               │   ├── OrderDetails.js      # Order details
│               │   └── Orders.css
│               │
│               ├── 📁 Users/
│               │   ├── UserList.js          # Customer management
│               │   ├── StaffList.js         # Staff management
│               │   └── Users.css
│               │
│               ├── 📁 Inventory/
│               │   ├── InventoryManagement.js  # Stock management
│               │   ├── Inventory.css
│               │   └── README.md
│               │
│               ├── 📁 Coupons/
│               │   ├── CouponList.js        # Coupon management
│               │   ├── CouponAddEdit.js     # Add/Edit coupon
│               │   └── Coupons.css
│               │
│               ├── 📁 Reviews/
│               │   ├── ReviewList.js        # Review management
│               │   └── Reviews.css
│               │
│               ├── 📁 Blogs/
│               │   ├── BlogList.js          # Blog management
│               │   ├── BlogAddEdit.js       # Add/Edit blog
│               │   └── Blogs.css
│               │
│               ├── 📁 Reports/
│               │   ├── ReportsDashboard.js  # Reports overview
│               │   ├── SalesReports.js      # Sales analytics
│               │   ├── OrderReports.js      # Order analytics
│               │   ├── ProductReports.js    # Product analytics
│               │   └── Reports.css
│               │
│               └── 📁 Settings/
│                   ├── Settings.js          # Site settings
│                   └── Settings.css
│
└── 📁 backend/                              # Backend API server
    │
    ├── 📄 package.json                      # Backend dependencies
    ├── 📄 package-lock.json                 # Backend lock file
    ├── 📄 server.js                         # Server entry point
    ├── 📄 .env                              # Environment variables
    ├── 📄 INVENTORY_BACKEND_GUIDE.md       # Backend inventory guide
    │
    ├── 📁 src/
    │   │
    │   ├── 📄 app.js                        # Express app configuration
    │   │
    │   ├── 📁 config/
    │   │   └── db.js                        # MongoDB connection
    │   │
    │   ├── 📁 models/                       # Database schemas (12 models)
    │   │   ├── User.js                      # User model
    │   │   ├── Product.js                   # Product model
    │   │   ├── ProductInventory.js          # Inventory tracking
    │   │   ├── CartReservation.js           # Cart reservations
    │   │   ├── Order.js                     # Order model
    │   │   ├── Category.js                  # Category model
    │   │   ├── Coupon.js                    # Coupon model
    │   │   ├── Review.js                    # Review model
    │   │   ├── Blog.js                      # Blog model
    │   │   ├── Address.js                   # Address model
    │   │   ├── Otp.js                       # OTP model
    │   │   └── SiteConfig.js                # Site configuration
    │   │
    │   ├── 📁 controllers/                  # Business logic (11 controllers)
    │   │   ├── AuthController.js            # Authentication
    │   │   ├── ProductController.js         # Product management
    │   │   ├── InventoryController.js       # Inventory management
    │   │   ├── OrderController.js           # Order processing
    │   │   ├── CategoryController.js        # Category management
    │   │   ├── UserController.js            # User management
    │   │   ├── CouponController.js          # Coupon management
    │   │   ├── ReviewController.js          # Review management
    │   │   ├── BlogController.js            # Blog management
    │   │   ├── ReportController.js          # Analytics & reports
    │   │   └── SiteConfigController.js      # Site settings
    │   │
    │   ├── 📁 routes/                       # API routes (14 route files)
    │   │   ├── authRoutes.js                # /api/auth
    │   │   ├── productRoutes.js             # /api/products
    │   │   ├── inventoryRoutes.js           # /api/inventory
    │   │   ├── orderRoutes.js               # /api/orders
    │   │   ├── categoryRoutes.js            # /api/categories
    │   │   ├── userRoutes.js                # /api/users
    │   │   ├── adminRoutes.js               # /api/admin
    │   │   ├── couponRoutes.js              # /api/coupons
    │   │   ├── reviewRoutes.js              # /api/reviews
    │   │   ├── blogRoutes.js                # /api/blogs
    │   │   ├── reportRoutes.js              # /api/reports
    │   │   ├── addressRoutes.js             # /api/addresses
    │   │   ├── uploadRoutes.js              # /api/upload
    │   │   └── siteConfigRoutes.js          # /api/settings
    │   │
    │   ├── 📁 middleware/
    │   │   └── auth.js                      # JWT authentication
    │   │
    │   ├── 📁 services/
    │   │   └── emailService.js              # Email sending
    │   │
    │   └── 📁 templates/
    │       └── emailTemplates.js            # Email templates
    │
    ├── 📁 uploads/                          # Uploaded files storage
    │   ├── products/
    │   ├── categories/
    │   ├── blogs/
    │   └── ... (other uploads)
    │
    └── 📁 utility-scripts/                  # Helper scripts
        ├── createAdmin.js                   # Create admin user
        ├── createSimpleAdmin.js             # Create simple admin
        ├── fixAdminRole.js                  # Fix admin roles
        ├── reset_admin_password.js          # Reset admin password
        ├── seed.js                          # Seed products
        ├── seedBlogs.js                     # Seed blogs
        ├── seedCoupons.js                   # Seed coupons
        ├── seedProImages.js                 # Seed product images
        ├── update-products-discount.js      # Update discounts
        ├── checkData.js                     # Check database
        ├── check_users.js                   # Check users
        ├── test_email_real.js               # Test email
        └── test_otp.js                      # Test OTP
```

---

## 📊 File Count Summary

### Frontend
- **Total Files:** ~160+ files
- **Pages:** 30+ pages
- **Components:** 50+ components
- **Context Providers:** 4
- **Services:** 3

### Backend
- **Total Files:** ~60 files
- **Models:** 12 database schemas
- **Controllers:** 11 business logic files
- **Routes:** 14 API route files
- **Utility Scripts:** 13 helper scripts

### Documentation
- **Total Docs:** 5 markdown files
- PROJECT_OVERVIEW.md
- FILE_STRUCTURE.md
- INVENTORY_SYSTEM_SUMMARY.md
- INVENTORY_QUICK_REFERENCE.md
- REVIEWS_IMPLEMENTATION.md

---

## 🔑 Key File Locations

### Configuration Files
- Frontend config: `/package.json`
- Backend config: `/backend/package.json`
- Environment: `/backend/.env`
- Database: `/backend/src/config/db.js`

### Entry Points
- Frontend: `/src/index.js`
- Backend: `/backend/server.js`
- App routing: `/src/App.js`
- API setup: `/backend/src/app.js`

### Core Features
- Shopping cart: `/src/context/ShopContext.js`
- Authentication: `/src/context/AuthContext.js`
- Inventory: `/backend/src/controllers/InventoryController.js`
- Orders: `/backend/src/controllers/OrderController.js`

---

## 📈 Total Project Size

- **Total Lines of Code:** ~15,000+ lines
- **Total Files:** 220+ files
- **Total Directories:** 50+ folders
- **Dependencies:** 1,731 packages (frontend + backend)

---

**Last Updated:** February 6, 2026

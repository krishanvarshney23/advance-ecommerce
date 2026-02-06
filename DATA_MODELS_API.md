# 📊 Data Models & API Reference

## 🗄️ Database Models

### 1. User Model
**Collection:** `users`

```javascript
{
  _id: ObjectId,
  name: String,
  email: String (unique, required),
  password: String (hashed),
  phone: String,
  role: String (enum: ['customer', 'admin', 'super_admin']),
  isActive: Boolean (default: true),
  wishlist: [ObjectId] (ref: 'Product'),
  createdAt: Date,
  updatedAt: Date
}
```

### 2. Product Model
**Collection:** `products`

```javascript
{
  _id: ObjectId,
  name: String (required),
  slug: String (unique),
  description: String,
  shortDescription: String,
  category: ObjectId (ref: 'Category'),
  price: Number (required),
  salePrice: Number,
  discount: Number,
  images: [String],
  variants: [{
    color: String,
    size: String,
    sku: String,
    stock: Number,
    price: Number
  }],
  tags: [String],
  status: String (enum: ['active', 'inactive', 'draft']),
  featured: Boolean,
  rating: Number,
  reviewCount: Number,
  createdAt: Date,
  updatedAt: Date
}
```

### 3. ProductInventory Model
**Collection:** `productinventories`

```javascript
{
  _id: ObjectId,
  productId: ObjectId (ref: 'Product', required),
  productName: String,
  category: String,
  variants: [{
    variantId: ObjectId,
    color: String,
    size: String,
    sku: String (unique, required),
    stock: Number (default: 0),
    reserved: Number (default: 0),
    lowStockThreshold: Number (default: 10)
  }],
  history: [{
    action: String (enum: ['RESERVED', 'RELEASED', 'DEDUCTED', 'RESTORED', 'ADDED', 'UPDATED']),
    variantId: ObjectId,
    sku: String,
    quantity: Number,
    previousStock: Number,
    newStock: Number,
    reason: String,
    adminName: String,
    orderId: String,
    date: Date (default: Date.now)
  }],
  createdAt: Date,
  updatedAt: Date
}
```

### 4. CartReservation Model
**Collection:** `cartreservations`

```javascript
{
  _id: ObjectId,
  userId: String,
  sessionId: String,
  items: [{
    productId: ObjectId (ref: 'Product'),
    variantId: ObjectId,
    sku: String,
    quantity: Number
  }],
  expiresAt: Date (TTL index - auto-delete),
  status: String (enum: ['ACTIVE', 'EXPIRED', 'CONVERTED', 'CANCELLED']),
  createdAt: Date,
  updatedAt: Date
}
```

### 5. Order Model
**Collection:** `orders`

```javascript
{
  _id: ObjectId,
  orderId: String (unique, auto-generated),
  userId: ObjectId (ref: 'User', required),
  items: [{
    productId: ObjectId (ref: 'Product'),
    name: String,
    image: String,
    variant: {
      color: String,
      size: String,
      sku: String
    },
    quantity: Number,
    price: Number,
    total: Number
  }],
  shippingAddress: {
    name: String,
    phone: String,
    address: String,
    city: String,
    state: String,
    pincode: String,
    country: String
  },
  paymentMethod: String,
  paymentStatus: String (enum: ['pending', 'paid', 'failed', 'refunded']),
  orderStatus: String (enum: ['pending', 'confirmed', 'processing', 'shipped', 'delivered', 'cancelled']),
  subtotal: Number,
  discount: Number,
  shippingCharges: Number,
  total: Number,
  couponCode: String,
  trackingNumber: String,
  notes: String,
  createdAt: Date,
  updatedAt: Date
}
```

### 6. Category Model
**Collection:** `categories`

```javascript
{
  _id: ObjectId,
  name: String (required, unique),
  slug: String (unique),
  description: String,
  image: String,
  status: String (enum: ['active', 'inactive']),
  productCount: Number (default: 0),
  createdAt: Date,
  updatedAt: Date
}
```

### 7. Coupon Model
**Collection:** `coupons`

```javascript
{
  _id: ObjectId,
  code: String (unique, required, uppercase),
  description: String,
  type: String (enum: ['percentage', 'fixed', 'free_shipping']),
  value: Number (required),
  minOrderValue: Number,
  maxDiscount: Number,
  usageLimit: Number,
  usedCount: Number (default: 0),
  validFrom: Date,
  validUntil: Date,
  status: String (enum: ['active', 'inactive', 'expired']),
  applicableCategories: [ObjectId] (ref: 'Category'),
  applicableProducts: [ObjectId] (ref: 'Product'),
  createdAt: Date,
  updatedAt: Date
}
```

### 8. Review Model
**Collection:** `reviews`

```javascript
{
  _id: ObjectId,
  productId: ObjectId (ref: 'Product', required),
  userId: ObjectId (ref: 'User', required),
  userName: String,
  rating: Number (required, min: 1, max: 5),
  title: String,
  comment: String,
  images: [String],
  verified: Boolean (default: false),
  status: String (enum: ['pending', 'approved', 'rejected']),
  helpful: Number (default: 0),
  createdAt: Date,
  updatedAt: Date
}
```

### 9. Blog Model
**Collection:** `blogs`

```javascript
{
  _id: ObjectId,
  title: String (required),
  slug: String (unique),
  content: String (required),
  excerpt: String,
  image: String,
  category: String,
  tags: [String],
  author: String,
  status: String (enum: ['draft', 'published', 'archived']),
  views: Number (default: 0),
  createdAt: Date,
  updatedAt: Date
}
```

### 10. Address Model
**Collection:** `addresses`

```javascript
{
  _id: ObjectId,
  userId: ObjectId (ref: 'User', required),
  name: String (required),
  phone: String (required),
  address: String (required),
  city: String (required),
  state: String (required),
  pincode: String (required),
  country: String (default: 'India'),
  isDefault: Boolean (default: false),
  type: String (enum: ['home', 'work', 'other']),
  createdAt: Date,
  updatedAt: Date
}
```

### 11. OTP Model
**Collection:** `otps`

```javascript
{
  _id: ObjectId,
  email: String (required),
  otp: String (required),
  expiresAt: Date (TTL index - auto-delete),
  verified: Boolean (default: false),
  createdAt: Date
}
```

### 12. SiteConfig Model
**Collection:** `siteconfigs`

```javascript
{
  _id: ObjectId,
  key: String (unique, required),
  value: Mixed,
  category: String,
  description: String,
  createdAt: Date,
  updatedAt: Date
}
```

---

## 🔌 API Endpoints Reference

### Authentication (`/api/auth`)

#### POST `/api/auth/signup`
Register a new user
```json
Request: {
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "phone": "9876543210"
}
Response: {
  "success": true,
  "token": "jwt_token",
  "user": { ... }
}
```

#### POST `/api/auth/login`
Login user
```json
Request: {
  "email": "john@example.com",
  "password": "password123"
}
Response: {
  "success": true,
  "token": "jwt_token",
  "user": { ... }
}
```

#### POST `/api/auth/forgot-password`
Request password reset OTP
```json
Request: {
  "email": "john@example.com"
}
Response: {
  "success": true,
  "message": "OTP sent to email"
}
```

#### POST `/api/auth/verify-otp`
Verify OTP
```json
Request: {
  "email": "john@example.com",
  "otp": "123456"
}
Response: {
  "success": true,
  "message": "OTP verified"
}
```

#### POST `/api/auth/reset-password`
Reset password
```json
Request: {
  "email": "john@example.com",
  "otp": "123456",
  "newPassword": "newpassword123"
}
Response: {
  "success": true,
  "message": "Password reset successful"
}
```

---

### Products (`/api/products`)

#### GET `/api/products`
Get all products (with filters)
```
Query params:
- category: ObjectId
- minPrice: Number
- maxPrice: Number
- search: String
- sort: String (price_asc, price_desc, newest, rating)
- page: Number
- limit: Number
```

#### GET `/api/products/:id`
Get single product

#### POST `/api/products` (Admin)
Create product

#### PUT `/api/products/:id` (Admin)
Update product

#### DELETE `/api/products/:id` (Admin)
Delete product

---

### Inventory (`/api/inventory`)

#### GET `/api/inventory` (Admin)
Get all inventory

#### GET `/api/inventory/product/:id` (Admin)
Get product inventory

#### GET `/api/inventory/check/:productId/variant/:variantId`
Check variant availability
```
Query params:
- quantity: Number (default: 1)
```

#### POST `/api/inventory/reserve`
Reserve stock for cart
```json
Request: {
  "userId": "user123",
  "sessionId": "session123",
  "items": [{
    "productId": "prod123",
    "variantId": "var123",
    "sku": "TS-BLK-M",
    "quantity": 2
  }]
}
```

#### POST `/api/inventory/release`
Release reserved stock
```json
Request: {
  "userId": "user123",
  "sessionId": "session123"
}
```

#### POST `/api/inventory/deduct`
Deduct stock (order placed)
```json
Request: {
  "orderId": "order123",
  "userId": "user123",
  "sessionId": "session123",
  "items": [...]
}
```

#### POST `/api/inventory/restore`
Restore stock (order cancelled)
```json
Request: {
  "orderId": "order123",
  "items": [...]
}
```

#### PUT `/api/inventory/product/:id/variant/:variantId` (Admin)
Update stock manually
```json
Request: {
  "quantity": 100,
  "reason": "New stock received",
  "adminName": "Admin Name"
}
```

#### GET `/api/inventory/product/:id/history` (Admin)
Get inventory history

#### GET `/api/inventory/alerts/low-stock` (Admin)
Get low stock alerts

#### GET `/api/inventory/alerts/out-of-stock` (Admin)
Get out of stock products

---

### Orders (`/api/orders`)

#### GET `/api/orders`
Get user orders (authenticated)

#### GET `/api/orders/all` (Admin)
Get all orders

#### GET `/api/orders/:id`
Get order details

#### POST `/api/orders`
Create order
```json
Request: {
  "items": [...],
  "shippingAddress": {...},
  "paymentMethod": "cod",
  "couponCode": "SAVE10"
}
```

#### PUT `/api/orders/:id` (Admin)
Update order status
```json
Request: {
  "orderStatus": "shipped",
  "trackingNumber": "TRACK123"
}
```

---

### Categories (`/api/categories`)

#### GET `/api/categories`
Get all categories

#### GET `/api/categories/:id`
Get single category

#### POST `/api/categories` (Admin)
Create category

#### PUT `/api/categories/:id` (Admin)
Update category

#### DELETE `/api/categories/:id` (Admin)
Delete category

---

### Coupons (`/api/coupons`)

#### GET `/api/coupons` (Admin)
Get all coupons

#### POST `/api/coupons/validate`
Validate coupon code
```json
Request: {
  "code": "SAVE10",
  "orderValue": 1000,
  "items": [...]
}
```

#### POST `/api/coupons` (Admin)
Create coupon

#### PUT `/api/coupons/:id` (Admin)
Update coupon

#### DELETE `/api/coupons/:id` (Admin)
Delete coupon

---

### Reviews (`/api/reviews`)

#### GET `/api/reviews/product/:id`
Get product reviews

#### POST `/api/reviews`
Submit review (authenticated)
```json
Request: {
  "productId": "prod123",
  "rating": 5,
  "title": "Great product!",
  "comment": "Loved it!",
  "images": [...]
}
```

#### PUT `/api/reviews/:id` (Admin)
Update review status
```json
Request: {
  "status": "approved"
}
```

#### DELETE `/api/reviews/:id` (Admin)
Delete review

---

### Blogs (`/api/blogs`)

#### GET `/api/blogs`
Get all blogs

#### GET `/api/blogs/:id`
Get single blog

#### POST `/api/blogs` (Admin)
Create blog

#### PUT `/api/blogs/:id` (Admin)
Update blog

#### DELETE `/api/blogs/:id` (Admin)
Delete blog

---

### Users (`/api/users`)

#### GET `/api/users/profile` (Authenticated)
Get user profile

#### PUT `/api/users/profile` (Authenticated)
Update user profile

#### GET `/api/users` (Admin)
Get all users

#### PUT `/api/users/:id` (Admin)
Update user

---

### Addresses (`/api/addresses`)

#### GET `/api/addresses` (Authenticated)
Get user addresses

#### POST `/api/addresses` (Authenticated)
Create address

#### PUT `/api/addresses/:id` (Authenticated)
Update address

#### DELETE `/api/addresses/:id` (Authenticated)
Delete address

---

### Reports (`/api/reports`)

#### GET `/api/reports/sales` (Admin)
Get sales reports
```
Query params:
- startDate: Date
- endDate: Date
- groupBy: String (day, week, month)
```

#### GET `/api/reports/orders` (Admin)
Get order reports

#### GET `/api/reports/products` (Admin)
Get product performance reports

---

### Settings (`/api/settings`)

#### GET `/api/settings` (Admin)
Get all settings

#### PUT `/api/settings/:key` (Admin)
Update setting

---

## 🔐 Authentication

All authenticated endpoints require JWT token in header:
```
Authorization: Bearer <token>
```

Admin endpoints require admin role.

---

**Last Updated:** February 6, 2026

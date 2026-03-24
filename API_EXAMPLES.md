# SmartStore API Examples

## 🔐 Authentication Endpoints

### Register New User
```bash
POST /api/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "securePassword123",
  "confirmPassword": "securePassword123"
}

Response (201):
{
  "message": "User registered successfully",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "user"
  }
}
```

### Login User
```bash
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "securePassword123"
}

Response (200):
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "user"
  }
}
```

### Get Current User
```bash
GET /api/auth/me
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

Response (200):
{
  "message": "User profile retrieved",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "user",
    "purchaseHistory": [...],
    "viewedProducts": [...]
  }
}
```

## 📦 Product Endpoints

### Get All Products
```bash
GET /api/products?search=headphones&category=Electronics&minPrice=0&maxPrice=100&page=1&limit=10

Response (200):
{
  "message": "Products retrieved successfully",
  "products": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "title": "Wireless Bluetooth Headphones",
      "description": "High-quality wireless headphones...",
      "price": 79.99,
      "category": "Electronics",
      "image": "https://via.placeholder.com/300",
      "stock": 50,
      "rating": 4.5,
      "reviews": [...]
    }
  ],
  "pagination": {
    "total": 50,
    "page": 1,
    "limit": 10,
    "pages": 5
  }
}
```

### Get Product by ID
```bash
GET /api/products/507f1f77bcf86cd799439011

Response (200):
{
  "message": "Product retrieved successfully",
  "product": {
    "_id": "507f1f77bcf86cd799439011",
    "title": "Wireless Bluetooth Headphones",
    "description": "High-quality wireless headphones with noise cancellation",
    "price": 79.99,
    "category": "Electronics",
    "image": "https://via.placeholder.com/300",
    "stock": 50,
    "rating": 4.5,
    "reviews": [
      {
        "_id": "507f1f77bcf86cd799439012",
        "userName": "user@example.com",
        "rating": 5,
        "comment": "Great product!",
        "createdAt": "2024-01-20T10:30:00Z"
      }
    ],
    "tags": ["wireless", "audio", "headphones"]
  }
}
```

### Get Categories
```bash
GET /api/products/categories

Response (200):
{
  "message": "Categories retrieved successfully",
  "categories": [
    "Beauty",
    "Books",
    "Clothing",
    "Electronics",
    "Food",
    "Home & Garden",
    "Sports",
    "Toys"
  ]
}
```

### Add Review to Product
```bash
POST /api/products/507f1f77bcf86cd799439011/reviews
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "rating": 5,
  "comment": "Excellent product, highly recommended!"
}

Response (201):
{
  "message": "Review added successfully",
  "product": {
    "_id": "507f1f77bcf86cd799439011",
    "title": "Wireless Bluetooth Headphones",
    ...
    "rating": 4.7,
    "reviews": [...]
  }
}
```

## 🛒 Order Endpoints

### Create Order
```bash
POST /api/orders
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "items": [
    {
      "productId": "507f1f77bcf86cd799439011",
      "title": "Wireless Bluetooth Headphones",
      "price": 79.99,
      "quantity": 2,
      "category": "Electronics"
    }
  ],
  "totalPrice": 175.98,
  "shippingAddress": {
    "street": "123 Main St",
    "city": "New York",
    "state": "NY",
    "zipCode": "10001",
    "country": "USA"
  },
  "paymentMethod": "credit_card"
}

Response (201):
{
  "message": "Order created successfully",
  "order": {
    "_id": "507f1f77bcf86cd799439020",
    "userId": "507f1f77bcf86cd799439011",
    "items": [...],
    "totalPrice": 175.98,
    "status": "pending",
    "shippingAddress": {...},
    "paymentMethod": "credit_card",
    "createdAt": "2024-01-20T10:30:00Z"
  }
}
```

### Get User Orders
```bash
GET /api/orders
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

Response (200):
{
  "message": "Orders retrieved successfully",
  "orders": [
    {
      "_id": "507f1f77bcf86cd799439020",
      "userId": "507f1f77bcf86cd799439011",
      "items": [...],
      "totalPrice": 175.98,
      "status": "processing",
      "createdAt": "2024-01-20T10:30:00Z"
    }
  ]
}
```

### Get Specific Order
```bash
GET /api/orders/507f1f77bcf86cd799439020
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

Response (200):
{
  "message": "Order retrieved successfully",
  "order": {...}
}
```

### Update Order Status (Admin)
```bash
PATCH /api/orders/507f1f77bcf86cd799439020/status
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "status": "shipped"
}

Response (200):
{
  "message": "Order status updated successfully",
  "order": {...}
}
```

## 👨‍💼 Admin Endpoints

### Get All Products (Admin)
```bash
GET /api/admin/products?page=1&limit=20
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
(User must have role: "admin")

Response (200):
{
  "message": "All products retrieved successfully",
  "products": [...]
}
```

### Create Product (Admin)
```bash
POST /api/admin/products
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "title": "New Product",
  "description": "Product description",
  "price": 99.99,
  "category": "Electronics",
  "stock": 100,
  "image": "https://url-to-image.jpg",
  "tags": ["new", "electronics"]
}

Response (201):
{
  "message": "Product created successfully",
  "product": {...}
}
```

### Update Product (Admin)
```bash
PUT /api/admin/products/507f1f77bcf86cd799439011
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "title": "Updated Product",
  "price": 89.99,
  "stock": 150
}

Response (200):
{
  "message": "Product updated successfully",
  "product": {...}
}
```

### Delete Product (Admin)
```bash
DELETE /api/admin/products/507f1f77bcf86cd799439011
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

Response (200):
{
  "message": "Product deleted successfully",
  "product": {...}
}
```

### Get Dashboard Statistics (Admin)
```bash
GET /api/admin/stats
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

Response (200):
{
  "message": "Dashboard statistics retrieved",
  "stats": {
    "totalProducts": 10,
    "totalUsers": 3,
    "totalOrders": 25,
    "totalRevenue": 2500.50
  }
}
```

## 🤖 Recommendation Endpoints

### Get Personalized Recommendations
```bash
GET /api/recommendations?limit=10
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
(Optional - works without auth but shows popular products)

Response (200):
{
  "message": "Personalized recommendations retrieved",
  "recommendations": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "title": "Recommended Product",
      ...
    }
  ]
}
```

### Get Similar Products
```bash
GET /api/recommendations/similar/507f1f77bcf86cd799439011?limit=6

Response (200):
{
  "message": "Similar products retrieved",
  "recommendations": [...]
}
```

### Get Recently Viewed
```bash
GET /api/recommendations/recently-viewed?limit=6
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

Response (200):
{
  "message": "Recently viewed products retrieved",
  "recommendations": [...]
}
```

## ⚠️ Error Responses

### 400 Bad Request
```bash
{
  "message": "All fields are required"
}
```

### 401 Unauthorized
```bash
{
  "message": "Invalid email or password"
}
```

### 403 Forbidden
```bash
{
  "message": "Admin access required"
}
```

### 404 Not Found
```bash
{
  "message": "Product not found"
}
```

### 409 Conflict
```bash
{
  "message": "Email already registered"
}
```

### 500 Internal Server Error
```bash
{
  "message": "Error message here",
  "error": "Error details"
}
```

## 🧪 cURL Examples

### Register User
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "securePassword123",
    "confirmPassword": "securePassword123"
  }'
```

### Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "securePassword123"
  }'
```

### Get Products
```bash
curl http://localhost:5000/api/products?page=1&limit=10
```

### Get Product
```bash
curl http://localhost:5000/api/products/507f1f77bcf86cd799439011
```

### Add Review
```bash
curl -X POST http://localhost:5000/api/products/507f1f77bcf86cd799439011/reviews \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "rating": 5,
    "comment": "Great product!"
  }'
```

### Create Order
```bash
curl -X POST http://localhost:5000/api/orders \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "items": [...],
    "totalPrice": 175.98,
    "shippingAddress": {...},
    "paymentMethod": "credit_card"
  }'
```

---

For more information, visit [API Documentation](./docs/SETUP.md)

# MongoDB Product Catalog API

A high-performance Product Catalog REST API built with Node.js, Express, and MongoDB. Supports advanced filtering, text search, and full CRUD operations.

## Features
- **Full CRUD**: Create, Read, Update, and Delete products.
- **Advanced Search**: Text search across product names and descriptions.
- **Filtering**: Filter by category and price range.
- **Sorting**: Sort by price, date, and more.
- **Validation**: Schema-level validation for product data.

## Setup

1. **Install Dependencies**:
   ```bash
   npm install
   ```

2. **Environment Variables**:
   Create a `.env` file in the root directory:
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/product_catalog
   ```

3. **Run the Server**:
   ```bash
   node server.js
   ```

## Queries & API Documentation

### 1. Create Product
**Endpoint**: `POST /api/products`  
**Body**:
```json
{
  "name": "Mechanical Keyboard",
  "description": "RGB Backlit tactile mechanical keyboard",
  "price": 89.99,
  "category": "Electronics",
  "stock": 50
}
```

### 2. Get Products (Search & Filter)
**Endpoint**: `GET /api/products`

#### Usage Examples:

- **Search by keyword**:  
  `GET /api/products?search=keyboard`
  
- **Filter by category**:  
  `GET /api/products?category=Electronics`

- **Filter by price range**:  
  `GET /api/products?minPrice=50&maxPrice=150`

- **Combining search and filters**:  
  `GET /api/products?search=keyboard&minPrice=50&category=Electronics`

- **Sorting**:  
  `GET /api/products?sort=price` (Ascending)  
  `GET /api/products?sort=-price` (Descending)  
  `GET /api/products?sort=-createdAt` (Newest first)

### 3. Get Single Product
**Endpoint**: `GET /api/products/:id`

### 4. Update Product
**Endpoint**: `PUT /api/products/:id`

### 5. Delete Product
**Endpoint**: `DELETE /api/products/:id`

---
Built with ❤️ for rapid product management.

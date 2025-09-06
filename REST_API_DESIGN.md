# InventoryPro REST API Design

## Cover Page
**Course:** Advanced Python Programming  
**Assignment:** Week 1 Project – REST API Design Fundamentals  
**Name:** Mariam Abu  
**Submission Date:** 6th September, 2025  


## Executive Summary
This document describes the API design for **InventoryPro**, which is an inventory management system created to help African retail businesses. The API follows REST principles. It ensures clear resource modeling, easy-to-use endpoints, and reliable error handling.


## Business Domain Analysis
The core business entities identified include:
- **Products**: Items tracked in inventory.
- **Categories**: Logical grouping of products.
- **Suppliers**: Entities providing products to stores.
- **Stores/Locations**: Physical retail outlets managing stock levels.

### Relationships
- A Category can have many Products (**one-to-many**).
- A Supplier can provide many Products (**one-to-many**).
- A Store manages many Products via Stock Levels (**many-to-many with quantity attributes**).

### Critical Business Operations
- Adding, updating, and removing products.
- Grouping products by categories.
- Tracking stock levels across multiple locations.
- Managing supplier information and product sourcing.


## Resource Specifications

### 1. Product
- **Attributes**: product_id (UUID), name (string), description (string), price (decimal), category_id (UUID), supplier_id (UUID).
- **Relationships**: Belongs to Category; supplied by Supplier.
- **Constraints**: Price must be ≥ 0.

### 2. Category
- **Attributes**: category_id (UUID), name (string), description (string).
- **Relationships**: Has many Products.

### 3. Supplier
- **Attributes**: supplier_id (UUID), name (string), contact_email (string), phone (string), address (string).
- **Relationships**: Supplies many Products.

### 4. Store/Stock
- **Attributes**: store_id (UUID), name (string), location (string).
- **Relationships**: Manages Products through stock levels.

### 5. StockLevel (association resource)
- **Attributes**: stock_id (UUID), product_id (UUID), store_id (UUID), quantity (integer).
- **Relationships**: Links Products to Stores.
- **Constraints**: Quantity ≥ 0.


## Endpoint Documentation

| Resource   | Operation             | HTTP Method | URI Pattern                | Request Body        | Success Response       | Error Response |
|------------|----------------------|-------------|----------------------------|---------------------|------------------------|----------------|
| Product    | Create Product        | POST        | /products                  | {name, description, price, category_id, supplier_id} | 201 Created + Product | 400 Bad Request |
| Product    | Retrieve All Products | GET         | /products                  | None                | 200 OK + [Products]    | 404 Not Found  |
| Product    | Retrieve Product      | GET         | /products/{id}             | None                | 200 OK + Product       | 404 Not Found  |
| Product    | Update Product        | PUT         | /products/{id}             | {fields to update}  | 200 OK + Updated Product | 400 Bad Request |
| Product    | Delete Product        | DELETE      | /products/{id}             | None                | 204 No Content         | 404 Not Found  |
| Category   | CRUD operations       | POST/GET/PUT/DELETE | /categories, /categories/{id} | ... | ... | ... |
| Supplier   | CRUD operations       | POST/GET/PUT/DELETE | /suppliers, /suppliers/{id}   | ... | ... | ... |
| Store      | CRUD operations       | POST/GET/PUT/DELETE | /stores, /stores/{id}         | ... | ... | ... |
| StockLevel | CRUD operations       | POST/GET/PUT/DELETE | /stock-levels, /stock-levels/{id} | ... | ... | ... |


## Advanced Features
- **Filter Products by Category**: `GET /categories/{id}/products`
- **Filter Products by Supplier**: `GET /suppliers/{id}/products`
- **Stock Levels per Store**: `GET /stores/{id}/stock`
- **Bulk Product Upload**: `POST /products/bulk`
- **Search Products**: `GET /products?search={query}`



## Design Rationale
The design focuses on REST compliance, clear resource naming, and scalability. The entities and relationships reflect real-world inventory practices in retail, making them relevant for African retail businesses. Features such as filtering and bulk operations help larger organizations work more efficiently.


## AI Usage Statement
I used AI (ChatGPT) to explain into details the project reguirement since I could not find the rubrics. So ChatGPT explained the project requirement for me.
Prompt Used: Could you explain into details what I need to do in this assignment to possibly get a perfect score?

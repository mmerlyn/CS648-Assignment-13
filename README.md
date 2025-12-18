# CS648 Assignment 13 - Product Inventory Management System

A full-stack MERN (MongoDB, Express, React, Node.js) web application for managing product inventory with complete CRUD functionality.

**Course:** CS 648 - Advanced Topics in Web and Mobile Applications
**University:** San Diego State University (SDSU)
**Author:** Merlyn Mercylona M

## Tech Stack

| Layer    | Technology                      |
| -------- | ------------------------------- |
| Frontend | React 18, Bootstrap 4, jQuery   |
| Backend  | Node.js, Express                |
| Database | MongoDB Atlas with Mongoose ODM |

## Features

- **Create** - Add new products with ID, name, category, price, and stock status
- **Read** - View all products in a responsive table
- **Update** - Edit existing product information
- **Delete** - Remove products from inventory
- **Search** - Filter products by name in real-time

## API Endpoints

| Method | Endpoint              | Description            |
| ------ | --------------------- | ---------------------- |
| GET    | `/product/get/`       | Retrieve all products  |
| POST   | `/product/create`     | Create a new product   |
| POST   | `/product/update/:id` | Update a product by ID |
| GET    | `/product/delete/:id` | Delete a product by ID |

## Learnings

### 1. Full-Stack Architecture

- Understood how frontend (React) and backend (Node/Express) communicate via HTTP requests
- Learned the importance of CORS middleware for cross-origin requests between different ports (3000 and 3003)

### 2. MongoDB & Mongoose

- Set up a cloud-based MongoDB Atlas cluster
- Defined Mongoose schemas to enforce data structure
- Performed CRUD operations using Mongoose methods (`find`, `save`, `updateOne`, `deleteOne`)

### 3. RESTful API Design

- Created RESTful endpoints following standard conventions
- Used appropriate HTTP methods (GET for retrieval, POST for creation/updates)
- Handled route parameters for dynamic endpoints (`/product/update/:id`)

### 4. React State Management

- Managed application state in a parent component and passed data via props
- Used `componentDidMount` lifecycle method for initial data fetching
- Implemented controlled form inputs with state binding

### 5. Asynchronous JavaScript

- Used `fetch` API and `XMLHttpRequest` for HTTP requests
- Handled promises with `.then()` and error callbacks
- Updated UI state after async operations complete

### 6. Component-Based Architecture

- Broke down UI into reusable components (ProductTable, ProductRow, ProductForm, Filters)
- Passed callback functions as props for child-to-parent communication
- Used conditional rendering for dynamic form headers and button labels

### 7. Data Flow in React

- Understood unidirectional data flow (parent to child via props)
- Lifted state up to common ancestor for shared data
- Used callback props for events that modify parent state

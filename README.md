# React Product Inventory Management

_A full-stack MERN application for managing product inventory with CRUD operations, real-time filtering, and MongoDB Atlas integration._

## Overview

This project uses React for the frontend and Express/MongoDB for the backend. Users can create, view, update, and delete products. The app features a search filter and stores data in MongoDB Atlas.

## Technologies Used

- React 18.2.0
- Bootstrap 4.3.1
- Node.js with Express
- MongoDB Atlas with Mongoose
- Fetch API for HTTP requests

## What I Implemented

### Product Table Component (ProductTable.js)

- **Array Mapping**: Converted products object to array using `Object.keys().map()`
- **Filtering**: Filtered products by name using `indexOf()` method
- **Dynamic Rows**: Created ProductRow components for each matching product

### Product Row Component (ProductRow.js)

- **Event Handlers**: Used `onClick` for update and delete buttons
- **Props Usage**: Passed product data and callback functions via props
- **Conditional Rendering**: Displayed "Yes"/"No" for stock status

### Product Form Component (ProductForm.js)

- **Controlled Inputs**: Bound form inputs to component state
- **Form Handling**: Used `onSubmit` and `onChange` events
- **Dynamic Labels**: Changed button text based on add/update mode

### Search Filter (Filters.js)

- **Real-time Filtering**: Updated filter text on each keystroke
- **Props Callback**: Passed filter value to parent component

### REST API (server.js)

- **CRUD Endpoints**: Created GET and POST routes for products
- **Mongoose Models**: Defined schema for product data structure
- **CORS Setup**: Enabled cross-origin requests between ports

### State Management (Products.js)

- **Lifting State**: Managed all product data in parent component
- **Lifecycle Methods**: Fetched data on `componentDidMount`
- **Callback Props**: Handled child events through parent functions

## API Endpoints

| Method | Endpoint              | Description            |
| ------ | --------------------- | ---------------------- |
| GET    | `/product/get/`       | Get all products       |
| POST   | `/product/create`     | Create new product     |
| POST   | `/product/update/:id` | Update product by ID   |
| GET    | `/product/delete/:id` | Delete product by ID   |

## Learnings

- How React components share data through props
- Managing state in a parent component and passing it down
- Using `componentDidMount` for initial API calls
- Building REST APIs with Express and Mongoose
- Connecting React frontend to Node.js backend
- Handling form inputs with controlled components
- Filtering data in real-time using array methods
- Setting up CORS for cross-origin requests

---

**Course:** CS 648 - Modern Web Development Frameworks<br>
**University:** San Diego State University (SDSU)<br>
**Author:** Merlyn Mercylona M

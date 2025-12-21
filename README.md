# Inventory Application
A full server side inventory management web application built with Node.js, Express, and PostgreSQL, developed as part of The Odin Project Node.js curriculum. This project demonstrates backend fundamentals, relational database usage, routing, and CRUD operations for multiple entities. 

## 🚀 Project Summary
This Inventory Application allows users to manage categories and items for a store of your choice (e.g., groceries, electronics, toys).
It supports full CRUD (Create, Read, Update, Delete) operations for both categories and items through a web interface. 
The Odin Project

## 🎨 Live preview  ( Non-reponsive)
The server will take a few second to start as it'is deployed on free plan (Le serveur prendra un peu de temps pour demarer car l'app est deploye sur un plan gratuit de Render).
[See the apllication (Voir l'application)](https://shopy-items-inventory.onrender.com/)

## ✨ Key Features
- Express server handling structured routes for categories and items
- PostgreSQL database with proper relations (e.g., categories ➝ items)
- Full CRUD operations for:
- Viewing all categories and related items
- Creating new categories and new items
- Updating existing categories and items
- Deleting categories and items
- Thoughtful error and edge-case handling (e.g., what happens when deleting a category with existing items)
- UI for users to interact with the inventory in the browser
- Enhanced with additional features like database seeding and deployment

### 🧱 Technologies Used
- Node.js — backend runtime
- Express — MVC pattern
- PostgreSQL — relational database
- Raw SQL queries for database operations (no ORM)
- Middleware for parsing form data and serving routes

### 📌 Core Concepts & Learnings
- This project reinforced my skills in:
- Designing a relational data model with entities and constraints
- Structuring an Express app with routes, controllers, and views
- Writing raw SQL for CRUD operations and joining tables
- Handling user interactions for resource creation, updates, and deletion
- Applying server-side logic and state via database persistence
- Deploying a full backend application with a live database
- Thinking through edge cases like dependent records and deletion behavior 

## 📁 Project Structure
```
.
├── README.md
├── app.js
├── controllers
│   ├── categoriesController.js
│   ├── indexController.js
│   └── itemsController.js
├── db
│   ├── CategoryModel.js
│   ├── Database.js
│   ├── ItemModel.js
│   ├── pool.js
│   └── populateDb.js
├── errors
│   └── MyNotFoundError.js
├── eslint.config.js
├── package-lock.json
├── package.json
├── public
│   ├── 404.css
│   ├── CRUDconfirm.css
│   ├── logo.png
│   ├── noImage.jpg
│   └── styles.css
├── routes
│   ├── categoriesRouter.js
│   ├── indexRouter.js
│   └── itemsRouter.js
└── views
    ├── pages/
    └── partials/
```

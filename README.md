# Catfe ☕🍰  
Mobile Web Ordering System

Catfe is a **PHP-based mobile web application** for ordering food & beverages online.  
It lets customers browse products, place orders, and locate nearby Catfe outlets while providing an admin dashboard to manage products, categories, users, and orders.

---

## 🌟 Features

### Customer Features

- **Responsive UI (Mobile & Tablet)**
  - Optimised layouts for phones and tablets with clear sections and card-based design. 

- **User Registration & Login**
  - Register with **username, email, password, confirm password** with validation.
  - Login using **username or email + password**; successful login redirects to Home page. 

- **Home Page**
  - Top navigation bar with links to **Home, About, Products, Map, Cart, Profile**. 
  - Embedded **welcome video** with quick actions:
    - *Explore Products* → Products page  
    - *Learn More* → About page 
  - **Our Categories** horizontal list (Coffee, Tea, Frappé, Juices, Pastries).
  - **Featured Products** grid with image, name, description, price, and `Add to Cart`. 
  - Embedded **background audio** and footer with quick links and contact info.

- **Products Page**
  - Displays **all products** in grid view.
  - Search bar to filter products by name.
  - Category filter bar (Coffee, Frappe, Juices, Pastries, Tea).
  - Product cards with image, category, description, price and `Add to Cart`. 

- **Shopping Cart**
  - Shows added items with image, name, description, unit price, quantity, and total. 
  - Cart summary: subtotal, tax, total.
  - `Continue Shopping` → Products page.
  - `Proceed to Checkout` → Checkout page.
  - Empty state with `Browse Menu` button. 

- **Checkout & Orders**
  - Delivery information form:
    - Full Name, Email, Phone Number, Address, City, State, ZIP Code, Country. 
  - Payment methods: **Credit/Debit Card, PayPal, GrabPay**. 
  - Order summary: items, quantity, price, subtotal, tax, total.
  - Order confirmation page with:
    - Order ID, date, status, total amount
    - Item list with quantity and totals
    - Quick actions: `Back to Home`, `Continue Shopping`. 

- **Map / Store Locator**
  - Store locator page with:
    - Store address, phone, email, operating hours. 
  - OpenStreetMap-based map with Catfe store markers and adjustable zoom.  
  - `Get My Location`: shows route/distance from user to store on map.  
  - `Show Route`: opens Google Maps with navigation to the store. 

- **User Profile**
  - View account details: username, registration date, account type, email.  
  - Update profile info (username, email, password) with validation; success message on update. 
  - View **order history** (order number, date, status, total).  
  - Quick actions: `Shop Now`, `View Cart`, `Find Us`, `About Us`. 

---

### Admin Features

Accessible after logging in as admin (`admin` / `admin123` by default). 

- **Admin Dashboard**
  - Summary cards for: total users, total products, total categories, total orders.
  - Quick links to manage Products, Categories, Users, and Orders. 

- **Manage Products**
  - List of products with name, category, price, stock, availability, featured status, image, description.  
  - `Add Product` with validation:
    - Name (text)
    - Category (Coffee / Frappe / Juices / Pastries / Tea / etc.)
    - Price (RM, 2 decimal places)
    - Stock quantity (integer)
    - Available (Yes/No)
    - Featured (Yes/No)
    - Image URL (valid image path)
    - Description (text, any length) 
  - Edit / delete product actions. 

- **Manage Categories**
  - List of categories with ID, name, description, icon (Font Awesome), image.  
  - `Add Category` with validation and edit/delete actions. 

- **Manage Users**
  - List of users with ID, username, email, role, created date.  
  - Delete user (admin account is protected and excluded).

- **Manage Orders**
  - View orders with ID, customer, amount, status, date.  
  - Edit order status & delete order. 

---

## 📱 App Overview

| Page | Screenshot |
|------|------------|
| Home | ![Home](https://github.com/user-attachments/assets/fba29aec-b97f-42e0-bba6-3ae1149ebd78) <img width="1903" height="1029" alt="image" src="https://github.com/user-attachments/assets/57d8c3e1-3a95-4948-920d-ffe235e1e457" /> <img width="1902" height="1023" alt="image" src="https://github.com/user-attachments/assets/3eeabf9c-d340-4eda-9950-ba5d3eea20e3" /> <img width="1901" height="1028" alt="image" src="https://github.com/user-attachments/assets/9ab61ac3-d662-49af-aaac-6a14e538cb62" /> |
| Products | ![Products](https://github.com/user-attachments/assets/629ef97a-a705-47a3-99fa-4c683b8acc70) <img width="1899" height="1024" alt="image" src="https://github.com/user-attachments/assets/c67fec66-c753-44c5-8b7c-83b6beb2e26a" /> |
| About | ![About](https://github.com/user-attachments/assets/85bc26bb-a58b-400c-a07c-a09700809b36) <img width="1902" height="1029" alt="image" src="https://github.com/user-attachments/assets/dc14c0a1-7a38-4d31-b80a-06247eebfd29" /> <img width="1898" height="1023" alt="image" src="https://github.com/user-attachments/assets/fae5553e-af84-4ced-a0dc-48f08867ba4a" /> |
| Map | ![Map](https://github.com/user-attachments/assets/d3f520ce-24af-4c2d-aafc-626eb397c2d2) |
| Cart | ![Cart](https://github.com/user-attachments/assets/3e677392-535e-44ce-ba1e-9234f1a4ee24) |
| Checkout | ![Checkout](https://github.com/user-attachments/assets/eccf48c2-ba43-4a5f-ad07-f01095e4d03e) <img width="1895" height="1021" alt="image" src="https://github.com/user-attachments/assets/143d924b-71f2-42e0-8b57-785da35261c7" /> |
| Order Confirmation | ![Order Confirmation](https://github.com/user-attachments/assets/c6e34ede-e43a-43c3-9fab-30b2c1e1c9f4) |
| Profile | ![Profile](https://github.com/user-attachments/assets/9f78b421-479e-4d48-b919-df04c5ababf5) |
| Sign in | ![Sign in](https://github.com/user-attachments/assets/4515e265-0ae0-44d2-9ece-bce7ce7e443b) |
| Sign up | ![Sign up](https://github.com/user-attachments/assets/d67cabdf-d1b2-4c8b-815d-e59bacd7e555) |
| Admin Dashboard | ![Admin Dashboard](https://github.com/user-attachments/assets/5b8b2a73-749b-45c3-a035-d27b4d013d72) |
| Admin Manage Products | ![Admin Manage Products](https://github.com/user-attachments/assets/b412d9b1-a74d-4105-b001-2b61532b54cf) |
| Admin Manage Categories | ![Admin Manage Categories](https://github.com/user-attachments/assets/a303a0c3-65cd-4264-9af9-1bdf05ce3fd4) |
| Admin Manage Orders | ![Admin Manage Orders](https://github.com/user-attachments/assets/7256500c-2460-4c74-8d89-9bb1e1f2ab52) |
| Admin Manage Users | ![Admin Manage Users](https://github.com/user-attachments/assets/ce3cf3c1-6053-4653-8f7e-6d72b7f70132) |

---

## 🛠 Tech Stack

- **Frontend:**  
  - HTML5, CSS3, JavaScript  
  - Responsive design for mobile & tablet & phone

- **Backend:**  
  - PHP (PDO for database access)  
  - MySQL

- **Location & Map:**  
  - OpenStreetMap + Leaflet / similar JS library  
  - Google Maps deep-link for navigation

- **Other:**  
  - Embedded video & audio players  
  - Font Awesome icons


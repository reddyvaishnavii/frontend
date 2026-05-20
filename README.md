
# 📦 Inventory Management System

A full-stack Inventory Management System (IMS) designed to streamline stock operations across multiple warehouses. The platform supports product management, incoming receipts, delivery orders, internal transfers, stock adjustments, and role-based user authentication through a modern and responsive dashboard.

---

## 🚀 Project Overview

This Inventory Management System digitizes and automates warehouse and stock operations for businesses. It provides real-time inventory visibility, low-stock alerts, and complete stock movement tracking to improve operational efficiency.

The system supports:

- Product catalog management
- Multi-warehouse inventory tracking
- Incoming stock receipts
- Delivery orders
- Internal warehouse transfers
- Stock adjustments
- Move history and stock ledger
- User authentication and password reset

---

## ✨ Features

### 🔐 Authentication & User Management
- User Signup and Login
- Forgot Password with OTP reset
- Secure session management
- Profile page

### 📊 Dashboard
- Total Products in Stock
- Low Stock and Out of Stock Alerts
- Pending Receipts
- Pending Deliveries
- Scheduled Internal Transfers
- KPI cards and analytics

### 📦 Product Management
- Add, edit, and delete products
- SKU and product code generation
- Product categories and units of measure
- Reordering rules
- Stock per warehouse

### 📥 Receipts
- Record incoming stock from suppliers
- Validate and update inventory automatically

### 📤 Delivery Orders
- Process outgoing orders
- Pick, pack, and validate shipments
- Reduce stock quantities upon delivery

### 🔄 Internal Transfers
- Transfer stock between warehouses
- Track transfer status and movement history

### ⚖️ Stock Adjustments
- Correct inventory discrepancies
- Maintain audit logs

### 📜 Move History
- Complete stock ledger of all inventory movements

### 🏢 Warehouse Management
- Add and manage multiple warehouse locations

### ⚙️ Settings
- System configuration and warehouse setup

---

## 🛠️ Tech Stack

### Frontend
- React.js
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui

### Backend
- Node.js
- Express.js

### Database
- MySQL

### Tools & Libraries
- Axios
- JWT Authentication
- Sonner Toast Notifications
- Git & GitHub

---

## 🏗️ System Architecture


React + TypeScript Frontend
            │
            ▼
      Express.js API Server
            │
            ▼
         MySQL Database
            │
            ▼
   Inventory & Warehouse Data

### 📁 Project Structure
inventory-management-system/
├── backend/                 # SQL schema files
├── server/                  # Node.js + Express backend
│   ├── db.js
│   ├── index.js
│   └── package.json
├── public/                  # Static assets
├── src/
│   ├── api/                 # API client functions
│   ├── components/          # Reusable UI components
│   ├── hooks/               # Custom React hooks
│   ├── lib/                 # Utility functions
│   ├── pages/               # Application pages
│   ├── App.tsx
│   └── main.tsx
├── package.json
├── vite.config.ts
├── tailwind.config.ts
└── README.md

### ⚙️ Installation & Setup
1. Clone the Repository
git clone https://github.com/reddyvaishnavii/inventory-management-system.git
cd inventory-management-system

2. Install Frontend Dependencies
npm install

3. Install Backend Dependencies
cd server
npm install
cd ..

5. Configure the Database

Create a MySQL database and import the SQL files from the backend/ folder.

mysql -u root -p < backend/inventory_system.sql

Import additional SQL files if required.

5. Configure Environment Variables

Create a .env file in the server/ folder and add:

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=inventory_system
PORT=5000
JWT_SECRET=your_secret_key

6. Start the Backend Server
cd server
npm start

8. Start the Frontend
Open a new terminal and run:
npm run dev

8. Open in Browser
http://localhost:5173

### 📊 Core Inventory Workflows

📥 Receive Stock
Create a receipt
Add supplier and products
Validate receipt
Stock quantities increase automatically

🔄 Transfer Inventory
Select source and destination warehouses
Add products and quantities
Validate transfer
Stock updates in both warehouses

📤 Deliver Products
Create delivery order
Pick and pack items
Validate delivery
Stock quantities decrease automatically

⚖️ Adjust Stock
Perform physical count
Enter counted quantities
Save adjustment
Audit log is created

### 👩‍💻 Contributors
Vaishnavi Reddy
Team Members and Collaborators

### 📄 License

This project was developed for educational purposes and is showcased as part of my software development portfolio.

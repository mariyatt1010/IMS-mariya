# SmartStock - Inventory Management System

**SmartStock** is a desktop-based inventory management system built with Python using the `Tkinter` GUI library and `SQLite` for local storage. This tool helps manage employees, suppliers, products, categories, sales, and billing in a structured and user-friendly interface.

## 👤 Author: Mariya T Thomas 
Project customized from open-source base and improved with personalized changes.

---

## 🔍 Overview
The application consists of multiple functional modules:
- 📊 Dashboard
- 👥 Employee Management
- 🏭 Supplier Details
- 📦 Product Management
- 📁 Category Grouping
- 🧾 Billing & Sales History

Each module is handled by a separate Python script and supports create/read/update/delete (CRUD) operations.

---

## 🗂️ Project Files and Features

### ✅ 1. `dashboard.py`
Main app window showing real-time updates and navigation buttons.

### ✅ 2. `employee.py`
- Add, search, update, or delete employee records.
- Search by email, name, or contact.

### ✅ 3. `supplier.py`
- Manage supplier information.
- Search by invoice number.

### ✅ 4. `product.py`
- Add/edit product information.
- Search by name, supplier, or category.
- Tracks stock quantity.

### ✅ 5. `category.py`
- Create/delete categories for products.

### ✅ 6. `sales.py`
- Shows billing history.
- Search by invoice number.

### ✅ 7. `create_db.py`
- Initializes the SQLite database.
- Must be run before anything else.

### ✅ 8. `billing.py`
- Creates printable bills.
- Calculates price, discount, and total.
- Contains a basic calculator.

---

## 🛠️ How to Run

> **Step-by-step:**

1. **Run this file first:**
   ```bash
   python create_db.py

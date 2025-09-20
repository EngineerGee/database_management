# database_management
Complete DB management system
# E‑Commerce Store Database Schema

This repository contains a complete MySQL schema for an **E‑Commerce Store** database. It is designed to be a full-featured relational database supporting customers, products, categories, orders, inventory, suppliers, reviews, addresses, payments, coupons, and wishlists.

---

## 📂 Contents

* `ecommerce_database.sql` — SQL file to create the database, tables, relationships, view, and stored procedure.

---

## 📝 Features

* **Well‑structured tables**: Users, Products, Categories, Orders, Inventory, Suppliers, Reviews, Addresses, Payments, Coupons, Wishlists, etc.
* **Relationships**:

  * One‑to‑Many (User → Addresses, Order → OrderItems, Product → ProductImages, Product → Reviews)
  * Many‑to‑Many (Products ↔ Categories, Products ↔ Wishlists)
  * One‑to‑One/Unique (Product ↔ Inventory)
* **Constraints**: `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`, and `CHECK` to ensure data integrity.
* **Views**: Example view `v_order_summary` for quick order overview.
* **Stored Procedure**: `sp_decrease_inventory_for_order` to automatically decrement inventory on order.

---

## ⚙️ Requirements

* **MySQL 8.0** or higher (recommended) with InnoDB storage engine.
* User with privileges to create databases, tables, views, and stored procedures.

---

## 🚀 Installation

1. Clone or download this repository.
2. Open a MySQL client (CLI or GUI like MySQL Workbench).
3. Run the SQL script:

   ```bash
   mysql -u your_user -p < ecommerce_database.sql
   ```

   This will create the database `ecommerce_store` and all tables.

---

## 🧪 Testing

* After creation, you can run `SHOW TABLES;` inside `USE ecommerce_store;` to see all tables.
* Insert some sample data into `users`, `products`, and `orders` to test constraints.
* Use the view `SELECT * FROM v_order_summary;` to verify data.

---

## 📊 Schema Overview

* **users**: Stores customer/admin data.
* **addresses**: User addresses (one‑to‑many).
* **suppliers**: Product suppliers.
* **categories**: Nested categories.
* **products**: Items for sale.
* **product\_images**: Images per product.
* **product\_category**: Junction table linking products & categories.
* **inventory**: Stock levels for products.
* **orders**: Customer orders.
* **order\_items**: Line items within orders.
* **payments**: Payments for orders.
* **coupons**: Discount codes.
* **product\_reviews**: Reviews from customers.
* **wishlists** & **wishlist\_items**: Customer wishlists.
* **product\_attributes**: Optional attributes per product.

---

## 🛠️ Customization

* Modify table structures to fit your business needs (add columns, change constraints, etc.).
* Add triggers or additional procedures for more automation.

---

## 📜 License

This schema is provided as an educational example. Use or modify it freely for your own projects.

---

## ✨ Credits

Created as part of a Database Management System assignment demonstrating a full‑featured relational database in MySQL.

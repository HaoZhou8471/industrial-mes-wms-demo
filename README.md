# Industrial MES & WMS System (Portfolio Demo)

⚠️ **LEGAL DISCLAIMER & NOTICE** ⚠️
**This repository does NOT contain any proprietary source code, confidential data, or intellectual property belonging to ZTE, Vtelca, or any affiliated entities.** This project is entirely a **personal portfolio demonstration**. It was built by modifying an open-source PHP framework. The "ZTE/Vtelca" branding and terminology were applied strictly as a conceptual theme to provide a realistic industrial context, inspired by my past professional experience in the telecommunications manufacturing sector.

---

## 📌 Project Overview

This repository showcases a functional demonstration of a **Manufacturing Execution System (MES)** and **Warehouse Management System (WMS)**. It is designed to illustrate how modern web technologies can be applied to solve complex industrial logistics, inventory tracking, and production line management challenges.

## 💡 Technical Accomplishments & Features

As a professional with hands-on experience in industrial environments, I customized this open-source base to demonstrate core AIDC (Automatic Identification and Data Capture), MES, and WMS functionalities:

- **Custom PHP Architecture:** Modified and optimized the backend logic to simulate real-time factory floor data handling.
- **Industrial UI/UX Theming:** Designed a realistic dashboard and user interface that mimics the rigorous environment of large-scale manufacturing facilities.
- **Inventory & Production Tracking:** (Simulated) Modules for tracking raw materials, managing storage locations, and overseeing production workflows.
- **Data Visualization:** Clear, structured data presentation suitable for shift managers and regional directors.

## 🛠️ Why This Theme?

When building portfolio projects, I believe in grounding software development in real-world scenarios. Having worked in major manufacturing environments, I themed this demo around the telecommunications sector to demonstrate my ability to bridge the gap between software engineering and practical, industrial business operations.

---
*Created and customized for portfolio purposes by Hao Zhou.*

### Login & Dashboard
![Login Page](./001.jpg)

### Inventory Management
![Inventory View](./002.jpg)

### WMS Tracking
![WMS Tracking](./003.jpg)
# IMES-WMS Project for VTELCA (Venezuela)
### Industrial Manufacturing Execution System & Warehouse Management Solution

## 🌐 Project Overview / 项目背景
Implementation of the **IMES-WMS** system at the **VTELCA** plant in Venezuela. This project focused on digitalizing production and warehousing for mobile devices.

本项目是在委内瑞拉 **VTELCA** 工厂实施的 **IMES-WMS** 系统，实现了手机制造流程的数字化管理。

---

## 🚀 Key Highlights / 项目亮点
* **Full Stack Logic:** Includes complete PHP `application` logic and `new.sql` database schema.
* **Bilingual Implementation:** Requirement analysis and support conducted in **English** and **Spanish**.
* **Industrial Scale:** Managed real-time traceability for large-scale manufacturing.

 

---

## 🇪🇸 Resumen (Spanish)
Sistema de gestión de almacenes del Proyecto VELCA en Venezuela, desarrollado con código fuente y diseño de base de datos para VTELCA y ZTE. El sistema cuenta con paneles (Dashboards), informes avanzados y administración de usuarios, optimizando las operaciones de cumplimiento de la cadena de suministro.

Implementación exitosa del sistema **IMES-WMS** en **VTELCA**, optimizando la trazabilidad y el control de inventarios en tiempo real.
=======
# iMES-WMS Vtelca (Industrial Manufacturing Execution System)

### 🚀 Project Overview
This project is a comprehensive **iMES (Manufacturing Execution System)** and **WMS (Warehouse Management System)** developed for the **Vtelca** mobile phone factory in Venezuela. It streamlines production tracking, inventory management, and logistics flows.

### 🛠 Tech Stack
* **Backend:** PHP (Core)
* **Database:** MySQL / PostgreSQL
* **Frontend:** HTML5, CSS3, JavaScript
* **Architecture:** Monolithic with RESTful API support

### 📂 Database Setup
The core database structure is contained in the `new.sql` file.
1. Create a new MySQL database.
2. Import `new.sql` to set up tables for Users, Products, Categories, and Transactions.

### 📡 API Features
The system includes a RESTful API layer for integration with mobile scanners and external platforms.
* **Endpoint:** `/api/get_products.php`
* **Method:** GET
* **Description:** Returns real-time inventory levels in JSON format.

### 💼 Key Highlights
* **Industrial Scale:** Designed for a real-world mobile phone production line.
* **Multilingual Support:** Implemented with localized logic for Latin American markets.
* **Logistics Efficiency:** Includes modules for warehouse entry/exit and barcode scanning logic.

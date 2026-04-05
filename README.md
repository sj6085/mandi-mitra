================================================================
        MANDI MITRA — Wholesale Business Management System
                  Project Repository Document
        Group 7 | KIIT University | SWE Project 2025–26
================================================================

TEAM MEMBERS
------------
  Raushan Kumar Mandal   |  Roll No. 2330038  |  Project Lead & Backend Architect
  Rounak Kumar           |  Roll No. 2330040  |  Frontend Developer
  Harsh Dixit            |  Roll No. 2330161  |  Module Developer
  Shruti Jha             |  Roll No. 2330192  |  UI Developer & Authentication

----------------------------------------------------------------
LINKS
----------------------------------------------------------------

  GitHub Repository  :  https://github.com/RaushanCODE-1401/mandi-mitra

  Demo Video         :  https://drive.google.com/file/d/1MYSiW6XLiSujCCJRiRVuCwO1i0sxWzEF/view?usp=drive_link

----------------------------------------------------------------
PROJECT DETAILS
----------------------------------------------------------------

  Project Title   :  Mandi Mitra – Wholesale Business Management System
  Version         :  1.0.0
  Institution     :  KIIT University, Bhubaneswar
  Course          :  Software Engineering (SWE)
  Academic Year   :  2025–26
  Last Updated    :  April 2026

----------------------------------------------------------------
TECHNOLOGY STACK
----------------------------------------------------------------

  Runtime         :  Node.js v18+
  Framework       :  Express.js v5.2.1
  Database        :  MySQL v8.0+
  Frontend        :  HTML5, CSS3, JavaScript (Vanilla)
  Templating      :  Static HTML views (served via Express)
  Authentication  :  express-session + bcrypt (password hashing)
  Reporting       :  ExcelJS (Excel export)
  Config          :  dotenv (.env based environment config)

  npm Dependencies:
    bcrypt            ^6.0.0
    dotenv            ^17.3.1
    exceljs           ^4.4.0
    express           ^5.2.1
    express-session   ^1.19.0
    mysql2            ^3.20.0

----------------------------------------------------------------
PREREQUISITES & SETUP
----------------------------------------------------------------

  Required Software:
    - Node.js v18 or above     →  https://nodejs.org
    - MySQL v8.0 or above      →  https://dev.mysql.com/downloads/mysql
    - Git                      →  https://git-scm.com

  Installation Steps:

    1. Clone or extract the project:
         git clone https://github.com/RaushanCODE-1401/mandi-mitra
         OR extract Mandi_Mitra.zip

    2. Navigate to the project folder and install dependencies:
         npm install

    3. Open MySQL and create the database:
         CREATE DATABASE mandi_mitra;

    4. Import the schema:
         mysql -u root -p mandi_mitra < mandi_mitra_schema.sql

    5. Create a .env file in the project root:
         DB_HOST=localhost
         DB_USER=root
         DB_PASSWORD=your_mysql_password
         DB_NAME=mandi_mitra
         SESSION_SECRET=mandi_mitra_secret_key_2024
         PORT=3000

    6. Start the server:
         node server.js

    7. Open browser and go to:
         http://localhost:3000

  Test Login Credentials:
    Owner  —  Phone: 9122129540  |  Password: @Raushan#918273645

----------------------------------------------------------------
PROJECT FOLDER STRUCTURE
----------------------------------------------------------------

  Mandi Mitra/
  │
  ├── server.js                        # App entry point, route mounting
  ├── package.json                     # Dependencies & project metadata
  ├── mandi_mitra_schema.sql           # Full MySQL database schema + seed data
  ├── .gitignore
  │
  ├── config/
  │   └── db.js                        # MySQL connection pool (mysql2)
  │
  ├── middleware/
  │   ├── auth.js                      # Session authentication guard
  │   └── roleGuard.js                 # Role-based route protection
  │
  ├── routes/
  │   ├── authRoutes.js                # Login / logout endpoints
  │   ├── ownerRoutes.js               # All owner-facing routes (products,
  │   │                                #   farmers, suppliers, customers,
  │   │                                #   purchases, sales, stock, reports)
  │   ├── managerRoutes.js             # Manager-facing routes
  │   └── customerRoutes.js            # Customer-facing routes
  │
  ├── controllers/
  │   ├── authController.js            # Login logic + session management
  │   ├── productController.js         # Product CRUD
  │   ├── farmerController.js          # Farmer CRUD
  │   ├── supplierController.js        # Supplier CRUD
  │   ├── customerController.js        # Customer CRUD
  │   ├── purchaseController.js        # Purchase entry + stock update
  │   ├── salesController.js           # Sales entry + stock reduction
  │   ├── stockController.js           # Stock tracking
  │   ├── transferController.js        # Godown ↔ Shop transfers
  │   ├── paymentController.js         # Dues & payments
  │   └── reportController.js          # Report generation
  │
  ├── models/                          # (Reserved for DB query functions)
  │   ├── farmerModel.js
  │   ├── supplierModel.js
  │   ├── customerModel.js
  │   ├── productModel.js
  │   ├── purchaseModel.js
  │   ├── salesModel.js
  │   ├── stockModel.js
  │   ├── transferModel.js
  │   ├── paymentModel.js
  │   └── reportModel.js
  │
  ├── views/
  │   ├── login.html                   # Login page (Shruti Jha)
  │   ├── owner/
  │   │   ├── dashboard.html           # Owner dashboard (Rounak Kumar)
  │   │   ├── products.html            # Products management (Harsh Dixit)
  │   │   ├── farmers.html             # Farmers management (Harsh Dixit)
  │   │   ├── suppliers.html           # Suppliers management (Harsh Dixit)
  │   │   ├── customers.html           # Customers management (Harsh Dixit)
  │   │   ├── purchase.html            # Purchase entry
  │   │   ├── sales.html               # Sales entry
  │   │   ├── stock.html               # Stock view
  │   │   ├── transfers.html           # Stock transfers
  │   │   ├── payments.html            # Dues & payments
  │   │   └── reports.html             # Reports page
  │   ├── manager/
  │   │   ├── dashboard.html
  │   │   ├── purchase.html
  │   │   ├── sales.html
  │   │   ├── stock.html
  │   │   ├── transfers.html
  │   │   └── payments.html
  │   └── customer/
  │       ├── dashboard.html
  │       ├── purchases.html
  │       └── payments.html
  │
  ├── public/
  │   ├── css/
  │   │   ├── main.css                 # Global styles
  │   │   ├── owner.css                # Owner dashboard styles
  │   │   ├── manager.css
  │   │   └── customer.css
  │   └── js/
  │       ├── main.js
  │       ├── purchase.js
  │       ├── sales.js
  │       ├── stock.js
  │       ├── payment.js
  │       └── reports.js
  │
  └── Screenshots/                     # 10 UI screenshots
      ├── 01_login.png
      ├── 02_owner_dashboard.png
      ├── 03_products.png
      ├── 04_farmers.png
      ├── 05_suppliers.png
      ├── 06_customers.png
      ├── 07_purchase_entry.png
      ├── 08_purchase_history.png
      ├── 09_sales_entry.png
      └── 10_sales_history.png

----------------------------------------------------------------
DATABASE SCHEMA  (mandi_mitra_schema.sql)
----------------------------------------------------------------

  11 Tables — MySQL 8.0, utf8mb4 charset

  Table              Description
  -----------------  -------------------------------------------------
  users              Login credentials, role (owner/manager/customer)
  products           Crop catalogue (potato, onion, garlic, etc.)
  farmers            Farmer master data (name, phone, address)
  suppliers          Supplier master data
  customers          Customer master data
  purchases          Purchase transactions linked to farmer/supplier
  bags               Individual bag records per purchase (weight, location,
                     status: in_stock / sold / transferred)
  sales              Sales transactions linked to customers
  stock              Aggregated stock by product & location
  stock_transfers    Godown ↔ Shop transfer log
  payments           Dues payments (payable & receivable)

----------------------------------------------------------------
SERVER ROUTING OVERVIEW
----------------------------------------------------------------

  /               →  login.html (GET)
  /auth/*         →  authRoutes  (login, logout)
  /owner/*        →  ownerRoutes (all owner operations)
  /manager/*      →  managerRoutes
  /customer/*     →  customerRoutes

  Session duration: 8 hours (httpOnly cookie, no HTTPS required in dev)

----------------------------------------------------------------
PHASE 1 — IMPLEMENTED FEATURES
----------------------------------------------------------------

  [✓]  User authentication with bcrypt password hashing
  [✓]  Role-based access control (Owner / Manager / Customer)
  [✓]  Product (crop) management — full CRUD
  [✓]  Farmer management — full CRUD
  [✓]  Supplier management — full CRUD
  [✓]  Customer management — full CRUD
  [✓]  Purchase entry — bag-level stock tracking, auto dues creation
  [✓]  Sales entry — bag deduction, auto receivables
  [✓]  Stock management — per product, per location (shop/godown)
  [✓]  Stock transfers — Godown ↔ Shop with transfer log
  [✓]  Dues & payments — payable and receivable tracking
  [✓]  Report generation — via ExcelJS

PHASE 2+ — PLANNED
----------------------------------------------------------------

  [ ]  Multi-godown support
  [ ]  Transport & vehicle management
  [ ]  Labor & worker management
  [ ]  Accounting & profit analytics
  [ ]  SMS / WhatsApp notifications
  [ ]  Mobile application
  [ ]  Batch & quality tracking
  [ ]  Multi-organization support

================================================================
                        END OF DOCUMENT
================================================================

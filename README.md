# 🦐 Prawn Accounts

**Prawn Accounts** is a desktop-based accounting and billing management application built with **Python, Tkinter, and SQLite**. It is designed to simplify customer record management, transaction tracking, billing calculations, invoice generation, and Excel-based data import.

The application provides a user-friendly graphical interface for managing day-to-day business records without requiring an external database server.

---

## ✨ Features

* 📋 **Customer & Transaction Management**

  * Add new customer records
  * Update existing records
  * Delete single or multiple records
  * Automatically generate serial numbers

* 💰 **Automatic Billing Calculations**

  * Quantity × Rate = Total
  * Advance payment tracking
  * Automatically calculates remaining balance
  * Prevents negative balance values

* 🔎 **Search & Filtering**

  * Search by customer name
  * Search by serial number
  * Filter records by item
  * Filter records by payment status
  * View records by month and year

* 📊 **Excel Import**

  * Import `.xlsx` and `.xls` files
  * Automatically process customer and transaction data
  * Validate customer names
  * Calculate totals and balances during import
  * Import multiple records at once

* 🧾 **Invoice Generation**

  * Dedicated invoice/receipt view
  * Displays customer details
  * Displays item, quantity, rate and payment information
  * Generates an invoice PDF
  * Uses a customizable background image

* 💾 **SQLite Database**

  * Local database storage
  * No external database server required
  * Fast record retrieval
  * Customer-based searching

* 🔐 **Database Safety**

  * Automatic database backup
  * Keeps recent backups
  * Database indexes for improved search performance

* 🎨 **Modern Desktop UI**

  * Tkinter-based graphical interface
  * Custom animated buttons
  * Calendar date picker
  * Auto-fill customer information
  * Auto-fill previous item rates
  * Responsive invoice preview

---

## 🛠️ Technology Stack

| Technology       | Purpose                                |
| ---------------- | -------------------------------------- |
| **Python**       | Core application development           |
| **Tkinter**      | Desktop graphical user interface       |
| **SQLite3**      | Local database                         |
| **Pandas**       | Excel data processing                  |
| **Pillow (PIL)** | Image processing and invoice rendering |
| **Threading**    | Background Excel import operations     |
| **OpenPyXL**     | Excel `.xlsx` file support             |

---

## 📂 Project Structure

```text
prawn/
│
├── main.py
├── operations.py
├── database.py
├── bill_view.py
├── requirements.txt
│
├── bgimg.jpg
├── Invoice.pdf
├── temp_invoice.png
│
├── prawn_accounts.db
│
└── Backups/
```

### File Description

**`main.py`**

Main application file containing the graphical interface, data entry forms, searching, filtering, Excel importing, calculations, database optimization and backup functionality.

**`operations.py`**

Contains SQLite database operations such as:

* Creating tables
* Inserting records
* Updating records
* Deleting records
* Fetching records
* Searching customers

**`database.py`**

Database-related functionality and configuration.

**`bill_view.py`**

Handles the invoice/receipt interface and PDF generation.

**`bgimg.jpg`**

Background image used in the invoice interface.

**`requirements.txt`**

Contains the Python dependencies required by the project.

---

## 🗄️ Database Structure

The application uses a local SQLite database named:

```text
prawn_accounts.db
```

The main `accounts` table stores:

| Field            | Description          |
| ---------------- | -------------------- |
| `sno`            | Unique serial number |
| `date`           | Transaction date     |
| `time`           | Transaction time     |
| `customer_name`  | Customer name        |
| `item`           | Item/product         |
| `count`          | Item count           |
| `quantity`       | Quantity             |
| `rate`           | Rate per unit        |
| `total`          | Total bill amount    |
| `advance_paid`   | Advance payment      |
| `amount`         | Remaining balance    |
| `phone`          | Customer phone       |
| `location`       | Customer location    |
| `payment_status` | Payment status       |

The database implementation uses SQLite and provides CRUD operations through `operations.py`.

---

## 🧮 Billing Calculation

The application automatically calculates the bill using:

```text
Total = Quantity × Rate
```

The remaining amount is calculated as:

```text
Balance = Total − Advance Paid
```

If the advance payment is greater than the total, the balance is limited to `0`.

---

## 📥 Excel Import

The application supports importing business records from Excel files.

Supported formats:

```text
.xlsx
.xls
```

Example Excel columns:

```text
CUSTOMER
DATE
ITEM
COUNT
QUANTITY
RATE
ADVANCE
PHONE
LOCATION
PAYMENT
```

During import, the application automatically calculates:

```text
TOTAL = QUANTITY × RATE
AMOUNT = TOTAL − ADVANCE
```

Records with an empty customer name are skipped.

---

## 🧾 Invoice Generation

Selecting a transaction allows the user to open its invoice view.

The invoice can display:

* Customer name
* Phone number
* Location
* Date and time
* Item
* Count
* Quantity
* Rate
* Total bill
* Advance paid
* Remaining balance

The application can capture the invoice view and save it as a PDF.

---

## 💾 Automatic Backups

Before operating with the database, the application can create a timestamped backup inside:

```text
Backups/
```

Example:

```text
Backups/
├── prawn_accounts_2026-08-09_20-15-30.db
├── prawn_accounts_2026-08-08_19-42-10.db
└── ...
```

The application maintains a limited number of recent backups to avoid unnecessary storage usage.

---

## ⚡ Database Performance

Indexes are created for frequently searched fields such as:

```text
CUSTOMER
DATE
ITEM
```

This helps improve database search and filtering performance as the number of records increases.

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/Karthikeya-0/prawn.git
```

### 2. Open the project

```bash
cd prawn
```

### 3. Create a virtual environment

Windows:

```bash
python -m venv venv
```

Activate it:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
python main.py
```

---

## 🖥️ Usage

### Add a Transaction

1. Open the application.
2. Enter customer details.
3. Enter item information.
4. Enter quantity and rate.
5. Enter the advance payment.
6. The total and balance are calculated automatically.
7. Save the record.

### Search a Customer

Enter the customer name and use the customer search functionality to retrieve matching records.

### Import Excel Data

1. Select **Import**.
2. Choose an Excel file.
3. Confirm the number of records.
4. The application imports valid records into SQLite.

### Generate an Invoice

1. Select a transaction.
2. Open the invoice view.
3. Review the bill.
4. Generate the PDF invoice.

---

## 🔄 Application Workflow

```text
             ┌─────────────────┐
             │   Start App     │
             └────────┬────────┘
                      │
                      ▼
             ┌─────────────────┐
             │ SQLite Database │
             └────────┬────────┘
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
       Add Data    Search      Import Excel
          │           │           │
          └───────────┼───────────┘
                      ▼
             ┌─────────────────┐
             │ Calculate Bill  │
             └────────┬────────┘
                      │
                      ▼
             ┌─────────────────┐
             │ Invoice / Bill  │
             └────────┬────────┘
                      │
                      ▼
             ┌─────────────────┐
             │    PDF Export   │
             └─────────────────┘
```

---

## 📌 Requirements

* Python **3.9+**
* Windows recommended for the complete desktop experience
* SQLite3
* Required Python packages listed in `requirements.txt`

---

## 🔒 Data & Privacy

Prawn Accounts uses a local SQLite database. Business records are stored locally on the computer rather than requiring a cloud database.

> **Important:** Do not commit private customer information, database files, credentials, or sensitive business data to GitHub.

Consider adding database files to `.gitignore`:

```gitignore
*.db
Backups/
*.xlsx
*.xls
__pycache__/
*.pyc
venv/
.env
```

---

## 🛣️ Future Improvements

Potential improvements include:

* [ ] User authentication
* [ ] Role-based access control
* [ ] Cloud database synchronization
* [ ] Automated scheduled backups
* [ ] Advanced financial reports
* [ ] Monthly revenue dashboards
* [ ] Customer payment history
* [ ] PDF invoice templates
* [ ] Multiple business profiles
* [ ] GST/tax calculation
* [ ] Dark mode
* [ ] Windows executable installer
* [ ] Data encryption

---

## 🤝 Contributing

Contributions, suggestions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature/new-feature
```

3. Make the changes.
4. Commit the changes.

```bash
git commit -m "Add new feature"
```

5. Push the branch.

```bash
git push origin feature/new-feature
```

6. Open a Pull Request.

---

## 📄 License

This project currently does not specify a license.

If this project is intended for public open-source use, consider adding an appropriate license such as the **MIT License**.

---

## 👨‍💻 Author

**Karthikeya Undavalli**

GitHub: [Karthikeya-0](https://github.com/Karthikeya-0)

---

## ⭐ Support

If this project is useful, consider giving the repository a ⭐ on GitHub.

**Repository:**
https://github.com/Karthikeya-0/prawn

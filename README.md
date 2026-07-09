<img width="1897" height="1080" alt="Screenshot 2025-05-21 172344" src="https://github.com/user-attachments/assets/fd6e56c2-e1b5-4b1d-9da0-247ea1f32b35" />

# UtiliSOFT - Utility Store Management System

Desktop application for managing utility store operations with role-based access control, inventory tracking, and sales management. Built with C++ and Qt.

## Features

- **Role-Based Access**: Owner, Manager, and Salesman access levels
- **Product Management**: CRUD operations, categorization, pricing
- **Stock Control**: Real-time tracking, low stock alerts
- **Sales Processing**: POS transactions, analytics dashboard with Qt Charts
- **Vendor Management**: Supplier information and purchase tracking
- **Worker Management**: Employee records and salary information
- **Debt Tracking**: Customer credit monitoring and payment history

## Tech Stack

- C++ (C++17)
- Qt 5/6 (Widgets, SQL, Charts)
- MySQL
- qmake

## Installation

### Prerequisites
- Qt 5.15+ or Qt 6.x with Qt Creator
- MySQL 5.7+ or 8.x
- MSVC 2019/2022 (Windows) or GCC 7+ (Linux)

### Database Setup

```sql
CREATE DATABASE utilisoft;
USE utilisoft;

CREATE TABLE Users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role ENUM('Owner', 'Manager', 'Salesman') NOT NULL,
    last_logout DATETIME
);

-- Additional tables: Products, Stock, Vendors, Workers, Debtors, Sales
```

Update `databasehandler.h` with your credentials:
```cpp
db.setHostName("localhost");
db.setDatabaseName("utilisoft");
db.setUserName("root");
db.setPassword("your_password");
```

### Build

```bash
git clone https://github.com/eyadarshad/UtiliSOFT-DB-ManagementSystem.git
cd UtiliSOFT-DB-ManagementSystem
qmake final.pro
make
./UtiliSOFT
```

Or open `final.pro` in Qt Creator and build.

## Project Structure

```
├── main.cpp                # Entry point
├── mainwindow.h/cpp/ui     # Main window
├── databasehandler.h       # Database manager
├── productmanager.h/cpp    # Product operations
├── stockmanager.h/cpp      # Stock control
├── salesmanager.h/cpp      # Sales processing
├── salesdashboard.h/cpp    # Analytics
├── vendormanager.h/cpp     # Vendor management
├── workermanager.h/cpp     # Employee records
├── debtmanager.h/cpp       # Debt tracking
└── final.pro               # Qt project file
```

## Usage

1. Launch application and ensure MySQL is running
2. Log in with owner credentials
3. Configure products, vendors, and employees
4. Process sales and manage inventory
5. Monitor analytics dashboard

## Security Notes

- Uses prepared statements to prevent SQL injection
- Implement password hashing for production (bcrypt/Argon2)
- Enable SSL/TLS for database connections
- Regular backups recommended

## License

Educational use only.

---

**Developed as part of university coursework demonstrating database management and GUI development.**

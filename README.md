# UtiliSOFT - Utility Store Database Management System

A comprehensive desktop application for managing utility store operations, featuring role-based access control, inventory management, and sales tracking. Built with C++ and Qt Widgets with MySQL database integration.

## Overview

UtiliSOFT is a full-featured database management system designed specifically for utility store operations. The application provides an intuitive interface for managing products, stock levels, vendors, employees, customer debts, and sales transactions. With built-in role-based access control, the system ensures secure and appropriate access to sensitive business data.

## Key Features

### Role-Based Access Control
- **Owner**: Full administrative access to all records and operations
- **Manager**: Access to worker, vendor, stock, and product management
- **Salesman**: Limited access to stock and product information only
- Secure authentication with user session tracking

### Product and Stock Management
- Complete CRUD operations for product catalog
- Real-time stock level tracking
- Low stock alerts and notifications
- Product categorization and organization
- Price management and updates
- Inventory valuation reporting

### Sales Management
- Point-of-sale transaction processing
- Sales history and analytics
- Revenue tracking and reporting
- Sales dashboard with visual charts
- Transaction logging and audit trail

### Vendor Management
- Vendor contact information database
- Purchase order tracking
- Supplier relationship management
- Restocking coordination

### Worker Management
- Employee information records
- Role and position tracking
- Contact details management
- Salary information (owner access only)

### Debt Management
- Customer credit tracking
- Outstanding payment records
- Due date monitoring
- Payment history
- Debt collection reporting

### Data Visualization
- Interactive sales charts using Qt Charts
- Revenue trend analysis
- Stock level visualizations
- Performance metrics dashboard

## Technical Architecture

### Technology Stack
- **Language**: C++ (C++17)
- **Framework**: Qt 5/6 (Widgets, SQL, Charts)
- **Database**: MySQL
- **IDE**: Qt Creator
- **Build System**: qmake

### Core Components

#### DatabaseHandler
Central database management class providing:
- MySQL connection management
- User authentication and session handling
- Query execution interface
- Connection state monitoring
- Automatic logout tracking

#### Manager Classes
Specialized modules for different business functions:
- **ProductManager**: Product catalog operations
- **StockManager**: Inventory control and tracking
- **SalesManager**: Transaction processing
- **VendorManager**: Supplier information management
- **WorkerManager**: Employee records management
- **DebtManager**: Customer credit tracking

#### MainWindow
Primary application interface featuring:
- Tabbed navigation for different modules
- Real-time data display
- Interactive forms for data entry
- Visual feedback and notifications
- Dashboard with charts and metrics

### Database Schema

The system uses a MySQL database (`utilisoft`) with the following core tables:
- **Users**: Authentication and role management
- **Products**: Product catalog with pricing
- **Stock**: Inventory levels and tracking
- **Vendors**: Supplier information
- **Workers**: Employee records
- **Debtors**: Customer credit accounts
- **Sales**: Transaction records

## Installation

### Prerequisites

1. **Qt Framework**
   - Qt 5.15+ or Qt 6.x
   - Qt Creator (recommended)
   - Qt Widgets, Qt SQL, and Qt Charts modules

2. **MySQL Server**
   - MySQL 5.7+ or MySQL 8.x
   - MySQL Connector/C++ (included with Qt SQL drivers)

3. **C++ Compiler**
   - MSVC 2019/2022 (Windows)
   - GCC 7+ (Linux)
   - Clang 7+ (macOS)

### Database Setup

1. **Install MySQL Server**
   ```bash
   # Download from https://dev.mysql.com/downloads/mysql/
   # Or use package manager
   ```

2. **Create Database**
   ```sql
   CREATE DATABASE utilisoft;
   USE utilisoft;
   ```

3. **Create Tables**
   ```sql
   CREATE TABLE Users (
       user_id INT AUTO_INCREMENT PRIMARY KEY,
       username VARCHAR(50) UNIQUE NOT NULL,
       password VARCHAR(255) NOT NULL,
       role ENUM('Owner', 'Manager', 'Salesman') NOT NULL,
       last_logout DATETIME
   );

   CREATE TABLE Products (
       product_id INT AUTO_INCREMENT PRIMARY KEY,
       name VARCHAR(100) NOT NULL,
       category VARCHAR(50),
       price DECIMAL(10, 2) NOT NULL,
       description TEXT
   );

   CREATE TABLE Stock (
       stock_id INT AUTO_INCREMENT PRIMARY KEY,
       product_id INT,
       quantity INT NOT NULL,
       last_updated DATETIME,
       FOREIGN KEY (product_id) REFERENCES Products(product_id)
   );

   -- Additional tables for Vendors, Workers, Debtors, Sales
   ```

4. **Configure Database Connection**
   
   Update `databasehandler.h` with your MySQL credentials:
   ```cpp
   db.setHostName("localhost");
   db.setDatabaseName("utilisoft");
   db.setUserName("root");
   db.setPassword("your_password");
   ```

### Build Instructions

1. **Clone Repository**
   ```bash
   git clone https://github.com/eyadarshad/UtiliSOFT-DB-ManagementSystem.git
   cd UtiliSOFT-DB-ManagementSystem
   ```

2. **Build with Qt Creator**
   - Open `final.pro` in Qt Creator
   - Configure project for your Qt kit
   - Build → Run

3. **Build with Command Line**
   ```bash
   qmake final.pro
   make
   ./UtiliSOFT
   ```

## Usage Guide

### First-Time Setup

1. **Launch Application**
   - Run the executable
   - Ensure MySQL server is running

2. **Initial Login**
   - Create an owner account in the database
   - Log in with owner credentials

3. **Configure System**
   - Add product categories
   - Set up vendor information
   - Add employee records
   - Configure initial stock levels

### Daily Operations

#### Managing Products
1. Navigate to Products tab
2. Click "Add Product" to create new entries
3. Enter product details (name, category, price)
4. Save to database

#### Processing Sales
1. Open Sales Manager
2. Select products for transaction
3. Enter quantities
4. Process payment
5. Generate receipt

#### Stock Management
1. View current stock levels
2. Receive low stock alerts
3. Update quantities after restocking
4. Generate stock reports

#### Debt Tracking
1. Record customer credit transactions
2. Set payment due dates
3. Track outstanding balances
4. Mark payments as received

### User Management

**Adding Users** (Owner only):
```sql
INSERT INTO Users (username, password, role) 
VALUES ('manager1', 'password123', 'Manager');
```

**Changing Roles**:
```sql
UPDATE Users SET role = 'Manager' WHERE username = 'user1';
```

## Project Structure

```
UtiliSOFT-DB-ManagementSystem/
├── main.cpp                    # Application entry point
├── mainwindow.h/cpp/ui         # Main application window
├── databasehandler.h           # Database connection manager
├── productmanager.h/cpp        # Product management module
├── stockmanager.h/cpp          # Stock control module
├── salesmanager.h/cpp          # Sales processing module
├── salesdashboard.h/cpp        # Sales analytics dashboard
├── vendormanager.h/cpp         # Vendor management module
├── workermanager.h/cpp         # Employee records module
├── debtmanager.h/cpp           # Debt tracking module
├── saleitem.h                  # Sale item data structure
├── clickableWidget.h           # Custom UI widget
├── final.pro                   # Qt project file
├── img.qrc                     # Resource file
└── images/                     # Application icons and images
```

## Security Considerations

### Authentication
- Password-based user authentication
- Session management with logout tracking
- Role-based access restrictions

### Database Security
- Prepared statements to prevent SQL injection
- Parameterized queries for all user input
- Connection validation before operations

### Recommendations for Production
- Implement password hashing (bcrypt, Argon2)
- Use encrypted database connections (SSL/TLS)
- Add input validation and sanitization
- Implement audit logging for sensitive operations
- Regular database backups
- Secure credential storage (not hardcoded)

## Troubleshooting

### Database Connection Issues

**Problem**: "Database connection failed"
- Verify MySQL server is running
- Check database credentials in `databasehandler.h`
- Ensure `utilisoft` database exists
- Verify Qt SQL MySQL driver is installed

**Problem**: "Table doesn't exist"
- Run database schema creation scripts
- Verify table names match code expectations

### Build Errors

**Problem**: "Qt Charts not found"
- Install Qt Charts module
- Add `QT += charts` to `.pro` file

**Problem**: "MySQL driver not loaded"
- Install MySQL connector for Qt
- Rebuild Qt SQL drivers if necessary

### Runtime Issues

**Problem**: Low stock alerts not appearing
- Check stock threshold settings
- Verify stock table has current data

**Problem**: Sales charts not displaying
- Ensure sales data exists in database
- Verify Qt Charts module is properly linked

## Future Enhancements

Potential improvements for future versions:
- Barcode scanning integration
- Receipt printing functionality
- Multi-store support
- Cloud database synchronization
- Mobile companion app
- Advanced reporting and analytics
- Automated reordering system
- Customer loyalty program integration
- Export to Excel/PDF functionality
- Real-time inventory alerts via email/SMS

## Contributing

Contributions are welcome. Please follow these guidelines:
1. Fork the repository
2. Create a feature branch
3. Follow Qt coding conventions
4. Test thoroughly with MySQL database
5. Submit pull request with detailed description

## License

This project is available for educational purposes. Contact the repository owner for commercial use inquiries.

## Acknowledgments

- Qt Framework for cross-platform GUI development
- MySQL for robust database management
- Qt Charts for data visualization capabilities

## Contact

For questions or support, please open an issue on the GitHub repository.

---

**Developed as part of university coursework demonstrating database management and GUI development skills.**

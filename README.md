# CAR RENTAL MANAGEMENT SYSTEM

## Enterprise Application Development - Coursework Project


---

## 📋 PROJECT OVERVIEW

A comprehensive Car Rental Management System built using Java, MySQL, and Jasper Reports. The system implements MVC architecture with DAO design pattern and provides full CRUD operations for managing customers, vehicles, and rental transactions.

---

## 🛠️ TECHNOLOGIES USED

- **Programming Language:** Java (JDK 17)
- **IDE:** Apache NetBeans 19
- **Database:** MySQL 8.0
- **Reporting:** Jasper Reports 6.20.0
- **Architecture:** MVC (Model-View-Controller)
- **Design Patterns:** Singleton, DAO (Data Access Object)

---

## 📦 REQUIRED LIBRARIES

- mysql-connector-j-9.6.0.jar
- jasperreports-6.20.0.jar
- commons-collections4-4.4.jar
- commons-logging-1.2.jar
- commons-beanutils-1.9.4.jar
- commons-digester-2.1.jar
- itext-2.1.7.jar

---

## 🗃️ DATABASE SCHEMA

**Database Name:** `car_rental_db`

**Tables:**
1. **customers** - Customer information
2. **vehicle_categories** - Vehicle category and pricing
3. **vehicles** - Vehicle inventory
4. **rentals** - Rental transactions (Main Transaction Table)

**Relationships:**
- rentals → customers (Many-to-One)
- rentals → vehicles (Many-to-One)
- vehicles → vehicle_categories (Many-to-One)

---

## ✨ KEY FEATURES

### 1. User Authentication
- Secure login system
- Default credentials: admin / admin123

### 2. Dashboard
- Real-time statistics
- Total customers count
- Total vehicles count
- Active rentals count
- Total revenue display

### 3. Customer Management
- Add new customers
- Update customer details
- Delete customers
- Search customers by name/phone/email
- Full validation (Email, Phone, NIC, License)

### 4. Vehicle Management
- Add new vehicles
- Update vehicle details
- Delete vehicles
- Search vehicles by brand/model/number
- Vehicle categories: Economy, SUV, Luxury, Van
- Status tracking: Available, Rented, Maintenance

### 5. Rental Management (Main Transaction)
- Create new rental bookings
- Automatic date calculation
- Dynamic pricing based on vehicle category
- Complete rental (return vehicle)
- Cancel rental
- Automatic vehicle status updates
- Filter: Active/All rentals

### 6. Reporting System
- Revenue Analysis by Vehicle Category
- Uses 3 tables with SQL JOINs
- Professional PDF output using Jasper Reports
- Grand total calculation
- Decision-making support

---

## 🎯 DESIGN PATTERNS IMPLEMENTED

### 1. Singleton Pattern
**Class:** `DatabaseConnection.java`
- Ensures single database connection instance
- Thread-safe implementation
- Prevents multiple connections

### 2. DAO Pattern
**Classes:** `CustomerDAO.java`, `VehicleDAO.java`, `RentalDAO.java`
- Separates data access logic from business logic
- Provides CRUD operations
- Easy to maintain and test

### 3. MVC Architecture
**Model:** Business entities (Customer, Vehicle, Rental)  
**View:** Swing forms (LoginForm, DashboardForm, etc.)  
**Controller:** Business logic handlers

---

## 📊 REPORT DETAILS

**Report Name:** Revenue Analysis by Vehicle Category

**SQL Query:**
```sql
SELECT 
    vc.category_name AS category,
    vc.daily_rate AS rate,
    COUNT(r.rental_id) AS total_rentals,
    SUM(r.total_amount) AS total_revenue,
    AVG(r.total_amount) AS avg_revenue,
    SUM(r.total_days) AS total_days
FROM rentals r
JOIN vehicles v ON r.vehicle_id = v.vehicle_id
JOIN vehicle_categories vc ON v.category_id = vc.category_id
WHERE r.status IN ('ACTIVE', 'COMPLETED')
GROUP BY vc.category_id, vc.category_name, vc.daily_rate
ORDER BY total_revenue DESC;
```

**Tables Used:**
1. rentals
2. vehicles
3. vehicle_categories

**Purpose:** Business decision-making - Identifies most profitable vehicle categories

---

## 🚀 INSTALLATION & SETUP

### Prerequisites
- JDK 17 or higher
- MySQL 8.0 or higher
- NetBeans IDE (or any Java IDE)

### Steps

1. **Clone/Download Project**
```
   Extract CarRentalSystem.zip
```

2. **Setup Database**
   - Open MySQL Workbench
   - Run `database/car_rental_db.sql`
   - Database and tables will be created automatically

3. **Configure Database Connection**
   - Open `src/com/carrental/dao/DatabaseConnection.java`
   - Update these lines:
```java
   private static final String URL = "jdbc:mysql://localhost:3306/car_rental_db";
   private static final String USERNAME = "root";
   private static final String PASSWORD = "your_password"; // Change this!
```

4. **Add Libraries**
   - Right-click project → Properties → Libraries
   - Add all JAR files from `/lib` folder

5. **Run Project**
   - Right-click project → Clean and Build
   - Right-click project → Run
   - Login with: admin / admin123

---

## 📁 PROJECT STRUCTURE
```
CarRentalSystem/
│
├── src/
│   └── com/carrental/
│       ├── Main.java
│       ├── model/
│       │   ├── Customer.java
│       │   ├── Vehicle.java
│       │   └── Rental.java
│       ├── dao/
│       │   ├── DatabaseConnection.java (Singleton)
│       │   ├── CustomerDAO.java
│       │   ├── VehicleDAO.java
│       │   └── RentalDAO.java
│       ├── controller/
│       │   └── ReportController.java
│       ├── view/
│       │   ├── LoginForm.java
│       │   ├── DashboardForm.java
│       │   ├── CustomerForm.java
│       │   ├── VehicleForm.java
│       │   └── RentalForm.java
│       └── util/
│           └── Validator.java
│
├── lib/
│   ├── mysql-connector-j-9.6.0.jar
│   ├── jasperreports-6.20.0.jar
│   └── [other JARs]
│
├── database/
│   └── car_rental_db.sql
│
├── dist/
│   └── CarRentalSystem.jar
│
└── README.md
```

---

## 🔒 VALIDATION & ERROR HANDLING

### Input Validations
- Email format validation
- Phone number validation (10 digits)
- NIC validation (Old: 9 digits + V/X, New: 12 digits)
- Vehicle number format validation
- Date range validation
- Positive number validation

### Exception Handling
- SQLException handling
- NumberFormatException handling
- User-friendly error messages
- Confirmation dialogs for delete operations

---

## 👤 DEFAULT LOGIN CREDENTIALS

**Username:** admin  
**Password:** admin123

---

## 🎓 LEARNING OUTCOMES ACHIEVED

1. ✅ Use core programming concepts for software development
2. ✅ Develop advanced User interfaces (Swing)
3. ✅ Use of Database operations (CRUD)
4. ✅ Apply design patterns (Singleton, DAO, MVC)
5. ✅ Produce advanced reports (Jasper Reports with JOINs)
6. ✅ Generate deployment version (JAR file)

---

## 📝 SAMPLE DATA

The system comes with pre-loaded sample data:
- 5 Customers
- 8 Vehicles (across 4 categories)
- 5 Sample rentals

---

## 🐛 TROUBLESHOOTING

### Issue: "ClassNotFoundException: com.mysql.cj.jdbc.Driver"
**Solution:** Add mysql-connector JAR to project libraries

### Issue: "Access denied for user 'root'@'localhost'"
**Solution:** Update password in DatabaseConnection.java

### Issue: Report generation fails
**Solution:** Ensure all Jasper Reports JARs are added to libraries

---



---

## 🙏 ACKNOWLEDGMENTS

- NIBM Faculty
- Enterprise Application Development Module Instructors
- MySQL Documentation
- Jasper Reports Community

---

**Developed with ❤️ for EAD Coursework - 2026**

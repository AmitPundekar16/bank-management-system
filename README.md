<div align="center">

```
██████╗  █████╗ ███╗   ██╗██╗  ██╗    ███╗   ███╗ ██████╗ ███╗   ███╗████████╗
██╔══██╗██╔══██╗████╗  ██║██║ ██╔╝    ████╗ ████║██╔════╝ ████╗ ████║╚══██╔══╝
██████╔╝███████║██╔██╗ ██║█████╔╝     ██╔████╔██║██║  ███╗██╔████╔██║   ██║   
██╔══██╗██╔══██║██║╚██╗██║██╔═██╗     ██║╚██╔╝██║██║   ██║██║╚██╔╝██║   ██║   
██████╔╝██║  ██║██║ ╚████║██║  ██╗    ██║ ╚═╝ ██║╚██████╔╝██║ ╚═╝ ██║   ██║   
╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═══╝╚═╝  ╚═╝   ╚═╝     ╚═╝ ╚═════╝ ╚═╝     ╚═╝   ╚═╝   
```

### 🏦 A Console-Based Banking Application in Java

<br/>

![Java](https://img.shields.io/badge/Java-17+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JDBC](https://img.shields.io/badge/JDBC-Connected-00758F?style=for-the-badge&logo=java&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow?style=for-the-badge)

<br/>

> *A fully functional banking system that covers every core Java concept — from OOP and Generics to Multithreading and JDBC — all in one project.*

</div>

---

## 📖 Overview

This is a **learning-first project** designed to help you practice and demonstrate every major Java concept in a real, database-connected application. It simulates core banking operations through a clean console interface — no frameworks, no shortcuts, just pure Java.

From managing accounts and processing transactions to running background threads for interest calculation, this project covers it all.

---

## ✨ Features

<table>
  <tr>
    <td>🧑‍💼</td>
    <td><b>Account Management</b></td>
    <td>Create, update, and delete customer accounts</td>
  </tr>
  <tr>
    <td>💸</td>
    <td><b>Transactions</b></td>
    <td>Deposit, withdraw, and transfer funds securely</td>
  </tr>
  <tr>
    <td>🏷️</td>
    <td><b>Loan Management</b></td>
    <td>Apply, approve/reject, and track loan repayments</td>
  </tr>
  <tr>
    <td>🔔</td>
    <td><b>Notifications</b></td>
    <td>Alerts for low balance and upcoming loan due dates</td>
  </tr>
  <tr>
    <td>📄</td>
    <td><b>Statement Export</b></td>
    <td>Export account statements as <code>.txt</code> files</td>
  </tr>
  <tr>
    <td>🛡️</td>
    <td><b>Admin Panel</b></td>
    <td>Manage all users and view system-wide data</td>
  </tr>
</table>

---

## 🧠 Java Concepts Covered

### 🔷 Object-Oriented Programming

| Concept | Implementation |
|---|---|
| Classes & Objects | `Account`, `Customer`, `Transaction`, `Loan` |
| Inheritance | `SavingsAccount`, `CurrentAccount` extend `Account` |
| Polymorphism | `processTransaction()` behaves differently per account type |
| Abstraction | Abstract class `Account` with abstract `calculateInterest()` |
| Interfaces | `Transactable`, `Loanable`, `Printable` |
| Encapsulation | Private fields with getters/setters across all models |

### 🔷 Core Java

| Concept | Implementation |
|---|---|
| Exception Handling | Custom: `InsufficientFundsException`, `AccountNotFoundException` |
| Collections | `HashMap` for lookups, `ArrayList` for history, `LinkedList` for queues |
| Generics | Generic `Repository<T>` class for DB operations |
| Enums | `AccountType`, `TransactionType`, `LoanStatus` |
| String Handling | Input parsing, validation, statement formatting |

### 🔷 Advanced Java

| Concept | Implementation |
|---|---|
| Multithreading | Background interest calculator, `BlockingQueue` for transactions, `ExecutorService`, `synchronized` blocks |
| File I/O | Export statements as `.txt` files |
| Serialization | Cache session data locally |
| Lambdas & Streams | Filter transactions by date, sort by balance |
| Functional Interfaces | Custom validators using `Predicate<T>` |
| Optional | Safe null-handling for account lookups |

### 🔷 Database (JDBC)

- ✅ Full CRUD on all entities
- ✅ `commit()` / `rollback()` for transaction safety
- ✅ Prepared Statements to prevent SQL injection
- ✅ Singleton `DBConnection` for connection pooling

---

## 🗄️ Database Schema

```sql
CREATE TABLE customers (
    id           INT PRIMARY KEY AUTO_INCREMENT,
    name         VARCHAR(100),
    email        VARCHAR(100),
    phone        VARCHAR(15),
    created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE accounts (
    id            INT PRIMARY KEY AUTO_INCREMENT,
    customer_id   INT,
    account_type  ENUM('SAVINGS', 'CURRENT'),
    balance       DECIMAL(15, 2),
    interest_rate DECIMAL(5, 2),
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);

CREATE TABLE transactions (
    id          INT PRIMARY KEY AUTO_INCREMENT,
    account_id  INT,
    type        ENUM('DEPOSIT', 'WITHDRAW', 'TRANSFER'),
    amount      DECIMAL(15, 2),
    timestamp   TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (account_id) REFERENCES accounts(id)
);

CREATE TABLE loans (
    id          INT PRIMARY KEY AUTO_INCREMENT,
    account_id  INT,
    amount      DECIMAL(15, 2),
    status      ENUM('PENDING', 'APPROVED', 'REJECTED', 'CLOSED'),
    due_date    DATE,
    FOREIGN KEY (account_id) REFERENCES accounts(id)
);
```

---

## 🗂️ Project Structure

```
BankManagementSystem/
│
├── 📁 src/
│   ├── 📁 main/
│   │   └── Main.java                        ← Entry point
│   │
│   ├── 📁 model/
│   │   ├── Account.java                     ← Abstract class
│   │   ├── SavingsAccount.java              ← Extends Account
│   │   ├── CurrentAccount.java              ← Extends Account
│   │   ├── Customer.java
│   │   ├── Transaction.java
│   │   └── Loan.java
│   │
│   ├── 📁 dao/
│   │   ├── AccountDAO.java
│   │   ├── CustomerDAO.java
│   │   ├── TransactionDAO.java
│   │   └── LoanDAO.java
│   │
│   ├── 📁 service/
│   │   ├── AccountService.java
│   │   ├── TransactionService.java
│   │   └── LoanService.java
│   │
│   ├── 📁 thread/
│   │   ├── InterestCalculatorThread.java
│   │   └── TransactionQueueWorker.java
│   │
│   ├── 📁 exception/
│   │   ├── InsufficientFundsException.java
│   │   └── AccountNotFoundException.java
│   │
│   ├── 📁 util/
│   │   ├── DBConnection.java                ← Singleton
│   │   ├── InputValidator.java
│   │   └── StatementExporter.java
│   │
│   └── 📁 ui/
│       ├── ConsoleMenu.java
│       ├── AdminMenu.java
│       └── CustomerMenu.java
│
├── 📁 sql/
│   └── schema.sql
│
├── pom.xml
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- ☕ Java 17+
- 🐬 MySQL 8.x
- 📦 Maven or Gradle

### Installation

**1. Clone the repo**
```bash
git clone https://github.com/your-username/bank-management-system.git
cd bank-management-system
```

**2. Set up the database**
```bash
mysql -u root -p
source sql/schema.sql
```

**3. Configure your DB credentials**

Open `src/util/DBConnection.java` and update:
```java
private static final String URL      = "jdbc:mysql://localhost:3306/bank_db";
private static final String USER     = "your_username";
private static final String PASSWORD = "your_password";
```

**4. Build and run**
```bash
mvn compile
mvn exec:java -Dexec.mainClass="main.Main"
```

---

## 🗓️ Build Roadmap

```
Week 1 ──── Models · DB Schema · JDBC · Basic CRUD
   │
Week 2 ──── Services · Exception Handling · Collections & Streams
   │
Week 3 ──── Multithreading · Interest Calculator · Transaction Queue
   │
Week 4 ──── File I/O · Lambdas · Console UI Polish ✅
```

---

## 🧩 Design Patterns Used

| Pattern | Where |
|---|---|
| 🔁 **Singleton** | `DBConnection` — single shared DB connection |
| 🗃️ **DAO** | `AccountDAO`, `TransactionDAO`, `LoanDAO` |
| 🏭 **Factory** | `AccountFactory` — creates `Savings` or `Current` accounts |
| 👁️ **Observer** | Notifies customer on low balance or loan due date |

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first.

```bash
# Steps
1. Fork the repository
2. git checkout -b feature/your-feature
3. git commit -m "Add: your feature"
4. git push origin feature/your-feature
5. Open a Pull Request 🎉
```

---

## 📜 License

This project is open-source under the [MIT License](LICENSE).

---

<div align="center">

Made with ☕ and Java

⭐ *Star this repo if it helped you learn!* ⭐

</div>

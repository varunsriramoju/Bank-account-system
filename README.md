# 🏦 Bank Account Management System

A robust, console-based Java application designed to simulate real-world banking operations. This project demonstrates core **Object-Oriented Programming (OOP)** principles like Encapsulation, Methods, and Data Validation.

## 🌟 Features

*   **Account Creation**: Initialize a new bank account with a holder's name and starting balance.
*   **Secure Deposits**: Add funds to your account with instant balance updates.
*   **Controlled Withdrawals**: Withdraw funds with built-in validation for insufficient balance.
*   **Real-time Balance Inquiry**: Instantly check your current available balance.
*   **Detailed Account Summary**: View a comprehensive overview of your account details.
*   **User-Friendly CLI**: A smooth, menu-driven interface for seamless user interaction.

## 🛠️ Tech Stack

*   **Language**: Java 8+
*   **Paradigm**: Object-Oriented Programming
*   **Interface**: Command Line (Console)

## 🚀 Getting Started

### Prerequisites
*   Ensure you have **Java Development Kit (JDK)** installed (Version 8 or higher).

### Installation & Execution
1.  **Clone or Download** the project to your local machine.
2.  **Navigate** to the project directory:
    ```bash
    cd bank_account_system
    ```
3.  **Compile** the source files:
    ```bash
    javac BankAccount.java Main.java
    ```
4.  **Run** the application:
    ```bash
    java Main
    ```

## 🏗️ Project Structure

- `BankAccount.java`: The core logic layer containing account attributes and business rules (Encapsulation).
- `Main.java`: The presentation layer handling user input and the main program loop.

## 🛡️ Validation Rules
- **Negative Deposits**: Prevented; only positive amounts allowed.
- **Insufficient Funds**: Withdrawals are blocked if the amount exceeds the current balance.
- **Invalid Inputs**: Graceful handling of non-numeric choices (Planned Enhancement).

## 🔮 Future Enhancements
- [ ] Support for multiple accounts using `ArrayList`.
- [ ] PIN-based security for operations.
- [ ] Persistent storage (File-based or Database).
- [ ] Migration to a Spring Boot REST API.

---
*Developed with ❤️ as a demonstration of Java excellence.*

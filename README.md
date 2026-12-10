# 🏦 Bank Account Management System (Java Swing GUI)

A desktop **Bank Account Management System** built in **Java** using **Java Swing** (`javax.swing`) and **AWT** event handling. Designed with an interactive graphical user interface and top menu bar navigation, the application enables users to create bank accounts, process deposits and withdrawals, and check account balances.

---

### ✨ Key Features

* **Account Creation (`Create Account` / `Ctrl + N`):** Register new customer bank accounts through an interactive Swing form.
* **Deposit & Withdrawal Transactions:** Process account deposits and balance-checked withdrawals via dedicated action buttons or the `Transaction` menu bar.
* **Balance Inquiry (`Check Balance` / `Ctrl + B`):** Quickly look up current account balances using account details.
* **Menu Bar & Keyboard Accelerators:** Full `JMenuBar` support with keyboard shortcuts (`Ctrl + N` for New Account, `Ctrl + B` for Check Balance, `Alt + F4` for Exit).

---

### 🛠️ Tech Stack

* **Language:** Java (JDK 8+)
* **GUI Framework:** Java Swing (`JFrame`, `JButton`, `JMenuBar`, `GroupLayout`) & AWT (`ActionListener`, `KeyEvent`)
* **IDE / Build:** Apache NetBeans / Standard Java Compiler (`javac`)

---

### 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd bank-account-management-java
   ```
2. **Open in an IDE (Recommended):**
   * Open the project folder in **Apache NetBeans**, **IntelliJ IDEA**, or **Eclipse** and run `BankMain.java`.
3. **Or Compile & Run via Terminal:**
   ```bash
   javac BankAccount/*.java
   java BankAccount.BankMain
   ```

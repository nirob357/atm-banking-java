# ATM Simulation with Banking Management

A desktop ATM and banking management application built in Java with a Swing GUI and flat-file persistence.

## Overview

This university Java project separates customer ATM workflows from bank staff (moderator) operations across Swing frames. Customer records are loaded from and written to local text files (`Recording.txt` and `Recordings.txt`) in the working directory so account updates persist between runs.

## Features

### Customer (ATM)

- Log in with an account PIN (`User`).
- Check current account balance.
- Deposit and withdraw funds with validation.
- Transfer funds to another account by account number.
- Change account PIN or delete the account.
- Self-register as a new customer with unique-PIN validation (`CustomerRegister`).

### Moderator (Bank Staff)

- Add new customer accounts with unique PINs, account types, account numbers, and starting balances (`Moderator`).
- View all stored customer accounts.
- Update a customer's PIN.
- Delete existing accounts with confirmation prompts.
- Save updated account records back to disk.

## Tech Stack

- Java
- Java Swing & AWT (`JFrame`, `JOptionPane`, event listeners)
- File I/O (`BufferedReader`, `FileReader`, `FileWriter`)

## Project Structure

```text
.idea/                      IntelliJ IDEA workspace metadata
JavaProject/src/
  ATM.java                  Main entry point launching InitialWindow
  CustomerRegister.java     New customer registration form
  Moderator.java            Staff account management dashboard
  User.java                 Customer login form and transaction dashboard
Atm_Simulation_with_Banking_Management.iml
Java-Project.iml
LICENSE                     MIT License
```

## Getting Started

### Prerequisites

- JDK (Java Development Kit) installed with `javac` and `java` on your `PATH` (or IntelliJ IDEA)

### Build & Run

```bash
git clone https://github.com/nirob357/atm-banking-java.git
cd atm-banking-java
javac JavaProject/src/*.java
java JavaProject.src.ATM
```

> **Build note:** `ATM.java`, `CustomerRegister.java`, and `User.java` declare `package JavaProject.src;`, while `Moderator.java` omits a `package` declaration. In addition, the helper classes `InitialWindow` (referenced by `ATM.java`) and `AccountData` (referenced by `CustomerRegister.java`, `Moderator.java`, and `User.java`) are not currently committed in this repository, so the project will not compile standalone until those classes are restored and `Moderator.java` shares the same package.

## License

[MIT](LICENSE)

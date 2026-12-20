# ATM Simulation with Banking Management

A desktop ATM and banking management system written in Java with a Swing GUI.

## Features

**Customer (ATM)**
- Log in with a PIN
- Check balance, deposit, withdraw, and transfer money
- Change PIN or delete the account

**Moderator (bank staff)**
- Register customers with unique PINs
- View, edit, and delete accounts

Account data is saved to local files, so it persists between runs.

## Project structure

```
JavaProject/src/
  ATM.java               Entry point (initial window)
  User.java              Customer dashboard and transactions
  Moderator.java         Staff account management
  CustomerRegister.java  New customer registration
```

## Run

Open the project in IntelliJ IDEA and run `ATM.java`, or compile from the command line:

```bash
javac JavaProject/src/*.java
java JavaProject.src.ATM
```

## License

[MIT](LICENSE)

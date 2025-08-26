# PairWork API Reference

The `PairWork` class provides a simple ATM-like interface with login, balance tracking, deposits, withdrawals, bill payments, and a CLI menu.

## Package

- Java package: default (file at `src/main/java/PairWork.java`)

## Lifecycle and State

- Uses static fields to hold global ATM state: `balance`, `totalDeposit`, `totalWithdraw`, `totalBillsPaidCount`, `totalBillsPaidAmount`.
- Methods like `deposit`, `withDraw`, `payBill`, and `printSummary` operate on this global state.

## Public API

### Constructor

```java
PairWork atm = new PairWork();
```

Creates a new instance bound to the shared static state.

### deposit

```java
public void deposit(double amount)
```

- **Description**: Adds the specified `amount` to the account balance.
- **Parameters**: `amount` — amount to deposit; must be positive.
- **Side effects**: Increments `balance` and `totalDeposit`. Prints status to stdout.
- **Errors/Edge cases**: Amounts `<= 0` are rejected and a message is printed.

Example
```java
PairWork atm = new PairWork();
atm.deposit(250.0); // prints: 250.0eklendi
```

### withDraw

```java
public void withDraw(double amount)
```

- **Description**: Withdraws `amount` from the balance, applying a commission if applicable.
- **Commission rule (current implementation)**: For amounts `>= 5000`, a commission logic is applied. Note: the current code uses `amount = 5000 * 0.02` which likely contains a bug; intended may be `komisyon = amount * 0.02` when `amount >= 5000`.
- **Side effects**: Decrements `balance` by `amount + komisyon`, increases `totalWithdraw` by `amount`. Prints a receipt.
- **Errors/Edge cases**: If `amount + komisyon` exceeds `balance`, prints "Yetersiz Bakiye".

Example
```java
PairWork atm = new PairWork();
atm.deposit(6000);
atm.withDraw(5200); // may apply 2% commission depending on correction
```

### payBill

```java
public void payBill(int billType, double amount)
```

- **Description**: Pays a bill with an automatic discount based on bill type.
- **Parameters**:
  - `billType` — 1: Elektrik (5%), 2: Su (3%), 3: İnternet (2%).
  - `amount` — original bill amount.
- **Discounts**: Applied to `amount` to compute `finalAmount`.
- **Side effects**: Decreases `balance` by `finalAmount`, increments `totalBillsPaidCount`. Prints breakdown.
- **Errors/Edge cases**:
  - If `amount <= 0`, should reject; current code checks `amount >= 0` and rejects, which is likely a bug. Intended check is probably `amount <= 0`.
  - If `billType` is invalid, prints an error.
  - If `finalAmount > balance`, prints insufficient balance.

Example
```java
PairWork atm = new PairWork();
atm.deposit(1000);
atm.payBill(1, 200); // Elektrik with 5% discount
```

### printSummary

```java
public void printSummary()
```

- **Description**: Prints a summary with current balance and aggregates.
- **Note**: `net` calculation currently uses `totalDeposit - (totalWithdraw + totalDeposit)` which always equals `-totalWithdraw`. This may be unintended.

### main

```java
public static void main(String[] args)
```

- **Description**: Entry point. Prompts for login (3 attempts), and on success opens the interactive menu.

### showMainMenu

```java
static void showMainMenu()
```

- **Description**: Interactive CLI loop with options to deposit, withdraw, view balance, pay bills, show summary, or exit.

## Usage

### Run the CLI

Compile and run using `javac` and `java`:

```bash
javac src/main/java/PairWork.java
java -cp src/main/java PairWork
```

Follow prompts for username and password. Default credentials:
- Username: `user`
- Password: `1234`

### Programmatic Usage (from another Java class)

```java
public class Demo {
	public static void main(String[] args) {
		PairWork atm = new PairWork();
		atm.deposit(500);
		atm.withDraw(200);
		atm.payBill(3, 120);
		atm.printSummary();
	}
}
```

## Known Issues in Current Implementation

- Login check unnecessarily calls `toString()` on `username` and `password`.
- `withDraw` commission calculation likely incorrect.
- `payBill` validation condition appears inverted; should enforce `amount > 0`.
- `printSummary` net movement calculation likely incorrect.
- Shared static `Scanner` and repeated creation of `Scanner` in menu may cause input issues.

## Recommendations

- Replace static state with an instance-based model to enable multiple accounts.
- Fix commission and bill validation logic.
- Extract I/O from business logic for easier testing.
- Add unit tests for deposits, withdrawals, and bill payments.
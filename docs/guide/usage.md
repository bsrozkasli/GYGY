# Usage Guide

This guide shows common tasks using the `PairWork` CLI and the programmatic API.

## CLI Walkthrough

1. Start the app:
   ```bash
   javac src/main/java/PairWork.java
   java -cp src/main/java PairWork
   ```
2. Login with `user` / `1234`.
3. Use the menu options:
   - 1: Deposit funds
   - 2: Withdraw funds
   - 3: View balance
   - 4: Pay a bill
   - 5: View summary
   - 6: Exit

### Example session

```
--- MENÜ ---
1- Para Yatır
2- Para Çek
3- Bakiye Görüntüle
4- Fatura Öde (Elektrik/Su/İnternet)
5- Özet Görüntüle
6- Çıkış
Seçiminizi yapın (1-6): 1
Yatırılacak tutarı girin: 500
500.0eklendi
```

## Programmatic Examples

### Deposit then withdraw

```java
PairWork atm = new PairWork();
atm.deposit(500);
atm.withDraw(200);
```

### Pay electricity bill with discount

```java
PairWork atm = new PairWork();
atm.deposit(1000);
atm.payBill(1, 300); // 5% discount
```

### Print a summary

```java
PairWork atm = new PairWork();
atm.printSummary();
```

## Tips

- Ensure amounts are positive for deposits and bills.
- Keep a sufficient balance to cover withdrawals plus any commission.
- For automated testing, refactor I/O into separate methods so you can call business logic directly.
# Bank Account

A C++ class for organzing bank accounts

## Data Dictionary

| Attribute                | Data Type     | Description                                                     |
|--------------------------|---------------|-----------------------------------------------------------------|
| `accountNumber`          | `std::string` | Stores the unique identifier for the bank account.              |
| `accountHolderName`      | `std::string` | Stores the name of the person who owns the account.             |
| `balance`                | `double`      | Stores the amount of money in the account.                      |


## Methods List

| Method Signature                                          | Return Type   | Description                                                                                      |
|-----------------------------------------------------------|---------------|--------------------------------------------------------------------------------------------------|
| `BankAccount(accountNumber, accountHolderName, balance)`  | (Constructor) | Initializes a new BankAccount object with a specified account number, name, and starting balance.|
| `getAccountNumber() const`                                | `Getter`      | Returns the account number of the bank account.                                                  |
| `getAccountHolderName() const`                            | `Getter`      | Returns the name of the account holder.                                                          |
| `getBalance() const`                                      | `Getter`      | Returns the current balance of the account.                                                      |
| `setAccountHolderName()`                                  | `Setter`      | Updates or changes the name of the account holder.                                               |
| `deposit()`                                               | `Action/Logic`| Adds a specified amount to the account's balance.                                                |
| `withdraw()`                                              | `Action/Logic`| Subtracts a specified amount from the account's balance, with checks for sufficient funds.       |

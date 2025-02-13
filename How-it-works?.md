## Application Cycle
When the user click into the app. The cycle begins as:
1. The user clicks the overview tab at the top or presses the Get Started button in which they are redirected to the overview page.
> [!NOTE]
> The overview page is the main page of the application in which the business behaviour begins.
2. The user sees that the accounts, upcoming transactions, and overview summary sections empty.
3. They find the create account button in the overview page and creates an account, which redirects them to that specific account page.
4. The user sees the empty data table, account trend, and the loading transaction details sections.
5. They find the create transaction button at the top, and creates a transaction.
> [!CAUTION]
> Transactions can send the account balance to the negative numbers. This is intended behaviour to give the user full tracking of their account balances. Moreover, account balances and reports will adjust when a user creates another transaction that precedes the previous transaction's date which will prompt a large record update which is being fixed with this [issue](https://github.com/ssanjose/transact/issues/3#issue-2847782913). Use with caution.
6. The transaction data table is updated, and the trend chart updates to reflect the change. The transaction detail sections will work when the user hovers over the new transaction(s).

> [!NOTE]
> You can check the all of the business behaviour by cloning and running the app.

## Models
All models support CRUD functionality in the app, along with several helper functions. However, these functionalities are stored in separate modules that can be found in the [services folder](https://github.com/ssanjose/transact/tree/master/src/services).

### Account
```typescript
interface Account {
  id?: number;
  name: string;
  balance: number;
  startingBalance?: number;
  createdAt?: Date;
  updatedAt?: Date;
}
```

### Transaction
```typescript
interface Transaction {
  id?: number;
  name: string;
  amount: number; // decimal
  date: Date;
  type: TransactionType; // 0 = expense, 1 = income
  frequency: Frequency; // 0 = one-time, 1 = daily, 2 = weekly, 3 = monthly
  status: "pending" | "processed";
  accountId: number; // foreign key
  categoryId?: number; // foreign key
  transactionId?: number; // foreign key to parent transaction
}
```

### Category
```typescript
interface Category {
  id?: number;
  name: string;
  color: string;
}
```

## Analysis & Functions
(TBD)
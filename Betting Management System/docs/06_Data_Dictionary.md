# Data Dictionary

## User

| Attribute | Data Type | Description |
|---|---|---|
| userID | INT (PK) | User ID |
| username | VARCHAR | Login name |
| password | VARCHAR | Password (encrypted) |
| email | VARCHAR | User email |
| role | VARCHAR | Role (Player/Admin) |
| status | VARCHAR | Account status |

## Wallet

| Attribute | Data Type | Description |
|---|---|---|
| walletID | INT (PK) | Wallet ID |
| userID | INT (FK) | Wallet owner |
| balance | DECIMAL | Current balance |
| lastUpdated | DATETIME | Last update time |

## Transaction

| Attribute | Data Type | Description |
|---|---|---|
| transactionID | INT (PK) | Transaction ID |
| walletID | INT (FK) | Related wallet |
| transactionType | VARCHAR | Deposit / Withdrawal |
| amount | DECIMAL | Amount |
| transactionDate | DATETIME | Time |
| status | VARCHAR | Status |

## Bet

| Attribute | Data Type | Description |
|---|---|---|
| betID | INT (PK) | Bet ID |
| userID | INT (FK) | Bettor |
| optionID | INT (FK) | Selected option |
| betAmount | DECIMAL | Bet amount |
| potentialWin | DECIMAL | Expected winnings |
| betStatus | VARCHAR | Bet status |

## BettingEvent

| Attribute | Data Type | Description |
|---|---|---|
| eventID | INT (PK) | Event ID |
| eventName | VARCHAR | Event name |
| eventType | VARCHAR | Sport type |
| startTime | DATETIME | Start time |
| status | VARCHAR | Status |

## BettingOption

| Attribute | Data Type | Description |
|---|---|---|
| optionID | INT (PK) | Option ID |
| eventID | INT (FK) | Event |
| optionName | VARCHAR | Option name |
| odds | DECIMAL | Odds |
| resultStatus | VARCHAR | Result |

# System Analysis

## Functional Overview
Functional decomposition of the Admin side: Login, Manage Event, Manage Odd, Manage Bettor, Notify Result, Money Transfer.

![Functional Overview](../diagrams/01_Functional_Overview/functional-overview.png)

## Data Flow Analysis
The Betting Management System is organized into these function groups: Money flow, Login, User, Odd and event, System, Safety, Betting and Admin management.

![System Context Diagram](../diagrams/02_DFD/system-context-diagram.png)

User flow: Login, Manage Wallet, View Odds, Check Wallet, Create Bet.

![User Betting Data Flow](../diagrams/02_DFD/user-betting-data-flow.png)

## Object-Oriented Analysis

### Use Case Modeling
Main use cases: Place Bet, Manage Odds, Manage Cash Flow, User Authentication & Security (see [03_Use_Case_Specifications.md](03_Use_Case_Specifications.md)).

![Place Bet](../diagrams/03_Use_Case/place-bet-use-case.png)
![Manage Odds](../diagrams/03_Use_Case/manage-odds-use-case.png)
![Manage Cash Flow](../diagrams/03_Use_Case/manage-cash-flow-use-case.png)
![Customer Information Security](../diagrams/03_Use_Case/customer-information-security-use-case.png)

### Sequence Modeling
Deposit/withdrawal, and placing a bet and processing the match result.

![Deposit and Withdrawal](../diagrams/04_Sequence/deposit-withdrawal-sequence.png)
![Place Bet and Process Result](../diagrams/04_Sequence/place-bet-sequence.png)

### Communication Modeling
![Betting and Money Transfer](../diagrams/05_Communication/betting-money-transfer-communication.png)
![Money Transfer (extra)](../diagrams/05_Communication/money-transfer-communication-extra.png)

### Class Modeling
Main classes: User, Player, Admin, Wallet, Transaction, BettingEvent, BettingOption, Bet.

![Class Diagram](../diagrams/06_Class_Diagram/system-class-diagram.png)

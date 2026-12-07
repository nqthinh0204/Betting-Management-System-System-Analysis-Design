# Data Model

## Entity Overview
User, Wallet, Transaction, Bet, BettingEvent, BettingOption.

## Entity Relationships
- A User has one Wallet.
- A Wallet generates many Transactions.
- A User places many Bets.
- A Bet belongs to one BettingEvent.
- A BettingEvent has many BettingOptions.
- A Bet selects one BettingOption.

## Entity Relationship Diagram
![ERD](../diagrams/07_ERD/system-erd.png)

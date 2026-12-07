# Betting Management System – System Analysis & Design

## 1. Project Overview

An academic system analysis and design project focused on a Betting Management System that supports betting operations between players and administrators.

The system aims to manage user accounts, betting events, odds, betting transactions, and wallet operations while incorporating security and risk-control mechanisms.

This project focuses on requirements analysis, business process modeling, system interaction analysis, and database design.

## 2. Project Objectives

- Analyze user and administrator requirements.
- Identify key system functions and business processes.
- Model system workflows and interactions.
- Design the database structure and relationships.
- Document functional requirements and system behavior.

## 3. System Actors

| Actor | Responsibilities |
|---|---|
| Player (Bettor) | Register, log in, manage wallet, place bets, view betting history, and track results. |
| Administrator | Manage users, betting events, odds, transactions, and system operations. |

## 4. Key Functional Areas

### 4.1 Betting Management
- Create and process betting tickets.
- Validate wallet balance before placing bets.
- Check betting conditions and potential risks.
- Manage eligible bet cancellation or modification.
- Maintain betting history.

### 4.2 Betting Event & Odds Management
- Retrieve and update betting odds.
- Synchronize odds data.
- Open and close betting options.
- Maintain odds change history.

### 4.3 Wallet & Transaction Management
- Support deposit and withdrawal operations.
- Record and reconcile transactions.
- Validate transaction status.
- Monitor suspicious transactions and withdrawal limits.

### 4.4 User Authentication & Security
- Manage user authentication and access control.
- Protect sensitive user information.
- Monitor suspicious login activities.
- Support data backup and recovery.

## 5. Business Process & System Modeling

The project includes the following analysis and design artifacts:

| Artifact | Purpose |
|---|---|
| Use Case Diagram | Identify actors and system functionalities. |
| Use Case Specification | Describe actors, triggers, normal flows, subflows, and alternative flows. |
| Data Flow Diagram (DFD) | Model data movement between system processes and external entities. |
| Sequence Diagram | Illustrate interactions between users, system components, and databases. |
| Communication Diagram | Represent interactions between participating objects. |
| Class Diagram | Identify system classes, attributes, operations, and relationships. |
| Entity Relationship Diagram (ERD) | Model database entities and relationships. |
| Data Dictionary | Document database fields, data types, and descriptions. |

## 6. Database Design

The system consists of six main entities:

- **User:** Stores user information and account roles.
- **Wallet:** Manages user balances.
- **Transaction:** Records deposit and withdrawal activities.
- **Bet:** Stores betting transactions and their statuses.
- **BettingEvent:** Stores betting event information.
- **BettingOption:** Stores available betting options, odds, and results.

The ERD defines relationships between these entities, including primary keys and foreign keys.

## 7. Key Analysis Scenarios

The project focuses on two important business scenarios:

**Scenario 1: Place a Bet**
1. Player selects a betting event and option.
2. Player enters the betting amount.
3. System validates wallet balance and betting conditions.
4. System processes the bet and updates relevant records.
5. System confirms the transaction and maintains betting history.

**Scenario 2: Deposit and Withdraw Money**
1. Player submits a deposit or withdrawal request.
2. System validates the request.
3. Transaction information is recorded and checked.
4. Wallet balance is updated when the transaction is successfully processed.
5. System returns the transaction status to the player.

## 8. Project Scope & Limitations

This project focuses on system analysis and design documentation rather than implementing a fully operational betting platform.

The documented workflows and diagrams represent the proposed system design. Integration with real payment providers, live odds APIs, and production security mechanisms is outside the demonstrated project scope.

## 9. Key Takeaways

Through this project, I gained practical experience in:

- Analyzing user requirements and system functionalities.
- Identifying actors, use cases, and business processes.
- Modeling system workflows using UML and DFD.
- Analyzing interactions between system components.
- Designing ERD and documenting database structures.

---

**Project Type:** Academic Project – System Analysis & Design  
**Domain:** Betting Management System

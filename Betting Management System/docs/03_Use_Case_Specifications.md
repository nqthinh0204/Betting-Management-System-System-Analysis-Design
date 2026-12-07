# Use Case Specifications

## UC-12 Place Bet

| Field | Detail |
|---|---|
| Use Case Name | Place Bet |
| ID | 12 |
| Importance Level | High |
| Primary Actor | Bettor |
| Use Case Type | Detail, Essential |
| Stakeholders and Interests | The bettor wants to create and process bet slips safely. The system performs safety checks, supports cancel/edit and shows history. |
| Brief Description | Describes the betting process: creating a slip, processing, safety check, cancel/edit and edit history. |
| Trigger | Bettor selects an event and bet type. (Type: External) |
| Association | Bettor, Betting System |
| Include | Bet Safety Check |
| Extend | Cancel or Edit Bet |
| Generalization | N/A |

**Normal Flow of Events**

1. Bettor creates a bet slip by choosing event, bet type and amount.
2. System processes the bet (deducts money from wallet).
3. System performs safety check (sufficient balance, no fraud).
4. System confirms and saves the bet slip.
5. System shows edit history if there were earlier changes.

**Subflows**

S1: Bet Safety Check
   1. Check wallet balance and transaction history.
   2. Detect fraud signs (e.g. unusually large bet).
   3. If safe, go to Normal Flow step 4.

S2: Cancel/Edit Bet
   1. Bettor requests cancel or edit before the event starts.
   2. System confirms and updates the slip.
   3. Change is stored in edit history.

**Alternative / Exceptional Flows**

- A1: If unsafe (S1), system rejects the bet and states the reason.
- A2: If the event has started, cancel/edit is blocked and full history is displayed.

![UC-12 Place Bet](../diagrams/03_Use_Case/place-bet-use-case.png)

## UC-13 Provide and Update Odds

| Field | Detail |
|---|---|
| Use Case Name | Provide and Update Odds |
| ID | 13 |
| Importance Level | High |
| Primary Actor | System (automatic) / Admin |
| Use Case Type | Detail, Essential |
| Stakeholders and Interests | Players need accurate, up-to-date odds. The system ensures sync, safe opening/closing of markets and change history. |
| Brief Description | Describes loading, updating and displaying odds, data sync, opening/closing markets, history logging and safety. |
| Trigger | Automatic schedule, or admin triggers an update. (Type: Internal) |
| Association | Betting System, Data Provider |
| Include | Odds Data Sync |
| Extend | Open/Close Market |
| Generalization | N/A |

**Normal Flow of Events**

1. System loads odds from the provider.
2. System updates and displays odds to players.
3. System syncs data to all users.
4. System stores odds change history.
5. System performs safety check (no abnormal changes).

**Subflows**

S1: Data Sync
   1. Connect to provider API to load new data.
   2. Check consistency.
   3. Go to Normal Flow step 3.

S2: Open/Close Market
   1. Admin or system decides to close a market (event ending soon).
   2. Status is updated and players are notified.
   3. Saved to change history.

**Alternative / Exceptional Flows**

- A1: If loading fails, use cached data and notify.
- A2: If an unsafe change is detected, temporarily lock updates.

![UC-13 Provide and Update Odds](../diagrams/03_Use_Case/manage-odds-use-case.png)

## UC-14 Manage Cash Flow

| Field | Detail |
|---|---|
| Use Case Name | Manage Cash Flow |
| ID | 14 |
| Importance Level | High |
| Primary Actor | Bettor / Admin |
| Use Case Type | Detail, Essential |
| Stakeholders and Interests | Bettors manage their wallet via deposit/withdrawal. The system records, reconciles and manages safety risk. |
| Brief Description | Describes wallet management, deposit/withdrawal, transaction recording/reconciliation and risk management. |
| Trigger | Bettor requests deposit/withdrawal, or admin performs a check. (Type: External) |
| Association | Bettor, Betting System, Payment Provider |
| Include | Record and Reconcile Transactions |
| Extend | Risk Management |
| Generalization | N/A |

**Normal Flow of Events**

1. System manages wallet (shows current balance).
2. Bettor deposits or withdraws money.
3. System records the transaction and reconciles with the bank.
4. System performs safety check and risk management (withdrawal limits).
5. System updates wallet and notifies.

**Subflows**

S1: Record and Reconcile
   1. Save transaction to log.
   2. Reconcile with third-party data.
   3. Go to Normal Flow step 4 if matched.

S2: Risk Management
   1. Check limits (e.g. max withdrawal per day).
   2. Detect suspicious transactions.
   3. If risk is high, temporarily lock the wallet.

**Alternative / Exceptional Flows**

- A1: If deposit/withdrawal fails, refund and log.
- A2: If reconciliation mismatches (S1), notify admin for manual check.

![UC-14 Manage Cash Flow](../diagrams/03_Use_Case/manage-cash-flow-use-case.png)

## UC-15 Customer Information Security

| Field | Detail |
|---|---|
| Use Case Name | Customer Information Security |
| ID | 15 |
| Importance Level | High |
| Primary Actor | System (automatic) / Admin |
| Use Case Type | Detail, Essential |
| Stakeholders and Interests | Players need their information to be safe. The system encrypts data, controls access, protects accounts, monitors, backs up and recovers. |
| Brief Description | Describes information security: encryption, access control, account protection, monitoring, backup and recovery. |
| Trigger | Data access, or backup schedule. (Type: Internal) |
| Association | Betting System, Admin |
| Include | Data Encryption |
| Extend | Monitoring and Recovery |
| Generalization | N/A |

**Normal Flow of Events**

1. System encrypts customer login data (email, password).
2. System controls access (authorization).
3. System protects accounts (detects unusual logins).
4. System monitors activity and backs up data.
5. System recovers if an incident occurs.

**Subflows**

S1: Data Encryption
   1. Apply an algorithm (AES) to sensitive data.
   2. Store securely.
   3. Go to Normal Flow step 2.

S2: Monitoring and Recovery
   1. Track access logs.
   2. If a breach is detected, trigger an alert.
   3. Periodic backup and restore from backup.

**Alternative / Exceptional Flows**

- A1: If access is unauthorized, deny and log.
- A2: If backup fails, retry and notify admin.

![UC-15 Customer Information Security](../diagrams/03_Use_Case/customer-information-security-use-case.png)

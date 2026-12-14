# Use Case Model

TITLE: Development of a Web- and Android-Based Rent and Utility Billing Management System using React and Flutter for Boarding Houses
TEAM: BankPay

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate users
    a. Give account-data consent
    b. Sign out
B. Manage user accounts
    c. Assign roles and property access
C. Configure property
D. Record readings and calculate utilities
    d. Configure shared-charge allocation
    e. Validate utility entries
    f. Show correction guidance
E. Prepare and publish bills
    g. Create bill draft
    h. Review and publish bill
    i. Record bill correction
F. View bills and submit payment proof
    j. View assigned bills
    k. Submit payment proof
    l. Submit privacy request
G. Review payment proofs
    m. Approve proof
    n. Reject proof
    o. Update payment status
H. Send bill notifications
I. Download monthly reports
J. Manage owner subscription
    p. Process subscription payment

## Actors
1. Boarding House Owner
2. Caretaker / Property Manager
3. Tenant / Boarder
4. System Administrator
5. Google Sign-In Service
6. Email Delivery Service
7. Subscription Payment Gateway

## Generalizations

## Communications
1 -> {A, B, C, D, E, F, G, H, I, J}
2 -> {A, D, E, G, H}
3 -> {A, F}
A <- {4, 5}
B <- 4
H <- {3, 6}
J <- 7

## Relationships
A -> a
b <- A
B -> c
d <- D
D -> e
f <- D
E -> {g, h}
i <- E
F -> j
k <- F
l <- F
G -> o
m <- G
n <- G
J -> p

## Specifications
A:
- pre-condition: The user can open the authentication screen and has an account accepted by Google Sign-In.
- post-condition: The user is signed in with an approved role or has signed out.
- exception: If authentication fails, the user lacks an approved role, or the user declines required consent, then show an access message on the authentication screen.
B:
- pre-condition: The owner is signed in with administrator permissions.
- post-condition: The account and its role or property access are updated and role changes are recorded.
- exception: If an account change or assignment is invalid, then show a correction message on the account form.
C:
- pre-condition: The owner is signed in and can manage the property.
- post-condition: The property's rooms, tenant assignments, billing settings, and utility rules are saved.
- exception: If required property information is invalid, then show the correction on the property form.
D:
- pre-condition: The owner or assigned caretaker can access the property and billing period.
- post-condition: The reading is saved and valid utility charges are calculated.
- exception: If a reading, rate, period, or tenant assignment is invalid, then show the required correction on the utility-entry form.
E:
- pre-condition: The owner or assigned caretaker can access the tenant's property and billing data.
- post-condition: One itemized bill is published for the period and its history is retained.
- exception: If billing data is incomplete or a bill already exists for the period, then show an error on the bill draft.
F:
- pre-condition: The tenant is assigned to the bill and is signed in.
- post-condition: The tenant can view the assigned bill and any submitted proof or privacy request is recorded.
- exception: If the tenant is not assigned to the bill or a proof upload fails, then show an access or upload error on the bill screen.
G:
- pre-condition: An owner or assigned caretaker can access a submitted payment proof.
- post-condition: The review decision, verifier, timestamp, amount, reference, and resulting status are recorded.
- exception: If the proof cannot be accessed or the decision cannot be saved, then show an error on the verification queue.
H:
- pre-condition: A bill has been published or has become overdue.
- post-condition: The in-app notice and configured email delivery status are recorded.
- exception: If email delivery fails, then show the undelivered status on the notification view.
I:
- pre-condition: The owner is signed in and can access monthly billing records.
- post-condition: The requested monthly summary is available to download.
- exception: If the report cannot be generated, then show an error on the report page.
J:
- pre-condition: The owner is signed in and can enroll in the service subscription.
- post-condition: The subscription payment result and access status are recorded separately from tenant bill payments.
- exception: If the payment gateway declines or cannot confirm payment, then show the failure on the subscription screen.

## Basic flow
A:
1. The user opens the app. -> The authentication screen appears.
2. The user selects Google sign-up or sign-in. -> Google Sign-In opens.
3. The user authenticates. -> Google Sign-In returns the account identity.
4. The user reviews and accepts the data-processing notice. -> The system records consent.
5. The system checks the user's assigned role. -> The approved home screen appears or access is denied.
6. The signed-in user selects sign out. -> The system ends the session.
B:
1. The owner opens account management. -> The system displays manageable accounts.
2. The owner creates, updates, disables, or changes access for an account. -> The system validates the changes.
3. The owner saves the changes. -> The system updates account access and records role changes.
C:
1. The owner opens property settings. -> The property form appears.
2. The owner enters rooms, tenant assignments, rent, billing dates, due dates, payment instructions, and utility rules. -> The system validates the entries.
3. The owner saves the property settings. -> The system stores the property configuration.
D:
1. The owner or assigned caretaker selects a tenant and billing period. -> The utility-entry form appears.
2. The user enters the meter identifier, previous and current readings, and any note or photo. -> The system validates the reading and assignment.
3. The user selects the configured utility method. -> The system calculates the charge and displays its inputs.
4. The user saves the reading. -> The system records the reading and calculated charge.
E:
1. The owner or assigned caretaker selects a tenant and billing period. -> The system gathers rent, utility charges, prior balance, adjustments, and due date.
2. The user reviews the draft. -> The system displays the itemized bill and total.
3. The user publishes the bill. -> The system prevents a duplicate, retains the published bill, and records the event.
F:
1. The tenant opens the bills page. -> The system displays only the tenant's assigned bills.
2. The tenant selects a bill. -> The system displays its items, balance, due date, payment instructions, history, and calculation inputs.
3. The tenant submits proof with its amount and payment date after providing required consent. -> The system records the proof or displays an upload error.
G:
1. The owner or assigned caretaker opens the payment-verification queue. -> The system displays submitted proofs for assigned properties.
2. The user selects a proof. -> The system displays the proof and related bill.
3. The user approves or rejects the proof with a reason. -> The system records the reviewer, time, amount, and reference.
4. The system updates the bill status. -> The updated status is available to the owner, caretaker, and tenant.
H:
1. The owner or assigned caretaker publishes a bill, or a bill becomes overdue. -> The system prepares the tenant notices.
2. The system sends an in-app notice and configured email. -> The email service returns a delivery result.
3. The system records the delivery result. -> The responsible operator can see any delivery failure.
I:
1. The owner selects a billing period and report filters. -> The system validates the owner's access and filters.
2. The owner requests the monthly summary. -> The system calculates billed, collected, outstanding, and utility amounts.
3. The owner downloads the summary. -> The system provides the report file.
J:
1. The owner selects a service subscription. -> The system prepares a subscription payment request.
2. The owner submits the payment. -> The system sends the request to the subscription payment gateway.
3. The gateway returns a payment result. -> The system records the result and subscription status separately from tenant bills.
4. The owner views the subscription status. -> The system displays the recorded status.
```

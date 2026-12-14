# Business Requirements

TITLE: Development of a Web- and Android-Based Rent and Utility Billing Management System using React and Flutter for Boarding Houses
TEAM: BankPay

## Requirements

```
# Requirements Determination

## User Requirements
1. The users can sign up, sign in, and sign out securely using Google Sign-In.
2. Users will be able to manage user accounts, assign roles, and set property assignments through administrator access.
3. The app will let boarding house owners configure a property, rooms or bedspaces, tenant assignments, monthly rent, billing dates, due dates, payment instructions, and utility rules.
4. The users can record meter readings and calculate electricity and water charges using sub-meter or shared-charge methods.
4.1. The users can configure utility rates and allocation counts for shared charges.
5. The app will prepare and publish itemized monthly bills for tenants.
6. The users can view assigned bills and payment history and submit proof of payment for verification.
6.1. Users will be able to consent to personal-data processing and request correction, deletion, or privacy support for account and receipt data.
7. The app will let owners and assigned caretakers review payment proofs, approve or reject them with a reason, and see an accurate payment status.
8. The app will send in-app notices and configured email reminders when bills are published or overdue.
9. The users can review and download monthly summaries of billed, collected, outstanding, and utility amounts with relevant filters.
10. The app will let owners subscribe to mint separately from tenant rent and utility payments.
---
-1. The app will offer opt-in public property and room availability and guest inquiries without exposing private tenant or financial data.
-2. The app will let tenants pay rent and utilities online and reconcile bank payments automatically.
-3. The app will let owners manage multiple properties from one account.
-4. The app will support SMS, push campaigns, scheduled campaigns, and other messaging channels.
-5. The app will support maintenance requests, lease generation, visitor management, and community chat.
-6. The app will support OCR receipt scanning, smart-meter integrations, predictive analytics, and dynamic pricing.
-7. The app will support full accounting, tax reporting, payroll, multi-currency, and multi-country features.
-8. The app will encrypt data in transit and at rest, store receipts in private object storage, minimize collected data, and enforce documented retention limits with legal exceptions.
-9. The app will store monetary values at fixed precision and define line-item rounding.
-10. The app will back up production data on a documented schedule and support tested restoration before launch.
-11. The app will define billing grace periods, late-fee policies, and detailed partial-payment behavior after those policies are decided.
## Functional Requirements
1. Authentication: The system shall allow the users to sign up, sign in, and sign out using Google Sign-In and restrict access until an approved role is assigned.
2. User Management: The system shall allow the users to manage accounts when they have administrator permissions, including assigning or changing roles and property access, recording role changes, and disabling accounts without deleting financial history.
3. Property Setup: The system shall allow the users to configure property rooms or bedspaces, tenant assignments, monthly rent, billing and due dates, payment instructions, utility methods, and rates when they have owner permissions.
4. Meter Readings: The system shall allow the users to record the meter identifier, dated previous and current readings, responsible user, and optional note or photo when they have owner or assigned-caretaker permissions.
4. Utility Calculations: The system shall allow the users to calculate sub-meter charges from the reading difference and configured rate and shared charges from the configured amount divided by the allocation count; reject negative differences, missing rates, invalid periods, or unassigned tenants with a correction message.
4.1. Shared Charge Setup: The system shall allow the users to configure the allocation count for shared utility charges when they have owner permissions.
5. Bill Preparation: The system shall allow the users to create a monthly draft containing rent, utility lines, prior balance, adjustments, due date, and total, and prevent duplicate bills for the same tenant and period when they have owner or assigned-caretaker permissions.
5. Bill Review and History: The system shall allow the users to review and publish bills, keep published bills immutable, record adjustments or replacements, and retain traceable events for bill publication and correction when they have owner or assigned-caretaker permissions.
6. Tenant Bill Access: The system shall allow the users to view only their assigned bills, balances, due dates, payment instructions, payment history, and bill calculation inputs when they have tenant permissions.
6. Proof of Payment: The system shall allow the users to upload one or more payment-proof files with amount and payment date, require applicable processing consent, and surface failed uploads instead of reporting success when they have tenant permissions.
6.1. Privacy Requests: The system shall allow the users to record consent before processing account or receipt data and submit correction, deletion, or privacy-help requests, subject to legal retention requirements.
7. Payment Verification: The system shall allow the users to approve or reject submissions with a reason and record the verifier, timestamp, amount, and receipt reference when they have owner or assigned-caretaker permissions.
7. Payment Status: The system shall allow the users to see one shared bill status of Unpaid, Proof submitted, Partially paid, Paid, or Overdue, with rejected proof returned to unpaid.
8. Bill Notifications: The system shall allow the users to receive in-app notices and configured email reminders for bill publication and overdue status and surface delivery failures to responsible operators when they have tenant permissions.
9. Owner Reports: The system shall allow the users to download monthly billed, collected, outstanding, and utility summaries filtered by property, room, billing period, and payment status when they have owner permissions.
10. Owner Subscription: The system shall allow the users to enroll in recurring service subscriptions, process subscription payments, and view subscription status separately from tenant rent and utility records when they have owner permissions.
```

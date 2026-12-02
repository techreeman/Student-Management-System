# Online Payment System Requirements Checklist

## Stakeholders
- [x] Customers who make payments
- [x] Merchants who receive payments
- [x] Payment gateway and bank
- [x] Support, security and compliance teams

## Project goals
- [x] Let customers pay for an order and receive a clear result
- [x] Prevent duplicate charges when a request is retried
- [x] Let authorized staff track payment status

## Success criteria
- [x] A successful gateway response marks the correct order as paid and creates a receipt
- [x] A declined payment leaves the order unpaid and displays a useful message
- [x] Retrying the same payment request with the same idempotency key does not create another charge

## Dependencies
- [x] Payment gateway API and test environment
- [x] Bank connectivity and HTTPS connection
- [x] Order database and authenticated user accounts

## Possible risks
- [x] Gateway downtime can delay payment confirmation
- [x] Repeated requests can cause duplicate charges without idempotency
- [x] Unauthorized access can expose payment information

These checked items mean the planning checklist is filled in. They do not claim a payment system has been built or tested.

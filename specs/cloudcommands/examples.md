# CloudCommands Examples

        ## UpdateCustomerAddress

        ```json
        {
  "specversion": "0.1",
  "id": "cmd-12345",
  "source": "urn:app:customer-portal",
  "type": "com.cloudmessages.command",
  "time": "2026-04-06T12:00:00Z",
  "commandname": "UpdateCustomerAddress",
  "operation": "update",
  "target": "urn:service:customer-profile",
  "correlationid": "corr-789",
  "requestid": "req-456",
  "expectedversion": 7,
  "data": {
    "customerId": "cust-1001",
    "address": {
      "line1": "10 Main Street",
      "city": "London",
      "postalCode": "SW1A 1AA",
      "country": "GB"
    }
  }
}
        ```

        ## CreateCustomer

        ```json
        {
          "specversion": "0.1",
          "id": "cmd-create-customer-1",
          "source": "urn:app:onboarding-portal",
          "type": "com.cloudmessages.command",
          "time": "2026-04-06T12:10:00Z",
          "commandname": "CreateCustomer",
          "operation": "create",
          "target": "urn:service:customer-profile",
          "requestid": "req-create-1",
          "correlationid": "corr-create-1",
          "data": {
            "email": "jane@example.com",
            "displayName": "Jane Doe"
          }
        }
        ```

        ## DeleteCustomer

        ```json
        {
          "specversion": "0.1",
          "id": "cmd-delete-customer-1",
          "source": "urn:app:ops-console",
          "type": "com.cloudmessages.command",
          "time": "2026-04-06T12:20:00Z",
          "commandname": "DeleteCustomer",
          "operation": "delete",
          "target": "urn:service:customer-profile",
          "data": {
            "customerId": "cust-1001"
          }
        }
        ```

        ## AssignAddressToCustomer

        ```json
        {
          "specversion": "0.1",
          "id": "cmd-assign-address-1",
          "source": "urn:app:customer-portal",
          "type": "com.cloudmessages.command",
          "time": "2026-04-06T12:25:00Z",
          "commandname": "AssignAddressToCustomer",
          "operation": "action",
          "target": "urn:service:customer-profile",
          "data": {
            "customerId": "cust-1001",
            "addressId": "addr-2001"
          }
        }
        ```

        ## DebitAccount with expectedversion

        ```json
        {
          "specversion": "0.1",
          "id": "cmd-debit-account-1",
          "source": "urn:app:payments",
          "type": "com.cloudmessages.command",
          "time": "2026-04-06T12:30:00Z",
          "commandname": "DebitAccount",
          "operation": "action",
          "target": "urn:service:ledger",
          "expectedversion": 18,
          "data": {
            "accountId": "acct-900",
            "amount": 125.0,
            "currency": "GBP"
          }
        }
        ```

        ## CreditAccount with idempotencykey

        ```json
        {
          "specversion": "0.1",
          "id": "cmd-credit-account-1",
          "source": "urn:app:payments",
          "type": "com.cloudmessages.command",
          "time": "2026-04-06T12:31:00Z",
          "commandname": "CreditAccount",
          "operation": "action",
          "target": "urn:service:ledger",
          "idempotencykey": "credit-2026-04-06-0001",
          "data": {
            "accountId": "acct-900",
            "amount": 125.0,
            "currency": "GBP"
          }
        }
        ```

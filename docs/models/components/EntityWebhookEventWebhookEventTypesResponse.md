# EntityWebhookEventWebhookEventTypesResponse

The list of events to enable for this webhook. You may specify `'*'` to add all events, except those
that require explicit selection.

## Example Usage

```java
import com.mollie.mollie.models.components.EntityWebhookEventWebhookEventTypesResponse;

EntityWebhookEventWebhookEventTypesResponse value = EntityWebhookEventWebhookEventTypesResponse.PAYMENT_PAID;

// Open enum: use .of() to create instances from custom string values
EntityWebhookEventWebhookEventTypesResponse custom = EntityWebhookEventWebhookEventTypesResponse.of("custom_value");
```


## Values

| Name                                         | Value                                        |
| -------------------------------------------- | -------------------------------------------- |
| `PAYMENT_PAID`                               | payment.paid                                 |
| `PAYMENT_AUTHORIZED`                         | payment.authorized                           |
| `PAYMENT_FAILED`                             | payment.failed                               |
| `PAYMENT_CANCELED`                           | payment.canceled                             |
| `PAYMENT_EXPIRED`                            | payment.expired                              |
| `PAYMENT_PENDING`                            | payment.pending                              |
| `REFUND_QUEUED`                              | refund.queued                                |
| `REFUND_PENDING`                             | refund.pending                               |
| `REFUND_PROCESSING`                          | refund.processing                            |
| `REFUND_REFUNDED`                            | refund.refunded                              |
| `REFUND_FAILED`                              | refund.failed                                |
| `REFUND_CANCELED`                            | refund.canceled                              |
| `CHARGEBACK_RECEIVED`                        | chargeback.received                          |
| `CHARGEBACK_REVERSED`                        | chargeback.reversed                          |
| `CAPTURE_SUCCEEDED`                          | capture.succeeded                            |
| `CAPTURE_FAILED`                             | capture.failed                               |
| `PAYMENT_LINK_PAID`                          | payment-link.paid                            |
| `BALANCE_TRANSACTION_CREATED`                | balance-transaction.created                  |
| `PAYOUT_INITIATED`                           | payout.initiated                             |
| `PAYOUT_PROCESSING_AT_BANK`                  | payout.processing-at-bank                    |
| `PAYOUT_COMPLETED`                           | payout.completed                             |
| `PAYOUT_CANCELED`                            | payout.canceled                              |
| `PAYOUT_FAILED`                              | payout.failed                                |
| `SALES_INVOICE_CREATED`                      | sales-invoice.created                        |
| `SALES_INVOICE_ISSUED`                       | sales-invoice.issued                         |
| `SALES_INVOICE_CANCELED`                     | sales-invoice.canceled                       |
| `SALES_INVOICE_PAID`                         | sales-invoice.paid                           |
| `SALES_INVOICE_E_INVOICE_FAILED`             | sales-invoice.e-invoice-failed               |
| `SALES_INVOICE_E_INVOICE_ISSUED`             | sales-invoice.e-invoice-issued               |
| `BUSINESS_ACCOUNT_TRANSFER_REQUESTED`        | business-account-transfer.requested          |
| `BUSINESS_ACCOUNT_TRANSFER_INITIATED`        | business-account-transfer.initiated          |
| `BUSINESS_ACCOUNT_TRANSFER_PENDING_REVIEW`   | business-account-transfer.pending-review     |
| `BUSINESS_ACCOUNT_TRANSFER_PROCESSED`        | business-account-transfer.processed          |
| `BUSINESS_ACCOUNT_TRANSFER_FAILED`           | business-account-transfer.failed             |
| `BUSINESS_ACCOUNT_TRANSFER_BLOCKED`          | business-account-transfer.blocked            |
| `BUSINESS_ACCOUNT_TRANSFER_RETURNED`         | business-account-transfer.returned           |
| `BUSINESS_ACCOUNT_DRAFT_TRANSFER_CREATED`    | business-account-draft-transfer.created      |
| `BUSINESS_ACCOUNT_DRAFT_TRANSFER_APPROVED`   | business-account-draft-transfer.approved     |
| `BUSINESS_ACCOUNT_DRAFT_TRANSFER_DECLINED`   | business-account-draft-transfer.declined     |
| `BUSINESS_ACCOUNT_DRAFT_TRANSFER_REQUESTED`  | business-account-draft-transfer.requested    |
| `BUSINESS_ACCOUNT_DRAFT_TRANSFER_EXECUTED`   | business-account-draft-transfer.executed     |
| `BUSINESS_ACCOUNT_DRAFT_TRANSFER_FAILED`     | business-account-draft-transfer.failed       |
| `BUSINESS_ACCOUNT_CREATED`                   | business-account.created                     |
| `UNMATCHED_CREDIT_TRANSFER_RECEIVED`         | unmatched-credit-transfer.received           |
| `UNMATCHED_CREDIT_TRANSFER_MATCHED`          | unmatched-credit-transfer.matched            |
| `UNMATCHED_CREDIT_TRANSFER_RETURNED`         | unmatched-credit-transfer.returned           |
| `UNMATCHED_CREDIT_TRANSFER_EXPIRED`          | unmatched-credit-transfer.expired            |
| `UNMATCHED_CREDIT_TRANSFER_MATCH_COMPLETED`  | unmatched-credit-transfer.match.completed    |
| `UNMATCHED_CREDIT_TRANSFER_MATCH_FAILED`     | unmatched-credit-transfer.match.failed       |
| `UNMATCHED_CREDIT_TRANSFER_RETURN_COMPLETED` | unmatched-credit-transfer.return.completed   |
| `UNMATCHED_CREDIT_TRANSFER_RETURN_FAILED`    | unmatched-credit-transfer.return.failed      |
| `REPORT_COMPLETED`                           | report.completed                             |
| `REPORT_FAILED`                              | report.failed                                |
| `DISPUTE_CREATED`                            | dispute.created                              |
| `DISPUTE_UPDATED`                            | dispute.updated                              |
| `DISPUTE_RESOLVED`                           | dispute.resolved                             |
| `FILE_ACCEPTED`                              | file.accepted                                |
| `FILE_REJECTED`                              | file.rejected                                |
| `FILE_FAILED`                                | file.failed                                  |
| `WILDCARD`                                   | *                                            |
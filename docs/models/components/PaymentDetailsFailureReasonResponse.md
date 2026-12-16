# PaymentDetailsFailureReasonResponse

A failure code to help understand why the payment failed.

Note: `Unknown reason` is a PPRO-specific fallback value and is returned
as-is (title case, with a space), unlike every other value in this enum.
It's distinct from `unknown_reason`, which is the equivalent fallback for
card payments.

## Example Usage

```java
import com.mollie.mollie.models.components.PaymentDetailsFailureReasonResponse;

PaymentDetailsFailureReasonResponse value = PaymentDetailsFailureReasonResponse.AUTHENTICATION_ABANDONED;

// Open enum: use .of() to create instances from custom string values
PaymentDetailsFailureReasonResponse custom = PaymentDetailsFailureReasonResponse.of("custom_value");
```


## Values

| Name                             | Value                            |
| -------------------------------- | -------------------------------- |
| `AUTHENTICATION_ABANDONED`       | authentication_abandoned         |
| `AUTHENTICATION_FAILED`          | authentication_failed            |
| `AUTHENTICATION_REQUIRED`        | authentication_required          |
| `AUTHENTICATION_UNAVAILABLE_ACS` | authentication_unavailable_acs   |
| `CARD_DECLINED`                  | card_declined                    |
| `CARD_EXPIRED`                   | card_expired                     |
| `INACTIVE_CARD`                  | inactive_card                    |
| `INSUFFICIENT_FUNDS`             | insufficient_funds               |
| `INVALID_ACCOUNT`                | invalid_account                  |
| `INVALID_CVV`                    | invalid_cvv                      |
| `INVALID_CARD_HOLDER_NAME`       | invalid_card_holder_name         |
| `INVALID_CARD_NUMBER`            | invalid_card_number              |
| `INVALID_CARD_TYPE`              | invalid_card_type                |
| `POSSIBLE_FRAUD`                 | possible_fraud                   |
| `REFUSED_BY_ISSUER`              | refused_by_issuer                |
| `SHOPPER_BLOCKED_CARD`           | shopper_blocked_card             |
| `UNKNOWN_REASON_LOWER`           | unknown_reason                   |
| `UNKNOWN_REASON_MIXED`           | Unknown reason                   |
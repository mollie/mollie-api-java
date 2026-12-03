# EvidenceTypeResponse

The type of evidence attached to a dispute defense.

## Example Usage

```java
import com.mollie.mollie.models.components.EvidenceTypeResponse;

EvidenceTypeResponse value = EvidenceTypeResponse.SHIPPING_PROOF;

// Open enum: use .of() to create instances from custom string values
EvidenceTypeResponse custom = EvidenceTypeResponse.of("custom_value");
```


## Values

| Name                     | Value                    |
| ------------------------ | ------------------------ |
| `SHIPPING_PROOF`         | shipping-proof           |
| `CUSTOMER_COMMUNICATION` | customer-communication   |
| `REFUND_PROOF`           | refund-proof             |
| `CANCELLATION_POLICY`    | cancellation-policy      |
| `TERMS_OF_SERVICE`       | terms-of-service         |
| `RECEIPT`                | receipt                  |
| `OTHER`                  | other                    |
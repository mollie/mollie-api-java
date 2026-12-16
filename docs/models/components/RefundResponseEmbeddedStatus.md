# RefundResponseEmbeddedStatus

## Example Usage

```java
import com.mollie.mollie.models.components.RefundResponseEmbeddedStatus;

RefundResponseEmbeddedStatus value = RefundResponseEmbeddedStatus.QUEUED;

// Open enum: use .of() to create instances from custom string values
RefundResponseEmbeddedStatus custom = RefundResponseEmbeddedStatus.of("custom_value");
```


## Values

| Name         | Value        |
| ------------ | ------------ |
| `QUEUED`     | queued       |
| `PENDING`    | pending      |
| `PROCESSING` | processing   |
| `REFUNDED`   | refunded     |
| `FAILED`     | failed       |
| `CANCELED`   | canceled     |
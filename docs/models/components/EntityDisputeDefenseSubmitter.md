# EntityDisputeDefenseSubmitter

Indicates who submitted the dispute defense.

## Example Usage

```java
import com.mollie.mollie.models.components.EntityDisputeDefenseSubmitter;

EntityDisputeDefenseSubmitter value = EntityDisputeDefenseSubmitter.CUSTOMER;

// Open enum: use .of() to create instances from custom string values
EntityDisputeDefenseSubmitter custom = EntityDisputeDefenseSubmitter.of("custom_value");
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `CUSTOMER`       | customer         |
| `PAYMENT_METHOD` | payment-method   |
| `ME`             | me               |
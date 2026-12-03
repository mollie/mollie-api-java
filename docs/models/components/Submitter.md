# Submitter

Indicates who submitted the dispute defense.

## Example Usage

```java
import com.mollie.mollie.models.components.Submitter;

Submitter value = Submitter.CUSTOMER;

// Open enum: use .of() to create instances from custom string values
Submitter custom = Submitter.of("custom_value");
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `CUSTOMER`       | customer         |
| `PAYMENT_METHOD` | payment-method   |
| `ME`             | me               |
# ProductVariantType

Determines how this product variant's `dimensions` are structured.

## Example Usage

```java
import com.mollie.mollie.models.components.ProductVariantType;

ProductVariantType value = ProductVariantType.PAYMENT_METHOD;

// Open enum: use .of() to create instances from custom string values
ProductVariantType custom = ProductVariantType.of("custom_value");
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `PAYMENT_METHOD` | payment-method   |
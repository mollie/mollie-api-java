# ProductVariantTaxCategory

The tax category that identifies the correct fee type for this product variant.

## Example Usage

```java
import com.mollie.mollie.models.components.ProductVariantTaxCategory;

ProductVariantTaxCategory value = ProductVariantTaxCategory.TRANSACTION_FEES;

// Open enum: use .of() to create instances from custom string values
ProductVariantTaxCategory custom = ProductVariantTaxCategory.of("custom_value");
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `TRANSACTION_FEES` | transaction-fees   |
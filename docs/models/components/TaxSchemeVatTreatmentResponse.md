# TaxSchemeVatTreatmentResponse

The VAT situation applied to this group of billable variants. Defaults to `standard` when omitted.

## Example Usage

```java
import com.mollie.mollie.models.components.TaxSchemeVatTreatmentResponse;

TaxSchemeVatTreatmentResponse value = TaxSchemeVatTreatmentResponse.STANDARD;

// Open enum: use .of() to create instances from custom string values
TaxSchemeVatTreatmentResponse custom = TaxSchemeVatTreatmentResponse.of("custom_value");
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `STANDARD` | standard   |
| `EXEMPT`   | exempt     |
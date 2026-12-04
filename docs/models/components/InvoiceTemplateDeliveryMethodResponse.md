# InvoiceTemplateDeliveryMethodResponse

An atomic delivery method used to send invoices generated with this template.

## Example Usage

```java
import com.mollie.mollie.models.components.InvoiceTemplateDeliveryMethodResponse;

InvoiceTemplateDeliveryMethodResponse value = InvoiceTemplateDeliveryMethodResponse.EMAIL;

// Open enum: use .of() to create instances from custom string values
InvoiceTemplateDeliveryMethodResponse custom = InvoiceTemplateDeliveryMethodResponse.of("custom_value");
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `EMAIL`     | email       |
| `E_INVOICE` | e-invoice   |
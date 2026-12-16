# PricingRateSource

Indicates where this pricing rate comes from.

## Example Usage

```java
import com.mollie.mollie.models.components.PricingRateSource;

PricingRateSource value = PricingRateSource.BASE;

// Open enum: use .of() to create instances from custom string values
PricingRateSource custom = PricingRateSource.of("custom_value");
```


## Values

| Name      | Value     |
| --------- | --------- |
| `BASE`    | base      |
| `SEGMENT` | segment   |
| `DEFAULT` | default   |
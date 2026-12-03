# Outcome

The canonical outcome of the resolution.

## Example Usage

```java
import com.mollie.mollie.models.components.Outcome;

Outcome value = Outcome.WON;

// Open enum: use .of() to create instances from custom string values
Outcome custom = Outcome.of("custom_value");
```


## Values

| Name   | Value  |
| ------ | ------ |
| `WON`  | WON    |
| `LOST` | LOST   |
# Status

The current status of the dispute.

## Example Usage

```java
import com.mollie.mollie.models.components.Status;

Status value = Status.OPEN;

// Open enum: use .of() to create instances from custom string values
Status custom = Status.of("custom_value");
```


## Values

| Name                | Value               |
| ------------------- | ------------------- |
| `OPEN`              | open                |
| `RESPONSE_REQUIRED` | response-required   |
| `UNDER_REVIEW`      | under-review        |
| `LOST`              | lost                |
| `WON`               | won                 |
# DisputeStatus

The current status of the dispute.

## Example Usage

```java
import com.mollie.mollie.models.components.DisputeStatus;

DisputeStatus value = DisputeStatus.OPEN;

// Open enum: use .of() to create instances from custom string values
DisputeStatus custom = DisputeStatus.of("custom_value");
```


## Values

| Name                | Value               |
| ------------------- | ------------------- |
| `OPEN`              | open                |
| `RESPONSE_REQUIRED` | response-required   |
| `UNDER_REVIEW`      | under-review        |
| `LOST`              | lost                |
| `WON`               | won                 |
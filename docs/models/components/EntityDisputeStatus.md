# EntityDisputeStatus

The current status of the dispute.

## Example Usage

```java
import com.mollie.mollie.models.components.EntityDisputeStatus;

EntityDisputeStatus value = EntityDisputeStatus.OPEN;

// Open enum: use .of() to create instances from custom string values
EntityDisputeStatus custom = EntityDisputeStatus.of("custom_value");
```


## Values

| Name                | Value               |
| ------------------- | ------------------- |
| `OPEN`              | open                |
| `RESPONSE_REQUIRED` | response-required   |
| `UNDER_REVIEW`      | under-review        |
| `LOST`              | lost                |
| `WON`               | won                 |
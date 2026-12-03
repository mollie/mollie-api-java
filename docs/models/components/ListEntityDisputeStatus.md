# ListEntityDisputeStatus

The current status of the dispute.

## Example Usage

```java
import com.mollie.mollie.models.components.ListEntityDisputeStatus;

ListEntityDisputeStatus value = ListEntityDisputeStatus.OPEN;

// Open enum: use .of() to create instances from custom string values
ListEntityDisputeStatus custom = ListEntityDisputeStatus.of("custom_value");
```


## Values

| Name                | Value               |
| ------------------- | ------------------- |
| `OPEN`              | open                |
| `RESPONSE_REQUIRED` | response-required   |
| `UNDER_REVIEW`      | under-review        |
| `LOST`              | lost                |
| `WON`               | won                 |
# ListEntityDisputeDefenseStatus

The processing state of the defense submission.

## Example Usage

```java
import com.mollie.mollie.models.components.ListEntityDisputeDefenseStatus;

ListEntityDisputeDefenseStatus value = ListEntityDisputeDefenseStatus.PENDING;

// Open enum: use .of() to create instances from custom string values
ListEntityDisputeDefenseStatus custom = ListEntityDisputeDefenseStatus.of("custom_value");
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `PENDING`   | pending     |
| `SUBMITTED` | submitted   |
| `COMPLETED` | completed   |
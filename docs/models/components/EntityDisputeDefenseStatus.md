# EntityDisputeDefenseStatus

The processing state of the defense submission.

## Example Usage

```java
import com.mollie.mollie.models.components.EntityDisputeDefenseStatus;

EntityDisputeDefenseStatus value = EntityDisputeDefenseStatus.PENDING;

// Open enum: use .of() to create instances from custom string values
EntityDisputeDefenseStatus custom = EntityDisputeDefenseStatus.of("custom_value");
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `PENDING`   | pending     |
| `SUBMITTED` | submitted   |
| `COMPLETED` | completed   |
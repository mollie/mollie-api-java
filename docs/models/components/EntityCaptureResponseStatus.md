# EntityCaptureResponseStatus

The capture's status.

## Example Usage

```java
import com.mollie.mollie.models.components.EntityCaptureResponseStatus;

EntityCaptureResponseStatus value = EntityCaptureResponseStatus.PENDING;

// Open enum: use .of() to create instances from custom string values
EntityCaptureResponseStatus custom = EntityCaptureResponseStatus.of("custom_value");
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `PENDING`   | pending     |
| `SUCCEEDED` | succeeded   |
| `FAILED`    | failed      |
# CaptureResponseEmbeddedStatus

The capture's status.

## Example Usage

```java
import com.mollie.mollie.models.components.CaptureResponseEmbeddedStatus;

CaptureResponseEmbeddedStatus value = CaptureResponseEmbeddedStatus.PENDING;

// Open enum: use .of() to create instances from custom string values
CaptureResponseEmbeddedStatus custom = CaptureResponseEmbeddedStatus.of("custom_value");
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `PENDING`   | pending     |
| `SUCCEEDED` | succeeded   |
| `FAILED`    | failed      |
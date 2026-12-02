# EntityFileStatus

The current status of the file.

## Example Usage

```java
import com.mollie.mollie.models.components.EntityFileStatus;

EntityFileStatus value = EntityFileStatus.PENDING;

// Open enum: use .of() to create instances from custom string values
EntityFileStatus custom = EntityFileStatus.of("custom_value");
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `PENDING`  | pending    |
| `ACCEPTED` | accepted   |
| `REJECTED` | rejected   |
| `FAILED`   | failed     |
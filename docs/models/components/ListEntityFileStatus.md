# ListEntityFileStatus

The current status of the file.

## Example Usage

```java
import com.mollie.mollie.models.components.ListEntityFileStatus;

ListEntityFileStatus value = ListEntityFileStatus.PENDING;

// Open enum: use .of() to create instances from custom string values
ListEntityFileStatus custom = ListEntityFileStatus.of("custom_value");
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `PENDING`  | pending    |
| `ACCEPTED` | accepted   |
| `REJECTED` | rejected   |
| `FAILED`   | failed     |
# Source

Indicates the pricing rate source. This endpoint never returns `segment`, since it
isn't scoped to a pricing segment.

## Example Usage

```java
import com.mollie.mollie.models.operations.Source;

Source value = Source.BASE;
```


## Values

| Name      | Value     |
| --------- | --------- |
| `BASE`    | base      |
| `DEFAULT` | default   |
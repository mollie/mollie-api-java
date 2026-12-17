# ResellPricing

## Overview

### Available Operations

* [list](#list) - List pricing segments
* [create](#create) - Create pricing segment
* [get](#get) - Get pricing segment
* [update](#update) - Update pricing segment
* [delete](#delete) - Delete pricing segment
* [listSegmentRates](#listsegmentrates) - List segment pricing rates
* [updateSegmentRate](#updatesegmentrate) - Update segment pricing rate
* [deleteSegmentRate](#deletesegmentrate) - Reset segment pricing rate
* [listSegmentClients](#listsegmentclients) - List segment clients
* [listRates](#listrates) - List pricing rates
* [updateRate](#updaterate) - Update base pricing rate
* [deleteRate](#deleterate) - Reset base pricing rate
* [listClients](#listclients) - List partner clients
* [listClientRates](#listclientrates) - List client pricing rates
* [getClient](#getclient) - Get partner client
* [updateClientSegment](#updateclientsegment) - Update client segment association

## list

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a paginated list of all pricing segments configured for your organization.

### Example Usage

<!-- UsageSnippet language="java" operationID="list-pricing-segments" method="get" path="/v2/connect/pricing-segments" example="list-pricing-segments-200-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.ListPricingSegmentsRequest;
import com.mollie.mollie.models.operations.ListPricingSegmentsResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        ListPricingSegmentsRequest req = ListPricingSegmentsRequest.builder()
                .limit(50L)
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();


        sdk.resellPricing().list()
                .callAsStream()
                .forEach((ListPricingSegmentsResponse item) -> {
                   // handle page
                });

    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [ListPricingSegmentsRequest](../../models/operations/ListPricingSegmentsRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[ListPricingSegmentsResponse](../../models/operations/ListPricingSegmentsResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 429               | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## create

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Creates a new pricing segment for your organization, so you can assign clients to it and override your base
rates for them.

### Example Usage

<!-- UsageSnippet language="java" operationID="create-pricing-segment" method="post" path="/v2/connect/pricing-segments" example="create-pricing-segment-201-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.components.SegmentRequest;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.CreatePricingSegmentResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        CreatePricingSegmentResponse res = sdk.resellPricing().create()
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .segmentRequest(SegmentRequest.builder()
                    .name("Amsterdam Bars")
                    .build())
                .call();

        if (res.object().isPresent()) {
            System.out.println(res.object().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `idempotencyKey`                                                                                                                                                                        | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `xClientSignature`                                                                                                                                                                      | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `xClientSignedAt`                                                                                                                                                                       | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |
| `segmentRequest`                                                                                                                                                                        | [SegmentRequest](../../models/components/SegmentRequest.md)                                                                                                                             | :heavy_check_mark:                                                                                                                                                                      | N/A                                                                                                                                                                                     |                                                                                                                                                                                         |

### Response

**[CreatePricingSegmentResponse](../../models/operations/CreatePricingSegmentResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 422, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## get

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a single pricing segment by its ID.

### Example Usage

<!-- UsageSnippet language="java" operationID="get-pricing-segment" method="get" path="/v2/connect/pricing-segments/{pricingSegmentId}" example="get-pricing-segment-200-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.GetPricingSegmentResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        GetPricingSegmentResponse res = sdk.resellPricing().get()
                .pricingSegmentId("rpst_y27tcqhafthxeHYn5g9AH")
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .call();

        if (res.object().isPresent()) {
            System.out.println(res.object().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pricingSegmentId`                                                                                                                                                                      | *String*                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                      | Provide the ID of the pricing segment.                                                                                                                                                  | rpst_y27tcqhafthxeHYn5g9AH                                                                                                                                                              |
| `idempotencyKey`                                                                                                                                                                        | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `xClientSignature`                                                                                                                                                                      | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `xClientSignedAt`                                                                                                                                                                       | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |

### Response

**[GetPricingSegmentResponse](../../models/operations/GetPricingSegmentResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 404, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## update

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Rename an existing pricing segment.

### Example Usage

<!-- UsageSnippet language="java" operationID="update-pricing-segment" method="patch" path="/v2/connect/pricing-segments/{pricingSegmentId}" example="update-pricing-segment-200-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.components.SegmentRequest;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.UpdatePricingSegmentRequest;
import com.mollie.mollie.models.operations.UpdatePricingSegmentResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        UpdatePricingSegmentRequest req = UpdatePricingSegmentRequest.builder()
                .pricingSegmentId("rpst_y27tcqhafthxeHYn5g9AH")
                .segmentRequest(SegmentRequest.builder()
                    .name("Amsterdam Bars")
                    .build())
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        UpdatePricingSegmentResponse res = sdk.resellPricing().update()
                .request(req)
                .call();

        if (res.object().isPresent()) {
            System.out.println(res.object().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [UpdatePricingSegmentRequest](../../models/operations/UpdatePricingSegmentRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[UpdatePricingSegmentResponse](../../models/operations/UpdatePricingSegmentResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 404, 422, 429     | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## delete

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Permanently delete a pricing segment. Clients assigned to this segment revert to your organization's base
rates.

### Example Usage

<!-- UsageSnippet language="java" operationID="delete-pricing-segment" method="delete" path="/v2/connect/pricing-segments/{pricingSegmentId}" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.DeletePricingSegmentResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        DeletePricingSegmentResponse res = sdk.resellPricing().delete()
                .pricingSegmentId("rpst_y27tcqhafthxeHYn5g9AH")
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pricingSegmentId`                                                                                                                                                                      | *String*                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                      | Provide the ID of the pricing segment.                                                                                                                                                  | rpst_y27tcqhafthxeHYn5g9AH                                                                                                                                                              |
| `idempotencyKey`                                                                                                                                                                        | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `xClientSignature`                                                                                                                                                                      | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `xClientSignedAt`                                                                                                                                                                       | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |

### Response

**[DeletePricingSegmentResponse](../../models/operations/DeletePricingSegmentResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 404, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## listSegmentRates

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve the pricing rates specific to a pricing segment. A product with no rate override here falls back to
your organization's base rate.

### Example Usage

<!-- UsageSnippet language="java" operationID="list-segment-pricing-rates" method="get" path="/v2/connect/pricing-segments/{pricingSegmentId}/rates" example="list-segment-pricing-rates-200-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.ListSegmentPricingRatesRequest;
import com.mollie.mollie.models.operations.ListSegmentPricingRatesResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        ListSegmentPricingRatesRequest req = ListSegmentPricingRatesRequest.builder()
                .pricingSegmentId("rpst_y27tcqhafthxeHYn5g9AH")
                .limit(50L)
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();


        sdk.resellPricing().listSegmentRates()
                .callAsStream()
                .forEach((ListSegmentPricingRatesResponse item) -> {
                   // handle page
                });

    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [ListSegmentPricingRatesRequest](../../models/operations/ListSegmentPricingRatesRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[ListSegmentPricingRatesResponse](../../models/operations/ListSegmentPricingRatesResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 404, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## updateSegmentRate

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Update or create a rate override for a product within this pricing segment.

### Example Usage

<!-- UsageSnippet language="java" operationID="update-segment-pricing-rate" method="patch" path="/v2/connect/pricing-segments/{pricingSegmentId}/rates" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.*;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.UpdateSegmentPricingRateRequest;
import com.mollie.mollie.models.operations.UpdateSegmentPricingRateResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        UpdateSegmentPricingRateRequest req = UpdateSegmentPricingRateRequest.builder()
                .pricingSegmentId("rpst_y27tcqhafthxeHYn5g9AH")
                .productVariantId("bvar_F7HzswwWiPa7BdUhzehoH")
                .updatePricingRateRequest(UpdatePricingRateRequest.builder()
                    .variableRate("2.50")
                    .fixedRate(Amount.builder()
                        .currency("EUR")
                        .value("10.00")
                        .build())
                    .build())
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        UpdateSegmentPricingRateResponse res = sdk.resellPricing().updateSegmentRate()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [UpdateSegmentPricingRateRequest](../../models/operations/UpdateSegmentPricingRateRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[UpdateSegmentPricingRateResponse](../../models/operations/UpdateSegmentPricingRateResponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| models/errors/ErrorResponse  | 400, 401, 403, 404, 422, 429 | application/hal+json         |
| models/errors/APIException   | 4XX, 5XX                     | \*/\*                        |

## deleteSegmentRate

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Reset the pricing rate for a product within this segment back to your organization's base rate.

### Example Usage

<!-- UsageSnippet language="java" operationID="delete-segment-pricing-rate" method="delete" path="/v2/connect/pricing-segments/{pricingSegmentId}/rates" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.DeleteSegmentPricingRateRequest;
import com.mollie.mollie.models.operations.DeleteSegmentPricingRateResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        DeleteSegmentPricingRateRequest req = DeleteSegmentPricingRateRequest.builder()
                .pricingSegmentId("rpst_y27tcqhafthxeHYn5g9AH")
                .productVariantId("bvar_F7HzswwWiPa7BdUhzehoH")
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        DeleteSegmentPricingRateResponse res = sdk.resellPricing().deleteSegmentRate()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [DeleteSegmentPricingRateRequest](../../models/operations/DeleteSegmentPricingRateRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[DeleteSegmentPricingRateResponse](../../models/operations/DeleteSegmentPricingRateResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 404, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## listSegmentClients

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a paginated list of clients assigned to this pricing segment.

### Example Usage

<!-- UsageSnippet language="java" operationID="list-segment-clients" method="get" path="/v2/connect/pricing-segments/{pricingSegmentId}/clients" example="list-segment-clients-200-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.ListSegmentClientsRequest;
import com.mollie.mollie.models.operations.ListSegmentClientsResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        ListSegmentClientsRequest req = ListSegmentClientsRequest.builder()
                .pricingSegmentId("rpst_y27tcqhafthxeHYn5g9AH")
                .limit(50L)
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();


        sdk.resellPricing().listSegmentClients()
                .callAsStream()
                .forEach((ListSegmentClientsResponse item) -> {
                   // handle page
                });

    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [ListSegmentClientsRequest](../../models/operations/ListSegmentClientsRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[ListSegmentClientsResponse](../../models/operations/ListSegmentClientsResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 404, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## listRates

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a paginated list of the pricing rate for every product variant. Each rate is either your own
override or Mollie's default rate, check `source` to tell which. These rates apply to every client that
isn't assigned to a pricing segment overriding them.

### Example Usage

<!-- UsageSnippet language="java" operationID="list-pricing-rates" method="get" path="/v2/connect/pricing-rates" example="list-pricing-rates-200-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.ListPricingRatesRequest;
import com.mollie.mollie.models.operations.ListPricingRatesResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        ListPricingRatesRequest req = ListPricingRatesRequest.builder()
                .limit(50L)
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();


        sdk.resellPricing().listRates()
                .callAsStream()
                .forEach((ListPricingRatesResponse item) -> {
                   // handle page
                });

    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [ListPricingRatesRequest](../../models/operations/ListPricingRatesRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[ListPricingRatesResponse](../../models/operations/ListPricingRatesResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 429               | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## updateRate

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Update the base pricing rate for a product variant. This rate applies to every client that isn't assigned to
a pricing segment overriding it.

### Example Usage

<!-- UsageSnippet language="java" operationID="update-pricing-rate" method="patch" path="/v2/connect/pricing-rates" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.*;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.UpdatePricingRateResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        com.mollie.mollie.models.operations.UpdatePricingRateRequest req = com.mollie.mollie.models.operations.UpdatePricingRateRequest.builder()
                .productVariantId("bvar_F7HzswwWiPa7BdUhzehoH")
                .updatePricingRateRequest(UpdatePricingRateRequest.builder()
                    .variableRate("2.50")
                    .fixedRate(Amount.builder()
                        .currency("EUR")
                        .value("10.00")
                        .build())
                    .build())
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        UpdatePricingRateResponse res = sdk.resellPricing().updateRate()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [UpdatePricingRateRequest](../../models/operations/UpdatePricingRateRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[UpdatePricingRateResponse](../../models/operations/UpdatePricingRateResponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| models/errors/ErrorResponse  | 400, 401, 403, 404, 422, 429 | application/hal+json         |
| models/errors/APIException   | 4XX, 5XX                     | \*/\*                        |

## deleteRate

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Reset the base pricing rate for a product variant back to Mollie's default pricing.

### Example Usage

<!-- UsageSnippet language="java" operationID="delete-pricing-rate" method="delete" path="/v2/connect/pricing-rates" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.DeletePricingRateResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        DeletePricingRateResponse res = sdk.resellPricing().deleteRate()
                .productVariantId("bvar_F7HzswwWiPa7BdUhzehoH")
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `productVariantId`                                                                                                                                                                      | *String*                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                      | Provide the ID of the product variant whose pricing rate you want to change.                                                                                                            | bvar_F7HzswwWiPa7BdUhzehoH                                                                                                                                                              |
| `idempotencyKey`                                                                                                                                                                        | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `xClientSignature`                                                                                                                                                                      | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `xClientSignedAt`                                                                                                                                                                       | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |

### Response

**[DeletePricingRateResponse](../../models/operations/DeletePricingRateResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 404, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## listClients

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a paginated list of your clients, including the pricing segment each one is assigned to. This is the
same list as the [Clients API](list-clients), with pricing segment information embedded.

### Example Usage

<!-- UsageSnippet language="java" operationID="list-partner-clients" method="get" path="/v2/connect/clients" example="list-partner-clients-200-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.ListPartnerClientsRequest;
import com.mollie.mollie.models.operations.ListPartnerClientsResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        ListPartnerClientsRequest req = ListPartnerClientsRequest.builder()
                .limit(50L)
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();


        sdk.resellPricing().listClients()
                .callAsStream()
                .forEach((ListPartnerClientsResponse item) -> {
                   // handle page
                });

    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [ListPartnerClientsRequest](../../models/operations/ListPartnerClientsRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[ListPartnerClientsResponse](../../models/operations/ListPartnerClientsResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 404, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## listClientRates

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve the pricing rates that apply to a client. Check `source` to see whether each rate comes from a
segment, your base rate, or Mollie's default.

### Example Usage

<!-- UsageSnippet language="java" operationID="list-client-pricing-rates" method="get" path="/v2/connect/clients/{organizationId}/pricing-rates" example="list-client-pricing-rates-200-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.ListClientPricingRatesRequest;
import com.mollie.mollie.models.operations.ListClientPricingRatesResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        ListClientPricingRatesRequest req = ListClientPricingRatesRequest.builder()
                .organizationId("org_1234567")
                .limit(50L)
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();


        sdk.resellPricing().listClientRates()
                .callAsStream()
                .forEach((ListClientPricingRatesResponse item) -> {
                   // handle page
                });

    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [ListClientPricingRatesRequest](../../models/operations/ListClientPricingRatesRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[ListClientPricingRatesResponse](../../models/operations/ListClientPricingRatesResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 404, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## getClient

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a single client by its ID, including the pricing segment it's assigned to. This is the same client
as the [Clients API](get-client), with pricing segment information embedded.

### Example Usage

<!-- UsageSnippet language="java" operationID="get-partner-client" method="get" path="/v2/connect/clients/{organizationId}" example="get-partner-client-200-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.GetPartnerClientRequest;
import com.mollie.mollie.models.operations.GetPartnerClientResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        GetPartnerClientRequest req = GetPartnerClientRequest.builder()
                .organizationId("org_1234567")
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        GetPartnerClientResponse res = sdk.resellPricing().getClient()
                .request(req)
                .call();

        if (res.entityPartnerClient().isPresent()) {
            System.out.println(res.entityPartnerClient().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [GetPartnerClientRequest](../../models/operations/GetPartnerClientRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[GetPartnerClientResponse](../../models/operations/GetPartnerClientResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 404, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## updateClientSegment

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Attach a client to a pricing segment, or pass `null` to detach them from their current segment. An attached
client inherits that segment's pricing rates.

### Example Usage

<!-- UsageSnippet language="java" operationID="update-client-segment-association" method="patch" path="/v2/connect/clients/{organizationId}" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.ClientSegmentAssociationRequest;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.UpdateClientSegmentAssociationRequest;
import com.mollie.mollie.models.operations.UpdateClientSegmentAssociationResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        UpdateClientSegmentAssociationRequest req = UpdateClientSegmentAssociationRequest.builder()
                .organizationId("org_1234567")
                .clientSegmentAssociationRequest(ClientSegmentAssociationRequest.builder()
                    .pricingSegment("rpst_y27tcqhafthxeHYn5g9AH")
                    .build())
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        UpdateClientSegmentAssociationResponse res = sdk.resellPricing().updateClientSegment()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                 | [UpdateClientSegmentAssociationRequest](../../models/operations/UpdateClientSegmentAssociationRequest.md) | :heavy_check_mark:                                                                                        | The request object to use for the request.                                                                |

### Response

**[UpdateClientSegmentAssociationResponse](../../models/operations/UpdateClientSegmentAssociationResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 404, 422, 429     | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |
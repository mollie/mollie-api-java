# TaxSchemes

## Overview

### Available Operations

* [create](#create) - Create tax scheme
* [list](#list) - List tax schemes
* [get](#get) - Get tax scheme
* [update](#update) - Update tax scheme
* [delete](#delete) - Delete tax scheme

## create

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change. To
> join the beta program, reach out to [partners@mollie.com](mailto:partners@mollie.com).

Create a new tax scheme for your organization. A tax-scheme resource serves as a blueprint for defining a tax
configuration applied to client fees.

### Example Usage: create-tax-scheme-201-1

<!-- UsageSnippet language="java" operationID="create-tax-scheme" method="post" path="/v2/connect/tax-schemes" example="create-tax-scheme-201-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.*;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.CreateTaxSchemeResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        CreateTaxSchemeResponse res = sdk.taxSchemes().create()
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .createOrUpdateTaxSchemeRequest(CreateOrUpdateTaxSchemeRequest.builder()
                    .transactionFees(CreateOrUpdateTaxSchemeRequestTransactionFees.builder()
                        .vat(CreateOrUpdateTaxSchemeRequestVat.builder()
                            .rate("21")
                            .treatment(TaxSchemeVatTreatment.STANDARD)
                            .build())
                        .description("Exempt due to reverse charge.")
                        .build())
                    .build())
                .call();

        if (res.entityTaxScheme().isPresent()) {
            System.out.println(res.entityTaxScheme().get());
        }
    }
}
```
### Example Usage: create-tax-scheme-400-1

<!-- UsageSnippet language="java" operationID="create-tax-scheme" method="post" path="/v2/connect/tax-schemes" example="create-tax-scheme-400-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.*;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.CreateTaxSchemeResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        CreateTaxSchemeResponse res = sdk.taxSchemes().create()
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .createOrUpdateTaxSchemeRequest(CreateOrUpdateTaxSchemeRequest.builder()
                    .transactionFees(CreateOrUpdateTaxSchemeRequestTransactionFees.builder()
                        .vat(CreateOrUpdateTaxSchemeRequestVat.builder()
                            .rate("21")
                            .treatment(TaxSchemeVatTreatment.STANDARD)
                            .build())
                        .description("Exempt due to reverse charge.")
                        .build())
                    .build())
                .call();

        if (res.entityTaxScheme().isPresent()) {
            System.out.println(res.entityTaxScheme().get());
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
| `createOrUpdateTaxSchemeRequest`                                                                                                                                                        | [CreateOrUpdateTaxSchemeRequest](../../models/components/CreateOrUpdateTaxSchemeRequest.md)                                                                                             | :heavy_check_mark:                                                                                                                                                                      | N/A                                                                                                                                                                                     |                                                                                                                                                                                         |

### Response

**[CreateTaxSchemeResponse](../../models/operations/CreateTaxSchemeResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 403, 422, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## list

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change. To
> join the beta program, reach out to [partners@mollie.com](mailto:partners@mollie.com).

Retrieve a paginated list of all tax schemes for your organization. If no tax schemes are available, the
resulting array will be empty.

### Example Usage

<!-- UsageSnippet language="java" operationID="list-tax-schemes" method="get" path="/v2/connect/tax-schemes" example="list-tax-schemes-200-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.ListTaxSchemesRequest;
import com.mollie.mollie.models.operations.ListTaxSchemesResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        ListTaxSchemesRequest req = ListTaxSchemesRequest.builder()
                .limit(50L)
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();


        sdk.taxSchemes().list()
                .callAsStream()
                .forEach((ListTaxSchemesResponse item) -> {
                   // handle page
                });

    }
}
```

### Parameters

| Parameter                                                                 | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `request`                                                                 | [ListTaxSchemesRequest](../../models/operations/ListTaxSchemesRequest.md) | :heavy_check_mark:                                                        | The request object to use for the request.                                |

### Response

**[ListTaxSchemesResponse](../../models/operations/ListTaxSchemesResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 403, 429                    | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## get

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change. To
> join the beta program, reach out to [partners@mollie.com](mailto:partners@mollie.com).

Retrieve a single tax scheme by its ID.

### Example Usage

<!-- UsageSnippet language="java" operationID="get-tax-scheme" method="get" path="/v2/connect/tax-schemes/{taxSchemeId}" example="get-tax-scheme-200-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.GetTaxSchemeResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        GetTaxSchemeResponse res = sdk.taxSchemes().get()
                .taxSchemeId("taxs_y27tcqhafthxeHYn5g9BJ")
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .call();

        if (res.entityTaxScheme().isPresent()) {
            System.out.println(res.entityTaxScheme().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `taxSchemeId`                                                                                                                                                                           | *String*                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                      | Provide the ID of the related tax scheme.                                                                                                                                               | taxs_y27tcqhafthxeHYn5g9BJ                                                                                                                                                              |
| `idempotencyKey`                                                                                                                                                                        | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `xClientSignature`                                                                                                                                                                      | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `xClientSignedAt`                                                                                                                                                                       | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |

### Response

**[GetTaxSchemeResponse](../../models/operations/GetTaxSchemeResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 403, 404, 429               | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## update

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change. To
> join the beta program, reach out to [partners@mollie.com](mailto:partners@mollie.com).

Replace the VAT configuration of a tax scheme. The full `transactionFees` object is required again — this
endpoint does not merge partial updates into the existing configuration.

### Example Usage

<!-- UsageSnippet language="java" operationID="update-tax-scheme" method="patch" path="/v2/connect/tax-schemes/{taxSchemeId}" example="tax-scheme-403-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.*;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.UpdateTaxSchemeRequest;
import com.mollie.mollie.models.operations.UpdateTaxSchemeResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        UpdateTaxSchemeRequest req = UpdateTaxSchemeRequest.builder()
                .taxSchemeId("taxs_y27tcqhafthxeHYn5g9BJ")
                .createOrUpdateTaxSchemeRequest(CreateOrUpdateTaxSchemeRequest.builder()
                    .transactionFees(CreateOrUpdateTaxSchemeRequestTransactionFees.builder()
                        .vat(CreateOrUpdateTaxSchemeRequestVat.builder()
                            .rate("21")
                            .treatment(TaxSchemeVatTreatment.STANDARD)
                            .build())
                        .description("Exempt due to reverse charge.")
                        .build())
                    .build())
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        UpdateTaxSchemeResponse res = sdk.taxSchemes().update()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [UpdateTaxSchemeRequest](../../models/operations/UpdateTaxSchemeRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[UpdateTaxSchemeResponse](../../models/operations/UpdateTaxSchemeResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 403, 404, 422, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## delete

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change. To
> join the beta program, reach out to [partners@mollie.com](mailto:partners@mollie.com).

Delete a tax scheme. A tax scheme that is currently attached to a client's billing configuration cannot be
deleted — detach it first.

### Example Usage

<!-- UsageSnippet language="java" operationID="delete-tax-scheme" method="delete" path="/v2/connect/tax-schemes/{taxSchemeId}" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.DeleteTaxSchemeResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        DeleteTaxSchemeResponse res = sdk.taxSchemes().delete()
                .taxSchemeId("taxs_y27tcqhafthxeHYn5g9BJ")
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
| `taxSchemeId`                                                                                                                                                                           | *String*                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                      | Provide the ID of the related tax scheme.                                                                                                                                               | taxs_y27tcqhafthxeHYn5g9BJ                                                                                                                                                              |
| `idempotencyKey`                                                                                                                                                                        | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `xClientSignature`                                                                                                                                                                      | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `xClientSignedAt`                                                                                                                                                                       | *Optional\<String>*                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |

### Response

**[DeleteTaxSchemeResponse](../../models/operations/DeleteTaxSchemeResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 403, 404, 409, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |
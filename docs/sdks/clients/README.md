# Clients

## Overview

### Available Operations

* [list](#list) - List clients
* [get](#get) - Get client
* [getBillingConfiguration](#getbillingconfiguration) - Get billing configuration
* [updateBillingConfiguration](#updatebillingconfiguration) - Update billing configuration

## list

Retrieve a list of all clients linked to your account.

The results are paginated.

### Example Usage

<!-- UsageSnippet language="java" operationID="list-clients" method="get" path="/v2/clients" example="list-clients-200-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.ListClientsRequest;
import com.mollie.mollie.models.operations.ListClientsResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        ListClientsRequest req = ListClientsRequest.builder()
                .embed("organization")
                .from("org_12345678")
                .limit(50L)
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();


        sdk.clients().list()
                .callAsStream()
                .forEach((ListClientsResponse item) -> {
                   // handle page
                });

    }
}
```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [ListClientsRequest](../../models/operations/ListClientsRequest.md) | :heavy_check_mark:                                                  | The request object to use for the request.                          |

### Response

**[ListClientsResponse](../../models/operations/ListClientsResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 404, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## get

Retrieve a single client by its ID.

### Example Usage: get-client-200-1

<!-- UsageSnippet language="java" operationID="get-client" method="get" path="/v2/clients/{organizationId}" example="get-client-200-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.GetClientRequest;
import com.mollie.mollie.models.operations.GetClientResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        GetClientRequest req = GetClientRequest.builder()
                .organizationId("org_1234567")
                .embed("organization")
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        GetClientResponse res = sdk.clients().get()
                .request(req)
                .call();

        if (res.object().isPresent()) {
            System.out.println(res.object().get());
        }
    }
}
```
### Example Usage: get-client-200-2

<!-- UsageSnippet language="java" operationID="get-client" method="get" path="/v2/clients/{organizationId}" example="get-client-200-2" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.GetClientRequest;
import com.mollie.mollie.models.operations.GetClientResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        GetClientRequest req = GetClientRequest.builder()
                .organizationId("org_1234567")
                .embed("organization")
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        GetClientResponse res = sdk.clients().get()
                .request(req)
                .call();

        if (res.object().isPresent()) {
            System.out.println(res.object().get());
        }
    }
}
```
### Example Usage: get-client-200-3

<!-- UsageSnippet language="java" operationID="get-client" method="get" path="/v2/clients/{organizationId}" example="get-client-200-3" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.GetClientRequest;
import com.mollie.mollie.models.operations.GetClientResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        GetClientRequest req = GetClientRequest.builder()
                .organizationId("org_1234567")
                .embed("organization")
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        GetClientResponse res = sdk.clients().get()
                .request(req)
                .call();

        if (res.object().isPresent()) {
            System.out.println(res.object().get());
        }
    }
}
```
### Example Usage: get-client-200-4

<!-- UsageSnippet language="java" operationID="get-client" method="get" path="/v2/clients/{organizationId}" example="get-client-200-4" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.GetClientRequest;
import com.mollie.mollie.models.operations.GetClientResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        GetClientRequest req = GetClientRequest.builder()
                .organizationId("org_1234567")
                .embed("organization")
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        GetClientResponse res = sdk.clients().get()
                .request(req)
                .call();

        if (res.object().isPresent()) {
            System.out.println(res.object().get());
        }
    }
}
```

### Parameters

| Parameter                                                       | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `request`                                                       | [GetClientRequest](../../models/operations/GetClientRequest.md) | :heavy_check_mark:                                              | The request object to use for the request.                      |

### Response

**[GetClientResponse](../../models/operations/GetClientResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 401, 404, 429               | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## getBillingConfiguration

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change. To
> join the beta program, reach out to [partners@mollie.com](mailto:partners@mollie.com).

Retrieve the billing configuration for a single client.

### Example Usage: get-billing-configuration-200-1

<!-- UsageSnippet language="java" operationID="get-billing-configuration" method="get" path="/v2/clients/{organizationId}/billing-configuration" example="get-billing-configuration-200-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.BillingConfigurationEmbed;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.GetBillingConfigurationRequest;
import com.mollie.mollie.models.operations.GetBillingConfigurationResponse;
import java.lang.Exception;
import java.util.List;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        GetBillingConfigurationRequest req = GetBillingConfigurationRequest.builder()
                .organizationId("org_1234567")
                .embed(List.of(
                    BillingConfigurationEmbed.INVOICE_TEMPLATE))
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        GetBillingConfigurationResponse res = sdk.clients().getBillingConfiguration()
                .request(req)
                .call();

        if (res.entityBillingConfiguration().isPresent()) {
            System.out.println(res.entityBillingConfiguration().get());
        }
    }
}
```
### Example Usage: get-billing-configuration-200-2

<!-- UsageSnippet language="java" operationID="get-billing-configuration" method="get" path="/v2/clients/{organizationId}/billing-configuration" example="get-billing-configuration-200-2" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.BillingConfigurationEmbed;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.GetBillingConfigurationRequest;
import com.mollie.mollie.models.operations.GetBillingConfigurationResponse;
import java.lang.Exception;
import java.util.List;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        GetBillingConfigurationRequest req = GetBillingConfigurationRequest.builder()
                .organizationId("org_1234567")
                .embed(List.of(
                    BillingConfigurationEmbed.INVOICE_TEMPLATE))
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        GetBillingConfigurationResponse res = sdk.clients().getBillingConfiguration()
                .request(req)
                .call();

        if (res.entityBillingConfiguration().isPresent()) {
            System.out.println(res.entityBillingConfiguration().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [GetBillingConfigurationRequest](../../models/operations/GetBillingConfigurationRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[GetBillingConfigurationResponse](../../models/operations/GetBillingConfigurationResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 401, 403, 404, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## updateBillingConfiguration

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change. To
> join the beta program, reach out to [partners@mollie.com](mailto:partners@mollie.com).

Update a client's billing configuration by attaching or detaching a tax scheme and/or an invoice template.

### Example Usage

<!-- UsageSnippet language="java" operationID="update-billing-configuration" method="patch" path="/v2/clients/{organizationId}/billing-configuration" example="update-billing-configuration-400-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.RequestUpdateBillingConfiguration;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.UpdateBillingConfigurationRequest;
import com.mollie.mollie.models.operations.UpdateBillingConfigurationResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .security(Security.builder()
                    .advancedAccessToken(System.getenv().getOrDefault("ADVANCED_ACCESS_TOKEN", ""))
                    .build())
            .build();

        UpdateBillingConfigurationRequest req = UpdateBillingConfigurationRequest.builder()
                .organizationId("org_1234567")
                .requestUpdateBillingConfiguration(RequestUpdateBillingConfiguration.builder()
                    .taxSchemeId("taxs_y27tcqhafthxeHYn5g9BJ")
                    .invoiceTemplateId("invt_y27tcqhafthxeHYn5g9BJ")
                    .build())
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        UpdateBillingConfigurationResponse res = sdk.clients().updateBillingConfiguration()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [UpdateBillingConfigurationRequest](../../models/operations/UpdateBillingConfigurationRequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[UpdateBillingConfigurationResponse](../../models/operations/UpdateBillingConfigurationResponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| models/errors/ErrorResponse  | 400, 401, 403, 404, 422, 429 | application/hal+json         |
| models/errors/APIException   | 4XX, 5XX                     | \*/\*                        |
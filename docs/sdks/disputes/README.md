# Disputes

## Overview

### Available Operations

* [listForPayment](#listforpayment) - List payment disputes
* [list](#list) - List disputes
* [get](#get) - Get dispute
* [listDefenses](#listdefenses) - List defenses
* [createDefense](#createdefense) - Create defense
* [createResolution](#createresolution) - Create dispute resolution
* [getDefense](#getdefense) - Get defense

## listForPayment

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns disputes linked to a payment.

### Example Usage

<!-- UsageSnippet language="java" operationID="list-payment-disputes" method="get" path="/v2/payments/{paymentId}/disputes" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.ListPaymentDisputesRequest;
import com.mollie.mollie.models.operations.ListPaymentDisputesResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .testmode(true)
                .security(Security.builder()
                    .apiKey(System.getenv().getOrDefault("API_KEY", ""))
                    .build())
            .build();

        ListPaymentDisputesRequest req = ListPaymentDisputesRequest.builder()
                .paymentId("tr_5B8cwPMGnU")
                .from("dsp_7MgL4wea46qkRcoTZjWEH")
                .limit(10L)
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();


        sdk.disputes().listForPayment()
                .callAsStream()
                .forEach((ListPaymentDisputesResponse item) -> {
                   // handle page
                });

    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [ListPaymentDisputesRequest](../../models/operations/ListPaymentDisputesRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[ListPaymentDisputesResponse](../../models/operations/ListPaymentDisputesResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 404, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## list

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns disputes for the authenticated merchant. Filter by status or payment ID, or sort by response deadline.
For update-time synchronization, sort by `updatedAt` in ascending order and follow each next link unchanged.
Pages can repeat disputes. This is an at-least-once scan, not an exactly-once change feed.

### Example Usage

<!-- UsageSnippet language="java" operationID="list-disputes" method="get" path="/v2/disputes" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.*;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.ListDisputesRequest;
import com.mollie.mollie.models.operations.ListDisputesResponse;
import java.lang.Exception;
import java.time.OffsetDateTime;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .testmode(false)
                .security(Security.builder()
                    .apiKey(System.getenv().getOrDefault("API_KEY", ""))
                    .build())
            .build();

        ListDisputesRequest req = ListDisputesRequest.builder()
                .from("dsp_7MgL4wea46qkRcoTZjWEH")
                .limit(10L)
                .status(DisputeStatus.RESPONSE_REQUIRED)
                .paymentId("tr_5B8cwPMGnU")
                .sortResponseDueBefore(DisputeSortResponseDueBefore.DESC)
                .sortUpdatedAt(DisputeSortUpdatedAt.ASC)
                .updatedSince(OffsetDateTime.parse("2026-01-15T10:30:00Z"))
                .cursor("opaque-cursor-value")
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();


        sdk.disputes().list()
                .callAsStream()
                .forEach((ListDisputesResponse item) -> {
                   // handle page
                });

    }
}
```

### Parameters

| Parameter                                                             | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `request`                                                             | [ListDisputesRequest](../../models/operations/ListDisputesRequest.md) | :heavy_check_mark:                                                    | The request object to use for the request.                            |

### Response

**[ListDisputesResponse](../../models/operations/ListDisputesResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 429               | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## get

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns details about a dispute, including its status, reason, amount, related payment, and requested embeds.

### Example Usage: get-dispute-200-1

<!-- UsageSnippet language="java" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-1" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.DisputeEmbed;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.GetDisputeRequest;
import com.mollie.mollie.models.operations.GetDisputeResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .testmode(false)
                .security(Security.builder()
                    .apiKey(System.getenv().getOrDefault("API_KEY", ""))
                    .build())
            .build();

        GetDisputeRequest req = GetDisputeRequest.builder()
                .disputeId("dsp_5B8cwPMGnU")
                .embed(DisputeEmbed.EVIDENCE)
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        GetDisputeResponse res = sdk.disputes().get()
                .request(req)
                .call();

        if (res.entityDisputeEmbedded().isPresent()) {
            System.out.println(res.entityDisputeEmbedded().get());
        }
    }
}
```
### Example Usage: get-dispute-200-2

<!-- UsageSnippet language="java" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-2" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.DisputeEmbed;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.GetDisputeRequest;
import com.mollie.mollie.models.operations.GetDisputeResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .testmode(true)
                .security(Security.builder()
                    .apiKey(System.getenv().getOrDefault("API_KEY", ""))
                    .build())
            .build();

        GetDisputeRequest req = GetDisputeRequest.builder()
                .disputeId("dsp_5B8cwPMGnU")
                .embed(DisputeEmbed.EVIDENCE)
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        GetDisputeResponse res = sdk.disputes().get()
                .request(req)
                .call();

        if (res.entityDisputeEmbedded().isPresent()) {
            System.out.println(res.entityDisputeEmbedded().get());
        }
    }
}
```
### Example Usage: get-dispute-200-3

<!-- UsageSnippet language="java" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-3" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.DisputeEmbed;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.GetDisputeRequest;
import com.mollie.mollie.models.operations.GetDisputeResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .testmode(false)
                .security(Security.builder()
                    .apiKey(System.getenv().getOrDefault("API_KEY", ""))
                    .build())
            .build();

        GetDisputeRequest req = GetDisputeRequest.builder()
                .disputeId("dsp_5B8cwPMGnU")
                .embed(DisputeEmbed.EVIDENCE)
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        GetDisputeResponse res = sdk.disputes().get()
                .request(req)
                .call();

        if (res.entityDisputeEmbedded().isPresent()) {
            System.out.println(res.entityDisputeEmbedded().get());
        }
    }
}
```
### Example Usage: get-dispute-200-4

<!-- UsageSnippet language="java" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-4" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.DisputeEmbed;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.GetDisputeRequest;
import com.mollie.mollie.models.operations.GetDisputeResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .testmode(true)
                .security(Security.builder()
                    .apiKey(System.getenv().getOrDefault("API_KEY", ""))
                    .build())
            .build();

        GetDisputeRequest req = GetDisputeRequest.builder()
                .disputeId("dsp_5B8cwPMGnU")
                .embed(DisputeEmbed.EVIDENCE)
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        GetDisputeResponse res = sdk.disputes().get()
                .request(req)
                .call();

        if (res.entityDisputeEmbedded().isPresent()) {
            System.out.println(res.entityDisputeEmbedded().get());
        }
    }
}
```
### Example Usage: get-dispute-200-5

<!-- UsageSnippet language="java" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-5" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.DisputeEmbed;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.GetDisputeRequest;
import com.mollie.mollie.models.operations.GetDisputeResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .testmode(true)
                .security(Security.builder()
                    .apiKey(System.getenv().getOrDefault("API_KEY", ""))
                    .build())
            .build();

        GetDisputeRequest req = GetDisputeRequest.builder()
                .disputeId("dsp_5B8cwPMGnU")
                .embed(DisputeEmbed.EVIDENCE)
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        GetDisputeResponse res = sdk.disputes().get()
                .request(req)
                .call();

        if (res.entityDisputeEmbedded().isPresent()) {
            System.out.println(res.entityDisputeEmbedded().get());
        }
    }
}
```

### Parameters

| Parameter                                                         | Type                                                              | Required                                                          | Description                                                       |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `request`                                                         | [GetDisputeRequest](../../models/operations/GetDisputeRequest.md) | :heavy_check_mark:                                                | The request object to use for the request.                        |

### Response

**[GetDisputeResponse](../../models/operations/GetDisputeResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 401, 404, 429               | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## listDefenses

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns defenses submitted for a dispute. Each defense contains the merchant's explanation and evidence.

### Example Usage

<!-- UsageSnippet language="java" operationID="list-defenses" method="get" path="/v2/disputes/{disputeId}/defenses" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.ListDefensesRequest;
import com.mollie.mollie.models.operations.ListDefensesResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .testmode(false)
                .security(Security.builder()
                    .apiKey(System.getenv().getOrDefault("API_KEY", ""))
                    .build())
            .build();

        ListDefensesRequest req = ListDefensesRequest.builder()
                .disputeId("dsp_5B8cwPMGnU")
                .from("dspd_5B8cwPMGnU6qLbRvo7qEZo")
                .limit(10L)
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();


        sdk.disputes().listDefenses()
                .callAsStream()
                .forEach((ListDefensesResponse item) -> {
                   // handle page
                });

    }
}
```

### Parameters

| Parameter                                                             | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `request`                                                             | [ListDefensesRequest](../../models/operations/ListDefensesRequest.md) | :heavy_check_mark:                                                    | The request object to use for the request.                            |

### Response

**[ListDefensesResponse](../../models/operations/ListDefensesResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 400, 401, 404, 429          | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |

## createDefense

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Submits a defense for a dispute. The API stores the defense before it submits the defense to the payment provider
asynchronously. Reuse the same idempotency key when you retry a request.

### Example Usage

<!-- UsageSnippet language="java" operationID="create-defense" method="post" path="/v2/disputes/{disputeId}/defenses" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.*;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.CreateDefenseResponse;
import java.lang.Exception;
import java.util.List;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .testmode(false)
                .security(Security.builder()
                    .apiKey(System.getenv().getOrDefault("API_KEY", ""))
                    .build())
            .build();

        com.mollie.mollie.models.operations.CreateDefenseRequest req = com.mollie.mollie.models.operations.CreateDefenseRequest.builder()
                .disputeId("dsp_5B8cwPMGnU")
                .createDefenseRequest(CreateDefenseRequest.builder()
                    .evidence(List.of(
                        CreateDefenseRequestEvidence.builder()
                            .fileId("file_1A2B3C4D5E")
                            .type(EvidenceType.SHIPPING_PROOF)
                            .description("Shipping confirmation")
                            .build()))
                    .description("Customer received the product and used it before disputing.")
                    .build())
                .idempotencyKey("123e4567-e89b-12d3-a456-426614174000")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        CreateDefenseResponse res = sdk.disputes().createDefense()
                .request(req)
                .call();

        if (res.entityDisputeDefense().isPresent()) {
            System.out.println(res.entityDisputeDefense().get());
        }
    }
}
```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `request`                                                               | [CreateDefenseRequest](../../models/operations/CreateDefenseRequest.md) | :heavy_check_mark:                                                      | The request object to use for the request.                              |

### Response

**[CreateDefenseResponse](../../models/operations/CreateDefenseResponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| models/errors/ErrorResponse  | 400, 401, 403, 404, 422, 429 | application/hal+json         |
| models/errors/ErrorResponse  | 503                          | application/hal+json         |
| models/errors/APIException   | 4XX, 5XX                     | \*/\*                        |

## createResolution

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Accepting the loss is an available action for a dispute.

Accepting the loss means that you have no evidence to submit and acknowledge the dispute as lost.

The dispute status changes to `lost`. The payment provider may create a chargeback or confirm an existing
chargeback.

The API processes this request synchronously. The action is irreversible.
Reuse the same idempotency key when you retry a request.

### Example Usage

<!-- UsageSnippet language="java" operationID="create-dispute-resolution" method="post" path="/v2/disputes/{disputeId}/resolutions" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.ResolutionType;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.*;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .testmode(false)
                .security(Security.builder()
                    .apiKey(System.getenv().getOrDefault("API_KEY", ""))
                    .build())
            .build();

        CreateDisputeResolutionRequest req = CreateDisputeResolutionRequest.builder()
                .disputeId("dsp_5B8cwPMGnU")
                .requestBody(CreateDisputeResolutionRequestBody.builder()
                    .type(ResolutionType.LOSS_ACCEPTED)
                    .build())
                .idempotencyKey("123e4567-e89b-12d3-a456-426614174000")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        CreateDisputeResolutionResponse res = sdk.disputes().createResolution()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [CreateDisputeResolutionRequest](../../models/operations/CreateDisputeResolutionRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[CreateDisputeResolutionResponse](../../models/operations/CreateDisputeResolutionResponse.md)**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| models/errors/ErrorResponse  | 400, 401, 403, 404, 422, 429 | application/hal+json         |
| models/errors/ErrorResponse  | 503                          | application/hal+json         |
| models/errors/APIException   | 4XX, 5XX                     | \*/\*                        |

## getDefense

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Retrieves the details of a specific defense, including all evidence and the merchant's explanation. Useful for
reviewing previously submitted responses to a dispute.

### Example Usage

<!-- UsageSnippet language="java" operationID="get-defense" method="get" path="/v2/disputes/{disputeId}/defenses/{defenseId}" -->
```java
package hello.world;

import com.mollie.mollie.Client;
import com.mollie.mollie.models.components.Security;
import com.mollie.mollie.models.errors.ErrorResponse;
import com.mollie.mollie.models.operations.GetDefenseRequest;
import com.mollie.mollie.models.operations.GetDefenseResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Client sdk = Client.builder()
                .testmode(false)
                .security(Security.builder()
                    .apiKey(System.getenv().getOrDefault("API_KEY", ""))
                    .build())
            .build();

        GetDefenseRequest req = GetDefenseRequest.builder()
                .disputeId("dsp_5B8cwPMGnU")
                .defenseId("dspd_5B8cwPMGnU6qLbRvo7qEZo")
                .idempotencyKey("123e4567-e89b-12d3-a456-426")
                .xClientSignature("MEUCIQDx8sJvK3z...")
                .xClientSignedAt("2025-01-01T12:00:00Z")
                .build();

        GetDefenseResponse res = sdk.disputes().getDefense()
                .request(req)
                .call();

        if (res.entityDisputeDefense().isPresent()) {
            System.out.println(res.entityDisputeDefense().get());
        }
    }
}
```

### Parameters

| Parameter                                                         | Type                                                              | Required                                                          | Description                                                       |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `request`                                                         | [GetDefenseRequest](../../models/operations/GetDefenseRequest.md) | :heavy_check_mark:                                                | The request object to use for the request.                        |

### Response

**[GetDefenseResponse](../../models/operations/GetDefenseResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| models/errors/ErrorResponse | 401, 404, 429               | application/hal+json        |
| models/errors/APIException  | 4XX, 5XX                    | \*/\*                       |
# ListSettlementChargebackResponseEmbedded

An object with the embedded resources you requested via the `embed` query string parameter. Only present
in the response of Get chargeback when the `embed` parameter was used; never present when listing
chargebacks.


## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `payment`                                                                        | [Optional\<PaymentResponseCore>](../../models/components/PaymentResponseCore.md) | :heavy_minus_sign:                                                               | N/A                                                                              |
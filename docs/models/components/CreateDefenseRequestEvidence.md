# CreateDefenseRequestEvidence


## Fields

| Field                                                   | Type                                                    | Required                                                | Description                                             | Example                                                 |
| ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `fileId`                                                | *String*                                                | :heavy_check_mark:                                      | The ID of an uploaded evidence file.                    | file_1A2B3C4D5E                                         |
| `description`                                           | *JsonNullable\<String>*                                 | :heavy_minus_sign:                                      | A short description of the evidence.                    | Shipping confirmation                                   |
| `type`                                                  | [EvidenceType](../../models/components/EvidenceType.md) | :heavy_check_mark:                                      | The type of evidence attached to a dispute defense.     | shipping-proof                                          |
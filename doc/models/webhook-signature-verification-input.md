
# Webhook Signature Verification Input

*This model accepts additional fields of type Any.*

## Structure

`WebhookSignatureVerificationInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | `str` | Required, Constant | Signature verification method type.<br><br>**Value**: `"HMAC_SHA256"` |
| `header` | `str` | Required | HTTP header where the signature is sent. |
| `algorithm` | `str` | Required, Constant | Hash algorithm used for signature verification.<br><br>**Value**: `"SHA256"` |
| `secret` | `str` | Required | Shared secret used for HMAC signature generation. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "HMAC_SHA256",
  "header": "header8",
  "algorithm": "SHA256",
  "secret": "secret4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```


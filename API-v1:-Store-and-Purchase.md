# Endpoint /v1/purchase/(?P<team_id>[0-9]+)

## Requirements
- Token with "__SYS_STORE" permissions
- Teams must have their "Store ID" set

Accepts: GET, POST

## GET

| Status Response | Meaning |
|:----------------|:--------|
| 200 | OK. (Sends the conversion rate.) |
| 401 | Missing token. |
| 403 | Missing or invalid permissions. |
| 404 | Team ID is invalid. |
| 500 | Internal server error. |

### Parameters

TeamID -> TeamID

```[text]
GET /api/v1/purchase/10
GET /api/v1/purchase/5
GET /api/v1/purchase/100
GET /api/v1/purchase/9999
```

Example 200 output:

```[json]
{
  "rate": 1.0
}
```

POST /purchase/(?P<team_id>[0-9]+)
{
  "team": team store id,
  "order": [
   {
     "item": "item name/desc", (must be <150c)
     "price": "item value
   }
  ]
}
400 - invalud order data
200 - processed
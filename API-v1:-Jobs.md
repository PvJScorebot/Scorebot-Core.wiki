# Endpoint /v1/api/job

## Requirements
- Monitor Token
  - Token does not need any permissions
  - Cannot be expired
- Monitor Instance Associated with a Token
- Monitor Instance Associated with a Game

Accepts: GET, POST

## GET /v1/api/job

| Status Response | Meaning |
|:----------------|:--------|
| 201 | New Job created. |
| 204 | No free hosts available to get a Job for. (Body will be empty) |
| 401 | Missing token. |
| 403 | Token is not a monitor token. |
| 404 | No games assigned to the token are running. |
| 500 | Internal server error. |

Example output for code 201 response:

```[json]
{
    "host": {
        "fqdn": "hostname.alpha.net",
        "services": [{
                "port": 80,
                "application": "http",
                "protocol": "tcp"
            },
            {
                "port": 22,
                "application": "ssh",
                "protocol": "tcp"
            },
            {
                "port": 9090,
                "application": "raw",
                "protocol": "udp",
                "content": {
                    "type": "text",
                    "content": "this is a flag"
                }
            }
        ]
    },
    "dns": [
        "10.10.10.60",
        "10.10.10.61"
    ],
    "timeout": 300
}
```

### Notes

- "dns" will be at-least one value.
- "service.protocol" will only be "tcp" or "udp".
- The value of "timeout" may be omitted. If so, the default is 300 (indicates 5 mins).
- Each "service" sub-object will have "port", "application" and "protocol". 
- "service.content" is optional, but will have "type" if supplied.
  - "content" field may be omitted, which means empty or no content.

## POST /v1/api/job

| Status Response | Meaning |
|:----------------|:--------|
| 200 | Job accepted |
| 400 | Invalid body or bad Job request type. |
| 401 | Missing token. |
| 403 | Token is not a monitor token. |
| 404 | Submitted Job ID does not exist. |
| 409 | Submitted Job ID has timed out or was already completed. |
| 500 | Internal server error. |

_Note: Codes 404 and 409 are not implemented currently, but are planned in future releases._

Body content is required for this endpoint.
The body must take the form of:
```[json]
{
    "id": <job ID submitting, required>,
    "ping_sent": <int (>=0), required>,
    "ping_respond": <int (>=0 and <= ping_sent), required>,
    "services": <object list, optional> [
        {
            "port": <int (>0), required>,
            "protocol": <string ("tcp" or "udp"), required>,
            "status": <string ("pass", "reset", "timeout", "refused" or "invalid"), required>,
            "content": <object, optional> {
                "status": <int (>=0 and <=100), required>
            }
        }
    ]
}
```

Example:

```[json]
{
    "id": 9001,
    "ping_sent": 0,
    "ping_respond": 0,
    "services": [{
            "port": 80,
            "protocol": "tcp",
            "status": "pass",
            "content": {
                "status": 100
            }
        },
        {
            "port": 21,
            "protocol": "tcp",
            "status": "refused"
        },
        {
            "port": 400,
            "protocol": "tcp",
            "status": "pass|reset|timeout|refused|invalid"
        }
    ]
}
```

### Notes
- "ping_sent" and "ping_respond" must be greater than or equal to zero.
  - "ping_respond" cannot be smaller than "ping_sent".
- "services" is optional and may be omitted.
- Each "service" sub-object must have "status", "port" and "protocol". 
  - "protocol" can only be "tcp" or "udp".
  - "status" must be one of the following
    - "pass" - Connection completed without errors.
    - "reset" - Connection was reset by the host.
    - "timeout" - Connect timeout occurred. (Does not matter in which part of connection).
    - "refused" - Connection to host was refused.
    - "invalid" - Other unspecified connection error.
- "content" is optional and may be omitted.
  - If supplied, must contain "status" as an integer of score value.

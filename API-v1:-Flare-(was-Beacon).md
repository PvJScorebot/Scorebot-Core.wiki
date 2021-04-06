POST /beacon
needs "__sys_beacon"

{
 "token": "<beacon uuid>",
 "address": "<ip source>"
}
IP address must be valid

400 - invalid or bad IP
403 - invalid host or game association
400 - missing "token"
401 - invalid/expired team token (currently 403)
403 - game not running, or non offensive team
208 - beacon already registered (diff token) (was 403)
200 - beacon time was updated
201 - beacon was created
404 - cannot find host via address

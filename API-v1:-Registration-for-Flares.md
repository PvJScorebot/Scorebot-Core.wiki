POST /register
requires "__sys_cli"

{
 "token": "<team token uuid>"
}

201 - Beacon token created
{"token": "<beacon token uuid>"}
400 - missing "token"
401 - invalid/expired team token (currently 403)
403 - game not running, or non offensive team
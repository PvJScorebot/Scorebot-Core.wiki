POST /flag
Needs : __sys_flag

{
 "team": "<team_uuid>",
 "flag": "flag value"
}

400 - missing "team"
401 - invalid/expired team token (currently 403)
403 - game not running, or non offensive team
404 - flag does not exist or is invalid

208 - flag was alredy submitted (was 204)
200 - flag was submitted!
{ "message": "<next>"}

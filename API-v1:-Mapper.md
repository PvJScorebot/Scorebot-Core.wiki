# TODO: Add auth
GET /map/(?P<game_id>[0-9]+)
GET /mapper/(?P<game_id>[0-9]+)
200 
{
  "teams": [
   { "id": <team_id>, "token": "<team uuid>" }
  ]
}

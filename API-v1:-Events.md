POST /event/(?P<game_id>[0-9]+)

{
  "data": {<json dict>},
  "type": <int, 0-4, opt>,
  "timeout": <timeout in seconds|30>
}
401 - invalid or bad token/must be offensive
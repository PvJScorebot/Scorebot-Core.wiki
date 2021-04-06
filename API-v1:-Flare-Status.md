GET /beacons/active
{
  [
  {
    "host": "<beacon hostname>",
    "token": "<beacon token>",
    "attacker": "<beacon team>",
    "start": "<beacon start>",
    "finish": "<beacon end>"
  }
  ]
}
200
401 - not authorized or invalid token (non-offensive)


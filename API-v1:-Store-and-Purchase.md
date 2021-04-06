GET /purchase/(?P<team_id>[0-9]+)
needs "__sys_store" perm

200
{
  "rate": float.rate
}
404 team not found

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
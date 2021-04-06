PUT /host
requires "__sys_cli"
{
   "team": "<team uuid>",
   "ip": "ip address", 
   "dns": "fqdn",
   "value": value opt,
   "services" (opt): [
   	{
   	  "port": port num,
   	  "name": "name",
   	  "protocol": "tcp|udp" (opt)
   	  "value": value, (opt)
   	  "application": "applicatio name" (opt)
   	  "bonus": true|false (opt)
   	}
   ]
}
201 - {"id": new host id} (was 200)

POST /host/(?P<host_id>[0-9]+)
{
   "team": "<team uuid>",
   "ip": "ip address", 
   "dns": "fqdn",
   "value": value opt,
   "services" (opt): [
   	{
   	  "port": port num,
   	  "name": "name",
   	  "protocol": "tcp|udp" (opt)
   	  "value": value, (opt)
   	  "application": "applicatio name" (opt)
   	  "bonus": true|false (opt)
   	}
   ]
}

200 - host updated

DELETE /host/(?P<host_id>[0-9]+)
200 - host was removed from a team

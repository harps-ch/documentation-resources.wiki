## Certbot for *.harps.ch
install last available installer for windows : [download Here](https://github.com/certbot/certbot/releases/tag/v2.8.0)
Follow the instruction [here](https://github.com/Infomaniak/certbot-dns-infomaniak) with the .ini file
*if after installing the module with pip you get an error saying that infomaniak module is not found check Path env var and check if something like that exists: ´C:\Users\USER\AppData\Roaming\Python\Python312\Scripts´

Check that the certbot renew task if in the task scheduler

Command looks like : 
```
certbot certonly --preferred-challenges='dns' --authenticator='dns-infomaniak'  --dns-infomaniak-credentials='E:\DNS\ops.harps.ch.ini' --server='https://acme-v02.api.letsencrypt.org/directory' --agree-tos --rsa-key-size 4096 -d 'harps.ch' -d '*.harps.ch'
```

## configure RabbitMQ : 
Before install add system env var
```
RABBITMQ_BASE=E:\rabbitmq
```
if you forget you  can move the folder into your user appdata to that location.

Then change the advanced.config with the follwing content : 
```
[
	{rabbit, [
		{ssl_listeners, [5671]},
		{ssl_options, [
			{cacertfile, "C:\\Certbot\\live\\harps.ch\\fullchain.pem"},
			{certfile,   "C:\\Certbot\\live\\harps.ch\\cert.pem"},
			{keyfile,    "C:\\Certbot\\live\\harps.ch\\privkey.pem"},
			{verify,     verify_none},
			{fail_if_no_peer_cert, false}
		]}
	]}
].
```

you can also add a renew_cert.ps1 file : 
```
& 'C:\Program Files\RabbitMQ Server\rabbitmq_server-4.0.3\sbin\rabbitmqctl.bat' eval -n rabbit@HARPS01 "ssl:clear_pem_cache()."
```

and the edit the file Certbot renew task action adding like that : 
```
-NoProfile -WindowStyle Hidden -Command "certbot renew --deploy-hook E:\RabbitMQ\renew_cert.ps1"
``` 

to export the current defintion of rabbit (user, vhost, queues, ...) you can use action in web admin Overview: Export definitions / Import Defintions

or use the following command
```
rabbitmqctl export_definitions /path/to/definitions.json
```

move the file to the new server and import it

```
rabbitmqctl import_definitions /path/to/definitions.json
```


## MariaDB
follow the intaller instruction, just put the data into the data disk MariaDB folder
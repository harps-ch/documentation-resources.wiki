## Certbot for *.harps.ch
install last available installer for windows : [download Here](https://github.com/certbot/certbot/releases/tag/v2.8.0)
Follow the instruction [here](https://github.com/Infomaniak/certbot-dns-infomaniak) with the .ini file
*if after installing the module with pip you get an error saying that infomaniak module is not found check Path env var and check if something like that exists: ´C:\Users\USER\AppData\Roaming\Python\Python312\Scripts´

Check that the certbot renew task if in the task scheduler

Command looks like : 
```
certbot certonly --preferred-challenges='dns' --authenticator='dns-infomaniak'  --dns-infomaniak-credentials='E:\DNS\ops.harps.ch.ini' --server='https://acme-v02.api.letsencrypt.org/directory' --agree-tos --rsa-key-size 4096 -d 'harps.ch' -d '*.harps.ch'
```

## configure RabbitMQ
Before install add system env var
```
RABBITMQ_BASE=E:\rabbitmq
```
if you forget you  can move the folder into your user appdata to that location.
and excute the follong : 
* Start an [administrative command prompt](https://technet.microsoft.com/en-us/library/cc947813%28v=ws.10%29.aspx)
cd into the sbin folder under the RabbitMQ server installation directory (such as C:\Program Files (x86)\RabbitMQ Server\rabbitmq_server-{version}\sbin)
* Run `rabbitmq-service.bat stop` to stop the service
* Run `rabbitmq-service.bat remove` to remove the Windows service (this will not remove RabbitMQ or its data directory)
* Set environment variables via command line, i.e. run commands like the following: `set RABBITMQ_BASE=C:\Data\RabbitMQ`
* Run `rabbitmq-service.bat install`
* Run `rabbitmq-service.bat start`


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

Rabbit can start the service and open the SSL port even if it had errors (permission or wrong path) to file, here is the command you can launch to check the SSL connectivity is active (openssl is needed):
```
openssl s_client -connect ops.harps.ch:5671
```

if it return something like that, everything is ok : 
```
CONNECTED(00000003)
depth=2 C = US, O = Internet Security Research Group, CN = ISRG Root X1
verify return:1
depth=1 C = US, O = Let's Encrypt, CN = E6
verify return:1
depth=0 CN = harps.ch
verify return:1
---
Certificate chain
 0 s:CN = harps.ch
   i:C = US, O = Let's Encrypt, CN = E6
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: ecdsa-with-SHA384
   v:NotBefore: Dec  5 12:25:56 2024 GMT; NotAfter: Mar  5 12:25:55 2025 GMT
 1 s:C = US, O = Let's Encrypt, CN = E6
   i:C = US, O = Internet Security Research Group, CN = ISRG Root X1
   a:PKEY: id-ecPublicKey, 384 (bit); sigalg: RSA-SHA256
   v:NotBefore: Mar 13 00:00:00 2024 GMT; NotAfter: Mar 12 23:59:59 2027 GMT
---
Server certificate
-----BEGIN CERTIFICATE-----
MIIDfTCCAwOgAwIBAgISBLSZC76JVdYvWw6zxZSaSgi/MAoGCCqGSM49BAMDMDIx
...
-----END CERTIFICATE-----
subject=CN = harps.ch
issuer=C = US, O = Let's Encrypt, CN = E6
---
No client certificate CA names sent
Peer signing digest: SHA256
Peer signature type: ECDSA
Server Temp Key: X25519, 253 bits
---
SSL handshake has read 2388 bytes and written 394 bytes
Verification: OK
---
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Server public key is 256 bit
Secure Renegotiation IS NOT supported
Compression: NONE
Expansion: NONE
No ALPN negotiated
Early data was not sent
Verify return code: 0 (ok)
---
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
follow the intaller instruction, just put the data into the data disk MariaDB folder.

If already done, stop the service got to the mysql installation file and run : 
```
xcopy data E:\MariaDB /O /X /E /H /K
```

Then change the my.ini file in the installation folder data direction using the new path as data directory and remove all other files

## NodeJs

Install nodeJs from choco, for now the last version of node 20 (sqlanywhere). install build tools with it


## pm2

clone a launcher somewhere (or go to an existing one) and run for its folder
```
npm run pm2-service
```

Install log rotate : 
```
pm2 install pm2-logrotate
```

and then edit the `module_conf.json` into PM2_HOME it must look like this : 
```
{
    "pm2-logrotate": {
        "max_size": "100M",
        "retain": "30",
        "compress": "true",
        "dateFormat": "YYYY-MM-DD_HH-mm-ss",
        "workerInterval": "30",
        "rotateInterval": "0 0 * * 1",
        "rotateModule": true
    },
    "module-db-v2": {
        "pm2-logrotate": {}
    }
}
```

## Nginx
Download the archive and uncompresse it into `C:\Program Files`

Change the permission on the folder to add all user and launch the nginx.exe whit pm2

the file in `conf\nginx.conf` should look like : 
```

#user  nobody;
worker_processes  1;

error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include							mime.types;
    default_type					application/octet-stream;
    sendfile						on;
    keepalive_timeout				65;
	
	server {
		listen						80;
        server_name					ops.harps.ch;
		return      				301 https://ops.harps.ch$request_uri;
	}
	
    server {
        listen						443 ssl;
        server_name					ops.harps.ch;

        #SSL
        ssl_certificate				C:\Certbot\live\harps.ch\fullchain.pem;
        ssl_certificate_key			C:\Certbot\live\harps.ch\privkey.pem;

        #Timeouts
        client_body_timeout			1860;
        client_header_timeout		1860;
        keepalive_timeout			1860;
        send_timeout				1860;
		proxy_connect_timeout		1d;
		proxy_send_timeout 			1d;
		proxy_read_timeout 			1d;

        #GZIP
        gzip						on;
        gzip_min_length				20;
        gzip_proxied				any;
        gzip_types					application/json;

		add_header 'Access-Control-Allow-Origin' '*';
		add_header 'Access-Control-Allow-Credentials' 'true';
		add_header 'Access-Control-Allow-Headers' 'Authorization,Accept,Origin,DNT,X-CustomHeader,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Content-Range,Range';
		add_header 'Access-Control-Allow-Methods' 'GET,POST,OPTIONS,PUT,DELETE,PATCH';

        #Proxy
		location /ws {
			proxy_pass http://127.0.0.1:5000;
			proxy_read_timeout 86400;
			proxy_connect_timeout 10;
			proxy_http_version 1.1;
			proxy_set_header host $host;
			proxy_set_header Upgrade $http_upgrade;
			proxy_set_header Connection "Upgrade";
		}

        location /front/ {
			if ($request_method = 'OPTIONS') {
				add_header 'Access-Control-Max-Age' 1728000;
				add_header 'Content-Type' 'text/plain charset=UTF-8';
				add_header 'Content-Length' 0;
				return 204;
			}

			proxy_redirect off;
			proxy_set_header host $host;
			proxy_set_header X-real-ip $remote_addr;
			proxy_set_header X-forward-for $proxy_add_x_forwarded_for;
			proxy_pass http://127.0.0.1:5000/front/;
		}
		
		location /auth/ {
			if ($request_method = 'OPTIONS') {
				add_header 'Access-Control-Max-Age' 1728000;
				add_header 'Content-Type' 'text/plain charset=UTF-8';
				add_header 'Content-Length' 0;
				return 204;
			}

			proxy_redirect off;
			proxy_set_header host $host;
			proxy_set_header X-real-ip $remote_addr;
			proxy_set_header X-forward-for $proxy_add_x_forwarded_for;
			proxy_pass http://127.0.0.1:5000/auth/;
		}
		
		location /api/ {
			if ($request_method = 'OPTIONS') {
				add_header 'Access-Control-Max-Age' 1728000;
				add_header 'Content-Type' 'text/plain charset=UTF-8';
				add_header 'Content-Length' 0;
				return 204;
			}

			proxy_redirect off;
			proxy_set_header host $host;
			proxy_set_header X-real-ip $remote_addr;
			proxy_set_header X-forward-for $proxy_add_x_forwarded_for;
			proxy_pass http://127.0.0.1:5000/api/;
		}

		location / {
			proxy_redirect off;
			proxy_set_header X-real-ip $remote_addr;
			proxy_set_header X-forward-for $proxy_add_x_forwarded_for;
			proxy_pass https://spiderbus.ch/;
		}
    }
}
```

## OPS server
follow the instruction of the readme, the launch it on port 5000. if you choose another port, you have to change the nginx.conf accordingly.

## Texlive
Follow the readme on ops.server. it take around 1h ton install it. at the end you might have some tweaking to do with permission for it to work properly




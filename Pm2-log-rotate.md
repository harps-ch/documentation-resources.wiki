in pm2 folder there is a file named `module_config.json`

it should have an empty json `{}`

Add the following into it, the file should look like that : 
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
    }
}
```

then run the following command :
```
pm2 install pm2-logrotate
```
Various Example Init Scripts

## Systemd

```
[Unit]
Description=Badge Store
After=multi-user.target

[Service]
Type=forking
ExecStart=/path/to/Mk3-Server/script/init.sh start
ExecStop=/path/to/Mk3-Server/script/init.sh stop
ExecReload=/path/to/Mk3-Server/script/init.sh reload
PidFile=/path/to/mk3appserver.pid
WorkingDirectory=/path/to/Mk3-Server
User=user

[Install]
WantedBy=multi-user.target
```
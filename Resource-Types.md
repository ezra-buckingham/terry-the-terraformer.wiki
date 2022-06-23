# Bare

Bare server

# Teamserver

Teamserver

# Redirector

## HTTPS Redirector

## DNS Redirector

Inside of the `setup-redirector.yml` file are variables that are used to tell the script what kind of redirectors to install. Once installed, the redirector will be installed as a service named `dns-redirector.service` and will be started automatically. In order to change the IP and port to redirect, change the `/opt/socat/dns-redirector.conf` file and then restart the `dns-redirector.service` service.

```bash
systemctl restart dns-redirector.service
```

# Lighthouse

Lighthouse

# Mailserver

Mailserver


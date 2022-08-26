
Below are all the different server types you may build using the `server -t <type>` or `server --type <type>` syntax. Some of these servers get special configuration based on the "type" (of which each is defined below) however, these also have an important distinction in the [Terraform mappings file](https://github.com/ezra-buckingham/terry-the-terraformer/blob/main/configurations/terraform_mappings.yml). Inside that file, there are default sizes and configurations set for each server type (as well as global defaults).

Please change those defaults to fit your needs.

# Bare

Bare servers are just that, they are bare with virtually nothing installed (except the base configuration). You may still choose to point a domain to a bare server or deploy containers to a Bare server.

# Teamserver

Teamserver is used mostly for deploying C2 containers. Inside the Terraform mappings file, they are alloted more resources to handle more load. Other than that, there is no special configuration deployed to the server.

# Redirector

Redirector servers are reverse proxies that will sit in front of your infrastructure to protect / mask it from the internet. Since Nebula exists by default, if you deploy a redirector, make sure that you are proxying your traffic **through the Nebula Network** and not directly over the internet.

Since the redirectors are very commonly used tools that have been adapted to fit our needs, there is additional information that is needed when configuring and setting up a DNS redirector.

## HTTPS Redirector

The default configuration of the HTTPS redirector is to use Apache2 as a reverse proxy, with the proxy values being defined in the `/var/www/html/.htaccess` file. Additionally, if there is an `domain` defined for the host (either by using the `server -d <domain>:<registrar>` or `server -sN serverMcServerFace ... domain -sN serverMcServerFace -t A -d example.com -p godaddy`), Terry will install certbot to the server and automatically attempt to install a self-signed SSL certificate **to the first domain specified for that server**.

## DNS Redirector

Inside of the `setup-redirector.yml` file are variables that are used to tell the script what kind of redirectors to install. Once installed, the redirector will be installed as a service named `dns-redirector.service` and will be started automatically. In order to change the IP and port to redirect, change the `/opt/socat/config.conf` file and then restart the `dns-redirector.service` service.

```bash
systemctl restart dns-redirector.service
```

# Lighthouse

Lighthouse servers are used to allow the Nebula subnet to communicate even when servers sit behind NAT's / firewalls. The Lighthouse node will also ship all logs from the Filebeats off to Elastic via Logstash (see the [Logging Configuration](./Logging-Configuration.md) to learn more).

# Mailserver

Mailserver .... Coming Soon!


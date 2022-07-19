All of the deployed servers come preinstalled with Filebeat. If a deployment has a Lighthouse in it, the Lighthouse node will come installed with Logstash.

Each of those beats will send their logs to the Lighthouse's Logstash instance which is the deployment's "micro-service" for shipping all logs in the cluster to Elasticsearch.

# Logstash Configuration

The Logstash configuration contains 2 main files: the runtime configuration and service configuration (that is my own nomenclature, not that of Elastic).

## The Service Configuration

The service configuration lives at `/etc/logstash/logstash.yml` and the contents of that configuration gets populated by the template located at `templates/elastic/logstash/logstash.yml.j2`.

This file contains all the base config for the Logstash service and even points the service to the Logstash runtime configuration. Generally speaking **you will not need to edit this file**.

## The Runtime Configuration

The runtime configuration lives at `/opt/logstash/logstash.conf` and the contents of that configuration gets populated by the template located at `templates/elastic/logstash/logstash.conf.j2`.

This is the file that may need to be tweaked based on your needs. By default, the credentials to authenticate to the Elasticsearch instance are put into this file from the `ELASTIC_SERVER` and `ELASTIC_API_KEY` environment variables (which get set by Terry at runtime from either an existing env var, CLI argument, configuration file value, or standard input).

The `ELASTIC_SERVER` should be the FQDN of the Elasticsearch instance OR the IP address of the instance (do not include the `https://` or the port).

By default, Logstash will listen on the Nebula interface for connections from the beats installed on the other nodes in the deployment.

# Filebeat Configuration

Coming soon!
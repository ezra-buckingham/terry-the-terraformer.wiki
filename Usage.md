# Usage

Using Terry is relatively easy. First thing's first, check out the [Getting Started](https://github.com/ezra-buckingham/terry-the-terraformer/wiki#getting-started--warnings). Once that is all complete, you can start leveraging the power of Terry! 

```text
Usage: terry.py [OPTIONS] COMMAND [ARGS]...

  Terry will help you with all of your red team infrastructure needs! He's not
  magic... he's Terry!

Options:
  -c, --config PATH               Path to configuration file in .yml format
  -o, --operation TEXT            Name for project or operation  [required]
  -a, --auto_approve              Auto approve the Terraform apply commands
                                  (only works when building, destory will
                                  auto-approve by default)
  -f, --force                     Force the build to go through, even if a
                                  deployment already exists with the opration
                                  name listed
  -q, --quiet                     Don't send Slack messages to configuration-
                                  defined webhook url upon infrastructure
                                  creation
  -v, --verbose                   Verbose output from Terry (does not change
                                  what is logged in the log file)
  -l, --log_file PATH             Location to write log file to
  -N, --no_nebula                 Skip setting up Nebula as a mesh vpn overlay
                                  on deployed resources
  -cR, --container_registry TEXT  Container registry to use for deploying
                                  containers (The URL for the registry)
  -cRU, --container_registry_username TEXT
                                  Username used to authenticate to the
                                  container registry (required if deploying
                                  containers)
  -cRP, --container_registry_password TEXT
                                  Password used to authenticate to the
                                  container registry (required if deploying
                                  containers)
  -awsAK, --aws_access_key_id TEXT
                                  AWS Access Key ID for AWS API
  -awsSAK, --aws_secret_access_key TEXT
                                  AWS Secret Access Key for AWS API
  -awsR, --aws_default_region TEXT
                                  AWS region
  -doT, --digital_ocean_token TEXT
                                  Token for Digital Ocean API
  -ncU, --namecheap_user_name TEXT
                                  Namecheap username for Namecheap API
  -ncA, --namecheap_api_user TEXT
                                  Namecheap API username for Namecheap API
                                  (Usually the same as username)
  -ncK, --namecheap_api_key TEXT  Namecheap API Key for Namecheap API
  -gdK, --godaddy_api_key TEXT    GoDaddy API Key for GoDaddy API
  -gdS, --godaddy_api_secret TEXT
                                  GoDaddy API Key Secret for GoDaddy API
  -csP, --cobaltstrike_password TEXT
                                  Password to use when connecting to
                                  teamserver
  -csMC2, --cobaltstrike_malleable_c2 PATH
                                  Path to malleable C2 profile to use when
                                  starting CobaltStrike
  -h, --how-use, --stupid-terry, --help, --freaking-help-plz
                                  Show this message and exit.

Commands:
  add          Add to an existing deployment
  create       Create a new deployment
  destroy      Destroy the deployment
  reconfigure  Reconfigure a deployment by refreshing deployment state,...
  refresh      Refresh the deployment state and map results back to an...
```

# Base Commands (Action Commands)

There are base commands and sub-commands. Think of the base commands as the "action" and then the subcommands as the tangible infrastructure.

## Create - `create`

```
Usage: terry.py create [OPTIONS] COMMAND1 [ARGS]... [COMMAND2 [ARGS]...]...

  Create a new deployment

Options:
  -h, --how-use, --stupid-terry, --freaking-help-plz, --help
                                  Show this message and exit.

Commands:
  domain  Create a domain resource
  server  Create a server resource
```

## Add - `add`

```
Usage: terry.py add [OPTIONS] COMMAND [ARGS]...

  Add to an existing deployment

Options:
  -h, --freaking-help-plz, --help, --stupid-terry, --how-use
                                  Show this message and exit.

Commands:
  domain  Create a domain resource
  server  Create a server resource
```

## Destroy - `destroy`

```
Usage: terry.py destroy [OPTIONS]

  Destroy the deployment

Options:
  -r, --recursive                 Destroy all files and folders associated
                                  with the deployment as well
  -h, --stupid-terry, --freaking-help-plz, --how-use, --help
                                  Show this message and exit.
```

### Examples

Let's say you wanted to destory an operation you previously built with the name of `supersecretoperaion`, but you want to keep all the files that were associated with that operation:

```bash
./terry.py -o supersecretoperaion destroy
```

Now, if you want to destory AND delete all the files assocaited with that operation, you can use the `-r / --recursive` option:

```bash
./terry.py -o supersecretoperaion destroy -r
```

## Reconfigure - `reconfigure`

```
Usage: terry.py reconfigure [OPTIONS]

  Reconfigure a deployment by refreshing deployment state, getting updated
  remote configurations, and re-running playbooks against each host

Options:
  -h, --freaking-help-plz, --help, --stupid-terry, --how-use
                                  Show this message and exit.
```

## Refresh - `refresh`

```
Usage: terry.py refresh [OPTIONS]

  Refresh the deployment state and map results back to an updated build
  manifest

Options:
  -h, --help, --freaking-help-plz, --stupid-terry, --how-use
                                  Show this message and exit.
```

# Subcommands (Resource Commands)

## Server - `server`

```
Usage: terry.py [create|add] server [OPTIONS]

  Create a server resource

Options:
  -p, --provider [aws|digitalocean]
                                  The cloud provider to use when creating the
                                  server  [required]
  -t, --type [bare|categorize|teamserver|lighthouse|redirector]
                                  The type of server to create  [required]
  -sN, --name TEXT                Name of the server (used for creating
                                  corresponding DNS records if you use the
                                  "domain" command)
  -cT, --container TEXT           Containers to install onto the server
  -rT, --redirector_type [http|https|dns|custom]
                                  Type redirector to build, with optional
                                  domain specified for that redirector
                                  formatted as
                                  "<provider>:<protocol>:<domain>:<registrar>"
                                  (Example: https redirector in AWS at domain
                                  example.com with registrar AWS should be
                                  "aws:https:example.com:aws)"
  -r2, --redirect_to TEXT         Domain to redirect to / impersonate (only
                                  deployed with categorize servers)
  -d, --fqdn TEXT                 Domain and registrar to use in creation of
                                  an A record for the resource formatted as
                                  "<domain>:<registrar>" (Example: domain
                                  example.com with registrar aws should be
                                  "example.com:aws)"
  -h, --how-use, --freaking-help-plz, --help, --stupid-terry
                                  Show this message and exit
```

### Examples

Below are some example commands you can run to deploy infrastructure:

#### Build a Categorization Server

To build a categorization server hosted on AWS with the domain registar being AWS, the command would be:

```bash
./terry.py -o categorization_server -c config.yml -N server -p aws -t categorize -r2 techelevator.com -d focusfireandsecuity.net:aws
```

Note the presence of the `-N` telling the build not to deploy Nebula (as that is not needed, since there is only one server in the deployment).

#### Build a Teamserver (no Redirectors)

To build a standalone teamserver hosted on DigitalOcean with CobaltStrike, but no redirectors, the command would be:

```bash
./terry.py -o standalone_teamserver -c config.yml -N server -p digitalocean -t teamserver -cT cobaltstrike
```

Note the presence of the `-N` telling the build not to deploy Nebula (as that is not needed, since there is only one server in the deployment).

#### Build a Teamserver (with HTTPS and DNS Redirectors)

Let's say you wanted to build a CobaltStrike teamserver in AWS with both an HTTPS redirector that points to a server in digitalocean with the domain registar being AWS and a DNS redirector that points to a server in digitalocean with the domain registar being AWS, the command would be:

```bash
./terry.py -o teamserver_with_redir create server -p aws -t teamserver -cT cobaltstrike -rT digitalocean:https:example.com:aws -rT digitalocean:dns:example.com:aws
```


## Domain - `domain`

```
Usage: terry.py [create|add] domain [OPTIONS]

  Create a domain resource

Options:
  -p, --provider [aws|digitalocean|namecheap|godaddy]
                                  The cloud/infrastructure provider to use
                                  when creating the server  [required]
  -d, --domain TEXT               FQDN to use in creation of an record type
                                  "<type>" (if no subdomain provided, the root
                                  will be used)  [required]
  -t, --type TEXT                 The type of record to create
  -v, --value TEXT                Value of the record (use this if you have a
                                  STATIC DNS record that doesn't depend on
                                  dynamic data returned from Terraform)
  -sN, --server_name TEXT         Name / UUID of the server resource whose
                                  public IP that you want to populate the
                                  value of the record (a resource with this
                                  name / uuid must exist in the build)
  -h, --stupid-terry, --freaking-help-plz, --how-use, --help
                                  Show this message and exit.
```

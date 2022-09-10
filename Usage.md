Using Terry is relatively easy. First thing's first, check out the [Getting Started](./Home#getting-started--warnings). Once that is all complete, you can start leveraging the power of Terry! 

```text
Usage: terry.py [OPTIONS] COMMAND [ARGS]...

  Terry will help you with all of your Red Team infrastructure needs! He's not
  magic... he's Terry!

Options:
  -c, --config PATH               Path to configuration file in .yml format
  -o, --operation TEXT            Name for project or operation  [required]
  -a, --auto_approve              Auto approve the Terraform commands
  -f, --force                     Force the build to go through, even if a
                                  deployment already exists with the operation
                                  name listed
  -q, --quiet                     Don't send Slack messages to configuration-
                                  defined webhook URL upon infrastructure
                                  creation
  -v, --verbose                   Verbose output from Terry (does not change
                                  what is logged in the log file)
  -l, --log_file PATH             Location to write log file to
  -N, --no_nebula                 Skip setting up Nebula as a mesh VPN overlay
                                  on deployed resources
  -Ne, --no_elastic               Skip setting up Logstash / Filebeats for
                                  deployed resources
  -cR, --container_registry TEXT  Container registry to use for deploying
                                  containers (the URL for the registry)
  -cRU, --container_registry_username TEXT
                                  Username used to authenticate to the
                                  container registry (required if deploying
                                  containers)
  -cRP, --container_registry_password TEXT
                                  Password used to authenticate to the
                                  container registry (required if deploying
                                  containers)
  -eS, --elastic_server TEXT      Elasticsearch public IP address or FQDN (for
                                  centralized logging) and port
  -eK, --elastic_api_key TEXT     API Key used to authenticate to the
                                  Elasticsearch server / cluster
  -awsAK, --aws_access_key_id TEXT
                                  AWS Access Key ID for AWS API
  -awsSAK, --aws_secret_access_key TEXT
                                  AWS Secret Access Key for AWS API
  -awsR, --aws_default_region TEXT
                                  AWS region
  -doT, --digital_ocean_token TEXT
                                  Token for DigitalOcean API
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
                                  Path to Malleable C2 profile to use when
                                  starting Cobalt Strike
  -h, --help, --how-use, --stupid-terry, --freaking-help-plz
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

## Create

The `create` command is the base command for creating a brand new operation of name `-o <operation_name>`. When running this command, it will create the basic [folder structure](./Folder-Structure) for the deployment. If the `<operation_name>` already exists, you will see errors and may use the `-f / --force` flag, **but this can cause orphan Terraform resources and or destroy you existing infrastructure** so use it with caution. When creating a deployment, you can use any of the subcommands chained together to create as many resources as you need.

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

## Add

The `add` command is used to add to an existing deployment. By default, Terry will load in the ` <operation_name>/.terry/build_manifest.yml` file from the operation directory and fully regenerate the Terraform plan from that as well as the added resources and then re-run Ansible against all hosts (this may change in the future and only run against added hosts).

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

## Destroy

The `destroy` command is used to destroy the Terraform resources in an operation. You may also want to destroy all files / folders associated with the operation and can do so using the `-r / --recursive` flag. Before destroying any resources, Terry will parse the ` <operation_name>/.terry/build_manifest.yml` file from the operation directory to see what providers were used and validate that all required credentials exist to destroy the resources. If you want to skip this check the `-f / --force` flag can be used and Terraform will attempt to destroy all resources.

```
Usage: terry.py destroy [OPTIONS]

  Destroy the deployment

Options:
  -r, --recursive                 Destroy all files and folders associated
                                  with the deployment as well
  -h, --stupid-terry, --freaking-help-plz, --how-use, --help
                                  Show this message and exit.
```

## Reconfigure

The `reconfigure` command will load in the `<operation_name>/.terry/build_manifest.yml` file from the operation directory and pull down all `remote_configurations` as defined in the `config.yml` and re-run all Ansible playbooks with the updated `remote_configurations`.

```
Usage: terry.py reconfigure [OPTIONS]

  Reconfigure a deployment by refreshing deployment state, getting updated
  remote configurations, and re-running playbooks against each host

Options:
  -h, --freaking-help-plz, --help, --stupid-terry, --how-use
                                  Show this message and exit.
```

The reason this command exists is so that if you have remote configurations (which in our use case, we have a private git repository with JSON files for each user that contains each user's desired username, public ssh key, and public ip address), Terry will reload those, reset all firewall rules, remove any users that were removed from the `remote_configuration`, and reconfigure the users and firewall rules for everyone. I realize that is a specific use case, but you may also want to run this if you change some of the Ansible `<operation_name>/ansible/inventory/hosts` file manually and want to re-run all the playbooks without having to import the ssh key manually and run all playbooks manually.

## Refresh

The `refresh` command will refresh the Terraform state and map the updated information back to the `<operation_name>/.terry/build_manifest.yml` file.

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

The `server` subcommand allows an operator to build a server resource for the given operation. This subcommand can be used when the `create` or `add` command is run.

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

## Domain - `domain`

The `domain` subcommand allows an operator to build a domain / DNS resource for the given operation. This subcommand can be used when the `create` or `add` command is run.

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

# Usage Examples

In order to familiarize yourself with some of the syntax, I have included some example commands as well as explanations of what Terry will build.

## Create Examples

Below are some example of using the `create` command.

### Create Example 1

To build a categorization server hosted on AWS with the domain registrar being AWS, the command would be:

```bash
./terry.py -o categorization_server -N server -p aws -t categorize -r2 techelevator.com -d focusfireandsecuity.net:aws
```

Note the presence of the `-N` telling the build not to deploy Nebula (as that is not needed, since there is only one server in the deployment).

### Create Example 2

To build a standalone teamserver hosted on DigitalOcean with CobaltStrike, but no redirectors, the command would be:

```bash
./terry.py -o standalone_teamserver -N create server -p digitalocean -t teamserver -cT cobaltstrike
```

Note the presence of the `-N` telling the build not to deploy Nebula (as that is not needed, since there is only one server in the deployment).

### Create Example 3

Let's say you wanted to build a CobaltStrike teamserver in AWS with both an HTTPS redirector that points to a server in digitalocean with the domain registar being AWS and a DNS redirector that points to a server in digitalocean with the domain registrar being AWS, the command would be:

```bash
./terry.py -o teamserver_with_redir create server -p aws -t teamserver -cT cobaltstrike server -t redirector -p digitalocean -rT https -d httpsc2.example.com:aws server -t redirector -p digitalocean -rT dns -d dnsc2.example.com:aws
```

### Create Example 4

Let's say you wanted to build the exact same as above, but have a second domain pointed to the HTTPS redirector. To do this, you first need to give a name to the HTTPs redirector using `-sN / --server_name` and create an additional `domain` object.

```bash
./terry.py -o teamserver_with_redir create server -p aws -t teamserver -cT cobaltstrike server -t redirector -sN httpsredir -p digitalocean -rT https -d httpsc2.example.com:aws server -t redirector -p digitalocean -rT dns -d dnsc2.example.com:aws domain -sN httpsredir -p namecheap -d second.domain.com -t A
```

## Add Examples

Below are some example of using the `add` command.

### Add Example 1

TODO

### Add Example 2

TODO

### Add Example 3

TODO

## Destroy Examples

Below are some example of using the `destroy` command.

### Destroy Example 1

Let's say you wanted to destory an operation you previously built with the name of `supersecretoperation`, but you want to keep all the files that were associated with that operation. The command would look like the following:

```bash
./terry.py -o supersecretoperation destroy
```

### Destroy Example 2

Let's say you wanted to destory an operation you previously built with the name of `supersecretoperation` and delete all the files that were associated with that operation. The command would look like the following:

```bash
./terry.py -o supersecretoperation destroy -r
```

The `-r / --recursive` option will recursively delete all files / folders associated with the `supersecretoperation`.

# Pro-tips

When you need to set a variety of credentials, you should build out one single command that you can copy and paste in order to automagically set all your environment variables. Doing this makes it so you don't need to store credentials in the config or pass them in as CLI args each time.

```bash
export HISTCONTROL=ignorespace \r\n
 export AWS_ACCESS_KEY_ID="" && export AWS_SECRET_ACCESS_KEY="" && export AWS_DEFAULT_REGION="us-east-2" && export DIGITALOCEAN_ACCESS_TOKEN="" && export PM_USER="" && export PM_PASS="" && export GODADDY_API_KEY="" && export GODADDY_API_SECRET="" && export NAMECHEAP_USER_NAME="" && export NAMECHEAP_API_USER="" && export NAMECHEAP_API_KEY=""
```

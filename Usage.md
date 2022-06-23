# Usage

Using Terry is relatively easy. First thing's first, copy the [example configuration](https://github.com/ezra-buckingham/terry-the-terraformer/blob/main/config_example.yml) to the Terry's root directory with the name `config.yml` (as Terry will default to looking for that, but you can give it an additional name and use the `-c / --config` to have it look in another location). Once that file is updated with the paths to any required binaries, as well as any other information needed, you are ready to go!

```
Usage: terry.py [OPTIONS] COMMAND1 [ARGS]... [COMMAND2 [ARGS]...]...

  Terry will help you with all of your red team infrastructure needs! He's not
  magic... he's Terry!

Options:
  -c, --config PATH               Path to configuration file in .yml format
  -o, --operation TEXT            Name for project or operation  [required]
  -a, --auto_approve              Auto approve the Terraform apply commands
                                  (only works when building, destory will
                                  auto-approve by default)
  -m, --modify                    Instead of creating a whole new deployment,
                                  modify an existing one with the same
                                  operation name
  -f, --force                     Force the build to go through, even if a
                                  deployment already exists with the opration
                                  name listed
  -q, --quiet                     Don't send Slack messages to configuration-
                                  defined webhook url upon infrastructure
                                  creation
  -v, --verbose                   Verbose output from Terry (does not change
                                  what is logged in the log file)
  -l, --log_file TEXT             Location to write log file to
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
  -h, --help, --how-use, --stupid-terry, --freaking-help-plz
                                  Show this message and exit.

Commands:
  destroy  Destroy the infrastructure built by terraform
  server   Create a server resource
```

## Server Options

There are many options you can use when building a server, all the options are below:

```
Usage: terry.py server [OPTIONS]

  Create a server resource

Options:
  -p, --provider [aws|digitalocean|namecheap|godaddy]
                                  The cloud/infrastructure provider to use when creating the server  [required]
  -t, --type [bare|categorize|teamserver|lighthouse|redirector]
                                  The type of server to create  [required]
  -cT, --container TEXT           Containers to install onto the server
  -rT, --redirector_type TEXT     Type redirector to build, with optional domain specified for that redirector formatted as "<protocol>:<domain>:<registrar>"  (Example: https redirector at domain example.com with registrar aws should be "https:example.com:aws"
  -r2, --redirect_to TEXT         Domain to redirect to / impersonate (for categorization usually)
  -d, --domain TEXT               Domain and registrar to use in creation of an A record for the resource formatted as "<domain>:<registrar>" (Example: domain example.com with registrar aws should be "example.com:aws"
  -h, --freaking-help-plz, --stupid-terry, --how-use, --help
                                  Show this message and exit.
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
./terry.py -o teamserver_with_redir server -p aws -t teamserver -cT cobaltstrike -rT digitalocean:https:example.com:aws -rT digitalocean:dns:example.com:aws
```

## Destroy Options

When destroying infrastructure, there are a few options that might help:

```
Usage: terry.py destroy [OPTIONS]

  Destroy the infrastructure built by terraform

Options:
  -r, --recursive                 Destroy all files and folders associated with the deployment as well
  -h, --how-use, --stupid-terry, --freaking-help-plz, --help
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
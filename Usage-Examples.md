
In order to familiarize yourself with some of the syntax, I have included some example commands as well as explanations of what Terry will build.

## Create Examples

Below are some example of using the `create` command.

### Create Example 1

To build a categorization server hosted on AWS with the domain registrar being AWS, the command(s) would be:

Short-hand Command:

```bash
./terry.py -o categorization_server -N -Ne -v server -p aws -t categorize -dI techelevator.com -d focusfireandsecuity.net:aws
```

Fully Qualified Command:

```bash
./terry.py --config config.yml --operation categorization_server --no_nebula --no_elastic --verbose server --provider aws --type categorize --domain_to_impersonate techelevator.com --fqdn focusfireandsecuity.net:aws
```

Note the presence of the `-N` / `--no_nebula` telling the build not to deploy Nebula and the `-Ne` / `--no_elastic` telling the build to not configure Elastic logging for the server (as that is not needed, since there is only one server in the deployment). Also, just for fun, the `-v` is used for verbose output to show you all the things Terry is doing in the background.

### Create Example 2

To build a standalone teamserver hosted on DigitalOcean with Cobalt Strike, no redirectors, with logs being sent to an Elastic Server at `elastic.example.com`, the command would be:

Short-hand Command:

```bash
./terry.py -o standalone_teamserver -N -v -eS elastic.example.com -eK <your_elastic_api_key> create server -p digitalocean -t teamserver -cT cobaltstrike
```

Fully Qualified Command:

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

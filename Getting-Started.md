> **Warning**: Since the computer / server that runs Terry will dynamically generate SSH Keys / Certificates / etc, that computer or server **MUST BE SECURE**. If you are not comfortable with that, stop what you are doing, clap your hands 4 times, and sing Happy Birthday in a southern accent. No just kidding, but you have been warned.

Before following this setup, make sure you have `pip3` installed.

1. Install all python dependencies by running:

```bash
python3 -m pip install -r requirements.txt
```

2. Copy the `config_example.yml` file to `config.yml` (as Terry will default to looking for the config at that location, but you can put it elsewhere and use the `-c / --config` flag to point Terry to a different location)

```bash
cp config_example.yml config.yml
```

3. Change the `config.yml` to your liking. At the very least, you will want to change the `default_users` map (of which the parent name is arbitrary) and the `main_email`. An example of what the `default_users` map should look like is below.

```yaml
  default_users:
    this-part-doesnt-matter:
      user: terry # Username to be configured on the host
      public_ip: 8.8.8.8 # Public IP of the user (as this will be the only IP allowed in port 22, SSH)
      public_key: # SSH Key of the user
```

>**Pro-Tip:** If you want to use a CIDR range instead of an IP, you can provide that in the `public_ip` spot instead

4. Copy the `./configurations/container_mappings_example.yml` file to `./configurations/container_mappings.yml` and update it by following the [Adding a Container](./Adding-to-Terry) documentation (only if you plan to build your resources with containers using the `-cT` flag, which I highly recommend you do)

```bash
cp configurations/container_mappings_example.yml configurations/container_mappings.yml
```

5. Install Terraform (for the system you are on) or download the Terraform binary (if you download only the binary, make sure you add the path to the `config.yml` file)
6. Install Nebula (for the system you are on) or download the Nebula binary (if you download only the binary, make sure you add the path to the `config.yml` file). If you will not use Nebula for your builds, ignore this step.
7. Install Git (for the system you are on) or download the Git binary (if you download only the binary, make sure you add the path to the `config.yml` file). If you will not use `remote_configurations` for your builds, ignore this step.

Once all of this is done, you are ready to get started! Check out the [Usage Page](./Usage) to learn how to Terry can help you!

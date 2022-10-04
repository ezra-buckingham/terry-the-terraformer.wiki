> **Warning**: Since the computer / server that runs Terry will dynamically generate SSH keys / certificates / etc, that device **MUST BE SECURE**. If you are not comfortable with that, stop what you are doing, clap your hands 4 times, and sing Happy Birthday in a southern accent. No just kidding, but you have been warned.

Before following this guide, make sure that you have `pip3` installed.

1. Install Python dependencies.

```bash
python3 -m pip install -r requirements.txt
```

2. Copy `config_example.yml` to `config.yml`. Terry will look for the config at that location. You can store the config elsewhere and use the `-c / --config` flag to point Terry to that location.

```bash
cp config_example.yml config.yml
```

3. Edit `config.yml` to your liking. At a minimum, edit the `main_email` and `default_users` map (of which the parent name is arbitrary). Here is an example of what that should look like.

```
# ===================== Miscellaneous Configurations =====================
ansible_configuration:
  global:
    main_email: joe.smith@acme.org
  # Default users for all systems
  default_users:
    terry:
      user: terry
      public_ip: 8.8.8.8 # Public IP of the user (this will be the only IP allowed in on port 22, SSH)
      public_key: # Either public key value or path to the public key file
```

>**Pro Tip:** You can use a CIDR instead of an IP address for the `public_ip`. You can also add multiple users with corresponding IPs/CIDRs, and SSH keys. Example: add a user for each of your red team operators.

4. Copy `./configurations/container_mappings_example.yml` to `./configurations/container_mappings.yml`. Update it by following the [Adding a Container](./Adding-to-Terry) documentation (only if you plan to build your resources with containers using the `-cT` flag, which I highly recommend). This step must be performed even if you do not plan on using containers. Additionally you will need to copy `./configurations/terraform_mappings_example.yml` to `./configurations/terraform_mappings.yml`.

```bash
cp configurations/container_mappings_example.yml configurations/container_mappings.yml
cp configurations/terraform_mappings_example.yml configurations/terraform_mappings.yml
```

5. Install Terraform on your local system or download the binary. If you choose to download the binary, make sure you add the path to `config.yml`.

```bash
https://www.terraform.io/downloads
Ubuntu/Debian > LINUX BINARY DOWNLOAD > Amd64
unzip <package>
mv terraform /usr/local/bin/
rm <package>
```

6. Install Nebula on your local system or download the binary. If you choose to download the binary, make sure you add the path to `config.yml`. If you do not plan on using Nebula for your builds, you can ignore this step.
7. Install Git on your local system or download the binary. If you choose to download the binary, make sure you add the path to `config.yml`. If you do not plan on using `remote_configurations` for your builds, you can ignore this step.

Once all of this is complete, you are ready to get started. Check out the [Usage Page](./Usage) to learn how Terry can help you!

# Ansible Inventory Format

Terry can build all types of servers. At runtime, Terry will dynamically generate an Ansible inventory file which will then be used to populate the playbook variables. The structure of the inventory is as follows:

```yaml
all:
  children:
    bare:
      hosts:
        18.217.237.1:
          ansible_user: admin
          domain: None
          name: bare1
          nebula_ip: 10.0.0.4
          provider: aws
          uuid: f8e2b589-2859-40d4-af2c-f8cafd87ed25
    categorize:
      hosts: {}
    lighthouse:
      hosts:
        167.71.252.123:
          am_lighthouse: true
          ansible_user: root
          name: documentation-lighthouse1
          nebula_ip: 10.0.0.1
          provider: digitalocean
          uuid: f3a50782-8dc7-4cd2-b0c7-7b876ee8f35e
    redirector:
      hosts:
        167.71.252.99:
          ansible_user: root
          domain_map:
          - dermain.example.com
          name: teamserver1-dns-redir
          nebula_ip: 10.0.0.3
          provider: digitalocean
          redirector_type: dns
          uuid: db44df6c-76d6-4199-b37a-f8bcc3a08c52
    teamserver:
      hosts:
        3.15.28.195:
          ansible_user: admin
          containers:
            sliver:
              name: sliver
              redirector_ip: null
          domain_map: []
          name: teamserver1
          nebula_ip: 10.0.0.2
          provider: aws
          uuid: 48875e2c-8e66-4f42-8e17-45ea5680a796
  vars:
    lighthouse_nebula_ip: 10.0.0.1
    lighthouse_public_ip: 1.1.1.1
    main_email: ezra@google.com
    nebula: true
    op_directory: /path/to/operation_dir
    team:
      ezra:
        public_ip: 8.8.8.8
        public_key: ssh-rsa AAAAB3NzaC1yc...< TRUNCATED >
        user: ezrab
```

Using the inventory structure above, all servers are configured using Ansible. In order for the playbooks to work, a few assumptions have been made:

* SSH is available (from your network, so if deploying to a private cloud that is behind a firewall, make sure you can route to that IP address)
* The host is running Debian

# Running a Playbook

In order to configure a "base" server with all the "base" configuration needed for all the other scripts to run, you can run the command below:

```bash
ansible-playbook ./playbooks/prep-all-systems.yml -i ./path/to/inventory_file 
```

Additional configuration is made to each of the specific types of servers.

# Adding a Playbook

Since the needs of each team is different, your team may need to expand the capabilities of the playbooks. In order to do so, there is the `extended_plays` section in the configuration. In that section, you can define the path to a custom playbook as well as any extra variables you may want to run against the deployed resources.

## Example of adding a Playbook

If you wanted to set the hostnames of all `teamserver`s to "teamserver" whenever you run the `create` command.  Let's also assume you do not want to hardcode that new hostname into the playbook, but rather pass it in dynamically. You can easily do that by adding a custom playbook. 

For this example, your playbook lives at `/tmp/set-hostname.yml` and looks like the following:

```yaml
---
- name: Set custom hostname for teamservers
  gather_facts: true
  hosts: teamserver
  become: true
  tasks:

  - name: Set the hostname of the teamserver to a new hostname
    ansible.builtin.hostname:
      name: "{{ new_hostname }}"

```

Now in your Terry configuration file, you may add the following to `ansible_configuration.extended_plays.create`:

```yaml
create:
  - path: /tmp/set-hostname.yml
    extra_vars:
      new_hostname: "teamserver"
```


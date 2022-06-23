# Using the Asnible Playbooks

# Ansible Inventory Format

Terry can build all types of servers. At runtime, Terry will dynamically generate an Ansible inventory file which will then be used to populate the playbook varaibles. The stucture of the inventory is as follows:

```yaml
bare?:
  hosts?: {}
categorize:
  hosts?: {}
lighthouse?:
  hosts?: 
    1.1.1.1:
      ansible_user: <ssh_user>
      provider: <cloud_provider>
redirector?:
  hosts?: 
    1.1.1.1:
      ansible_user: <ssh_user>
      provider: <cloud_provider>
      http_redirector?: 
      dns_redirector?: 
teamserver?:
  hosts?:
    1.1.1.1:
      ansible_user: <ssh_user>
      provider: <cloud_provider>
```

**NOTE:**

A question mark after a varaible name in the example above denotes that it is **not** required.

Using the inventory structure above, all servers are configured using Ansible and assume the host has SSH available, is running Debian, and is internet connected. In order to configure a "base" server with all the "base" configuration needed for all the other scripts to run, you can run the command below:

```bash
ansible-playbook ./playbooks/prep-all-systems.yml -i ./path/to/inventory_file
```

Additional configuration is made to each of the specific types of servers. Below are all the different types of servers as well as the ansible playbooks used to configure each type.
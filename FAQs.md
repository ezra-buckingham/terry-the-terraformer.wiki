Some of the most commonly asked questions about Terry!

## Can I add multiple users / IP addresses to my builds?

**Answer:** 
Yes! Much like in the example configuration, you can create a new user key. Under the `ansible_configuration.default_users` you can create as many users as you would like.

```yml
  default_users:
    terry:
      user: terry
      public_ip: 8.8.8.8
      public_key: 
    terry2:
      user: terry2
      public_ip: 8.8.8.8
      public_key: 
```

## Can I use a CIDR range for the IP addresses in the config?

**Answer:** 
Yes! 


## I want to add to my deployment, but do not know the server names or GUIDs to reference. Where can I find those?

**Answer:** 
The server names, if not assigned using the command line are randomly generated (as are the GUIDs). In order to look those up, you can look at the `<operation-name>/ansible/inventory/hosts` file or in the `<operation-name>/.terry/build_manifest.yml` file.

## Why are there GUIDs assigned as names for resources?

**Answer:**
Since you may have multiple users who may use the same organization and may inadvertently use the same `<operation-name>`, a unique GUID is generated for each build and that is used for the core resources (like SSH keys where there is one per cloud, per deployment).


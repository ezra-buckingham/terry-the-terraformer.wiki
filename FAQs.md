Some of the most commonly asked questions about Terry!

## Can I add multiple users / IP addresses to my builds?

**Answer:** 
Yes! Much like in the example configuration, you can create a new user map.

## Can I use a CIDR range for the IP addresses in the config?

**Answer:** 
Yes!


## I want to add to my deployment, but do not know the server names or GUIDs to reference. Where can I find those?

**Answer:** 
The server names, if not assigned using the command line are randomly generated (as are the GUIDs). In order to look those up, you can look at the `<operation-name>/ansible/inventory/hosts` file or in the `<operation-name>/.terry/build_manifest.yml` file.


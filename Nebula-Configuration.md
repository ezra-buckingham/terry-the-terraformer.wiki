# Nebula

Nebula is an open source project (found [here](https://github.com/slackhq/nebula)) from the Slack team. 

## Why use Nebula?

Nebula will allow for secure communications across all nodes in a deployment, even nodes that are behind firewalls and inside of NAT'ed networks. This is possible by using a "Lighthouse" node on the internet to act as the gateway or router for the Nebula network. The advantage is that all reverse proxies can send traffic through the secure network instead of needing to setup firewall rules or mess with host firewall rules (as the Nebula network has freedom to communicate freely with each other and will ALLOW ALL traffic to and from the Nebula network interface).

## Opting out of Nebula

The default behavior of Terry is to deploy nebula to all nodes in a deployment, unless you explicitly tell Terry not to use Nebula (can be done using the `-N / --no_nebula` flag). 

## Configuration

If Nebula is defined for the build (the opt out flag isn't present), Terry will validate that *one* Lighthouse node exists in the build. If no Lighthouse is defined, Terry will prompt you to confirm you want to build one.

If you confirm, Terry will create the root certificate and host certificates inside of the `<project_folder>/nebula/` folder on the server where Terry is running. Terry will first generate the root certificate and then the host certificates.

Once all certificates and keys are built, Terry will [install Nebula](https://github.com/ezra-buckingham/terry-the-terraformer/blob/main/playbooks/install/install-nebula.yml) on each server, deploy the [default configuration](https://github.com/ezra-buckingham/terry-the-terraformer/blob/main/templates/nebula/nebula-configuration.yaml.j2), and create a `nebula` service on the host that is started automatically.

That Nebula network will be allowed to freely communicate, without any UFW or Nebula firewall restrictions.

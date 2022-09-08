The architecture of Terry mirrors that of what some of the 3 letter government agencies use. Below is a general architecture diagram that shows how C2 communications come into the mesh and how that traffic is routed in the network.

![Architecture](https://raw.githubusercontent.com/ezra-buckingham/terry-the-terraformer/main/.docs/terry-architecture.png)

# Going Deeper

Since Terry is building resources in cloud providers that may not condone Red Team infrastructures being built in their cloud, Terry by default will route all the internal communications through Nebula. It is highly encouraged to follow that design pattern.
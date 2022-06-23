# Disclaimer

Before adding to Terry, you must read and understand all the design paradigms that went into building Terry as some of them will directly impact how you add to the project

# Getting Started

# Development Paradigms

# Deployed Resource Design Paradigms

When deploying repeatable infrastructure, I took the liberty of defining a "framwwork

* All hosts use UFW for the host-based firewall
* All playbooks assume you are running Debian.
* All software installed directly on the host system is installed at `/opt/<software>`
* All Containers are deployed to `/opt/<container>/<container_name>`
# Disclaimer

Before adding to Terry, you must read and understand all the design paradigms that went into building Terry as some of them will directly impact how you add to the project.

# Getting Started & Warnings

> **Warning**: Since the computer / server that runs Terry will dynamically generate SSH Keys / Certificates / etc, that computer or server **MUST BE SECURE**. If you are not comfortable, stop what you are doing and clap your hands 4 times. No just kidding, but you have been warned.

First, install all python dependencies by running:

```bash
pip install -r requirements.txt
```

Next, either install Terraform (for the system you are on) or download the Terraform binary. 

# Development Paradigms

# Deployed Resource Design Paradigms

When deploying repeatable infrastructure, I took the liberty of defining a "framwwork

* All hosts use UFW for the host-based firewall
* All playbooks assume you are running Debian.
* All software installed directly on the host system is installed at `/opt/<software>`
* All Containers are deployed to `/opt/<container>/<container_name>`
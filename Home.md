## Index

- [What and why of Docker](#what-and-why-of-docker)
- [Docker vs virtual machines](#docker-vs-virtual-machines)
- Install docker locally 
- Images vs containers
- Public and private registries
- Run containers
- Create own image (Docker file)
- Main Docker commands
- Image Versioning
- Docker workflow big picture
- Resources over web

---

## What and why of Docker<a name="what-and-why-docker"></a>

 - Virtualization software that allows to run applications in isolated containers.
 - Packages application with all dependencies, configurations, libraries, and runtime.

**Why is it a big deal?** and **how was it being done before?**

 - Each developer had to install, and configure all dependencies on their local machine.
 - Machine or platform dependent issues.
 - Multiple commands to run the application.

 **With the help of Docker, start service as a container and run it anywhere using one command.**

---

## Docker vs virtual machines <a name="docker-vs-virtual-machines"></a>

- Docker is virtualization tool, then why not virtual machines?

| **Docker** | **Virtual Machines** |
|------------|----------------------|
| Runs on the host OS | Hypervisor runs multiple virtual machines |
| Runs containers | Each VM has its own OS |
| Containers share the host OS | Each VM has its own memory, CPU, storage |
| Containers share the kernel | Each VM has its own kernel |
| Containers are lightweight | Each VM has its own boot time |
| Containers boot instantly | Each VM has its own overhead |
| Containers have low overhead | |


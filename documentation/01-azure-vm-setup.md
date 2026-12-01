Azure VM Provisioning and Docker Host Setup
Repository:
slide-container-poc
GitHub owner: abhilash-1
1. Purpose
This document records the infrastructure preparation for the
containerized GitHub Actions runner POC. The Azure VM acts as the Docker
host. The GitHub Actions runner and application workloads run in
containers on that host.
2. Azure resources
The following VM details were recorded during the POC:
  Item                                Recorded configuration
  Cloud provider                      Microsoft Azure

  Operating system                    Ubuntu 24.04

  Architecture                        ARM64

  vCPU                                1

  Memory                              4 GB
Role                                Docker host for containerized
runners and application containers
Confirm before presenting: The exact Azure VM resource name, region,
VM size/SKU, disk type/size, virtual network, subnet, NSG rules, and
public IP configuration are not recorded in this guide. Add the values
from the Azure Portal if you want the document to be a complete
infrastructure inventory. The VM was deallocated when the POC work was
paused; retained disks and networking resources may still incur charges.
3. Create and access the VM
Create an Ubuntu 24.04 VM in the Azure Portal. Configure SSH access and
the required network rules. Record the final VM size and networking
details in the table above.

Connect from a terminal:
ssh <admin-username>@<public-ip-address>
If using a private key:
ssh -i <path-to-private-key> <admin-username>@<public-ip-address>
Do not commit private keys, passwords, or connection secrets to GitHub.
4. Update Ubuntu
After connecting to the VM:
sudo apt update
sudo apt upgrade -y
Useful host checks:
uname -m
lsb_release -a
free -h
nproc
df -h
uname -m should report the machine architecture. For the recorded
ARM64 VM, the expected value is typically aarch64.
5. Install Docker
The POC uses Docker Engine on the VM to run the runner and application
containers.

One Ubuntu package-based installation path is:
sudo apt update
sudo apt install -y docker.io docker-compose-v2
sudo systemctl enable --now docker
Verify the installation:
sudo docker version
sudo docker compose version
sudo systemctl status docker
If Docker Compose is not available from the configured Ubuntu package
sources, install Docker Engine and the Compose plugin using Docker's
official Ubuntu installation instructions. Record the actual
installation method used on this VM if it differs from the commands
above.
6. Allow the login user to run Docker commands
The following commands add the current user to the Docker group:
sudo usermod -aG docker "$USER"
newgrp docker
Verify:
docker ps
docker compose version
A new login session may be required for group membership to take effect.
Membership in the Docker group grants powerful host-level privileges;
only trusted users should have access.
7. Useful Docker and Linux commands
# List running containers
sudo docker ps

# List all containers, including stopped containers
sudo docker ps -a

# Show a one-time resource usage snapshot
sudo docker stats --no-stream

# Show live resource usage
sudo docker stats

# List local images
sudo docker images

# Follow a container's logs
sudo docker logs -f <container-name>

# Inspect a container
sudo docker inspect <container-name>

# Show Compose services and their state
sudo docker compose ps

# Show disk usage used by Docker
sudo docker system df
8. VM lifecycle and cost notes
Deallocating the VM stops its compute billing, but retained resources
such as managed disks and certain networking resources may continue to
incur charges. The POC also involved removing or disassociating a public
IP to reduce ongoing cost. To reconnect later, a public IP may need to
be re-created or re-associated and the required network rules checked.

Before deleting resources, verify which disks, IP addresses, and other
resources you intend to retain.
9. Values to complete before the demo
- Azure subscription/resource group:
- VM name:
- Azure region:
- VM size/SKU:
- OS disk size and type:
- Virtual network/subnet:
- NSG inbound SSH rule:
- Current public IP status:
Keep this inventory factual and do not publish sensitive subscription
identifiers or private network details unless the repository is private
and sharing is approved.

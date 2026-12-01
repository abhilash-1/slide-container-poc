# Azure VM Setup and Docker Configuration

In this part of the POC, I created an Azure VM and prepared it to run Docker containers. This VM acts as the host for my containerized GitHub Actions runners and application containers.

## 1. Azure VM details

These are the VM details recorded during the POC:

| Configuration | Details |
|---|---|
| Cloud platform | Microsoft Azure |
| Operating system | Ubuntu 24.04 |
| Architecture | ARM64 |
| vCPU | 1 |
| Memory | 4 GB |
| Purpose | Host Docker containers |

> **Note:** I still need to confirm the exact VM size, Azure region, disk configuration and networking details from the Azure Portal before treating this as the final infrastructure inventory.

## 2. Connecting to the VM

After creating the VM, I connected to it over SSH.

```bash
ssh <username>@<public-ip-address>
```

If I am using a private key, the command is:

```bash
ssh -i <path-to-private-key> <username>@<public-ip-address>
```

I should replace the placeholders with the actual VM username, IP address and key path. I don't store private keys or passwords in this repository.

## 3. Updating Ubuntu

Once connected to the VM, I updated the package list and installed the available updates.

```bash
sudo apt update
sudo apt upgrade -y
```

A few commands I can use to check the VM configuration:

```bash
# Check the operating system
lsb_release -a

# Check the machine architecture
uname -m

# Check available memory
free -h

# Check the number of CPU cores
nproc

# Check disk space
df -h
```

Since this VM uses ARM64 architecture, `uname -m` should normally return `aarch64`.

## 4. Installing Docker

I installed Docker on the Ubuntu VM because I wanted the GitHub runner and application workloads to run as containers.

The package-based installation commands are:

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2
```

I enabled and started the Docker service:

```bash
sudo systemctl enable --now docker
```

I verified the installation using:

```bash
sudo docker version
sudo docker compose version
sudo systemctl status docker
```

If the Compose package is not available in the configured Ubuntu repositories, Docker Engine and the Compose plugin can instead be installed using Docker's official Ubuntu installation instructions. The commands above should be checked against the installation method actually used on this VM.

## 5. Running Docker without sudo

Initially, Docker commands can be run using `sudo`. To allow my login user to run Docker commands without typing `sudo` every time, I added the user to the Docker group.

```bash
sudo usermod -aG docker "$USER"
newgrp docker
```

I then verified it:

```bash
docker ps
docker compose version
```

If the group change is not reflected immediately, I can log out and log in again.

**Security note:** Access to the Docker group provides powerful control over the host. I should only grant it to trusted users.

## 6. Docker commands used during the POC

These are some of the commands I use regularly to check containers, images and resource utilization.

### Check running containers

```bash
sudo docker ps
```

Shows the containers that are currently running, including their names, images, status and port mappings.

### Check all containers

```bash
sudo docker ps -a
```

Shows running as well as stopped containers.

### Check container resource utilization

```bash
sudo docker stats
```

Displays live CPU, memory, network and block I/O statistics for running containers.

For a one-time snapshot:

```bash
sudo docker stats --no-stream
```

### Check locally available Docker images

```bash
sudo docker images
```

Displays the images available on the VM.

### Check container logs

```bash
sudo docker logs -f <container-name>
```

Displays the container logs and continues following new log entries.

### Check Docker Compose services

```bash
sudo docker compose ps
```

Displays the status of services managed by the current Compose project.

### Check Docker disk usage

```bash
sudo docker system df
```

Displays Docker's disk usage.

## 7. VM shutdown and public IP considerations

During the POC, I also checked how to reduce Azure costs when I was not actively using the VM.

Deallocating the VM stops its compute billing, but some attached resources, such as managed disks and certain networking resources, can continue to incur charges.

I also removed or disassociated the public IP to avoid unnecessary costs. If I need to connect to the VM again, I can create or associate a public IP and verify the network security rules.

Before deleting any Azure resource, I should check whether I still need it.

## 8. Things to verify in Azure before the demo

| Item | Value to confirm |
|---|---|
| Resource group | Add actual resource group |
| VM name | Add actual VM name |
| Region | Add Azure region |
| VM size | Confirm from Azure Portal |
| OS disk | Confirm size and type |
| Virtual network/subnet | Confirm actual names |
| Public IP | Confirm current status |

This completes the VM preparation. The next document covers how I created the containerized GitHub Actions runner, registered it with GitHub and used it for application build and deployment workflows.

# Dockerized SOC Homelab — Phase 0: Setup

**Project type:** Homelab / Blue-team detection engineering foundation  
**Phase:** 0 — Setup  
**Status:** Complete  
**Environment:** VirtualBox + Ubuntu Server 26.04.1 LTS + Docker Engine + Docker Compose + Wazuh 5.0.0  
**Host access:** Windows PowerShell over SSH; Wazuh Dashboard through a VirtualBox port forward

---

## Project overview

This is the first phase of a larger **Dockerized SOC Homelab** project. The purpose of this phase is to build and verify the infrastructure that the rest of the project will run on.

The overall goal is to create a small, reproducible security operations lab where I can generate activity, collect telemetry, investigate alerts, and evaluate how well the SIEM detects what is happening. Later phases will expand the environment with attacker and target systems, segmented Docker networks, and controlled attack-and-detection scenarios.

The long-term work will include both sides of each exercise:

- **Red team:** perform controlled reconnaissance and attacks against intentionally vulnerable lab systems.
- **Blue team:** review the telemetry in Wazuh, investigate alerts, identify relevant detection rules and map activity to MITRE ATT&CK.
- **Gap analysis:** document what was detected, what was missed, and what could be improved through configuration or detection engineering.

This phase is the **setup portion** only. It establishes the Ubuntu VM, Docker environment, remote administration, and Wazuh SIEM stack. It does not yet include the target machines, attack simulations, or detection exercises.

## 1. Create the Ubuntu Server VM

I downloaded the Ubuntu Server ISO and used VirtualBox to create the VM.

The initial VM configuration was:

| Setting | Configuration |
|---|---|
| Operating system | Ubuntu Server 26.04.1 LTS |
| VM name | `ubuntu_server` |
| Hostname | `khayon` |
| Linux user | `iskandar` |
| RAM | 8 GB allocated |
| CPUs | 4 |
| Virtual disk | Approximately 60 GB |
| Network | VirtualBox NAT |

I installed Ubuntu Server and ran the initial package update and upgrade:

```bash
sudo apt update
sudo apt upgrade
```

The VM is stored on the external G: drive. This keeps the virtual machine files separate from the Windows system drive.


### Evidence

![Screenshot 01: Ubuntu Server installer completed.](assets/screenshot-01.png)

*Screenshot 01 — Ubuntu Server installer completed.*

![Screenshot 02: VirtualBox VM creation and configuration.](assets/screenshot-02.png)

*Screenshot 02 — VirtualBox VM creation and configuration.*

![Screenshot 03: Ubuntu Server installation in progress.](assets/screenshot-03.png)

*Screenshot 03 — Ubuntu Server installation in progress.*


## 2. Install Docker and Docker Compose

I installed the packages needed to add Docker's official Ubuntu repository and configure its signing key:

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

I then installed Docker Engine, the Docker CLI, containerd, Buildx, and the Docker Compose plugin:

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Docker Compose is important for this project because the Wazuh deployment consists of multiple containers. Compose lets me manage those related services together using a single YAML configuration.


### Evidence

![Screenshot 05: Package and repository setup in the Ubuntu terminal.](assets/screenshot-05.png)

*Screenshot 05 — Package and repository setup in the Ubuntu terminal.*

![Screenshot 07: Docker installation and service verification.](assets/screenshot-07.png)

*Screenshot 07 — Docker installation and service verification.*

![Screenshot 09: Docker installation/test output.](assets/screenshot-09.png)

*Screenshot 09 — Docker installation/test output.*


## 3. Configure SSH access from Windows

I wanted to administer the Ubuntu VM from Windows PowerShell instead of working directly in the VirtualBox console. Copy and paste through the VirtualBox console was not working reliably, so I switched to SSH.

The SSH server was not installed during the Ubuntu setup, so I installed and enabled it:

```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
systemctl status ssh --no-pager
ss -tln | grep ':22'
```

I configured VirtualBox NAT port forwarding so the Windows host could connect to the VM:

| Rule | Host port | Guest port |
|---|---:|---:|
| SSH | 2222 | 22 |
| Wazuh Dashboard | 8443 | 443 |

From Windows PowerShell, I connected with:

```powershell
ssh -p 2222 iskandar@127.0.0.1
```

The connection succeeded, confirming that SSH was installed, running, and reachable from the Windows host. From this point on, I used the PowerShell SSH session for terminal work.

The Dashboard forwarding rule would later let me open the Wazuh web interface from Windows at `https://127.0.0.1:8443`.


### Evidence

![Screenshot 11: VirtualBox network settings for NAT port forwarding.](assets/screenshot-11.png)

*Screenshot 11 — VirtualBox network settings for NAT port forwarding.*

![Screenshot 12: SSH and Dashboard port-forward rules.](assets/screenshot-12.png)

*Screenshot 12 — SSH and Dashboard port-forward rules.*

![Screenshot 22: SSH service and kernel setting checks from the remote session.](assets/screenshot-22.png)

*Screenshot 22 — SSH service and kernel setting checks from the remote session.*

![Screenshot 23: Successful SSH connection from Windows PowerShell.](assets/screenshot-23.png)

*Screenshot 23 — Successful SSH connection from Windows PowerShell.*


## 4. Configure the kernel setting required by Wazuh

Wazuh Indexer requires a higher `vm.max_map_count` value than the default on many Linux systems. I set the value to `262144` and made the setting persistent across reboots.

```bash
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-wazuh.conf
sysctl vm.max_map_count
```

The runtime check returned:

```text
vm.max_map_count = 262144
```

The setting is also stored in:

```text
/etc/sysctl.d/99-wazuh.conf
```

I tested Docker with the standard `hello-world` image:

```bash
docker run hello-world
```

The container ran successfully and printed `Hello from Docker!`. This confirmed that the Docker client could communicate with the Docker daemon, pull an image, create a container, and run it.


### Evidence

![Screenshot 16: The persistent vm.max_map_count configuration and its verified value.](assets/screenshot-16.png)

*Screenshot 16 — The persistent vm.max_map_count configuration and its verified value.*

![Screenshot 18: Docker and system configuration verification.](assets/screenshot-18.png)

*Screenshot 18 — Docker and system configuration verification.*

![Screenshot 20: VM resource and system verification.](assets/screenshot-20.png)

*Screenshot 20 — VM resource and system verification.*


## 5. Verify the VM foundation

Before deploying Wazuh, I checked the VM's resources and installed tools.

The verification results were:

| Check | Result |
|---|---|
| Hostname | `khayon` |
| Linux user | `iskandar` |
| Ubuntu | Ubuntu Server 26.04.1 LTS |
| CPU cores | 4 |
| RAM allocated | 8 GB |
| RAM reported by Ubuntu | 7.3 GiB |
| Root filesystem | 59 GB total, approximately 52 GB available at the time of the check |
| Docker Engine | 29.10.0 |
| Docker Compose | 5.8.0 |
| Git | 2.53.0 |
| Docker test | `hello-world` successful |
| SSH | Successful connection from Windows PowerShell |
| `vm.max_map_count` | `262144` |

The VM was at the documented minimum resource level for a single-node Wazuh deployment: 4 CPU cores, 8 GB RAM, and 50 GB of storage. The available space inside Ubuntu was close to that minimum, so I checked the external G: drive as well. It had approximately 1.18 TB free.

I decided to proceed without resizing the virtual disk at this stage, but disk usage needs to be monitored as Wazuh images, indexes, and event data accumulate. Free space on the external drive does not automatically increase the capacity of the VM's virtual disk.


### Evidence

![Screenshot 14: Ubuntu host and system verification.](assets/screenshot-14.png)

*Screenshot 14 — Ubuntu host and system verification.*

![Screenshot 15: Docker and Git version checks.](assets/screenshot-15.png)

*Screenshot 15 — Docker and Git version checks.*

![Screenshot 20: Resource and installed-tool verification.](assets/screenshot-20.png)

*Screenshot 20 — Resource and installed-tool verification.*


## 6. Create a recovery snapshot

Once the Ubuntu and Docker foundation had been verified, I shut down the VM and created a VirtualBox snapshot.

The newer snapshot was named:

```text
Phase 0 - Docker Ready
```

The earlier snapshot was retained. This gives me a known-good restore point from before the Wazuh deployment.


### Evidence

![Screenshot 17: VirtualBox snapshot configuration.](assets/screenshot-17.png)

*Screenshot 17 — VirtualBox snapshot configuration.*

![Screenshot 19: Snapshot manager showing the saved VM state.](assets/screenshot-19.png)

*Screenshot 19 — Snapshot manager showing the saved VM state.*

![Screenshot 25: VirtualBox VM storage and snapshot context.](assets/screenshot-25.png)

*Screenshot 25 — VirtualBox VM storage and snapshot context.*


## 7. Download the official Wazuh Docker deployment

With the VM foundation verified, I moved on to the Wazuh SIEM installation.

I chose the official Wazuh Docker repository and checked out version `v5.0.0`:

```bash
cd ~
git clone https://github.com/wazuh/wazuh-docker.git -b v5.0.0
cd ~/wazuh-docker
```

I verified the checked-out revision:

```bash
git describe --tags --exact-match
git rev-parse --short HEAD
```

The results identified the release as `v5.0.0` and the short commit as:

```text
c52c319e
```

The repository was in a detached-HEAD state because I checked out a release tag rather than a regular development branch. That was expected for this version-pinned deployment.

I selected the `single-node` deployment because this is a small lab environment:

```bash
cd ~/wazuh-docker/single-node
```

The Compose file defines three main services:

| Service | Purpose |
|---|---|
| Wazuh Manager | Receives and analyzes endpoint security data and manages agents |
| Wazuh Indexer | Stores and indexes the collected data |
| Wazuh Dashboard | Provides the web interface for searching and viewing security data |

The Compose configuration also defines persistent Docker volumes and the ports used by the Wazuh services.


### Evidence

![Screenshot 29: Wazuh Docker repository and release checkout.](assets/screenshot-29.png)

*Screenshot 29 — Wazuh Docker repository and release checkout.*

![Screenshot 31: Repository and single-node deployment files.](assets/screenshot-31.png)

*Screenshot 31 — Repository and single-node deployment files.*

![Screenshot 34: Navigating to the single-node deployment directory.](assets/screenshot-34.png)

*Screenshot 34 — Navigating to the single-node deployment directory.*

![Screenshot 36: Checking the deployment directory and files.](assets/screenshot-36.png)

*Screenshot 36 — Checking the deployment directory and files.*


## 8. Generate certificates and credentials

The single-node deployment needs certificates and credentials before the containers can start.

I downloaded the Wazuh certificate-generation tool using `curl`, then created the `config.yml` file in the `single-node` directory using `nano`. The configuration described the Wazuh nodes for which certificates would be generated.

I ran the certificate deployment helper from the `single-node` directory. The first attempt failed due to permissions, so I reran it with `sudo`. The certificate generation then completed successfully.

The resulting configuration included separate certificate directories for:

- `wazuh_indexer`
- `wazuh_manager`
- `wazuh_dashboard`
- `root-ca`

The certificate process also created supporting directories and a log. The generated files were placed under `config/`, which is where the Compose deployment expects to find them.

I then ran the credentials helper from the repository's deployment tools. It generated the credentials required by the containers and stored them under:

```text
config/credentials/
```

The generated credentials are local deployment secrets. They should not be published in a public GitHub repository. The administrator password was retrieved locally from the generated environment file when I needed it to sign in to the Dashboard; the password itself is intentionally not included in this write-up.


### Evidence

![Screenshot 41: Wazuh certificate configuration and node definitions.](assets/screenshot-41.png)

*Screenshot 41 — Wazuh certificate configuration and node definitions.*

![Screenshot 42: Certificate-generation helper execution.](assets/screenshot-42.png)

*Screenshot 42 — Certificate-generation helper execution.*

![Screenshot 44: Certificate generation output.](assets/screenshot-44.png)

*Screenshot 44 — Certificate generation output.*

![Screenshot 46: Credentials helper execution.](assets/screenshot-46.png)

*Screenshot 46 — Credentials helper execution.*

![Screenshot 48: Generated certificate and credential-related files.](assets/screenshot-48.png)

*Screenshot 48 — Generated certificate and credential-related files.*

![Screenshot 49: Deployment configuration and generated files.](assets/screenshot-49.png)

*Screenshot 49 — Deployment configuration and generated files.*


## 9. Start the Wazuh single-node stack

From the `single-node` directory, I started the deployment:

```bash
docker compose up -d
```

The command uses the Compose configuration in the current directory. `up` creates and starts the services described in the YAML file, while `-d` runs them in detached mode so they continue running in the background and return the terminal prompt.

I checked the container status with:

```bash
docker compose ps
```

All three services eventually reported a healthy status:

- `single-node-wazuh.manager`
- `single-node-wazuh.indexer`
- `single-node-wazuh.dashboard`

This confirmed that the three core Wazuh services had started and passed their configured health checks.


### Evidence

![Screenshot 50: Starting the Wazuh Compose deployment.](assets/screenshot-50.png)

*Screenshot 50 — Starting the Wazuh Compose deployment.*

![Screenshot 58: Docker Compose service status and health checks.](assets/screenshot-58.png)

*Screenshot 58 — Docker Compose service status and health checks.*

![Screenshot 59: Follow-up container verification.](assets/screenshot-59.png)

*Screenshot 59 — Follow-up container verification.*


## 10. Access the Wazuh Dashboard

With the containers healthy, I opened the Dashboard from the Windows host using the VirtualBox port forward:

```text
https://127.0.0.1:8443
```

I retrieved the generated administrator password from the local credentials file and signed in using the `admin` account.

The browser displayed a certificate warning because the deployment uses its generated certificate authority rather than a certificate trusted by the Windows browser. I proceeded to the local Dashboard.

As an additional verification, I compared the certificate fingerprint shown by the browser with the fingerprint of the certificate stored on disk. The fingerprints matched.

This confirmed that the certificate presented by the Dashboard matched the certificate generated for the deployment. It does not make the certificate publicly trusted; it verifies that the local service is presenting the expected certificate.


### Evidence

![Screenshot 51: Browser certificate warning for the locally generated certificate.](assets/screenshot-51.png)

*Screenshot 51 — Browser certificate warning for the locally generated certificate.*

![Screenshot 52: Certificate details shown by the browser.](assets/screenshot-52.png)

*Screenshot 52 — Certificate details shown by the browser.*

![Screenshot 53: Wazuh Dashboard login page.](assets/screenshot-53.png)

*Screenshot 53 — Wazuh Dashboard login page.*

![Screenshot 55: Certificate validity and fingerprint details.](assets/screenshot-55.png)

*Screenshot 55 — Certificate validity and fingerprint details.*

![Screenshot 60: Authenticated Wazuh Dashboard.](assets/screenshot-60.png)

*Screenshot 60 — Authenticated Wazuh Dashboard.*


## 11. Reboot and persistence test

After confirming that the Dashboard was accessible and that I could log in, I shut down the VM and created a snapshot for the completed Wazuh setup.

I then performed a reboot test to make sure the environment would survive a normal shutdown and startup.

When I first checked `docker compose ps` after the reboot, only one service showed as healthy. I waited and checked again. After another minute, all three services were healthy.

I also confirmed that the Dashboard was accessible again through:

```text
https://127.0.0.1:8443
```

I was able to log in as `admin`, confirming that the Wazuh stack and its Dashboard access persisted after the VM reboot.

---


### Evidence

![Screenshot 58: Wazuh services after restart.](assets/screenshot-58.png)

*Screenshot 58 — Wazuh services after restart.*

![Screenshot 59: Terminal verification after reboot.](assets/screenshot-59.png)

*Screenshot 59 — Terminal verification after reboot.*

![Screenshot 60: Dashboard available after the reboot.](assets/screenshot-60.png)

*Screenshot 60 — Dashboard available after the reboot.*


## Outcome

The setup portion of the project is complete.

At this point, I have:

- Created an Ubuntu Server VM in VirtualBox.
- Installed and verified Docker Engine and Docker Compose.
- Installed and verified Git.
- Configured SSH access from Windows PowerShell.
- Configured the kernel setting required by Wazuh Indexer.
- Created a recovery snapshot for the base VM.
- Cloned the official Wazuh Docker repository at `v5.0.0`.
- Generated the certificates and credentials required by the deployment.
- Started the Wazuh single-node stack.
- Confirmed that the Manager, Indexer, and Dashboard containers are healthy.
- Logged in to the Wazuh Dashboard from the Windows host.
- Verified the Dashboard certificate fingerprint against the certificate stored on disk.
- Rebooted the VM and confirmed that the services returned to a healthy state.

**The SIEM infrastructure is running, but the SOC lab itself is not finished.** No attacker or target systems have been deployed yet, and no attack simulations or detection tests have been performed in this phase.

## What comes next

The next project phase will expand the environment around the working Wazuh deployment. The plan is to add lab targets and agents, introduce a Kali attacker environment, and build separate Docker networks for the attacker, DMZ, and internal systems.

After that, I can begin controlled scenarios such as network reconnaissance and SSH brute-force attempts, then investigate what Wazuh records and alerts on. Each scenario will be documented from both the red-team and blue-team perspectives, followed by a gap check to identify missed activity and opportunities to improve detection.

**Phase 0 establishes the foundation. The next phases turn that foundation into a working SOC training environment.**

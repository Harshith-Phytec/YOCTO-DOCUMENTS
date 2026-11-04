.. START:section:0:0
Build Environment Overview
==========================

.. END:section:0:0

.. START:main_content:0:0
.. csv-table:: Build Environment Overview
   :header: "Item", "Value"
   :widths: 25, 75
   :align: left

   "Target Board", "Rugged Board A5D2x (SD card and NOR flash images)"
   "Yocto Release", "Sumo (branch: sumo-rba5d2x)"
   "Host OS", "Ubuntu 18.04 / 20.04 (or newer) with Docker Engine"
   "Build Container", "Ubuntu 16.04 (also tested: 14.04, 18.04, 20.04 for SSH access)"
   "Audience", "Embedded Linux developers and server administrators at PHYTEC"

.. END:main_content:0:0

.. START:section:0:1
Questions covered
=================

.. END:section:0:1

.. START:main_content:0:1
| Does this BSP require Docker, Podman or a PHYTEC-provided container?
| How do I create, enter and exit a container?
| How do I persist the BSP workspace and copy files/logs between host and container?
| How do I resolve package, ownership, network and disk-space problems?

.. END:main_content:0:1

.. START:section:0:2
Introduction
============

.. END:section:0:2

What is Docker?
---------------

| Docker is a platform for building, testing and deploying applications quickly. It packages software into standardized units called
| containers, which bundle everything the software needs to run: code, runtime, system tools and libraries.
| Containers run as resource-isolated processes. They resemble virtual machines, but they share the host kernel, which
| makes them lighter, faster to start and easier to move between machines.

Why use Docker for Yocto builds?
--------------------------------

| Reproducibility: every developer builds in the same environment, regardless of the host distribution.
| Legacy compatibility: the sumo release was validated against older distributions such as Ubuntu 16.04, which is awkward
| to keep on a modern host. A container provides it without touching the host.
| Isolation: the many build dependencies stay inside the container and do not clutter the host.
| Portability: a configured container can be committed to an image (or described in a Dockerfile) and shared with the team.

.. START:section:0:3
Prerequisites
=============

.. END:section:0:3

.. START:main_content:0:3
| A 64-bit Ubuntu host with sudo rights and internet access.
| At least 50 GB of free disk space for a Yocto build (100 GB or more is recommended if several builds are kept) and 8 GB of
| RAM or more for comfortable build times.
| Access to the GitHub repositories used in Section 7.
| Basic familiarity with the Linux command line and Git.

.. END:main_content:0:3

.. START:note:0:3:0

.. note::

   | Note: Commands starting with $ or shown without a prompt run on the host unless the text says "inside the container".
   | Container prompts look like root@<container-id>:/#.

.. END:note:0:3:0

.. START:section:0:4
Installing Docker Engine on the Host
====================================

.. END:section:0:4

.. START:main_content:0:4
This section is performed once per host PC, by an administrator. It uses Docker's official APT repository.

.. END:main_content:0:4

Step 1: Update the package index and install prerequisites
----------------------------------------------------------

| $ sudo apt update
| $ sudo apt install -y ca-certificates curl gnupg lsb-release

Step 2: Add Docker's GPG key
----------------------------

| $ sudo install -m 0755 -d /etc/apt/keyrings
| $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
| $ sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
| $ sudo chmod a+r /etc/apt/keyrings/docker.gpg

Step 3: Add the Docker repository
---------------------------------

| $ echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
| https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
| $ sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
| $ sudo apt update

.. START:note:0:4:3

.. note::

   | Note: Older guides use apt-key add and add-apt-repository with a hard-coded release name such as focal. apt-key is
   | deprecated, and lsb_release -cs makes the command work on any supported Ubuntu release.

.. END:note:0:4:3

Step 4: Confirm the package comes from the Docker repository
------------------------------------------------------------

$ apt-cache policy docker-ce

The output should list a candidate version from download.docker.com, not from the default Ubuntu repositories.

Step 5: Install Docker
----------------------

| $ sudo apt install -y docker-ce docker-ce-cli containerd.io \
| docker-buildx-plugin docker-compose-plugin

Step 6: Verify that the service is running
------------------------------------------

$ sudo systemctl status docker

The service should be reported as active (running) and enabled, meaning it also starts on boot.

| docker.service - Docker Application Container Engine
| Loaded: loaded (/lib/systemd/system/docker.service; enabled; ...)
| Active: active (running) since ...

.. START:section:0:5
Running Docker Without sudo
===========================

.. END:section:0:5

.. START:main_content:0:5
| By default the Docker daemon socket is owned by root. To avoid typing sudo before every command, add your user to the
| docker group.
| $ sudo usermod -aG docker ${USER}
| Apply the new membership by logging out and back in, or by starting a new login shell (you will be asked for your password):
| $ su - ${USER}
| Confirm the membership:
| $ groups
| # example output: phytec sudo docker
| To add a different user, pass the name explicitly:
| $ sudo usermod -aG docker <username>

.. END:main_content:0:5

.. START:warning:0:5:0

.. warning::

   Warning: Members of the docker group effectively have root access to the host. Only add trusted users.

.. END:warning:0:5:0

.. START:section:0:6
Docker Basics
=============

.. END:section:0:6

Command syntax
--------------

.. csv-table:: Basic Docker Commands
   :header: "Command", "Purpose"
   :widths: 35, 65
   :align: left

   "docker", "List all available subcommands"
   "docker <subcommand> --help", "Show the options of one subcommand"
   "docker info", "Show system-wide information about Docker"

Working with images
-------------------

| Check that Docker can reach Docker Hub and run containers:
| $ docker run hello-world
| If the installation works, the output ends with Hello from Docker!. The image is downloaded automatically the first time.
| $ docker search ubuntu       # search Docker Hub
| $ docker pull ubuntu:16.04       # download a specific version
| $ docker images         # list local images

.. START:tip:0:6:2

.. tip::

   | Tip: Always pin a tag such as ubuntu:16.04. Without a tag Docker uses latest, which changes over time and breaks
   | reproducibility.

.. END:tip:0:6:2

Running and managing containers
-------------------------------

The -i and -t switches together give an interactive shell inside the container:
$ docker run -it ubuntu:16.04
# root@d9b100f2f636:/#


Docker Container Management Commands
======================================

.. csv-table:: Docker Container Management Commands
   :header: "Command", "Purpose"
   :widths: 40, 60
   :align: left

   "docker ps", "List running containers"
   "docker ps -a", "List all containers, running and stopped"
   "docker ps -l", "Show the most recently created container"
   "docker start <ID|NAME>", "Start a stopped container"
   "docker attach <ID|NAME>", "Attach your terminal to a running container"
   "docker stop <ID|NAME>", "Stop a running container"
   "docker rm <ID|NAME>", "Remove a stopped container"
   "docker rmi <image>", "Remove an image"

.. START:tip:0:6:4

.. tip::

   | Tip: To leave a container without stopping it, press Ctrl+P then Ctrl+Q. Typing exit stops the container if the shell was its
   | main process.

.. END:tip:0:6:4

.. START:section:0:7
Preparing the Yocto Build Container
===================================

.. END:section:0:7

.. START:main_content:0:7
The steps below turn a plain Ubuntu 16.04 container into a Yocto build machine.

.. END:main_content:0:7

Create the container
--------------------

| On the host:
| $ docker pull ubuntu:16.04
| $ docker run -it --name yocto-build ubuntu:16.04
| You are now inside the container (prompt root@<container-id>:/#). The remaining steps in this section run inside the container.

Install the required packages
-----------------------------

| $ apt-get update
| $ apt-get install -y gawk wget git-core diffstat unzip texinfo gcc-multilib \
| build-essential chrpath socat cpio python python3 python3-pip \
| python3-pexpect xz-utils debianutils iputils-ping libsdl1.2-dev \
| curl vim sudo locales

Configure the locale
--------------------

| BitBake requires the en_US.UTF-8 locale.
| $ locale-gen en_US.UTF-8
| $ update-locale LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8
| Add the following lines to ~/.bashrc:
| $ export LC_ALL=en_US.UTF-8
| $ export LANG=en_US.UTF-8
| $ export LANGUAGE=en_US.UTF-8
| Add these lines to /etc/environment:
| $ LC_ALL=en_US.UTF-8
| $ LANG=en_US.UTF-8
| Then reload the shell configuration:
| $ source ~/.bashrc

Use bash as the default shell
-----------------------------

| Yocto requires /bin/sh to be bash, not dash. Run the command below and answer No when asked "Install dash as /bin/sh?".
| $ dpkg-reconfigure dash

Install the repo tool
---------------------

| $ mkdir -p /opt/bin && cd /opt/bin
| $ curl https://storage.googleapis.com/git-repo-downloads/repo > ./repo
| $ chmod a+x repo
| $ export PATH=/opt/bin:$PATH
| # add this line to ~/.bashrc to make it permanent

Save the container as an image
------------------------------

| Exit the container, then commit it on the host so that the setup can be reused without repeating Sections 6.2 to 6.5:
| $ exit
| $ docker ps -a        # note the container ID or name
| $ docker commit -m "Packages required for Yocto (sumo) builds" \
| -a "<your name>" yocto-build phytec/yocto-build-machine:1.0

| Here phytec/yocto-build-machine is the image name and 1.0 its version tag. Create new containers from it with:
| $ docker run -it --name yocto-dev phytec/yocto-build-machine:1.0

.. START:note:0:7:6

.. note::

   | Note: docker commit is convenient but undocumented: nobody can see what is inside the image. For team use, consider
   | describing the setup in a Dockerfile instead, which can be version-controlled and rebuilt at any time.

.. END:note:0:7:6

.. START:section:0:8
Setting Up the BSP Workspace
============================

.. END:section:0:8

.. START:main_content:0:8
| Start the container and open a shell in it:
| $ docker start <container-ID|name>
| $ docker attach <container-ID|name>

.. END:main_content:0:8

Configure Git
-------------

| $ git config --global user.name "<Your Name>"
| $ git config --global user.email "<your.email@example.com>"

Create the directory structure
------------------------------

| $ mkdir -p /opt/PHYTEC_BSPs/yocto_rba5d2x/sources
| $ cd /opt/PHYTEC_BSPs/yocto_rba5d2x/sources

Clone the layers
----------------

| Clone each repository with the correct branch:
| $ git clone https://github.com/rugged-board/meta-rba5d2x.git -b sumo-rba5d2x
| $ git clone https://github.com/rugged-board/poky.git -b sumo-rba5d2x
| $ git clone https://git.openembedded.org/meta-openembedded -b sumo
| $ git clone https://github.com/intel-iot-devkit/meta-iot-cloud.git -b sumo

.. START:tip:0:8:3

.. tip::

   | Tip: The git:// protocol is blocked on many corporate networks. Use the https:// URL for meta-openembedded as shown
   | above.

.. END:tip:0:8:3

Initialize the build environment
--------------------------------

| $ cd..       # back to yocto_rba5d2x
| $ source sources/poky/oe-init-build-env
| This creates the build/ directory and changes into it. The command must be repeated in every new shell session before running bitbake.
| If build/conf/bblayers.conf does not already list the layers cloned above, add them (or use bitbake-layers add-layer) before the first build.

.. START:section:0:9
Building the Images
===================

.. END:section:0:9

.. START:main_content:0:9
Select the target by setting MACHINE in conf/local.conf, then build the matching image.

.. END:main_content:0:9

SD card images
--------------

| $ vi conf/local.conf
| Set the machine and save the file:
| MACHINE ?= "rugged-board-a5d2x-sd1"

| $ bitbake rb-sd-core-image-minimal
| When the build finishes, the images are located in:
| $ cd tmp/deploy/images/rugged-board-a5d2x-sd1/

NOR flash images
----------------

| $ vi conf/local.conf
| Set the machine and save the file:
| MACHINE ?= "rugged-board-a5d2x"

| $ bitbake rb-nor-core-image-minimal
| The images are located in:
| $ cd tmp/deploy/images/rugged-board-a5d2x/

Copy the images to the host
---------------------------

| From the host (not inside the container):
| $ docker cp <container>:/opt/PHYTEC_BSPs/yocto_rba5d2x/build/tmp/deploy/images/rugged-board-a5d2x-sd1 ./images
| If the workspace is mounted from the host (Section 9.2), the images are already available there.

.. START:tip:0:9:3

.. tip::

   | Tip: Speed up later builds by keeping the download and shared-state caches outside the build directory, for example
   | DL_DIR and SSTATE_DIR in conf/local.conf pointing to a mounted volume.

.. END:tip:0:9:3

.. START:section:0:10
Persisting and Sharing Data
===========================

.. END:section:0:10

.. START:main_content:0:10
| Anything written inside a container is lost when the container is removed. A Yocto workspace is large and valuable, so keep
| it on a volume or bind mount.

.. END:main_content:0:10

Docker volumes
--------------

| Volumes are the preferred mechanism for persisting data generated and used by containers.
| $ docker volume create my-vol
| $ docker volume ls
| $ docker volume inspect my-vol
| $ docker volume rm my-vol
| Start a container with the volume mounted at /volume:
| $ docker run -itd --name vol-test --mount source=my-vol,target=/volume ubuntu:20.04

Bind-mounting a host directory (recommended for BSP work)
---------------------------------------------------------

| A bind mount makes a host directory appear inside the container, so sources and build output stay on the host disk and
| survive container removal.

| $ mkdir -p ~/PHYTEC_BSPs
| $ docker run -it --name yocto-dev \
| -v ~/PHYTEC_BSPs:/opt/PHYTEC_BSPs \
| phytec/yocto-build-machine:1.0

.. START:note:0:10:2

.. note::

   | Note: Files created by root inside the container are owned by root on the host. Consider building as a normal, non-root
   | user instead.

.. END:note:0:10:2

Sharing one volume between several containers
---------------------------------------------

| This is useful for testing the same sources against several Ubuntu versions.
| $ docker pull ubuntu:14.04 && docker pull ubuntu:16.04
| $ docker pull ubuntu:18.04 && docker pull ubuntu:20.04
| # first container creates and mounts the volume
| $ docker run -ti --name ubuntu14 -v shared-vol:/volume-shared ubuntu:14.04
| # the others reuse its volumes
| $ docker run -ti --name ubuntu16 --volumes-from ubuntu14 ubuntu:16.04
| $ docker run -ti --name ubuntu18 --volumes-from ubuntu14 ubuntu:18.04
| $ docker run -ti --name ubuntu20 --volumes-from ubuntu14 ubuntu:20.04

| Files stored in /volume-shared are now visible in every container. On the host the data lives in the volume's _data directory:
| by default /var/lib/docker/volumes/shared-vol/_data. On this setup the Docker data root is /home/phytec/DOCKER, so the path
| is /home/phytec/DOCKER/volumes/shared-vol/_data.

.. START:section:0:11
SSH Access to the Container
===========================

.. END:section:0:11

.. START:main_content:0:11
Connecting to a container over SSH is convenient for remote developers and for IDE integration.

.. END:main_content:0:11

Set up the SSH server (inside the container)
--------------------------------------------

| $ apt-get update
| $apt-get install -y openssh-server nano net-tools
| $ passwd
| # set a root password (choose a strong one)

| Edit /etc/ssh/sshd_config and allow root login:
| $ nano /etc/ssh/sshd_config
| # set:
| PermitRootLogin yes

| Start the service and check it:
| $ service ssh start
| $ service --status-all

| Containers normally have no systemd, so use service ssh restart or /etc/init.d/ssh restart (systemctl may not work). The SSH
| service does not start automatically when the container restarts; run service ssh start again, or start it from the container's
| entry command.

.. START:warning:0:11:1

.. warning::

   | Warning: Never write passwords into documentation or share them in plain text. Allowing root password login is
   | acceptable only on a trusted internal network. Prefer key-based authentication (ssh-copy-id) and set PermitRootLogin
   | prohibit-password where possible.

.. END:warning:0:11:1

Find the container IP address
-----------------------------

| # inside the container
| $ ifconfig
| # or: hostname -I
| # from the host
| $ docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container>

Connect from the host
---------------------

| ping 172.17.0.2
| ssh root@172.17.0.2

| Alternatively, publish the SSH port when creating the container and connect through the host address. This avoids the
| routing problems described below:
| $ docker run -it -p 2222:22 --name yocto-dev phytec/yocto-build-machine:1.0
| $ ssh -p 2222 root@<host-ip>

Test results on different hosts
-------------------------------

| The combinations below were tested. Host A and Host B run Ubuntu 20.04 (focal); Host C is a local PHYTEC machine
| running Ubuntu 18.04 (bionic).

Container Connectivity Test Results
-----------------------------------

.. csv-table:: Container Connectivity Test Results
   :header: "Container", "Host A (20.04, 192.168.1.253)", "Host B (20.04)", "Host C (18.04)"
   :widths: 15, 35, 25, 25
   :align: left

   "Ubuntu 14.04", "Ping OK; SSH refused until ``service ssh start``", "Ping and SSH OK", "Ping failed until route added (Fix 3); then OK"
   "Ubuntu 16.04", "Ping OK; SSH refused until ``service ssh start``", "Ping and SSH OK", "Ping and SSH OK"
   "Ubuntu 18.04", "Host identification warning (Fix 2)", "Host identification warning (Fix 2)", "Ping and SSH OK"
   "Ubuntu 20.04", "Ping and SSH OK", "Ping and SSH OK", "Host identification warning (Fix 2)"

Fixes
-----

Fix 1: "ssh: connect to host 172.17.0.x port 22: Connection refused"
--------------------------------------------------------------------

| The SSH service is not running. Inside the container:
| $ service ssh start

Fix 2: "WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!"
---------------------------------------------------------

| Docker reuses IP addresses for new containers, so the stored host key no longer matches. On the host, remove only the stale entry:
| $ ssh-keygen -R 172.17.0.2
| Deleting the whole ~/.ssh/known_hosts file also works but removes the stored keys of every other machine.

Ping to the container does not respond
--------------------------------------

| Add a route on the host to the Docker network through the host's LAN address:
| $ sudo ip route add 172.17.0.0/24 via 192.168.1.253

.. START:section:0:12
Troubleshooting
===============

.. END:section:0:12

.. START:main_content:0:12
Docker and Yocto Troubleshooting
=================================

.. csv-table:: Common Symptoms, Causes, and Solutions
   :header: "Symptom", "Likely cause and solution"
   :widths: 30, 70
   :align: left

   "permission denied ... /var/run/docker.sock", "The user is not in the docker group, or the new group membership has not been applied. See Section 4 and log in again."
   "NO_PUBKEY or key errors during apt update", "The Docker GPG key was not installed correctly. Repeat Section 3, Step 2."
   "BitBake: system needs the en_US.UTF-8 locale", "Locale not generated or exported. Repeat Section 6.3 and run ``source ~/.bashrc``."
   "Build fails with shell syntax errors", "``/bin/sh`` is dash. Repeat Section 6.4."
   "BitBake refuses to run as root", "Some Yocto releases do not allow builds as root. Build as a normal, non-root user."
   "git clone fails with git:// URLs", "Port 9418 is blocked. Use the ``https://`` URL instead."
   "Fetch errors behind a proxy", "Pass the proxy into the container: ``docker run -e http_proxy=... -e https_proxy=...`` and configure Git accordingly."
   "No space left on device", "Check ``docker system df`` and free disk space. Yocto builds need tens of GB. Move the Docker data root or use a bind mount on a larger disk."
   "Container exits immediately", "Its main process ended. Run it with ``-it`` and start a shell, or use ``docker logs <container>`` to see why."
   "docker attach shows nothing", "Press Enter. Check that the container is running with ``docker ps``."

.. END:main_content:0:12

.. START:section:0:13
Container Management
====================

.. END:section:0:13

Renaming a container
--------------------

| docker rename <old-name> <new-name>
| # example: docker rename mystifying_tesla ubuntu16

Starting containers automatically
---------------------------------

| A restart policy of unless-stopped restarts a container after a reboot or Docker restart, unless it was stopped explicitly.
| # new container
| $ docker run -d --restart unless-stopped <image>
| # example: docker run -d --restart unless-stopped ubuntu:22.04
| # existing container
| $ docker update --restart unless-stopped <container-ID|name>
| # all currently running containers
| $ docker update --restart unless-stopped $(docker ps -q)

Cleaning up
-----------

| $ docker container prune    # remove all stopped containers
| $ docker image prune    # remove dangling images
| $ docker system df      # show disk usage by Docker

.. START:warning:0:13:3

.. warning::

   | Warning: Prune commands delete data permanently. Check with docker ps -a first, and never prune while your only copy
   | of a workspace lives inside a stopped container.

.. END:warning:0:13:3

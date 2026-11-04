.. START:section:0:0
**Yocto Host Setup and Prerequisites for PHYTEC BSPs**
======================================================

.. END:section:0:0

.. START:main_content:0:0
**Purpose** 

This guide explains what you need on your computer (the "host") before you can build a PHYTEC Board Support Package
(BSP) with the Yocto Project. Follow the steps in order. Once they are done, you can build the BSP image for your PHYTEC
module or board.

.. END:main_content:0:0

**Customer questions covered** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Which host operating system and version are supported?

Which host packages and tools are required?

How much RAM, CPU and free disk space should be available?

How do I troubleshoot missing host tools, package, locale or permission errors?

**What will you need.** 
~~~~~~~~~~~~~~~~~~~~~~~~

.. START:table:0:0:2

.. csv-table::
   :header: "Item ", "Requirement"

   "Operating system", "64-bit Linux, Ubuntu LTS recommended (check the exact version in your BSP release notes)"
   "CPU ", "Multi-core x86-64 (4 cores minimum, 8 or more recommended)"
   "RAM", "8 GB minimum, 16 GB or more recommended"
   "Free disk space ", "About 100 GB or more (a full build needs a lot of space; SSD strongly recommended)"
   "Internet", "Stable connection (the build downloads many source packages)"
   "User account ", "A normal user with sudo rights. Do not build as root"
   "Filesystem", "A native Linux filesystem such as ext4. Avoid NTFS or Windows-shared folders."

.. END:table:0:0:2

 **Step to follow**
~~~~~~~~~~~~~~~~~~~

**Step 1**  

Update Your System
sudo apt update
sudo apt upgrade -y

**Step 2** 

Install Required Packages
Install the standard Yocto host packages (Ubuntu/Debian):

.. START:code:0:0:5

.. code-block:: python

   sudo apt install -y gawk wget git diffstat unzip texinfo gcc build-essential chrpath socat cpio python3 python3-pip python3-pexpect xzutils debianutils iputils-ping python3-git python3-jinja2 python3-subunit zstd liblz4-tool file locales libacl1 xterm

.. END:code:0:0:5

For the PHYTEC BSP you also need the repo tool and a few helpers:

.. START:code:0:0:7

.. code-block:: python

   sudo apt install -y repo curl bmap-tools

.. END:code:0:0:7

The exact package list can differ between BSP releases. Always compare with the Quickstart / BSP Manual for your
release.

**Step 3**  

Set the Locale

Yocto needs a UTF-8 locale:

.. START:code:0:0:11

.. code-block:: python

   sudo locale-gen en_US.UTF-8
   sudo update-locale LANG=en_US.UTF-8

.. END:code:0:0:11

Log out and log in again (or reboot) so the change takes effect.

**Step 4** 

Configure Git

The repo tool and Yocto need your Git identity:


.. START:code:0:0:14

.. code-block:: python

   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"

.. END:code:0:0:14

If you are behind a company proxy, also set the proxy for Git and your shell (http_proxy, https_proxy).

**Step 5** 

Verify essential host tools

.. START:code:0:0:17

.. code-block:: python

   lsb_release -a
   uname -m
   git –version
   python3 –version
   gcc –version
   make –version
   tar --version
   Page 2
   df -h ~
   free -h
   nproc

.. END:code:0:0:17

Confirm that you have enough free space, RAM and CPU cores as listed in section 2.

**Step 6** 

Create a Working Directory

.. START:code:0:0:20

.. code-block:: python

   mkdir -p ~/yocto/phytec
   cd ~/yocto/phytec

.. END:code:0:0:20

Use a path without spaces or special characters.

**Step 7** 

Get the PHYTEC BSP Sources

PHYTEC delivers its BSPs through a phylinux script manifest. Here is the BSP setup example for BSP-Yocto-NXP-i.MX8MP
Create a fresh project folder, get phyLinux, and make the script executable:

.. START:code:0:0:23

.. code-block:: python

   host:~ mkdir ~/yocto
   host:~ cd yocto/
   host:~ /yocto$ wget https://download.phytec.de/Software/Linux/Yocto/Tools/phyLinux
   host:~ /yocto$ chmod +x phyLinux
   host:~ /yocto$ ./phyLinux init

.. END:code:0:0:23

This downloads the Yocto layers (Poky, meta-openembedded, meta-phytec, and the vendor layers).

**Step 8** 

Set Up the Build Environment


source sources/poky/oe-init-build-env

This creates the build folder and prepares your shell. You must run this command in every new terminal before building.

**Step 9** 

Start the Build

Use the image name from your BSP Quickstart Guide, for example

.. START:code:0:0:28

.. code-block:: python

   vim conf/local.conf
   # Uncomment to accept NXP EULA
   # EULA can be found under ../sources/meta-freescale/EULA
   ACCEPT_FSL_EULA= “1”
   run the command in build directory
   bitbake phytec-qt6demo-image

.. END:code:0:0:28

The first build can take several hours. Later builds are much faster.

**Quick Checklist** 
~~~~~~~~~~~~~~~~~~~~

.. START:list:0:0:31

.. LIST_META: {"type": "bullet", "head": "", "items": ["64-bit Ubuntu LTS (or supported Linux) installed", "At least 100 GB free disk, 8 GB RAM or more", "Packages installed", "UTF-8 locale set", "Git name and email configured", "Normal user (not root)", "Working directory without spaces", "Internet / proxy working", "BSP sources fetched with repo"]}

- 64-bit Ubuntu LTS (or supported Linux) installed
- At least 100 GB free disk, 8 GB RAM or more
- Packages installed
- UTF-8 locale set
- Git name and email configured
- Normal user (not root)
- Working directory without spaces
- Internet / proxy working
- BSP sources fetched with repo

.. END:list:0:0:31

**Common Problems and Fixes** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. START:table:0:0:34

.. csv-table::
   :header: "Problem", "Likely cause ", "Fix"

   """Do not use Bitbake as root"" ", "Running as root", "Log in as a normal user"
   """Your system needs to support the en_US.UTF-8 locale""", "Locale missing ", "Repeat Step 3"
   "Missing package or command error ", "Host package not installed ", "Install the missing package from Step 2"
   "Download / fetch failures", " Network or proxy issue", "Check connection and proxy settings, then run the build again"
   "Build stops, ""no space left""", "Disk full ", "Free space or use a larger disk"
   "Very slow or killed build", "Not enough RAM ", "Add RAM or swap, or reduce parallel jobs"

.. END:table:0:0:34

**Notes and Support** 
~~~~~~~~~~~~~~~~~~~~~~

Supported host distributions and package lists depend on the Yocto release inside your BSP. Always check your BSP's
release notes and Quickstart Guide.

For PHYTEC-specific questions, contact PHYTEC support and provide your module name, BSP release, and the error
log

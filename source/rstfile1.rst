.. START:section:0:0
Overview
========

.. END:section:0:0

.. START:list:0:0:0

.. LIST_META: {"type": "bullet", "head": "Questions covered", "items": ["Why is my application missing from the target image even though the recipe builds?", "Why does an executable exist but report \"No such file or directory\" or fail to start?", "How do I diagnose missing shared libraries, incorrect architecture or permission errors?", "Why does a systemd service fail or behave differently from manual execution?", "How do I verify package contents, runtime dependencies and root filesystem configuration?"]}

.. container:: spx-list-head

    **Questions covered**

- Why is my application missing from the target image even though the recipe builds?
- Why does an executable exist but report "No such file or directory" or fail to start?
- How do I diagnose missing shared libraries, incorrect architecture or permission errors?
- Why does a systemd service fail or behave differently from manual execution?
- How do I verify package contents, runtime dependencies and root filesystem configuration?

.. END:list:0:0:0

.. START:list:0:0:1

.. LIST_META: {"type": "bullet", "head": "Before you start", "items": ["Record the PHYTEC SoM/carrier revision, BSP release, machine, image recipe, application recipe and target kernel/userspace versions.", "Keep the complete BitBake task log and the exact target-side error. Determine whether the application is missing, cannot execute, starts and exits, or fails only as a service.", "Use the correct target executable and SDK for the board architecture. Do not copy host-built binaries into the image unless they are built for the target ABI."]}

.. container:: spx-list-head

    **Before you start**

- Record the PHYTEC SoM/carrier revision, BSP release, machine, image recipe, application recipe and target kernel/userspace versions.
- Keep the complete BitBake task log and the exact target-side error. Determine whether the application is missing, cannot execute, starts and exits, or fails only as a service.
- Use the correct target executable and SDK for the board architecture. Do not copy host-built binaries into the image unless they are built for the target ABI.

.. END:list:0:0:1

.. START:section:0:1
Check whether the application is installed
==========================================

.. END:section:0:1

.. START:code:0:1:0

.. code-block:: console

   # On the target
   $ command -v <application>
   $ ls -l <path-to-application>
   $ file <path-to-application>
   # Check storage and mount options if files cannot be written
   $ df -h
   $ mount | grep -E ' / | /usr | /var '
   # In the Yocto build environment: inspect image/package configuration
   $ bitbake -e <image-name> | grep -E '^(IMAGE_INSTALL|IMAGE_FEATURES|PACKAGE_INSTALL)=

.. END:code:0:1:0

.. START:list:0:1:1

.. LIST_META: {"type": "auto", "head": "", "items": ["Confirm that the correct image target was built and flashed. Check the image manifest in the deploy directory for the", "expected package.", "Check the package name, not only the recipe name. A recipe can generate multiple output packages, and the executable", "may be assigned to a package other than ${PN}.", "Use package data from the initialized build environment to find which package owns a file and which recipe provides a", "package."]}

1. Confirm that the correct image target was built and flashed. Check the image manifest in the deploy directory for the
2. expected package.
3. Check the package name, not only the recipe name. A recipe can generate multiple output packages, and the executable
4. may be assigned to a package other than ${PN}.
5. Use package data from the initialized build environment to find which package owns a file and which recipe provides a
6. package.

.. END:list:0:1:1

.. START:code:0:1:2

.. code-block:: console

   # Run in the initialized build environment, with pkgdata available
   $ oe-pkgdata-util find-path /usr/bin/<application>
   $ oe-pkgdata-util lookup-recipe <package-name>

.. END:code:0:1:2

.. START:note:0:1:3

.. note::

   For a quick image test, a package can be appended to IMAGE_INSTALL in local.conf. For a maintained customer product, prefer a custom image recipe or customer layer so the change is version-controlled.

.. END:note:0:1:3

.. START:code:0:1:4

.. code-block:: bash

   # Example only: replace with the actual output package name
   IMAGE_INSTALL:append = " <package-name>"

.. END:code:0:1:4

.. START:section:0:2
Diagnose executable and shared-library errors
=============================================

.. END:section:0:2

.. START:code:0:2:0

.. code-block:: console

   # On target (use the actual application path)
   $ file /usr/bin/<application>
   $ readelf -h /usr/bin/<application>
   $ readelf -l /usr/bin/<application> | grep -i interpreter
   $ ldd /usr/bin/<application>

.. END:code:0:2:0

.. START:list:0:2:1

.. LIST_META: {"type": "bullet", "head": "", "items": ["Check the ELF architecture and ABI against the target (for example, 32-bit versus 64-bit and the expected CPU architecture).", "If the file exists but execution says \"No such file or directory\", inspect the ELF interpreter path shown by readelf; the dynamic loader may be missing or incompatible.", "If a library is missing, identify the provider package in pkgdata and add the required runtime package dependency to the recipe. Do not copy arbitrary host libraries onto the target.", "Use ldd only on a trusted executable and, preferably, on the target or in a matching target environment. It is not a substitute for checking the binary ABI and recipe dependencies."]}

- Check the ELF architecture and ABI against the target (for example, 32-bit versus 64-bit and the expected CPU architecture).
- If the file exists but execution says "No such file or directory", inspect the ELF interpreter path shown by readelf; the dynamic loader may be missing or incompatible.
- If a library is missing, identify the provider package in pkgdata and add the required runtime package dependency to the recipe. Do not copy arbitrary host libraries onto the target.
- Use ldd only on a trusted executable and, preferably, on the target or in a matching target environment. It is not a substitute for checking the binary ABI and recipe dependencies.

.. END:list:0:2:1

.. START:section:0:3
Check permissions, paths and device access
==========================================

.. END:section:0:3

.. START:code:0:3:0

.. code-block:: console

   # Inspect owner, mode and parent directories
   $ ls -l /usr/bin/<application>
   $ namei -l /path/to/config-or-data
   $ id
   # Check a device node and its permissions
   $ ls -l /dev/<device>
   # Look for filesystem space / read-only issues
   $ df -h
   $ df -i
   $ mount | grep ' on / '

.. END:code:0:3:0

.. START:list:0:3:1

.. LIST_META: {"type": "bullet", "head": "", "items": ["Confirm the service/user has permission to execute the binary and read configuration/data files.", "For hardware access, check device-node ownership, group membership, udev rules and whether a kernel driver has claimed the device.", "Do not solve permission problems by applying chmod 777. Grant only the required owner/group permissions.", "Check whether the root filesystem is read-only. Store mutable application state in the location defined by the product design (for example, a designated data partition or /var)."]}

- Confirm the service/user has permission to execute the binary and read configuration/data files.
- For hardware access, check device-node ownership, group membership, udev rules and whether a kernel driver has claimed the device.
- Do not solve permission problems by applying chmod 777. Grant only the required owner/group permissions.
- Check whether the root filesystem is read-only. Store mutable application state in the location defined by the product design (for example, a designated data partition or /var).

.. END:list:0:3:1

.. START:section:0:4
Troubleshoot a systemd service
==============================

.. END:section:0:4

.. START:main_content:0:4
| # On target
| $ systemctl status <service-name> --no-pager
| $ journalctl -u <service-name> -b --no-pager
| $ journalctl -b -p err --no-pager
| $ systemctl cat <service-name>

.. END:main_content:0:4

.. START:list:0:4:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Read the first failure message and the service exit status. Confirm the ExecStart path, user/group, working directory and environment.", "Run the application manually using the same user and required environment, where safe, to determine whether the problem is application-specific or service-specific.", "Check recipe packaging: the service unit must be installed into the correct package, the systemd integration must be enabled for that recipe, and the unit must be enabled/started as intended by the BSP.", "After changing the recipe or unit file, rebuild and install the updated image/package and verify the service after a clean boot."]}

1. Read the first failure message and the service exit status. Confirm the ExecStart path, user/group, working directory and environment.
2. Run the application manually using the same user and required environment, where safe, to determine whether the problem is application-specific or service-specific.
3. Check recipe packaging: the service unit must be installed into the correct package, the systemd integration must be enabled for that recipe, and the unit must be enabled/started as intended by the BSP.
4. After changing the recipe or unit file, rebuild and install the updated image/package and verify the service after a clean boot.

.. END:list:0:4:0

.. START:section:0:5
Common symptoms and corrective actions
======================================

.. END:section:0:5

.. START:table:0:5:0

.. csv-table:: Table. Common symptoms and corrective actions
   :header: "Symptom", "What to check / action"
   :widths: 30, 70
   :align: center

   "Application not found", "Check command path, package manifest, IMAGE_INSTALL and whether the executable was included in the correct output package."
   "Exists but will not execute", "Check executable bit, ELF machine type, interpreter/loader path, ABI and target architecture."
   "Shared library not found", "Use ldd/readelf, identify the library provider with pkgdata and add the correct runtime dependency."
   "Permission denied", "Check file mode, parent-directory access, service user/group, device-node permissions and mount options."
   "Service fails at boot", "Inspect systemctl status and journalctl; check unit path, ExecStart, dependencies, environment and ordering."
   "Works manually but not as service", "Compare service user, PATH, working directory, environment, writable paths and startup dependencies."

.. END:table:0:5:0

.. START:section:0:6
Official References
===================

.. END:section:0:6

.. START:main_content:0:6
PHYTEC phyCORE-AM62x BSP Development Guide: `PHYTEC Documentation <https://docs.phytec.com/projects/yocto-phycore-am62x/en/latest/>`_

Yocto Project 5.2.4 Documentation: `Yocto Project Documentation <https://docs.yoctoproject.org/5.2.4/>`_

Yocto Package Information / oe-pkgdata-util Reference: `Yocto Project Package Management Documentation <https://docs.yoctoproject.org/5.2.4/dev-manual/packages.html>`_

systemd systemctl Manual: `systemctl Manual <https://www.freedesktop.org/software/systemd/man/latest/systemctl.html>`_

systemd journalctl Manual: `journalctl Manual <https://www.freedesktop.org/software/systemd/man/latest/journalctl.html>`_

.. END:main_content:0:6

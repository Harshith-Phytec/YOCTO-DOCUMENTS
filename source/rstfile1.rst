.. START:section:0:0
Part A - Build and debug a userspace application
================================================

.. END:section:0:0

1. Select a development method
------------------------------

.. START:list:0:0:1

.. LIST_META: {"type": "bullet", "head": "", "items": ["For reproducible production integration, add a recipe in a custom layer.", "For host-side iterative compilation, use an SDK generated for the intended image and architecture.", "For source changes to an existing recipe, consider devtool."]}

- For reproducible production integration, add a recipe in a custom layer.
- For host-side iterative compilation, use an SDK generated for the intended image and architecture.
- For source changes to an existing recipe, consider devtool.

.. END:list:0:0:1

Recipe workflow
---------------

.. START:list:0:0:3

.. LIST_META: {"type": "bullet", "head": "", "items": ["Create a recipe with the correct source URI, version, license information and build dependencies.", "Use the appropriate build class, such as cmake or meson, if the project uses that build system. For a simple Make-based project, ensure the recipe uses the cross-compile variables provided by Yocto.", "Install binaries, libraries, configuration files and systemd units into the correct ${D} paths using do_install or the selected build class.", "Build the recipe and inspect task logs. Add the output package to the image or package group, then rebuild the image target."]}

- Create a recipe with the correct source URI, version, license information and build dependencies.
- Use the appropriate build class, such as cmake or meson, if the project uses that build system. For a simple Make-based project, ensure the recipe uses the cross-compile variables provided by Yocto.
- Install binaries, libraries, configuration files and systemd units into the correct ${D} paths using do_install or the selected build class.
- Build the recipe and inspect task logs. Add the output package to the image or package group, then rebuild the image target.

.. END:list:0:0:3

.. START:code:0:0:4

.. code-block:: console

   $ bitbake <application-recipe>
   $ bitbake <image-target>

.. END:code:0:0:4

3. Verify on target
-------------------

.. START:code:0:0:6

.. code-block:: console

   $ file <application>
   $ readelf -h <application>
   $ ldd <application> # run on the target for a dynamically linked target binary
   ./<application>

.. END:code:0:0:6

If the application runs as a systemd service, also inspect systemctl status <service> and journalctl -u <service> -b. ldd is not a substitute for checking the target sysroot/loader when cross-inspecting a binary from the host.

.. START:section:0:1
Part B - Build an out-of-tree kernel module
===========================================

.. END:section:0:1

4. Create a module recipe
-------------------------

Follow the Yocto kernel development manual and use the module class when the external source uses the standard kernel kbuild interface. The recipe must identify the source, version and licensing accurately.

.. START:code:0:1:1

.. code-block:: bash

   # Illustrative recipe skeleton only: adapt source and licence metadata
   SUMMARY = "Example out-of-tree kernel module"
   LICENSE = "CLOSED"
   SRC_URI = "file://Makefile file://example.c"
   S = "${WORKDIR}"
   inherit module
   # Example Makefile for the kernel kbuild interface:
   # obj-m := example.o

.. END:code:0:1:1

| The CLOSED license setting is only a placeholder for proprietary code. For redistributable code, set the correct LICENSE
| and any required LIC_FILES_CHKSUM. Some modules need additional build dependencies or source-fetch details; use the recipe template supplied by the Yocto release.

5. Build, package and install
-----------------------------

.. START:code:0:1:4

.. code-block:: console

   $ bitbake <module-recipe>
   # Inspect produced package names using the tools available in this BSP
   # Add the actual generated kernel-module package to your image/package group

.. END:code:0:1:4

.. START:section:0:2
Verify module compatibility on target
=====================================

.. END:section:0:2

.. START:code:0:2:0

.. code-block:: console

   $ uname -r
   $ modinfo <module-name>
   $ lsmod
   $ dmesg | tail -100
   # If appropriate for the driver and target policy:
   $ modprobe <module-name>

.. END:code:0:2:0

Check that the module was built against the kernel and configuration that ship in the image. Use modinfo to inspect vermagic and dependencies. Do not force loading a module with a mismatched kernel ABI as a workaround.

.. START:section:0:3
Common problems and checks
==========================

.. END:section:0:3

.. START:table:0:3:0

.. csv-table:: Table 1. Common problems and checks
   :header: "Symptom", "What to check"
   :widths: 30, 70
   :align: center

   "Application: No such file or directory", "Check path, executable bit, interpreter/loader path and target architecture; the file may exist but require a missing loader."
   "Application: shared library missing", "Ensure the correct runtime package is installed and recipe RDEPENDS/package splitting is correct."
   "Module: invalid module format", "Compare uname -r with the built kernel version and inspect modinfo/vermagic; rebuild for the exact kernel."
   "Module: unknown symbol", "Check kernel configuration, exported symbols, module dependency order and whether the matching kernel image is running."
   "Module built but not in image", "Find the actual generated package name and explicitly add it to the image or package group."
   "Module probe fails", "Inspect dmesg, device-tree node/status, compatible string, bus/pinmux/resources and required firmware."

.. END:table:0:3:0

.. START:list:0:3:1

.. LIST_META: {"type": "bullet", "head": "Verification checklist", "items": ["Build logs show successful package creation.", "The intended application/module package is present in the image manifest.", "The running target uses the expected kernel version.", "Application output or module loading/probe messages confirm expected behavior."]}

.. container:: spx-list-head

    **Verification checklist**

- Build logs show successful package creation.
- The intended application/module package is present in the image manifest.
- The running target uses the expected kernel version.
- Application output or module loading/probe messages confirm expected behavior.

.. END:list:0:3:1

.. START:section:0:4
Official references
===================

.. END:section:0:4

.. START:main_content:0:4
Yocto Project – Kernel Development Common Tasks and Out-of-Tree Modules: `Yocto Project Kernel Development Manual <https://docs.yoctoproject.org/5.2.4/kernel-dev/common.html>`_

Yocto Project – Module Class Reference: `Yocto Project Module Class Reference <https://docs.yoctoproject.org/5.2.4/ref-manual/classes.html#module>`_

PHYTEC – Application Development / SDK Overview: `PHYTEC Documentation <https://docs.phytec.com/>`_

PHYTEC – Modify the BSP: `Modifying the PHYTEC BSP <https://docs.phytec.com/projects/yocto-phycore-am62x/en/latest/developingwithyocto/modifyBSP.html>`_

.. END:main_content:0:4

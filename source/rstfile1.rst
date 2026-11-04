.. START:section:0:0
Questions covered
=================

.. END:section:0:0

.. START:list:0:0:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["How do I identify the kernel recipe used by my PHYTEC BSP?", "How do I enable a kernel option and keep the change after a clean build?", "How do I add a source patch through my own meta-layer?", "Why does a patch fail to apply, or why is my configuration not present in the final kernel?"]}

- How do I identify the kernel recipe used by my PHYTEC BSP?
- How do I enable a kernel option and keep the change after a clean build?
- How do I add a source patch through my own meta-layer?
- Why does a patch fail to apply, or why is my configuration not present in the final kernel?

.. END:list:0:0:0

**Before you start**

.. START:list:0:0:2

.. LIST_META: {"type": "bullet", "head": "", "items": ["Record the exact SOM, carrier-board revision, BSP release/tag, machine and kernel version.", "Confirm the unmodified BSP builds successfully and save a known-good image and source revision.", "Use a customer-owned meta-layer for permanent changes. Do not edit files under tmp/work as the final solution; those files may be regenerated.", "Use the kernel recipe and branch documented for the exact BSP. Examples below are templates, not universal PHYTEC filenames."]}

- Record the exact SOM, carrier-board revision, BSP release/tag, machine and kernel version.
- Confirm the unmodified BSP builds successfully and save a known-good image and source revision.
- Use a customer-owned meta-layer for permanent changes. Do not edit files under tmp/work as the final solution; those files may be regenerated.
- Use the kernel recipe and branch documented for the exact BSP. Examples below are templates, not universal PHYTEC filenames.

.. END:list:0:0:2

.. START:section:0:1
Identify the active kernel recipe
=================================

.. END:section:0:1

.. START:code:0:1:0

.. code-block:: console

   # Run in the initialized PHYTEC build environment
   bitbake-layers show-recipes | grep -iE 'linux|kernel'
   bitbake-layers show-appends
   # Replace <kernel-recipe> with the recipe shown above
   bitbake -e <kernel-recipe> | grep -E '^(PN|PV|SRC_URI|SRCREV|WORKDIR|S|B)=

.. END:code:0:1:0

Recipe names vary. PHYTEC BSPs may use recipes such as linux-phytec, linux-phytec-ti, linux-imx or another vendor-specific name. Use the exact name reported by your build.

.. START:section:0:2
Enable a kernel configuration option
====================================

.. END:section:0:2

.. START:main_content:0:2
**1. Test the change: run menuconfig if the active kernel recipe supports it.**

.. END:main_content:0:2

.. START:code:0:2:0

.. code-block:: console

   bitbake <kernel-recipe> -c menuconfig

.. END:code:0:2:0

**2. Save the configuration: select the required option, save and exit. This is a test step; edits in the build work directory are not a permanent customization.**

**3. Create a small configuration fragment: where supported by the kernel recipe, generate the differences with:**

.. START:code:0:2:2

.. code-block:: console

   bitbake <kernel-recipe> -c diffconfig

.. END:code:0:2:2

Inspect the generated fragment and retain only the intended CONFIG_ settings. Check the actual final .config because Kconfig dependencies can prevent a requested option from being enabled.

.. START:section:0:3
Keep configuration changes in your own layer
============================================

.. END:section:0:3

.. START:main_content:0:3
A common Yocto pattern is to extend the existing kernel recipe with a .bbappend and place the fragment beside it. Confirm the layout supported by your PHYTEC release before applying this example.

.. END:main_content:0:3

.. START:code:0:3:0

.. code-block:: bash

   meta-custom/
   └── recipes-kernel/
       └── linux/
           ├── <kernel-recipe>_%.bbappend
           └── <kernel-recipe>/
               └── my-kernel.cfg

.. END:code:0:3:0

**Example .bbappend for releases using modern override syntax**

.. START:code:0:3:2

.. code-block:: bash

   FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"
   SRC_URI += "file://my-kernel.cfg"

.. END:code:0:3:2

**Example configuration fragment**

.. START:code:0:3:4

.. code-block:: bash

   CONFIG_I2C_CHARDEV=y
   # CONFIG_SOME_OPTION is not set

.. END:code:0:3:4

The options above are examples only. Use real Kconfig symbols supported by your kernel. Some PHYTEC kernel recipes use other mechanisms (for example SCC/features or BSP-specific variables) to apply configuration fragments.

.. START:section:0:4
Create and integrate a source patch
===================================

.. END:section:0:4

Step 1: Use the correct kernel source
-------------------------------------

Make changes in a separate checkout of the exact PHYTEC kernel branch or in a supported devtool workspace. Avoid making the only copy of a change under tmp/work.

Step 2: Review the change before exporting it
---------------------------------------------

Run the following commands from the kernel source repository:

.. START:code:0:4:2

.. code-block:: console

   git status
   git diff --check
   git diff

.. END:code:0:4:2

Step 3: Create a patch
----------------------

Commit the intended change in the working repository, then export it.

.. START:code:0:4:4

.. code-block:: console

   git add <changed-files>
   git commit -m "kernel: describe the change"
   git format-patch -1 -o <path-to-custom-layer-patch-dir>

.. END:code:0:4:4

Step 4: Add the patch to the custom layer
-----------------------------------------

Keep the patch filename and .bbappend entry in sync. For a recipe named <kernel-recipe>, a common pattern is:

.. START:code:0:4:6

.. code-block:: bash

   # <kernel-recipe>_%.bbappend
   FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"
   SRC_URI:append = " file://0001-example-kernel-change.patch"

.. END:code:0:4:6

Syntax warning: The example uses colon override syntax. Older Yocto releases may require underscore syntax (for example, SRC_URI_append). Follow the syntax supported by your BSP branch; do not mix forms blindly.

.. START:section:0:5
Build the kernel and image
==========================

.. END:section:0:5

.. START:code:0:5:0

.. code-block:: console

   #Check that the append is discovered
   bitbake-layers show-appends
   # Build the kernel recipe
   bitbake <kernel-recipe>
   # Build the target image so it contains the updated kernel/artifacts
   bitbake <image-name>

.. END:code:0:5:0

Use the image target and deployment procedure specified by the matching PHYTEC BSP guide. Rebuild the complete image when needed so the updated kernel, modules and related artifacts remain consistent.

.. START:section:0:6
Verify the change
=================

.. END:section:0:6

.. START:list:0:6:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Confirm the BitBake command completed without task failures.", "For a patch issue, inspect the recipe's log.do_patch; for configuration or compilation errors, inspect log.do_configure or log.do_compile. The exact file paths are printed in the error output.", "To inspect the active recipe paths, run bitbake -e <kernel-recipe> | grep -E '^(WORKDIR|S|B)='. The build directory layout varies by recipe and release.", "On the target, verify the running kernel with uname -a or uname -r. If kernel config export is enabled, inspect /proc/config.gz; otherwise inspect the kernel config artifact supplied by that BSP.", "Confirm the changed driver or feature through relevant dmesg output and a functional test on the target hardware."]}

- Confirm the BitBake command completed without task failures.
- For a patch issue, inspect the recipe's log.do_patch; for configuration or compilation errors, inspect log.do_configure or log.do_compile. The exact file paths are printed in the error output.
- To inspect the active recipe paths, run bitbake -e <kernel-recipe> | grep -E '^(WORKDIR|S|B)='. The build directory layout varies by recipe and release.
- On the target, verify the running kernel with uname -a or uname -r. If kernel config export is enabled, inspect /proc/config.gz; otherwise inspect the kernel config artifact supplied by that BSP.
- Confirm the changed driver or feature through relevant dmesg output and a functional test on the target hardware.

.. END:list:0:6:0

Target-side verification commands
---------------------------------

.. START:code:0:6:2

.. code-block:: console

   uname -a
   dmesg | grep -iE 'kernel|driver|firmware|error' | tail -80
   
   # Available only if the kernel enables IKCONFIG_PROC:
   zcat /proc/config.gz | grep 'CONFIG_<OPTION>'

.. END:code:0:6:2

.. START:section:0:7
Common problems and actions
===========================

.. END:section:0:7

.. START:table:0:7:0

.. csv-table:: Table 1. Common kernel customization problems and actions
   :header: "Symptom", "What to check / action"
   :widths: 35, 65
   :align: center

   "Patch does not apply", "Check the patch was made against the correct PHYTEC kernel branch/revision. Read log.do_patch; refresh the patch context rather than bypassing the failure."
   ".bbappend is ignored", "Check exact recipe name and append pattern, confirm the layer is enabled, and verify that bitbake-layers show-appends lists the append."
   "Config option missing from final .config", "Check symbol spelling, Kconfig dependencies, fragment discovery and recipe-specific config mechanism. Review the final generated .config and config validation warnings."
   "Kernel recipe builds but target runs old kernel", "Confirm the new image/artifact was deployed to the intended boot medium/partition and that bootloader selection points to it. Check uname -r after reboot."
   "Compilation fails after patch", "Read the first meaningful error in log.do_compile. Check API changes, kernel version mismatch, missing dependencies and whether the patch matches the source branch."

.. END:table:0:7:0

.. START:section:0:8
Official references
===================

.. END:section:0:8

.. START:main_content:0:8
PHYTEC – Modify the BSP (phyCORE-AM62Ax example): `PHYTEC BSP Modification Guide <https://docs.phytec.com/projects/yocto-phycore-am62ax/en/latest/developingwithyocto/modifyBSP.html>`_

PHYTEC – Create a Custom Meta-Layer (phyCORE-AM62x PD25.1.0 example): `PHYTEC Documentation <https://docs.phytec.com/>`_

Yocto Project – Linux Kernel Development Manual: `Linux Kernel Development Manual <https://docs.yoctoproject.org/kernel-dev/>`_

Yocto Project – Kernel Configuration Fragments and menuconfig: `Kernel Configuration Documentation <https://docs.yoctoproject.org/kernel-dev/common.html#configuring-the-kernel>`_

.. END:main_content:0:8

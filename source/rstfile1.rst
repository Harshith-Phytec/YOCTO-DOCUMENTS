Adding a New Machine Configuration in Yocto
===========================================

Purpose and scope
-----------------

Create a machine configuration for a new board variant in a customer layer while reusing the closest supported PHYTEC machine metadata where possible.

Customer questions covered
---------------------------

- Where should a new ``MACHINE`` configuration live?
- Which hardware, kernel, bootloader and device-tree variables must be reviewed?
- How can the selected configuration be verified before building an image?

Before you start
----------------

- A checked-out PHYTEC BSP and a working build directory.
- The exact board/SOM, carrier revision, boot medium and BSP release identified.
- A custom layer with a valid ``conf/layer.conf`` and compatibility declaration.

.. warning::

   **Important:** Examples are release-dependent starting points. Replace placeholders and validate syntax, package names, paths and supported features against the selected PHYTEC BSP.

Step-by-step procedure
----------------------

Identify the closest supported machine
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Inspect the BSP's existing ``conf/machine`` files and product documentation. Prefer a supported PHYTEC machine as the starting point. Do not copy a machine file from a different SoC family or release without reviewing its includes and overrides.

.. code-block:: console

   find ../sources -path '*/conf/machine/*.conf' -type f
   bitbake-layers show-layers
   bitbake-layers show-machines

Create the machine configuration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Place the new file in the customer layer. The following is a structural example only. Use the exact kernel provider, bootloader, device-tree names, tune and include files defined by the BSP.

.. code-block:: console

   # meta-customer/conf/machine/customer-board.conf
   require conf/machine/<closest-supported-machine>.conf

   MACHINEOVERRIDES =. "customer-board:"
   # Set only when the BSP requires a different value:
   # KERNEL_DEVICETREE = "<vendor>/<board>.dtb"
   # UBOOT_CONFIG = "<configuration>"
   # SERIAL_CONSOLES = "115200;ttyS0"

   MACHINE_FEATURES:append = " <feature-if-supported>"

Review machine-specific metadata
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Check ``MACHINEOVERRIDES``, machine include files, kernel provider, U-Boot configuration, device-tree targets, boot media and image types. Keep product policy out of the machine file unless it genuinely describes hardware or board capability.

Register and select the machine
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ensure the layer is enabled in ``bblayers.conf``, then select the exact machine in ``local.conf`` or the build setup. Do not edit vendor metadata for a customer-specific variant.

.. code-block:: console

   # conf/local.conf
   MACHINE = "customer-board"

   bitbake-layers show-layers
   bitbake -e <image-target> | grep -E '^(MACHINE|MACHINEOVERRIDES|KERNEL_DEVICETREE|UBOOT_CONFIG)='

Validate incrementally
~~~~~~~~~~~~~~~~~~~~~~

First parse the configuration, then build the kernel/bootloader or image target required by the BSP. Inspect the deploy directory and confirm that the expected DTB and boot artifacts are generated.

.. code-block:: console

   bitbake virtual/kernel
   bitbake <image-target>
   bitbake -e <image-target> | grep '^DEPLOY_DIR_IMAGE='

Expected result / verification
------------------------------

- BitBake resolves ``MACHINE`` to the intended name and reports no missing include or override errors.
- The expected kernel, bootloader and device-tree artifacts are generated for the selected machine.
- The image boots on the exact board revision and boot medium documented by PHYTEC.

Common symptoms and corrective actions
--------------------------------------

.. csv-table::
   :header: "Symptom", "What to check / corrective action"

   "Unknown machine", "Check spelling, conf/machine filename, layer inclusion and BBFILES pattern."
   "Missing include file", "Use the include path from the same BSP release; avoid mixing release branches."
   "Wrong DTB or bootloader", "Inspect KERNEL_DEVICETREE, UBOOT_CONFIG and bootloader environment for the selected machine."
   "Configuration parses but board does not boot", "Compare boot media, DDR, pinmux, PMIC and carrier revision against the supported reference machine."

BSP and product cautions
------------------------

A machine configuration is hardware-specific. Do not treat a successful parse or build as proof of board support. Validate the complete boot chain and hardware revision.

When to contact PHYTEC support
------------------------------

Provide the following information:

- Exact board/SOM and carrier-board revision
- BSP release/tag and repository revisions
- Host/container OS
- ``MACHINE`` and ``DISTRO`` values
- Complete command and relevant task log or serial-console output
- Steps already attempted
- Whether the issue reproduces on an unmodified PHYTEC reference image

Redact credentials, tokens and private keys.

AM62x implementation example
----------------------------

AM62x worked example: machine configuration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Board baseline**

- Target BSP: BSP-Yocto-Ampliphy-AM62x-PD23.2.1
- Board: PHYTEC phyBOARD-Lyra AM62x (kit KPB-07124-002.A0)
- ``MACHINE``: ``phyboard-lyra-am62xx-3``
- ``DISTRO``: ``ampliphy-xwayland``
- Image: ``phytec-qt5demo-image``
- Yocto: Kirkstone 4.0.16
- Linux: 6.1.69
- U-Boot: 2023.04

**Inspect the supported machine before creating a variant**

.. code-block:: console

   cd ~/BSP-Yocto-Ampliphy-AM62x-PD23.2.1
   find sources -path "*/conf/machine/phyboard-lyra-am62xx-3.conf" -o -path "*/conf/machine/*lyra*"
   grep -R "phyboard-lyra-am62xx-3" sources/*/conf/machine 2>/dev/null

**Recommended approach**

For the standard KPB-07124-002.A0 kit, keep ``MACHINE=phyboard-lyra-am62xx-3``. Create a new machine only for a genuinely different hardware design, such as a custom carrier board. Start by copying the closest Lyra machine file into your own layer, then review every include, kernel provider, U-Boot configuration, DTB, boot-media setting and tune against PD23.2.1.

**Select and validate**

.. code-block:: console

   # Add the custom layer to conf/bblayers.conf
   # Set MACHINE in conf/local.conf
   bitbake -p
   bitbake-layers show-layers
   bitbake -e | grep -E "^(MACHINE|DISTRO)="

.. START:section:0:0

Purpose and customer questions
==============================

.. END:section:0:0

.. START:main_content:0:0

Use this guide to inspect U-Boot environment settings, test kernel command-line
changes, and make persistent changes through the Yocto BSP. It covers questions
such as: Which U-Boot recipe is used? Where do bootargs come from? How can I
test a change before saving it? How do I make a reproducible change in my custom
layer?

.. important::

   U-Boot commands, environment variables, boot media, and persistent-environment
   storage differ across PHYTEC boards and BSP releases. Use the matching board
   manual. Do not save unknown environment changes to a production device.

Identify the active bootloader recipe
-------------------------------------

#. Initialize the build environment using the procedure for the exact PHYTEC BSP
   release.
#. Inspect the provider used for the bootloader and its metadata. Do not assume
   the recipe is named ``u-boot`` or ``u-boot-imx``.
#. Keep the BSP release, ``MACHINE``, ``DISTRO``, and image target recorded for
   reproducibility.

.. code-block:: console

   bitbake -e virtual/bootloader | grep -E '^(PN|PV|WORKDIR|SRC_URI|SRCREV)='
   bitbake-layers show-appends

If the virtual target cannot be resolved in your release, use the bootloader
recipe named by the PHYTEC BSP documentation and query that recipe directly.

Inspect bootargs at the target
------------------------------

#. Connect the documented serial console and interrupt autoboot when prompted.
#. Use ``printenv`` to inspect the current environment and the variables that
   build the boot command.
#. Check whether ``bootargs`` is set directly or assembled by boot scripts,
   distro boot, ``extlinux.conf``, or a vendor-specific environment.

.. code-block:: console

   => printenv
   => printenv bootargs
   => printenv bootcmd

If ``bootargs`` is empty, do not assume the kernel receives no arguments. Some
BSPs construct the command line during boot. Inspect the relevant ``bootcmd``
and scripts, and consult the matching PHYTEC guide.

Test a change safely
--------------------

#. Back up the current environment by saving the serial log or recording the
   relevant ``printenv`` output.
#. Use only the variable and temporary test supported by the board guide. Test
   one parameter at a time, such as console output or log verbosity.
#. Boot once without saving persistent environment changes. Confirm the kernel
   receives the intended argument and that normal boot still succeeds.
#. Only persist the change after the recovery method is known and the behavior
   has been verified.

.. warning::

   Changing ``root=``, ``console=``, ``earlycon``, memory settings, or boot
   scripts can prevent the board from booting or remove console access. Never
   copy bootargs from a different SoC or board as-is.

Make the change persistent in Yocto
-----------------------------------

#. Identify how the specific BSP generates its U-Boot environment or boot
   script. Locate the recipe, configuration fragment, source file, or deployment
   file documented for that release.
#. Create a custom layer and a matching ``.bbappend`` or configuration file
   rather than editing the vendor layer directly.
#. Keep patches and text files under the documented ``FILESEXTRAPATHS`` search
   path, and reference them through ``SRC_URI`` where appropriate.
#. Check that the ``.bbappend`` is applied, rebuild the relevant bootloader or
   image target, then deploy using the documented PHYTEC update procedure.
#. Verify the running environment and final kernel command line after reboot.

.. code-block:: console

   bitbake-layers show-appends
   bitbake -e <bootloader-recipe> | grep -E '^(PN|PV|SRC_URI|WORKDIR)='
   # On the running Linux target, when /proc is available:
   cat /proc/cmdline

Common symptoms and checks
--------------------------

.. list-table::
   :header-rows: 1
   :widths: 23 77

   * - Symptom
     - What to check
   * - A bootargs change is ignored
     - Check whether scripts regenerate bootargs or load a saved environment;
       inspect ``bootcmd`` and the boot path.
   * - Change works once but disappears
     - A temporary ``setenv`` change is not persistent; implement the supported
       change in Yocto or save only when the board manual permits.
   * - Board stops booting
     - Use the documented recovery/serial procedure; restore a known-good
       environment or image. Avoid random environment-default commands.
   * - Yocto change is not applied
     - Check the recipe name, ``.bbappend`` pattern, ``SRC_URI``, active layers,
       and deploy output.
   * - Wrong console output
     - Verify the board-specific UART, baud rate, ``console=`` argument, and
       kernel configuration.

Verification checklist
----------------------

* The board boots with the intended bootargs.
* ``cat /proc/cmdline`` shows the expected Linux command line when available.
* The configuration change is in the custom layer and can be rebuilt from a
  clean checkout.
* A recovery path is documented for the exact board.

When to contact PHYTEC support
-------------------------------

If the steps do not resolve the issue, provide the exact SOM and carrier-board
name/revision, BSP release/tag, ``MACHINE`` and ``DISTRO``, modified
layers/recipes, command executed, complete relevant build log, and steps already
attempted. Redact passwords, access tokens, private keys, and customer-sensitive
information. Attach the original and modified ``printenv`` output, serial log
from power-on, the active bootloader recipe, and the relevant patch or
``.bbappend``.

Official references
-------------------

* PHYTEC: Configuring the Bootloader - phyCORE-AM62x
* PHYTEC: Configuring the Bootloader - phyCORE-AM64x
* PHYTEC: Custom BSP modifications
* Yocto Project Reference Manual

.. END:main_content:0:0

.. START:section:0:0
Purpose
=======

.. END:section:0:0

.. START:main_content:0:0
| This guide explains how to select packages or optional software features for different PHYTEC products. Use the narrowest
| mechanism that matches the requirement: image contents, machine hardware capability, distribution policy, or an optional
| recipe build feature.

.. END:main_content:0:0

.. START:section:0:1
Choose the right mechanism
==========================

.. END:section:0:1

.. START:table:0:1:0

.. csv-table:: Table 1. Package and feature configuration mechanisms
   :header: "Requirement", "Typical mechanism"
   :widths: 40, 60
   :align: center

   "Install a package in one product image", "Custom image recipe or package group; IMAGE_INSTALL."
   "Different packages for different boards", "MACHINE override or board-specific image/package group."
   "Distribution-wide policy", "DISTRO configuration and DISTRO_FEATURES, where supported."
   "Declare available hardware capability", "MACHINE_FEATURES and BSP-specific machine overrides."
   "Enable/disable optional functionality in one recipe", "PACKAGECONFIG, with supported options defined by that recipe."
   "Choose a package based on SoC family", "Use BSP-defined SOC_FAMILY/SOC_FAMILY-related overrides only if the selected BSP defines them; otherwise use the actual machine/SoC metadata."

.. END:table:0:1:0

.. START:important:0:1:3

.. important::

   MACHINE_FEATURES and DISTRO_FEATURES are metadata signals; they do not automatically install every related package. Recipes, image configuration or package groups must explicitly consume those features.

.. END:important:0:1:3

.. START:section:0:2
Verify available overrides and current values
=============================================

.. END:section:0:2

.. START:code:0:2:0

.. code-block:: console

   $ bitbake -e <image-target> | grep -E '^(MACHINE|DISTRO|MACHINEOVERRIDES|OVERRIDES|MACHINE_FEATURES|
   $ DISTRO_FEATURES)='
   $ bitbake -e <recipe> | grep -E '^(PACKAGECONFIG|DEPENDS|RDEPENDS)='

.. END:code:0:2:0

Use the exact MACHINE and DISTRO names from your build. PHYTEC product variants and BSP releases may define different override sets.

.. START:section:0:3
Example: add a package to one MACHINE
=====================================

.. END:section:0:3

.. START:code:0:3:0

.. code-block:: bash

   # In a custom image recipe or suitable configuration file:
   IMAGE_INSTALL:append:my-phytec-machine = " package-for-this-machine"

.. END:code:0:3:0

| Replace my-phytec-machine with the exact MACHINE override used by the build and package-for-this-machine with the actual package name. Validate the final value with bitbake -e <image-target>. For long-lived projects, prefer to place machine-
| specific logic in an appropriate custom layer rather than editing vendor metadata.

.. START:section:0:4
Example: configure an optional recipe feature
=============================================

.. END:section:0:4

.. START:code:0:4:0

.. code-block:: bash

   # Illustrative example only: the recipe must define this PACKAGECONFIG option
   PACKAGECONFIG:append:pn-example-recipe = " optional-feature"

.. END:code:0:4:0

A PACKAGECONFIG name is not universal. Read the recipe and its help/comments to check the exact option name and any DEPENDS/RDEPENDS or distro-feature conditions. A PACKAGECONFIG setting can change build dependencies and compile options; it does not necessarily install the final runtime package into the image.

.. START:section:0:5
Check the final result
======================

.. END:section:0:5

.. START:list:0:5:1

.. LIST_META: {"type": "auto", "head": "", "items": ["Parse the relevant image and recipe with the correct build environment.", "Inspect the final variable values and any warnings about unhandled overrides or unsupported features.", "Build the affected recipe and image, then review the generated manifest.", "Test the feature on the target. If it requires kernel configuration, device-tree support, firmware or hardware wiring, confirm those separately."]}

1. Parse the relevant image and recipe with the correct build environment.
2. Inspect the final variable values and any warnings about unhandled overrides or unsupported features.
3. Build the affected recipe and image, then review the generated manifest.
4. Test the feature on the target. If it requires kernel configuration, device-tree support, firmware or hardware wiring, confirm those separately.

.. END:list:0:5:1

.. START:code:0:5:2

.. code-block:: console

   $ bitbake -e <image-target> | grep ^IMAGE_INSTALL=
   $ bitbake -e <recipe> | grep ^PACKAGECONFIG=
   $ bitbake <image-target>
   $ grep -i <package-name> <image-manifest-file>

.. END:code:0:5:2

.. START:section:0:6
Common issues and checks
========================

.. END:section:0:6

.. START:table:0:6:0

.. csv-table:: Table 2. Common issues and checks
   :header: "Symptom", "What to check"
   :widths: 35, 65
   :align: center

   "Package appears on all boards", "Ensure the override is present and scoped to the intended MACHINE; check whether a shared image adds the same package unconditionally."
   "Override has no effect", "Verify exact override spelling and that it appears in OVERRIDES/MACHINEOVERRIDES; inspect final variable value."
   "Feature flag is set but package is absent", "Add the package through the image recipe/package group if needed; a feature flag alone may not install packages."
   "PACKAGECONFIG option ignored", "Confirm the recipe defines that exact option and the active recipe/append is the one being parsed."
   "Works on one release only", "Compare release-specific overrides, metadata and syntax; do not copy a layer or variable assumption from another BSP version."

.. END:table:0:6:0

.. START:section:0:7
Guidelines and References
=========================

.. END:section:0:7

Guidelines
----------

.. START:list:0:7:1

.. LIST_META: {"type": "bullet", "head": "", "items": ["Keep machine-specific decisions in machine-aware metadata; keep distro policy in distro configuration.", "Use PACKAGECONFIG for options a recipe explicitly supports.", "Avoid manually forcing MACHINEOVERRIDES unless the BSP documentation requires it.", "Do not conflate feature declarations, package installation and kernel driver enablement."]}

- Keep machine-specific decisions in machine-aware metadata; keep distro policy in distro configuration.
- Use PACKAGECONFIG for options a recipe explicitly supports.
- Avoid manually forcing MACHINEOVERRIDES unless the BSP documentation requires it.
- Do not conflate feature declarations, package installation and kernel driver enablement.

.. END:list:0:7:1

References
----------

Yocto Project – Features: MACHINE_FEATURES and DISTRO_FEATURES: `Yocto Project Features Documentation <https://docs.yoctoproject.org/5.2.4/ref-manual/features.html>`_

PHYTEC – Modify the BSP and Add Packages: `PHYTEC BSP Modification Guide <https://docs.phytec.com/projects/yocto-phycore-am62x/en/latest/developingwithyocto/modifyBSP.html>`_

Yocto Project Reference Manual: `Yocto Project Reference Manual <https://docs.yoctoproject.org/5.2.4/ref-manual/index.html>`_

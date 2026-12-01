.. START:section:0:0
Creating a Custom Packagegroup
==============================

.. END:section:0:0

.. START:section:0:1
Purpose and scope
=================

.. END:section:0:1

.. START:main_content:0:1
Collect related runtime packages into a named package group so an image can install a maintainable feature set.

.. END:main_content:0:1

.. START:section:0:2
Customer questions covered
==========================

.. END:section:0:2

.. START:section:0:3
Customer questions covered
==========================

.. END:section:0:3

.. START:list:0:3:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["How do I create a packagegroup recipe?", "How do I add it to an image?", "How can I diagnose missing package names and runtime dependencies?"]}

- How do I create a packagegroup recipe?
- How do I add it to an image?
- How can I diagnose missing package names and runtime dependencies?

.. END:list:0:3:0

.. START:section:0:4
Before you start
================

.. END:section:0:4

.. START:list:0:4:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["A custom layer enabled in bblayers.conf.", "The exact runtime package names confirmed from recipes or package data.", "An image target and build environment for the selected BSP."]}

- A custom layer enabled in bblayers.conf.
- The exact runtime package names confirmed from recipes or package data.
- An image target and build environment for the selected BSP.

.. END:list:0:4:0

.. START:tip:0:4:1

.. tip::

   **Important**: Examples are release-dependent starting points. Replace placeholders and validate syntax, package names, paths and supported features against the selected PHYTEC BSP.

.. END:tip:0:4:1

.. START:section:0:5
Step-by-step procedure
======================

.. END:section:0:5

Create the packagegroup recipe
------------------------------

Use a recipe name beginning with packagegroup- and inherit packagegroup. The recipe name is not necessarily the same as each output package name.

.. START:code:0:5:1

.. code-block:: console

   # meta-customer/recipes-core/packagegroups/packagegroup-customer-tools.bb
   SUMMARY = "Customer product tools"
   LICENSE = "MIT"
   
   inherit packagegroup
   
   PACKAGES = "${PN}"
   
   RDEPENDS:${PN} = " \\
       <runtime-package-a> \\
       <runtime-package-b> \\
       <runtime-package-c> \\
   "

.. END:code:0:5:1

Add optional feature splits
---------------------------

Use separate package groups for independently selectable features, such as diagnostics, connectivity or multimedia. Keep runtime dependencies in RDEPENDS; use DEPENDS for build-time recipe dependencies.

Include the group in an image
-----------------------------

For a product-specific image, add the packagegroup to IMAGE_INSTALL or to the image recipe. Avoid editing a vendor image directly; use a custom image or a .bbappend when appropriate.

.. START:code:0:5:4

.. code-block:: console

   IMAGE_INSTALL:append = " packagegroup-customer-tools"
   # Or in a custom image recipe:
   # IMAGE_INSTALL += "packagegroup-customer-tools"

.. END:code:0:5:4

Confirm the package is available
--------------------------------

Check that the recipe is parsed and that the generated package name matches the name added to the image.

.. START:code:0:5:6

.. code-block:: console

   bitbake-layers show-recipes 'packagegroup-*'
   bitbake packagegroup-customer-tools
   oe-pkgdata-util list-pkgs | grep customer

.. END:code:0:5:6

Build and inspect the image
---------------------------

Build the intended image, then inspect the image manifest or package data to verify that all required packages were included.

.. START:section:0:6
Expected result / verification
==============================

.. END:section:0:6

.. START:list:0:6:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["The packagegroup recipe parses and builds successfully.", "The image manifest contains the packagegroup and its runtime dependencies.", "The target contains the expected commands, libraries or services."]}

- The packagegroup recipe parses and builds successfully.
- The image manifest contains the packagegroup and its runtime dependencies.
- The target contains the expected commands, libraries or services.

.. END:list:0:6:0

.. START:section:0:7
Common symptoms and corrective actions
======================================

.. END:section:0:7

.. START:table:0:7:0

.. csv-table::
   :header: "Symptom", "What to check / corrective action"

   "Nothing PROVIDES packagegroup name", "Check recipe filename, layer pattern, layer priority and bitbake-layers show-recipes."
   "Nothing RPROVIDES package", "Use the actual output package name, not always the recipe name; inspect pkgdata."
   "Package installed but command missing", "Check whether the command is split into a separate output package."
   "Runtime dependency conflict", "Check package architecture, version constraints, provider selection and package backend."

.. END:table:0:7:0

.. START:section:0:8
BSP and product cautions
========================

.. END:section:0:8

.. START:main_content:0:8
Package names and package splitting vary by BSP release and PACKAGECONFIG. Verify actual package output rather than assuming upstream naming.

.. END:main_content:0:8

.. START:section:0:9
When to contact PHYTEC support
==============================

.. END:section:0:9

.. START:main_content:0:9
Provide the exact board/SOM and carrier-board revision; BSP release/tag and repository revisions; host/container OS; MACHINE and DISTRO values; complete command and relevant task log or serial-console output; steps already attempted; and whether the issue reproduces on an unmodified PHYTEC reference image. Redact credentials, tokens and private keys.

.. END:main_content:0:9

.. START:section:0:10
AM62x implementation example
============================

.. END:section:0:10

AM62x worked example — packagegroup
-----------------------------------

| **Board baseline**
| Target BSP: BSP-Yocto-Ampliphy-AM62x-PD23.2.1 | Board: PHYTEC phyBOARD-Lyra AM62x (kit KPB-07124-002.A0) | MACHINE: phyboard-lyra-am62xx-3 | DISTRO: ampliphy-xwayland | Image: phytec-qt5demo-image | Yocto: Kirkstone 4.0.16 | Linux: 6.1.69 | U-Boot: 2023.04

| **Create a customer package group**
| Create sources/meta-customer/recipes-core/packagegroups/packagegroup-customer-am62x.bb. Example:

| SUMMARY = "Customer packages for phyBOARD-Lyra AM62x"
| LICENSE = "MIT"

inherit packagegroup

| RDEPENDS:${PN} = "\
|     bash \
|     i2c-tools \
|     ethtool \
|     python3-core \
| "

| **Add it to the image**
| In a customer image .bbappend or conf/local.conf add: IMAGE_INSTALL:append = " packagegroup-customer-am62x". Confirm every package exists in this BSP with: bitbake-layers show-recipes | grep -E "i2c-tools|ethtool|python3-core". Then bitbake phytec-qt5demo-image.

| **Verify on target**
| After flashing the rebuilt image, run: opkg list-installed 2>/dev/null || rpm -qa 2>/dev/null || dpkg-query -W 2>/dev/null. The package manager depends on the image package-management configuration.

| **PHYTEC release-specific reference**
| Use the PD23.2.1 release notes and BSP development guide for authoritative release-specific settings. The examples above are tailored to the KPB-07124-002.A0 default kit; confirm hardware revision and layer contents before applying to another kit.

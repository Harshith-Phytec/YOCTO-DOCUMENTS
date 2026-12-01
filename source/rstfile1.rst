.. START:section:0:0
Creating a Custom Yocto Distribution Configuration
==================================================

.. END:section:0:0

.. START:section:0:1
Purpose and scope
=================

.. END:section:0:1

.. START:main_content:0:1
Define product-wide policy in a custom distro configuration while inheriting the correct PHYTEC distribution baseline.

.. END:main_content:0:1

.. START:section:0:2
Customer questions covered
==========================

.. END:section:0:2

.. START:main_content:0:2
| When should I create a custom distro?
| Which settings belong in distro configuration rather than machine or image metadata?
| How do I validate distro features and package policy?

.. END:main_content:0:2

.. START:section:0:3
Before you start
================

.. END:section:0:3

.. START:main_content:0:3
| The PHYTEC BSP release and its supported base distro are identified.
| A clear product policy requirement exists beyond one image or board.
| The custom layer is enabled and its compatibility series is correct.

.. END:main_content:0:3

.. START:tip:0:3:0

.. tip::

   **Important:** Examples are release-dependent starting points. Replace placeholders and validate syntax, package names, paths and supported features against the selected PHYTEC BSP.

.. END:tip:0:3:0

.. START:section:0:4
Step-by-step procedure
======================

.. END:section:0:4

Decide whether a custom distro is needed
----------------------------------------

Use a distro configuration for product-wide policy such as init system, libc, security, package format and distribution features. Use machine metadata for hardware and image recipes/packagegroups for image composition.

Create the distro configuration
-------------------------------

Place the file under conf/distro in the custom layer. Inherit the supported PHYTEC distro where appropriate; do not assume distro filenames or include paths are identical across BSP releases.

.. START:code:0:4:2

.. code-block:: console

   # meta-customer/conf/distro/customer-product.conf
   require conf/distro/<phytec-base-distro>.conf
   
   DISTRO = "customer-product"
   DISTRO_NAME = "Customer Product Distribution"
   
   # Add only features supported by the selected BSP:
   # DISTRO_FEATURES:append = " <feature>"
   # PACKAGE_CLASSES = "package_ipk"  # only if product policy requires it

.. END:code:0:4:2

Set feature and package policy carefully
----------------------------------------

Review DISTRO_FEATURES, init manager, systemd/sysvinit, security flags, package backend and image classes. Some changes require rebuilding large parts of the system and may be incompatible with vendor integration.

Select the distro
-----------------

Set DISTRO in local.conf or the build setup. Verify the resolved value and active features.

.. START:code:0:4:5

.. code-block:: console

   DISTRO = "customer-product"
   bitbake -e <image-target> | grep -E '^(DISTRO|DISTRO_FEATURES|VIRTUAL-RUNTIME_init_manager|PACKAGE_CLASSES)='

.. END:code:0:4:5

Build and regression-test
-------------------------

Build the product image and test boot, services, networking, package management, update mechanism, graphics and application functionality. Record the exact layer revisions.

.. START:section:0:5
Expected result / verification
==============================

.. END:section:0:5

.. START:main_content:0:5
| BitBake resolves the custom distro and all required includes.
| The distro features and init/package policy match the product requirements.
| A full image boots and passes product regression tests.

.. END:main_content:0:5

.. START:section:0:6
Common symptoms and corrective actions
======================================

.. END:section:0:6

.. START:table:0:6:0

.. csv-table::
   :header: "Symptom", "What to check / corrective action"

   "Distro not found", "Check conf/distro filename, layer inclusion and DISTRO value."
   "Feature conflict", "Compare with inherited PHYTEC distro policy and inspect distro feature backfilling/overrides."
   "Layer series mismatch", "Use a layer branch compatible with the core Yocto series in the BSP."
   "Image boots differently after init change", "Review VIRTUAL-RUNTIME_init_manager and service packages; test migration and boot scripts."

.. END:table:0:6:0

.. START:section:0:7
BSP and product cautions
========================

.. END:section:0:7

.. START:main_content:0:7
A custom distro can change ABI, init behavior, package format and vendor integration. Start from the PHYTEC-supported distro and change only policy that has been tested.

.. END:main_content:0:7

.. START:section:0:8
When to contact PHYTEC support
==============================

.. END:section:0:8

.. START:main_content:0:8
Provide the exact board/SOM and carrier-board revision; BSP release/tag and repository revisions; host/container OS; MACHINE and DISTRO values; complete command and relevant task log or serial-console output; steps already attempted; and whether the issue reproduces on an unmodified PHYTEC reference image.

.. END:main_content:0:8

.. START:section:0:9
AM62x implementation example
============================

.. END:section:0:9

AM62x worked example — custom distro
------------------------------------

| **Extend the PHYTEC distro without editing vendor files**
| A custom distro is appropriate only when product policy must differ from ampliphy-xwayland. Create conf/distro/customer-am62x.conf in meta-customer and use the closest PD23.2.1 distro as a reviewed base. Do not simply rename ampliphy-xwayland or remove its required includes.

| **Review distro metadata**
| Inspect the actual release file first: find sources -path "*/conf/distro/ampliphy-xwayland.conf". Review DISTROOVERRIDES, DISTRO_FEATURES, TCLIBC, package format, init manager, graphics stack and required distro include files. Set DISTRO = "customer-am62x" only after the layer and distro configuration are valid.

| **Validate**
| bitbake -p; bitbake -e | grep -E "^(DISTRO|DISTRO_FEATURES|MACHINE)="; bitbake phytec-qt5demo-image. Ensure the resulting deploy directory matches deploy-customer-am62x/images/phyboard-lyra-am62xx-3/.

| **PHYTEC release-specific reference**
| Use the PD23.2.1 release notes and BSP development guide for authoritative release-specific settings. The examples above are tailored to the KPB-07124-002.A0 default kit; confirm hardware revision and layer contents before applying to another kit.

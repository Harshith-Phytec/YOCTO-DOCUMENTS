.. START:section:0:0
Customizing IMAGE_FEATURES and EXTRA_IMAGE_FEATURES
===================================================

.. END:section:0:0

.. START:section:0:1
Purpose and scope
=================

.. END:section:0:1

.. START:main_content:0:1
Select supported image-level capabilities using the correct feature variable and confirm that each requested feature is actually implemented by the BSP.

.. END:main_content:0:1

.. START:section:0:2
Customer questions covered
==========================

.. END:section:0:2

.. START:main_content:0:2
| What is the difference between IMAGE_FEATURES and EXTRA_IMAGE_FEATURES?
| How do I add debug or package-management features?
| Why does adding a feature not install the expected application?

.. END:main_content:0:2

.. START:section:0:3
Before you start
================

.. END:section:0:3

.. START:main_content:0:3
| The selected image recipe and its inherited classes are known.
| The active Yocto series and distro configuration are identified.
| The required feature names are confirmed from the metadata.

.. END:main_content:0:3

.. START:tip:0:3:0

.. tip::

   Important: Examples are release-dependent starting points. Replace placeholders and validate syntax, package names, paths and supported features against the selected PHYTEC BSP.

.. END:tip:0:3:0

.. START:section:0:4
Step-by-step procedure
======================

.. END:section:0:4

Understand the two variables
----------------------------

IMAGE_FEATURES is consumed by image classes and recipes to control image content/behavior. EXTRA_IMAGE_FEATURES is commonly used by the reference core-image classes as an additional configuration input; support depends on the image class and BSP.

Inspect the active image metadata
---------------------------------

Query the expanded values and inspect the image recipe/class to see which features are supported. Do not assume a feature name is universal.

.. START:code:0:4:2

.. code-block:: console

   bitbake -e <image-target> | grep -E '^(IMAGE_FEATURES|EXTRA_IMAGE_FEATURES)='
   bitbake -e <image-target> | grep '^IMAGE_INSTALL='

.. END:code:0:4:2

Add only documented features
----------------------------

Use the variable expected by the image class and the syntax appropriate to the release. A generic example:

.. START:code:0:4:4

.. code-block:: console

   # Example only; feature must be supported by the image class
   IMAGE_FEATURES:append = " <supported-feature>"
   # Some core-image based configurations use:
   EXTRA_IMAGE_FEATURES:append = " <supported-extra-feature>"

.. END:code:0:4:4

Add packages explicitly when necessary
--------------------------------------

A feature flag does not automatically add arbitrary application packages. Add required software with IMAGE_INSTALL, a packagegroup or the image recipe's documented mechanism.

Rebuild and inspect
-------------------

Build the image, inspect the manifest and test the feature on target. Review security impact before enabling debug tools, package managers or SSH access.

.. START:section:0:5
Expected result / verification
==============================

.. END:section:0:5

.. START:main_content:0:5
| BitBake expands the intended feature variable and does not report unsupported features.
| The image manifest shows the expected packages and the target exhibits the intended behavior.
| Production images do not unintentionally include debug-only tools or services.

.. END:main_content:0:5

.. START:section:0:6
Common symptoms and corrective actions
======================================

.. END:section:0:6

.. START:table:0:6:0

.. csv-table::
   :header: "Symptom", "What to check / corrective action"

   "Feature has no effect", "Check whether the image class consumes the variable and whether the feature name is supported."
   "Feature parse error", "Remove unsupported feature and verify exact spelling and release documentation."
   "Expected package missing", "Add the package explicitly or inspect the feature's implementation in image classes."
   "Image size or attack surface increases", "Review package manifest and remove unneeded debug, package-management or network services."

.. END:table:0:6:0

.. START:section:0:7
BSP and product cautions
========================

.. END:section:0:7

.. START:main_content:0:7
IMAGE_FEATURES and EXTRA_IMAGE_FEATURES are not interchangeable in every BSP. Their behavior depends on the image recipe, inherited classes and Yocto release.

.. END:main_content:0:7

.. START:section:0:8
IMAGE_FEATURES and EXTRA_IMAGE_FEATURES are not interchangeable in every BSP. Their behavior depends on the image recipe, inherited classes and Yocto release.
==============================================================================================================================================================

.. END:section:0:8

.. START:main_content:0:8
Provide the exact board/SOM and carrier-board revision; BSP release/tag and repository revisions; host/container OS; MACHINE and DISTRO values; complete command and relevant task log or serial-console output; steps already attempted; and whether the issue reproduces on an unmodified PHYTEC reference image.

.. END:main_content:0:8

.. START:section:0:9
AM62x implementation example
============================

.. END:section:0:9

AM62x worked example — image features
-------------------------------------

| **Customize image features carefully**
| Use IMAGE_FEATURES for standard image capabilities and EXTRA_IMAGE_FEATURES for local build additions where appropriate. Example in local.conf for development only: EXTRA_IMAGE_FEATURES:append = " tools-debug debug-tweaks". Do not ship debug-tweaks in a production image; it weakens default security.

| **Inspect result**
| bitbake -e phytec-qt5demo-image | grep -E "^(IMAGE_FEATURES|EXTRA_IMAGE_FEATURES)="; bitbake phytec-qt5demo-image. Confirm package inclusion and security posture on the target.

| **PHYTEC release-specific reference**
| Use the PD23.2.1 release notes and BSP development guide for authoritative release-specific settings. The examples above are tailored to the KPB-07124-002.A0 default kit; confirm hardware revision and layer contents before applying to another kit.

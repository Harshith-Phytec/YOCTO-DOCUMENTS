.. START:section:0:0
Writing and Extending BitBake Recipes
=====================================

.. END:section:0:0

.. START:section:0:1
Purpose and scope
=================

.. END:section:0:1

.. START:main_content:0:1
Create maintainable recipes and .bbappend files that fetch, configure, build, package and verify software using BitBake tasks.

.. END:main_content:0:1

.. START:section:0:2
Customer questions covered
==========================

.. END:section:0:2

.. START:main_content:0:2
| What are the essential recipe variables?
| When should I create a .bbappend?
| How do I inspect tasks, variables and logs?

.. END:main_content:0:2

.. START:section:0:3
Before you start
================

.. END:section:0:3

.. START:main_content:0:3
| A working build environment and enabled custom layer.
| Source URL/revision, build system, licence and dependency information.
| Knowledge of the target architecture and intended output package.

.. END:main_content:0:3

.. START:tip:0:3:0

.. tip::

   **Important:** Examples are release-dependent starting points. Replace placeholders and validate syntax, package names, paths and supported features against the selected PHYTEC BSP.

.. END:tip:0:3:0

.. START:section:0:4
Step-by-step procedure
======================

.. END:section:0:4

Create a recipe skeleton
------------------------

Use a descriptive recipe name and set summary, licence, source URI, version and source revision. Pin Git revisions for reproducibility.

.. START:code:0:4:1

.. code-block:: console

   SUMMARY = "Customer utility"
   DESCRIPTION = "Example utility for a PHYTEC target"
   LICENSE = "MIT"
   LIC_FILES_CHKSUM = "file://LICENSE;md5=<verified-md5>"
   
   SRC_URI = "git://example.invalid/customer-utility.git;branch=main;protocol=https"
   SRCREV = "<full-commit-hash>"
   S = "${WORKDIR}/git"

.. END:code:0:4:1

Select the correct build class
------------------------------

Use the class matching the upstream build system (for example cmake, meson, autotools or a supported Python packaging class). For simple Make projects, ensure cross-compilation uses Yocto-provided variables.

Declare dependencies correctly
------------------------------

DEPENDS lists build-time recipe dependencies; RDEPENDS:${PN} lists runtime package dependencies. Use PACKAGECONFIG only for options defined by the recipe.

Install and package outputs
---------------------------

Install under ${D} with standard path variables. Inspect FILES and split debug, development or data packages only when needed.

Extend vendor recipes with .bbappend
------------------------------------

Use an append matching the active recipe name/version and keep patches in the customer layer. Verify the append is applied using show-appends and bitbake -e.

.. START:code:0:4:6

.. code-block:: console

   bitbake-layers show-appends
   bitbake -e <recipe> | less
   bitbake <recipe> -c patch
   bitbake <recipe>

.. END:code:0:4:6

Debug task execution
--------------------

Inspect the task log and runqueue. Use cleansstate only when appropriate; avoid routinely deleting downloads and shared-state caches.

.. START:section:0:5
Expected result / verification
==============================

.. END:section:0:5

.. START:main_content:0:5
| Recipe parses, fetches the pinned source and completes the expected tasks.
| Packages contain the intended files and dependencies.
| The resulting application runs on the intended target architecture.

.. END:main_content:0:5

.. START:section:0:6
Common symptoms and corrective actions  Symptom
===============================================

.. END:section:0:6

.. START:table:0:6:0

.. csv-table::
   :header: "Common symptoms and corrective actions  Symptom", "What to check / corrective action"

   "No recipes in default available", "Check layer BBFILES patterns, recipe filename and append matching."
   "Fetch failure or missing revision", "Verify URI, protocol, branch and full SRCREV; check network/proxy."
   "QA errors", "Fix architecture, installed-vs-shipped, rpaths, license checksum and file ownership issues rather than suppressing QA globally."
   "Build works locally but not cleanly", "Check undeclared dependencies, unpinned sources, host contamination and task reproducibility."

.. END:table:0:6:0

.. START:section:0:7
BSP and product cautions
========================

.. END:section:0:7

.. START:main_content:0:7
Avoid broad BBMASK, global QA suppression and unpinned source references as quick fixes. Validate syntax against the BitBake/Yocto series used by the PHYTEC BSP.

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

AM62x worked example — BitBake recipes
--------------------------------------

| **Use a customer layer**
| Keep product-specific recipes in meta-customer, separate from meta-phytec and meta-ti. Check active layers with bitbake-layers show-layers and recipe visibility with bitbake-layers show-recipes.

| **Example application recipe**
| SUMMARY = "Customer application for phyBOARD-Lyra AM62x"
| LICENSE = "CLOSED"
| SRC_URI = "file://customer-app.sh"
| S = "${WORKDIR}"
| do_install() {
|     install -D -m 0755 ${WORKDIR}/customer-app.sh ${D}${bindir}/customer-app
| }
| FILES:${PN} += "${bindir}/customer-app"

| **Validate recipe**
| bitbake -c clean customer-app; bitbake customer-app; oe-pkgdata-util list-pkgs | grep customer-app. Use Kirkstone override syntax (:append, :pn-...) consistently; do not copy syntax blindly from newer Yocto releases.

| **PHYTEC release-specific reference**
| Use the PD23.2.1 release notes and BSP development guide for authoritative release-specific settings. The examples above are tailored to the KPB-07124-002.A0 default kit; confirm hardware revision and layer contents before applying to another kit.

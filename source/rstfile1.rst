.. START:section:0:0
Debugging Missing Packages and Runtime Dependencies
===================================================

.. END:section:0:0

.. START:section:0:1
Purpose and scope
=================

.. END:section:0:1

.. START:main_content:0:1
Trace a missing package from recipe/provider through package output, image inclusion and target runtime dependency resolution.

.. END:main_content:0:1

.. START:section:0:2
Customer questions covered
==========================

.. END:section:0:2

.. START:main_content:0:2
| Why does BitBake report Nothing PROVIDES or Nothing RPROVIDES?
| Why is a built package absent from the image?
| How do I diagnose missing shared libraries or commands on target?

.. END:main_content:0:2

.. START:section:0:3
Before you start
================

.. END:section:0:3

.. START:main_content:0:3
| Exact failing BitBake command and complete error log.
| Selected MACHINE, DISTRO, image target and enabled layers.
| Access to build/tmp/deploy, pkgdata and target console.

.. END:main_content:0:3

.. START:tip:0:3:0

.. tip::

   **Important:** Examples are release-dependent starting points. Replace placeholders and validate syntax, package names, paths and supported features against the selected PHYTEC BSP.

.. END:tip:0:3:0

.. START:section:0:4
Step-by-step procedure
======================

.. END:section:0:4

Classify the failure
--------------------

Distinguish recipe/provider errors (Nothing PROVIDES), runtime package resolution (Nothing RPROVIDES), image rootfs dependency conflicts, package-not-installed issues and target dynamic-linker failures.

Confirm layer and recipe availability
-------------------------------------

Check enabled layers, series compatibility, recipe name and providers. A recipe name, output package name and executable name can all differ.

.. START:code:0:4:2

.. code-block:: console

   bitbake-layers show-layers
   bitbake-layers show-recipes '*<name>*'
   bitbake-layers show-appends

.. END:code:0:4:2

Inspect package outputs and dependencies
----------------------------------------

Use pkgdata after the recipe has been built. Query package files and runtime dependencies; confirm that the package name used in IMAGE_INSTALL or RDEPENDS is an actual output package.

.. START:code:0:4:4

.. code-block:: console

   oe-pkgdata-util list-pkgs | grep -i <name>
   oe-pkgdata-util list-pkg-files <package-name>
   oe-pkgdata-util read-value RDEPENDS <package-name>

.. END:code:0:4:4

Trace variable expansion and image inclusion
--------------------------------------------

Inspect IMAGE_INSTALL, packagegroup RDEPENDS, PACKAGE_EXCLUDE, BAD_RECOMMENDATIONS and provider settings. Use bitbake -e on the relevant image or recipe.

Inspect rootfs and target runtime
---------------------------------

Review the image manifest and rootfs task log. On target, inspect executable path, ELF interpreter and shared libraries. Use readelf on the host and ldd on target where available.

.. START:code:0:4:7

.. code-block:: console

   bitbake -e <image-target> | grep -E '^(IMAGE_INSTALL|PACKAGE_EXCLUDE|BAD_RECOMMENDATIONS)='
   journalctl -b

.. END:code:0:4:7

Apply the smallest corrective change
------------------------------------

Enable the missing layer, use the real package name, add a runtime dependency or select the correct provider. Rebuild the affected recipe/image and preserve the original error/log for comparison.

.. START:section:0:5
Expected result / verification
==============================

.. END:section:0:5

.. START:main_content:0:5
| The package provider and output package are identified unambiguously.
| The image manifest contains the required package and runtime dependencies.
| The target executable starts and all required shared libraries/plugins are resolved.

.. END:main_content:0:5

.. START:section:0:6
Common symptoms and corrective actions
======================================

.. END:section:0:6

.. START:table:0:6:0

.. csv-table::
   :header: "Symptom", "What to check / corrective action"

   "Nothing PROVIDES", "Recipe absent, layer disabled, BBFILES mismatch, masked recipe or incompatible layer."
   "Nothing RPROVIDES", "Wrong output package name, package split or missing runtime provider."
   "Package excluded from image", "Check PACKAGE_EXCLUDE, BAD_RECOMMENDATIONS, packagegroup and image features."
   "Shared library not found", "Check RDEPENDS, package split, SONAME, target architecture and dynamic linker path."
   "Package installed but command missing", "The executable may be in another output package or installed under a different path."

.. END:table:0:6:0

.. START:section:0:7
BSP and product cautions
========================

.. END:section:0:7

.. START:main_content:0:7
Do not hide dependency errors by disabling sanity checks or globally suppressing QA. Capture the exact error, package name, layer revisions and image manifest before changing metadata.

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

AM62x worked example — missing packages and runtime dependencies
----------------------------------------------------------------

| **Trace a missing package**
| bitbake-layers show-layers; bitbake-layers show-recipes | grep -i <recipe>; bitbake -e phytec-qt5demo-image | grep ^IMAGE_INSTALL=; bitbake -g phytec-qt5demo-image. Distinguish recipe name, output package name and runtime dependency name.

| **Inspect package data**
| oe-pkgdata-util list-pkgs | grep -i <name>; oe-pkgdata-util find-path /usr/bin/<binary>. Add runtime dependencies with RDEPENDS:${PN} = "<runtime-package>" only after identifying the package that owns the required file.

| **Rebuild and verify**
| bitbake -c cleansstate <recipe> only when necessary, then bitbake phytec-qt5demo-image. Check the target with command -v <binary>, ldd <binary> (where available), and journalctl/dmesg. Confirm package architecture and ABI match the AM62x target.

| **PHYTEC release-specific reference**
| Use the PD23.2.1 release notes and BSP development guide for authoritative release-specific settings. The examples above are tailored to the KPB-07124-002.A0 default kit; confirm hardware revision and layer contents before applying to another kit.

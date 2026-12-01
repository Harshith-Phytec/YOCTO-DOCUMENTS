.. START:section:0:0
Installing Custom Files, Scripts and Configuration
==================================================

.. END:section:0:0

.. START:section:0:1
Purpose and scope
=================

.. END:section:0:1

.. START:main_content:0:1
Package application assets, init scripts, configuration files and helper utilities in a repeatable Yocto recipe.

.. END:main_content:0:1

.. START:section:0:2
Customer questions covered
==========================

.. END:section:0:2

.. START:main_content:0:2
| How do I install files under /etc, /usr/bin or /usr/share?
| How do I set executable permissions?
| How do I preserve customer configuration across upgrades?

.. END:main_content:0:2

.. START:section:0:3
Before you start
================

.. END:section:0:3

.. START:main_content:0:3
| Files/scripts are maintained in the customer layer or fetched from a controlled source.
| Correct destination paths and ownership are defined.
| Configuration upgrade and persistence policy is understood.

.. END:main_content:0:3

.. START:tip:0:3:0

.. tip::

   **Important:** Examples are release-dependent starting points. Replace placeholders and validate syntax, package names, paths and supported features against the selected PHYTEC BSP.

.. END:tip:0:3:0

.. START:section:0:4
Step-by-step procedure
======================

.. END:section:0:4

Organize recipe files
---------------------

Keep local files in a recipe-specific files/ directory and list them in SRC_URI. Use source control and review changes like application source.

Install files using do_install
------------------------------

Use ${D} as the staging root. Never write directly to the host's /etc or /usr during a BitBake task.

.. START:code:0:4:2

.. code-block:: console

   SRC_URI += "file://customer.conf file://customer-helper.sh"
   
   do_install() {
       install -D -m 0644 ${WORKDIR}/customer.conf \\
           ${D}${sysconfdir}/customer/customer.conf
       install -D -m 0755 ${WORKDIR}/customer-helper.sh \\
           ${D}${bindir}/customer-helper
   }
   
   FILES:${PN} += "${sysconfdir}/customer/customer.conf ${bindir}/customer-helper"

.. END:code:0:4:2

Handle configuration ownership and upgrades
-------------------------------------------

Use the configuration packaging conventions supported by the package backend and Yocto release. For files under /etc, decide whether local modifications should be preserved or replaced on package upgrade; test the behavior.

Split packages when appropriate
-------------------------------

Separate configuration, documentation, development headers and runtime binaries when users need independent installation. Ensure FILES entries match the actual staged paths.

Build and inspect package contents
----------------------------------

Build the recipe and use pkgdata or package inspection tools to verify the files and modes.

.. START:code:0:4:6

.. code-block:: console

   bitbake <recipe>
   oe-pkgdata-util list-pkg-files <package-name>
   bitbake -e <recipe> | grep '^D='

.. END:code:0:4:6

.. START:section:0:5
Expected result / verification
==============================

.. END:section:0:5

.. START:main_content:0:5
| All files appear in the expected output package and target paths.
| Scripts have executable mode and configuration files have restrictive permissions.
| Package upgrades behave as intended and preserve user-managed settings where required.

.. END:main_content:0:5

.. START:section:0:6
Common symptoms and corrective actions
======================================

.. END:section:0:6

.. START:table:0:6:0

.. csv-table::
   :header: "Symptom", "What to check / corrective action"

   "Installed file missing", "Check SRC_URI, do_install, FILES and package split."
   "File installed under wrong path", "Use Yocto path variables such as ${bindir}, ${sysconfdir}, ${libdir}."
   "Permission denied executing script", "Check shebang, executable bit, interpreter availability and line endings."
   "Configuration overwritten on upgrade", "Review conffile handling for the package backend and use a clear default-versus-user configuration strategy."

.. END:table:0:6:0

.. START:section:0:7
BSP and product cautions
========================

.. END:section:0:7

.. START:main_content:0:7
Use standard Yocto directory variables instead of hard-coded paths where practical. Never modify the host filesystem from recipe tasks.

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

AM62x worked example — custom files and configuration
-----------------------------------------------------

| **Install a configuration file**
| Create a recipe under meta-customer/recipes-core/customer-config/. Add files using SRC_URI = "file://customer.conf" and install them in do_install, for example install -D -m 0644 ${WORKDIR}/customer.conf ${D}${sysconfdir}/customer/customer.conf. Use FILES:${PN} if the default packaging does not include the path.

| **Add to the image and verify**
| Add the recipe package to packagegroup-customer-am62x or IMAGE_INSTALL:append. Build phytec-qt5demo-image. On target: ls -l /etc/customer/customer.conf; cat /etc/customer/customer.conf. Use conffile handling appropriate to the selected package backend when upgrades must preserve local edits.

| **PHYTEC release-specific reference**
| Use the PD23.2.1 release notes and BSP development guide for authoritative release-specific settings. The examples above are tailored to the KPB-07124-002.A0 default kit; confirm hardware revision and layer contents before applying to another kit.

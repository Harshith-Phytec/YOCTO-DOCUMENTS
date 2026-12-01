.. START:section:0:0
Adding Node.js and npm Application Support
==========================================

.. END:section:0:0

.. START:section:0:1
Purpose and scope
=================

.. END:section:0:1

.. START:main_content:0:1
Integrate Node.js runtime and a JavaScript application into an image with repeatable, offline-capable dependency handling.

.. END:main_content:0:1

.. START:section:0:2
Customer questions covered
==========================

.. END:section:0:2

.. START:main_content:0:2
| How do I add Node.js to the image?
| How should npm dependencies be staged for reproducible builds?
| How do I deploy and run the application as a service?

.. END:main_content:0:2

.. START:section:0:3
Before you start
================

.. END:section:0:3

.. START:main_content:0:3
| A BSP layer that provides Node.js for the target architecture.
| Application source, package.json and lockfile.
| A plan for dependency licensing, network restrictions and application lifecycle.

.. END:main_content:0:3

.. START:tip:0:3:0

.. tip::

   **Important:** Examples are release-dependent starting points. Replace placeholders and validate syntax, package names, paths and supported features against the selected PHYTEC BSP.

.. END:tip:0:3:0

.. START:section:0:4
Step-by-step procedure
======================

.. END:section:0:4

Confirm Node.js recipe availability
-----------------------------------

Search enabled layers and check supported Node.js versions and target architecture. Confirm whether npm is split into a separate package in the BSP.

.. START:code:0:4:1

.. code-block:: console

   bitbake-layers show-recipes '*nodejs*'
   bitbake-layers show-recipes '*npm*'

.. END:code:0:4:1

Add the runtime
---------------

Add the correct Node.js and, if required, npm output packages to a packagegroup or image. Verify actual package names in pkgdata.

Prepare application dependencies reproducibly
---------------------------------------------

Create a recipe that fetches the application source and prepared dependencies, installs files under ${D}${libdir} or ${D}${datadir}, and declares runtime dependencies. Do not install into the host filesystem or write directly to the target root during a task.

Add service integration if needed
---------------------------------

Install a systemd unit using the systemd class or a separate service recipe. Run the application as a dedicated unprivileged user and define its working directory, environment and restart policy.

Verify on target
----------------

Check runtime versions, application files, dependency resolution and service logs.

.. START:code:0:4:6

.. code-block:: console

   node --version
   npm --version
   node /usr/share/<application>/app.js
   systemctl status <application>.service
   journalctl -u <application>.service -b

.. END:code:0:4:6

.. START:section:0:5
Expected result / verification
==============================

.. END:section:0:5

.. START:main_content:0:5
| The Node.js runtime and application packages are included in the image.
| The application starts without missing modules or native ABI errors.
| The service runs with the intended user, working directory and restart behavior.

.. END:main_content:0:5

.. START:section:0:6
Common symptoms and corrective actions
======================================

.. END:section:0:6

.. START:table:0:6:0

.. csv-table::
   :header: "Symptom", "What to check / corrective action"

   "Node.js recipe unavailable", "Enable the correct layer or use the BSP-supported version; check series compatibility."
   "npm install attempts network access", "Use the layer's offline/reproducible dependency workflow and prefetch locked sources."
   "Native npm module fails to load", "Rebuild it for the target architecture and ABI using the target sysroot/toolchain."
   "Service starts then exits", "Inspect journalctl, environment, file permissions, working directory and dependency paths."

.. END:table:0:6:0

.. START:section:0:7
BSP and product cautions
========================

.. END:section:0:7

.. START:main_content:0:7
Do not copy host node_modules into a target image when packages contain native binaries. Native modules must match the target CPU, libc and Node.js ABI.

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

AM62x worked example — Node.js and npm
--------------------------------------

| **Check BSP recipe availability first**
| Node.js is not assumed to be part of this PD23.2.1 image. Check the enabled layers and recipes: bitbake-layers show-layers; bitbake-layers show-recipes | grep -iE "nodejs|npm". If unavailable, add a Node.js layer revision compatible with Kirkstone 4.0.16 and review its dependencies before enabling it.

| **Add runtime and application**
| Once a compatible recipe is available, add the actual runtime package names reported by that layer to a customer package group. Package the application with a BitBake recipe; avoid running npm install on the target as a production deployment method. Verify with node --version and npm --version on the target.

| **PHYTEC release-specific reference**
| Use the PD23.2.1 release notes and BSP development guide for authoritative release-specific settings. The examples above are tailored to the KPB-07124-002.A0 default kit; confirm hardware revision and layer contents before applying to another kit.

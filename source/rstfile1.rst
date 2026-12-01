.. START:section:0:0
Adding Qt Libraries and Application Support
===========================================

.. END:section:0:0

.. START:section:0:1
Purpose and scope
=================

.. END:section:0:1

.. START:main_content:0:1
Integrate the Qt runtime and a cross-compiled Qt application using the Qt version, graphics stack and packaging model supported by the PHYTEC BSP.

.. END:main_content:0:1

.. START:section:0:2
Customer questions covered
==========================

.. END:section:0:2

.. START:main_content:0:2
| Which Qt layer and version match the BSP?
| How do I include Qt modules and deploy an application?
| What should I check when the application does not display?

.. END:main_content:0:2

.. START:section:0:3
Before you start
================

.. END:section:0:3

.. START:main_content:0:3
| The exact BSP release, Yocto series and supported Qt layer branch.
| Target graphics/display backend and Qt platform plugin requirements.
| Application source and a suitable SDK or BitBake recipe.

.. END:main_content:0:3

.. START:tip:0:3:0

.. tip::

   **Important:** Examples are release-dependent starting points. Replace placeholders and validate syntax, package names, paths and supported features against the selected PHYTEC BSP.

.. END:tip:0:3:0

.. START:section:0:4
Step-by-step procedure
======================

.. END:section:0:4

Confirm layer compatibility
---------------------------

Check the BSP's manifest and release documentation for the Qt layer revision. Do not combine a kirkstone layer with a scarthgap core unless the vendor explicitly provides a compatible port.

.. START:code:0:4:1

.. code-block:: console

   bitbake-layers show-layers
   bitbake-layers show-recipes 'qt*'

.. END:code:0:4:1

Select the required Qt modules
------------------------------

Identify the Qt major version and modules used by the application (for example Core, Gui, Widgets, Network or QML). Add the actual runtime packages to a packagegroup/image; package names vary by layer and release.

Configure graphics integration
------------------------------

Confirm Wayland, X11, EGLFS or the vendor-specific backend supported by the image. Ensure kernel DRM/KMS, GPU drivers, EGL/GLES libraries and Qt platform plugins are mutually compatible.

Build the application
---------------------

Prefer a Yocto recipe using the Qt build integration provided by the selected layer, or use the matching SDK for development. Cross-compile against the target sysroot; do not link against host Qt libraries.

Install and launch
------------------

Install the binary, Qt resources, QML modules and required plugins to standard paths. Set environment variables only when required by the selected backend; avoid hard-coding development paths.

Verify on target
----------------

Inspect linked libraries, Qt plugin discovery and display environment. Run from the target console and collect Qt diagnostics.

.. START:code:0:4:7

.. code-block:: console

   ldd <application>
   QT_DEBUG_PLUGINS=1 <application>
   echo $WAYLAND_DISPLAY
   echo $DISPLAY
   dmesg | grep -Ei 'drm|gpu|egl|display'

.. END:code:0:4:7

.. START:section:0:5
Expected result / verification
==============================

.. END:section:0:5

.. START:main_content:0:5
| The Qt layer is compatible with the BSP series and the selected Qt version.
| The application links to target Qt libraries and finds the correct platform plugin.
| The application renders on the intended display backend with expected input and graphics acceleration.

.. END:main_content:0:5

.. START:section:0:6
Common symptoms and corrective actions
======================================

.. END:section:0:6

.. START:table:0:6:0

.. csv-table::
   :header: "Symptom", "What to check / corrective action"

   "Layer not compatible with core", "Use the vendor-provided branch/tag matching the BSP Yocto series."
   "Could not load Qt platform plugin", "Check platform plugin package, plugin path, dependent shared libraries and graphics backend."
   "Application links to host libraries", "Rebuild using the target SDK/sysroot and inspect ELF interpreter and RPATH."
   "Black screen or no EGL display", "Check DRM device, compositor, permissions, GPU driver and supported backend."

.. END:table:0:6:0

.. START:section:0:7
BSP and product cautions
========================

.. END:section:0:7

.. START:main_content:0:7
Qt package names, modules and graphics integration vary significantly across BSP releases. Confirm the PHYTEC-supported Qt stack before changing distro or graphics settings.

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

AM62x worked example — Qt5
--------------------------

| **Use the supported Qt generation**
| PD23.2.1 documents phytec-qt5demo-image with ampliphy-xwayland for phyboard-lyra-am62xx-3. Qt5 is supported in this release; Qt6 is not listed as supported. Start from the vendor image and add only the Qt modules your application needs.

| **Add application and packages**
| Use a BitBake application recipe and appropriate Qt5 runtime packages discovered from this release: bitbake-layers show-recipes | grep -i qt. Avoid copying package names from a newer Scarthgap BSP. Build with: bitbake phytec-qt5demo-image.

| **Verify display stack**
| On target check the compositor/session and display output. Validate the exact HDMI/OLDI configuration and overlay; the PD23.2.1 release notes mention a Weston issue when HDMI and LVDS are both used during boot.

| **PHYTEC release-specific reference**
| Use the PD23.2.1 release notes and BSP development guide for authoritative release-specific settings. The examples above are tailored to the KPB-07124-002.A0 default kit; confirm hardware revision and layer contents before applying to another kit.

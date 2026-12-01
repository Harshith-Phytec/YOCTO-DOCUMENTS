.. START:section:0:0
Adding GStreamer and Multimedia Support
=======================================

.. END:section:0:0

.. START:section:0:1
Purpose and scope
=================

.. END:section:0:1

.. START:main_content:0:1
Enable the GStreamer runtime and only the plugin, codec, device and hardware-acceleration components required by the product.

.. END:main_content:0:1

.. START:section:0:2
Customer questions covered
==========================

.. END:section:0:2

.. START:main_content:0:2
| Which GStreamer packages and plugins are required?
| How do I test audio/video pipelines?
| How do I distinguish missing plugin issues from hardware/display issues?

.. END:main_content:0:2

.. START:section:0:3
Before you start
================

.. END:section:0:3

.. START:main_content:0:3
| The PHYTEC board's documented multimedia capabilities and supported BSP release.
| Required camera, display, audio or codec hardware identified.
| Codec licensing and product distribution requirements reviewed.

.. END:main_content:0:3

.. START:tip:0:3:0

.. tip::

   **Important:** Examples are release-dependent starting points. Replace placeholders and validate syntax, package names, paths and supported features against the selected PHYTEC BSP.

.. END:tip:0:3:0

.. START:section:0:4
Step-by-step procedure
======================

.. END:section:0:4

Inspect available recipes and package splits
--------------------------------------------

Search the enabled layers for GStreamer core and plugin recipes. Common upstream package families include base, good, bad, ugly and libav, but availability and licensing differ by release and distro policy.

.. START:code:0:4:1

.. code-block:: console

   bitbake-layers show-recipes '*gstreamer*'

.. END:code:0:4:1

Select the minimum required runtime packages
--------------------------------------------

Add gstreamer1.0 core tools and the specific plugin packages needed for the pipeline. Do not install every plugin set by default; some components may be unavailable or restricted by licence.

Check hardware acceleration and display stack
---------------------------------------------

Confirm the SoC multimedia driver, firmware, kernel configuration, device tree, graphics backend and vendor acceleration plugins. A generic software decoder may work but not meet performance targets.

Add packages to the image
-------------------------

Use a packagegroup for a reusable multimedia feature set. Validate PACKAGECONFIG options on the actual recipes before enabling them.

Test progressively on target
----------------------------

Start with gst-inspect-1.0 to confirm plugins, then test a simple source/sink, followed by the actual camera/display/audio pipeline.

.. START:code:0:4:6

.. code-block:: console

   gst-inspect-1.0
   gst-inspect-1.0 <plugin-or-element>
   gst-launch-1.0 -v videotestsrc num-buffers=60 ! videoconvert ! fakesink
   gst-launch-1.0 -v audiotestsrc num-buffers=100 ! fakesink

.. END:code:0:4:6

Diagnose performance and access
-------------------------------

Check /dev nodes, user permissions, kernel logs, negotiated caps, CPU utilization and memory bandwidth. Use the vendor-supported pipeline for hardware codecs.

.. START:section:0:5
Expected result / verification
==============================

.. END:section:0:5

.. START:main_content:0:5
| All required elements are visible through gst-inspect-1.0.
| A test pipeline completes and the real hardware pipeline negotiates expected caps.
| Hardware acceleration is used when required and performance meets product targets.

.. END:main_content:0:5

.. START:section:0:6
Common symptoms and corrective actions
======================================

.. END:section:0:6

.. START:table:0:6:0

.. csv-table::
   :header: "Symptom", "What to check / corrective action"

   "No element ...", "Install the package containing that element; inspect plugin package splits and gst-inspect output."
   "Pipeline cannot negotiate", "Check formats, caps, resolution, framerate and supported source/sink combinations."
   "Permission denied on /dev/video or audio device", "Check udev/device ownership, groups and service user permissions."
   "Video works but is slow", "Confirm the vendor hardware plugin/codec path is active; inspect CPU load and negotiated pipeline."

.. END:table:0:6:0

.. START:section:0:7
BSP and product cautions
========================

.. END:section:0:7

.. START:main_content:0:7
GStreamer plugin availability and hardware acceleration are SoC/BSP-specific. Review codec patent/licensing obligations before shipping a product.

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

AM62x worked example — GStreamer and multimedia
-----------------------------------------------

| **Add GStreamer components**
| The Lyra BSP supports multimedia interfaces; select plugins based on the application and image. Example starting packages: gstreamer1.0, gstreamer1.0-plugins-base, gstreamer1.0-plugins-good and gstreamer1.0-plugins-bad (where available). Verify names in the release: bitbake-layers show-recipes | grep gstreamer.

| **Validate pipeline on hardware**
| Build the image, then on target run: gst-inspect-1.0 --version; gst-inspect-1.0 | head; gst-device-monitor-1.0. Test the actual camera/display/audio pipeline and the relevant device-tree overlay. Do not assume every codec or hardware-accelerated element is enabled merely because GStreamer builds.

| **PHYTEC release-specific reference**
| Use the PD23.2.1 release notes and BSP development guide for authoritative release-specific settings. The examples above are tailored to the KPB-07124-002.A0 default kit; confirm hardware revision and layer contents before applying to another kit.

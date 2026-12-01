.. START:section:0:0
Creating and Enabling a systemd Service
=======================================

.. END:section:0:0

.. START:section:0:1
Purpose and scope
=================

.. END:section:0:1

.. START:main_content:0:1
Install a service unit through a Yocto recipe and enable a custom application to start and be managed by systemd.

.. END:main_content:0:1

.. START:section:0:2
Customer questions covered
==========================

.. END:section:0:2

.. START:main_content:0:2
| How do I install a unit file?
| How do I enable a service at image build time?
| How do I inspect failures and startup ordering?

.. END:main_content:0:2

.. START:section:0:3
Before you start
================

.. END:section:0:3

.. START:main_content:0:3
| The target image uses systemd as its init manager.
| The application binary/script and runtime dependencies are packaged.
| A defined service user, working directory and configuration path.

.. END:main_content:0:3

.. START:tip:0:3:0

.. tip::

   **Important:** Examples are release-dependent starting points. Replace placeholders and validate syntax, package names, paths and supported features against the selected PHYTEC BSP.

.. END:tip:0:3:0

.. START:section:0:4
Step-by-step procedure
======================

.. END:section:0:4

Write a unit file
-----------------

Use explicit paths, a suitable service type and least-privilege execution. This example assumes a foreground application; adapt ExecStart and dependencies.

.. START:code:0:4:1

.. code-block:: console

   [Unit]
   Description=Customer application
   After=network-online.target
   Wants=network-online.target
   
   [Service]
   Type=simple
   User=customer
   Group=customer
   WorkingDirectory=/var/lib/customer-app
   ExecStart=/usr/bin/customer-app
   Restart=on-failure
   RestartSec=3
   
   [Install]
   WantedBy=multi-user.target

.. END:code:0:4:1

Install the unit from a recipe
------------------------------

Add the unit to SRC_URI and install it under ${D}${systemd_system_unitdir}. Inherit systemd and set SYSTEMD_SERVICE for the output package.

.. START:code:0:4:3

.. code-block:: console

   inherit systemd
   
   SRC_URI += "file://customer-app.service"
   
   do_install:append() {
       install -D -m 0644 ${WORKDIR}/customer-app.service \\
           ${D}${systemd_system_unitdir}/customer-app.service
   }
   
   SYSTEMD_SERVICE:${PN} = "customer-app.service"
   SYSTEMD_AUTO_ENABLE:${PN} = "enable"

.. END:code:0:4:3

 Add the recipe to the image
----------------------------

Include the application package in the image or packagegroup. Confirm that systemd is the selected init manager and that the recipe's output package owns the unit file.

Verify service state on target
------------------------------

Use systemctl and journalctl. Enable/start manually only for diagnosis; the packaged image should carry the intended enablement policy.

.. START:code:0:4:6

.. code-block:: console

   systemctl status customer-app.service
   systemctl is-enabled customer-app.service
   journalctl -u customer-app.service -b
   systemctl restart customer-app.service

.. END:code:0:4:6

Check startup dependencies
--------------------------

Use After= for ordering and Requires=/Wants= for dependency semantics. Avoid unnecessary network-online dependencies; ensure the relevant wait-online service is actually present.

.. START:section:0:5
Expected result / verification
==============================

.. END:section:0:5

.. START:main_content:0:5
| The unit file is installed in the systemd unit directory.
| The service is enabled as intended and starts successfully at boot.
| Logs show clean startup and the process runs under the configured user.

.. END:main_content:0:5

.. START:section:0:6
Common symptoms and corrective actions
======================================

.. END:section:0:6

.. START:table:0:6:0

.. csv-table::
   :header: "Symptom", "What to check / corrective action"

   "Unit not found", "Check package contents, SYSTEMD_SERVICE, unit path and whether the package is installed."
   "Service disabled after image build", "Check SYSTEMD_AUTO_ENABLE and package post-install behavior for the selected BSP."
   "Start request repeated too quickly", "Inspect journalctl and application exit code; correct the underlying failure before changing restart policy."
   "Service starts before resource is ready", "Add correct ordering/dependency and a robust application-level retry mechanism."

.. END:table:0:6:0

.. START:section:0:7
BSP and product cautions
========================

.. END:section:0:7

.. START:main_content:0:7
Do not run long-lived applications as root unless required. systemd unit syntax and Yocto class behavior should be checked against the active release.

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

AM62x worked example — systemd service
--------------------------------------

| **Create a service recipe**
| Package the application and unit file in meta-customer. Recipe pattern: inherit systemd; SRC_URI += "file://customer-app.service"; SYSTEMD_SERVICE:${PN} = "customer-app.service"; SYSTEMD_AUTO_ENABLE:${PN} = "enable". Ensure the recipe packages the unit under ${systemd_system_unitdir}.

| **Example unit**
| [Unit]
| Description=Customer application
| After=network-online.target
| Wants=network-online.target

| [Service]
| ExecStart=/usr/bin/customer-app
| Restart=on-failure

| [Install]
| WantedBy=multi-user.target

| **Verify on target**
| systemctl status customer-app.service; systemctl is-enabled customer-app.service; journalctl -u customer-app.service -b. Confirm ExecStart points to the installed binary and service user/permissions are configured.

| **PHYTEC release-specific reference**
| Use the PD23.2.1 release notes and BSP development guide for authoritative release-specific settings. The examples above are tailored to the KPB-07124-002.A0 default kit; confirm hardware revision and layer contents before applying to another kit.

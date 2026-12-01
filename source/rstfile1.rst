.. START:section:0:0
Adding Custom Users, Groups and File Permissions
================================================

.. END:section:0:0

.. START:section:0:1
Purpose and scope
=================

.. END:section:0:1

.. START:main_content:0:1
Create a dedicated runtime identity and assign controlled ownership and permissions to application data and device access.

.. END:main_content:0:1

.. START:section:0:2
Customer questions covered
==========================

.. END:section:0:2

.. START:main_content:0:2
| How do I create users and groups in a recipe?
| How do I set file ownership and modes?
| How should an application access devices without running as root?

.. END:main_content:0:2

.. START:section:0:3
Before you start
================

.. END:section:0:3

.. START:main_content:0:3
| The application package and its runtime file layout are known.
| The selected image uses the expected user/group database and init system.
| Device access requirements are documented.

.. END:main_content:0:3

.. START:tip:0:3:0

.. tip::

   **Important:** Examples are release-dependent starting points. Replace placeholders and validate syntax, package names, paths and supported features against the selected PHYTEC BSP.

.. END:tip:0:3:0

.. START:section:0:4
Step-by-step procedure
======================

.. END:section:0:4

Use the useradd class
---------------------

Declare the package that owns the account creation and define the group/user parameters. The example creates a system account with no interactive login; adapt shell and home policy.

.. START:code:0:4:1

.. code-block:: console

   inherit useradd
   
   USERADD_PACKAGES = "${PN}"
   GROUPADD_PARAM:${PN} = "--system customer"
   USERADD_PARAM:${PN} = "--system --gid customer --home-dir /var/lib/customer --no-create-home --shell /sbin/nologin customer"

.. END:code:0:4:1

Set ownership and permissions at install time
---------------------------------------------

Install immutable application files with root ownership and restrictive modes. Create writable state directories using a supported tmpfiles or package install mechanism, depending on the BSP policy.

Grant device access narrowly
----------------------------

Prefer a dedicated group and udev rule for a specific device over broad world-writable permissions. Add the service user to only the groups it needs.

Verify account and file metadata
--------------------------------

Build the package/image and check the target's account database, directory ownership, file mode and service identity.

.. START:code:0:4:5

.. code-block:: console

   id customer
   getent passwd customer
   getent group customer
   stat -c '%U:%G %a %n' /usr/bin/customer-app
   ps -o user,group,args -C customer-app

.. END:code:0:4:5

Test access as the service user
-------------------------------

Run the application under its configured user and verify it can access only the required paths and devices.

.. START:section:0:5
Expected result / verification
==============================

.. END:section:0:5

.. START:main_content:0:5
| The account and group are created by the package installation process.
| Application files have the expected owner and mode; writable state is limited to designated directories.
| The service works without unnecessary root privileges.

.. END:main_content:0:5

.. START:section:0:6
Common symptoms and corrective actions
======================================

.. END:section:0:6

.. START:table:0:6:0

.. csv-table::
   :header: "Symptom", "What to check / corrective action"

   "User does not exist", "Check USERADD_PACKAGES and package installation order; inspect package post-install logs."
   "Group ID conflict", "Avoid fixed numeric IDs unless product policy requires them; coordinate IDs across packages."
   "Permission denied on device", "Check udev rule, device group, ACL and service supplementary groups."
   "Read-only filesystem prevents writes", "Use a designated persistent/volatile data location supported by the image design."

.. END:table:0:6:0

.. START:section:0:7
BSP and product cautions
========================

.. END:section:0:7

.. START:main_content:0:7
Avoid chmod 777 and broad device permissions. Ensure user/group creation is deterministic across package upgrades and compatible with read-only root filesystem policies.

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

AM62x worked example — users and permissions
--------------------------------------------

| **Create a non-root application account**
| In the application recipe use inherit useradd and define USERADD_PACKAGES = "${PN}" plus GROUPADD_PARAM:${PN} and USERADD_PARAM:${PN}. Example: GROUPADD_PARAM:${PN} = "--system customer"; USERADD_PARAM:${PN} = "--system -g customer -d /var/lib/customer -s /sbin/nologin customer". Add the required directories with install -d and correct ownership in do_install.

| **Verify on target**
| id customer; getent group customer; stat -c "%U:%G %a %n" /var/lib/customer. Avoid running the application as root unless hardware access requirements explicitly justify it.

| **PHYTEC release-specific reference**
| Use the PD23.2.1 release notes and BSP development guide for authoritative release-specific settings. The examples above are tailored to the KPB-07124-002.A0 default kit; confirm hardware revision and layer contents before applying to another kit.

.. START:section:0:0
Adding an Out-of-Tree Kernel Module
===================================

.. END:section:0:0

.. START:section:0:1
Purpose and scope
=================

.. END:section:0:1

.. START:main_content:0:1
Build and package an external Linux kernel module using the kernel build artifacts from the exact PHYTEC BSP.

.. END:main_content:0:1

.. START:section:0:2
Customer questions covered
==========================

.. END:section:0:2

.. START:list:0:2:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["How do I write a recipe for an external module?", "How do I include and load the module?", "Why do vermagic or unresolved-symbol errors occur?"]}

- How do I write a recipe for an external module?
- How do I include and load the module?
- Why do vermagic or unresolved-symbol errors occur?

.. END:list:0:2:0

.. START:section:0:3
Before you start
================

.. END:section:0:3

.. START:list:0:3:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Kernel source and configuration/build artifacts matching the BSP image.", "A module source tree using the Linux kbuild interface.", "Correct module licence and source provenance."]}

- Kernel source and configuration/build artifacts matching the BSP image.
- A module source tree using the Linux kbuild interface.
- Correct module licence and source provenance.

.. END:list:0:3:0

.. START:tip:0:3:1

.. tip::

   **Important:** Examples are release-dependent starting points. Replace placeholders and validate syntax, package names, paths and supported features against the selected PHYTEC BSP.

.. END:tip:0:3:1

.. START:section:0:4
Step-by-step procedure
======================

.. END:section:0:4

Prepare the module source
-------------------------

A typical external module has a kbuild Makefile and one or more source files. The module must use the kernel APIs and configuration shipped in the target BSP.

.. START:code:0:4:1

.. code-block:: console

   # Makefile
   obj-m := customer_driver.o
   
   # Example build rule (normally invoked by the kernel build system)
   all:
    $(MAKE) -C $(KERNEL_SRC) M=$(PWD) modules
   
   clean:
    $(MAKE) -C $(KERNEL_SRC) M=$(PWD) clean

.. END:code:0:4:1

Create a module recipe
----------------------

Build the module recipe and inspect its output packages. The module class normally handles kernel-module packaging conventions; do not hard-code a package name until you have checked the generated output.

.. START:code:0:4:3

.. code-block:: console

   bitbake <module-recipe>
   oe-pkgdata-util list-pkgs | grep -i customer
   oe-pkgdata-util list-pkg-files <actual-module-package>

.. END:code:0:4:3

Add the module to the image
---------------------------

Add the generated kernel-module package to the image or a packagegroup. If automatic loading is required, add a modules-load configuration file or use the BSP-supported mechanism after checking module dependencies.

Verify on the target
--------------------

Compare the running kernel release and module vermagic. Load the module using modprobe where possible, then inspect kernel messages.

.. START:code:0:4:6

.. code-block:: console

   uname -r
   modinfo customer_driver
   modprobe customer_driver
   lsmod | grep customer
   dmesg | tail -100

.. END:code:0:4:6

.. START:section:0:5
Expected result / verification
==============================

.. END:section:0:5

.. START:main_content:0:5
| The module recipe builds against the intended kernel recipe and configuration.
| The module package is present in the image and its vermagic matches the running kernel.
| modprobe succeeds and the driver probes the intended hardware without kernel errors.

.. END:main_content:0:5

.. START:section:0:7
Common symptoms and corrective actions
======================================

.. END:section:0:7

.. START:table:0:7:0

.. csv-table::
   :header: "Symptom", "What to check / corrective action"

   "Invalid module format", "Compare uname -r with modinfo vermagic; rebuild against the exact BSP kernel build."
   "Unknown symbol", "Check kernel configuration, exported symbols, module dependencies and symbol-versioning settings."
   "Module package not found", "Inspect generated packages with oe-pkgdata-util; package names can include a kernel version."
   "Module loads but device does not bind", "Check device-tree compatible strings, bus enumeration, modalias, probe logs and hardware wiring."

.. END:table:0:7:0

.. START:section:0:8
BSP and product cautions
========================

.. END:section:0:8

.. START:main_content:0:8
Never force-load a module built for a different kernel ABI. A successful compilation on the host does not establish compatibility with the PHYTEC target kernel.

.. END:main_content:0:8

.. START:section:0:9
When to contact PHYTEC support
==============================

.. END:section:0:9

.. START:main_content:0:9
Provide the exact board/SOM and carrier-board revision; BSP release/tag and repository revisions; host/container OS; MACHINE and DISTRO values; complete command and relevant task log or serial-console output; steps already attempted; and whether the issue reproduces on an unmodified PHYTEC reference image.

.. END:main_content:0:9

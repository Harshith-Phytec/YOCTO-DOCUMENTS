.. START:section:0:0
Adding Python Packages
======================

.. END:section:0:0

.. START:section:0:1
Purpose and scope
=================

.. END:section:0:1

.. START:main_content:0:1
Add Python runtime components to a PHYTEC Yocto image using existing recipes where possible and reproducible recipes for custom modules.

.. END:main_content:0:1

.. START:section:0:2
Customer questions covered
==========================

.. END:section:0:2

.. START:main_content:0:2
| How do I identify the package name for a Python module?
| When should I use an existing recipe versus create one?
| How do I test Python imports on the target?

.. END:main_content:0:2

.. START:section:0:3
Before you start
================

.. END:section:0:3

.. START:main_content:0:3
| A BSP layer set that provides the required Python recipe.
| The Python major/minor version used by the target image.
| Package licence, source URL and dependency information.

.. END:main_content:0:3

.. START:tip:0:3:0

.. tip::

   **Important:** Examples are release-dependent starting points. Replace placeholders and validate syntax, package names, paths and supported features against the selected PHYTEC BSP.

.. END:tip:0:3:0

.. START:section:0:4
Step-by-step procedure
======================

.. END:section:0:4

Search existing recipes first
-----------------------------

Use bitbake-layers and recipe search to find a package already provided by the BSP or an enabled layer. Yocto package names often use python3- prefixes and may differ from pip distribution names.

.. START:code:0:4:1

.. code-block:: console

   bitbake-layers show-recipes '*python3*'
   bitbake-layers show-recipes | grep -i <module-name>

.. END:code:0:4:1

Add the runtime package
-----------------------

Add the actual output package to the image or packagegroup. Use IMAGE_INSTALL for image composition; use RDEPENDS in an application recipe when the Python module is a runtime dependency of that application.

.. START:code:0:4:4

.. code-block:: console

   IMAGE_INSTALL:append = " python3-<module-package>"
   # In an application recipe:
   # RDEPENDS:${PN} += "python3-<module-package>"

.. END:code:0:4:4

Create a recipe only when needed
--------------------------------

For a new Python project, prefer the class and recipe pattern supported by the selected Yocto series (for example setuptools3 or the current Python packaging workflow). Include accurate licence checksums and runtime dependencies; do not assume pip install on the target is the production integration path.

Handle PyPI sources reproducibly
--------------------------------

Use the layer's supported PyPI fetcher conventions or a pinned source archive and checksum. Pin versions and record transitive dependencies. Avoid fetching arbitrary latest packages during image construction.

Build and verify
----------------

Build the recipe/image and test the import using the target interpreter. Confirm the import name may differ from the distribution/package name.

.. START:code:0:4:8

.. code-block:: console

   bitbake <python-recipe>
   bitbake <image-target>
   python3 -c 'import <python_module>; print(<python_module>.__file__)'
   python3 -m pip list  # only if pip is intentionally included

.. END:code:0:4:8

.. START:section:0:6
Expected result / verification
==============================

.. END:section:0:6

.. START:main_content:0:6
| The Python recipe is available and builds for the target architecture.
| The runtime package appears in the image manifest.
| The target Python interpreter imports the module successfully and application tests pass.

.. END:main_content:0:6

.. START:section:0:7
Common symptoms and corrective actions
======================================

.. END:section:0:7

.. START:table:0:7:0

.. csv-table::
   :header: "Symptom", "What to check / corrective action"

   "Nothing PROVIDES python3-...", "Search recipe and output package names; confirm the providing layer is enabled."
   "ImportError on target", "Check package split, Python ABI/version, module import name and missing transitive dependencies."
   "pip works manually but image build fails", "Package dependencies in BitBake recipes; do not rely on target-side manual installation."
   "Build fetches unpinned content", "Pin source version and checksum; ensure offline/reproducible fetch support."

.. END:table:0:7:0

.. START:section:0:8
BSP and product cautions
========================

.. END:section:0:8

.. START:main_content:0:8
Python package naming, packaging classes and PyPI fetcher behavior vary by Yocto release. Verify against the active branch and preserve licence and dependency metadata

.. END:main_content:0:8

.. START:section:0:9
When to contact PHYTEC support
==============================

.. END:section:0:9

.. START:main_content:0:9
Provide the exact board/SOM and carrier-board revision; BSP release/tag and repository revisions; host/container OS; MACHINE and DISTRO values; complete command and relevant task log or serial-console output; steps already attempted; and whether the issue reproduces on an unmodified PHYTEC reference image.

.. END:main_content:0:9

.. START:section:0:10
AM62x implementation example
============================

.. END:section:0:10

AM62x worked example — Python packages
--------------------------------------

| **Install a Python runtime/package**
| For a Python application, add the runtime and individual modules to a package group or image append. Example: IMAGE_INSTALL:append = " python3-core python3-modules python3-requests". Package names are recipe/package split names; verify them with bitbake-layers show-recipes | grep -i python and oe-pkgdata-util list-pkgs | grep python3-requests.

| **Build and verify**
| bitbake phytec-qt5demo-image. On the target: python3 --version; python3 -c "import requests; print(requests.__version__)". If a module is not available, add its recipe and dependencies to the customer layer rather than installing it manually on the target.

| **PHYTEC release-specific reference**
| Use the PD23.2.1 release notes and BSP development guide for authoritative release-specific settings. The examples above are tailored to the KPB-07124-002.A0 default kit; confirm hardware revision and layer contents before applying to another kit.

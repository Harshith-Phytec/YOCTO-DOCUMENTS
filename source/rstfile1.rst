.. START:section:0:0
1. Purpose
==========

.. END:section:0:0

.. START:main_content:0:0
A custom layer stores customer-specific recipes, patches, configuration and application metadata separately from vendor BSP layers. This makes changes easier to review, reproduce and carry forward when a PHYTEC BSP is updated.

.. END:main_content:0:0

.. START:section:0:1
2. Before creating a layer
==========================

.. END:section:0:1

.. START:list:0:1:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Build and initialize the exact PHYTEC BSP release first.", "Check whether an existing layer already provides the needed functionality. Verify that its branch supports the BSP Yocto release and dependencies.", "Use a version-controlled source tree and keep a record of MACHINE, DISTRO and the manifest/tag."]}

- Build and initialize the exact PHYTEC BSP release first.
- Check whether an existing layer already provides the needed functionality. Verify that its branch supports the BSP Yocto release and dependencies.
- Use a version-controlled source tree and keep a record of MACHINE, DISTRO and the manifest/tag.

.. END:list:0:1:0

.. START:section:0:2
3. Create and enable a custom layer
===================================

.. END:section:0:2

.. START:code:0:2:0

.. code-block:: console

   $ cd "$BUILDDIR"
   $ bitbake-layers create-layer "$BUILDDIR/../sources/meta-customer"
   $ bitbake-layers add-layer "$BUILDDIR/../sources/meta-customer"
   $ bitbake-layers show-layers

.. END:code:0:2:0

Replace meta-customer with your layer name and use the directory layout from the BSP guide. The create-layer command generates a starter layer and example recipe. Do not run these commands until the PHYTEC build environment is initialized.

.. START:section:0:3
4. Check layer compatibility
============================

.. END:section:0:3

.. START:list:0:3:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Open meta-customer/conf/layer.conf and confirm the BBPATH and BBFILES patterns include the layer recipes and appends.", "Set LAYERSERIES_COMPAT_meta-customer to the Yocto series supported by the layer and BSP; do not copy a codename from another release.", "Add dependencies only when needed and ensure each dependent layer is present and compatible.", "Review the build log for parsing warnings after adding the layer."]}

- Open meta-customer/conf/layer.conf and confirm the BBPATH and BBFILES patterns include the layer recipes and appends.
- Set LAYERSERIES_COMPAT_meta-customer to the Yocto series supported by the layer and BSP; do not copy a codename from another release.
- Add dependencies only when needed and ensure each dependent layer is present and compatible.
- Review the build log for parsing warnings after adding the layer.

.. END:list:0:3:0

**Verification commands**

.. START:code:0:3:2

.. code-block:: console

   $ bitbake-layers show-layers
   $ bitbake-layers show-recipes
   $ bitbake-layers show-appends

.. END:code:0:3:2

.. START:section:0:4
5. Add a recipe extension (.bbappend)
=====================================

.. END:section:0:4

.. START:main_content:0:4
Use a .bbappend when extending an existing vendor recipe. The base of the append filename must match the recipe name; a version wildcard is useful only when the same change is intended for the matching recipe versions.

.. END:main_content:0:4

.. START:code:0:4:0

.. code-block:: console

   meta-customer/
   ├── conf/
   │   └── layer.conf
   └── recipes-kernel/
       └── linux/
           ├── linux-phytec_%.bbappend
           └── linux-phytec/
               └── my-change.patch

.. END:code:0:4:0

**Example contents of linux-phytec_%.bbappend**

.. START:code:0:4:2

.. code-block:: bash

   FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:" 
   SRC_URI:append = " file://my-change.patch"

.. END:code:0:4:2

.. START:important:0:4:3

.. important::

   The example above is schematic. Replace linux-phytec with the real recipe name in the selected BSP and place the patch under the matching FILESEXTRAPATHS directory. Check the exact PHYTEC documentation before adopting a wildcard across releases.

.. END:important:0:4:3

.. START:section:0:5
6. Validate the layer and its changes
=====================================

.. END:section:0:5

.. START:list:0:5:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Confirm that the expected layer appears in show-layers and the .bbappend appears in show-appends.", "Inspect the final recipe metadata to confirm the file or variable is included.", "Build the affected recipe first; then rebuild the image target if the change affects the root filesystem or deployed image.", "Commit the layer and its source changes to version control. Test from a fresh workspace before sharing with a customer."]}

- Confirm that the expected layer appears in show-layers and the .bbappend appears in show-appends.
- Inspect the final recipe metadata to confirm the file or variable is included.
- Build the affected recipe first; then rebuild the image target if the change affects the root filesystem or deployed image.
- Commit the layer and its source changes to version control. Test from a fresh workspace before sharing with a customer.

.. END:list:0:5:0

.. START:code:0:5:1

.. code-block:: console

   $ bitbake-layers show-appends
   $ bitbake -e <recipe> | grep -E '^(PN|PV|SRC_URI|FILESEXTRAPATHS|WORKDIR)='
   $ bitbake <recipe>
   $ bitbake <image-target>

.. END:code:0:5:1

.. START:section:0:6
7. Common issues and checks
===========================

.. END:section:0:6

.. START:table:0:6:0

.. csv-table:: Table 1. Common issues and checks
   :header: "Symptom", "What to check"
   :align: center
   :class: align-center

   "Layer not found", "Confirm path, conf/layer.conf and that add-layer ran from the initialized build environment."
   "Layer compatibility warning", "Set the supported Yocto series in LAYERSERIES_COMPAT; verify dependent layer branches."
   ".bbappend is not applied", "Compare recipe name/version, run show-appends, check BBFILES and layer inclusion."
   "Patch file not found", "Check FILESEXTRAPATHS, directory names, case and SRC_URI spelling."
   "Recipe masked/overridden", "Run show-overlayed, inspect priorities and BBMASK; avoid changing priority without understanding the provider selection."

.. END:table:0:6:0

Best practices
--------------

.. START:list:0:6:2

.. LIST_META: {"type": "bullet", "head": "", "items": ["Do not edit meta-phytec or other vendor layers directly for production customizations.", "Keep patches, configuration and custom recipes under version control.", "Keep layer compatibility, licensing and dependencies correct.", "On BSP upgrades, review each append and patch; a wildcard filename does not guarantee a patch applies to a new source version."]}

- Do not edit meta-phytec or other vendor layers directly for production customizations.
- Keep patches, configuration and custom recipes under version control.
- Keep layer compatibility, licensing and dependencies correct.
- On BSP upgrades, review each append and patch; a wildcard filename does not guarantee a patch applies to a new source version.

.. END:list:0:6:2

.. START:section:0:7
8. Official references
======================

.. END:section:0:7

.. START:main_content:0:7
PHYTEC – Create a Custom Meta-Layer for phyCORE-AM64x: `PHYTEC Documentation <https://docs.phytec.com/>`_

PHYTEC – Create a Custom Meta-Layer for phyCORE-AM62x: `PHYTEC Documentation <https://docs.phytec.com/>`_

PHYTEC – Modify the BSP: `PHYTEC BSP Modification Guide <https://docs.phytec.com/projects/yocto-phycore-am62x/en/latest/developingwithyocto/modifyBSP.html>`_

Yocto Project Reference Manual: `Yocto Project Reference Manual <https://docs.yoctoproject.org/5.2.4/ref-manual/index.html>`_

.. END:main_content:0:7

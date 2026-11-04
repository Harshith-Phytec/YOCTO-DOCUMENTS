.. START:section:0:0
Check whether the package is already available
==============================================

.. END:section:0:0

.. START:list:0:0:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Initialize the correct PHYTEC BSP build environment and identify the image target and MACHINE.", "Check the generated image manifest to see what is already included.", "If the package is not in the manifest, search available recipes and confirm the runtime package name."]}

1. Initialize the correct PHYTEC BSP build environment and identify the image target and MACHINE.
2. Check the generated image manifest to see what is already included.
3. If the package is not in the manifest, search available recipes and confirm the runtime package name.

.. END:list:0:0:0

.. START:code:0:0:1

.. code-block:: console

   # List recipes known to BitBake
   $ bitbake -s | grep -i <search-term>
   # Find the active image deploy directory (if available in this BSP)
   $ bitbake -e <image-target> | grep ^DEPLOY_DIR_IMAGE=
   # Inspect the corresponding .manifest file in the deploy directory

.. END:code:0:0:1

A recipe name and package name are not always the same. One recipe can produce several packages (for example, a main package, a development package, debug symbols or separate command-line utilities). Use the manifest and package data for the selected BSP to confirm the correct package name.

.. START:section:0:1
Add a package for a quick test
==============================

.. END:section:0:1

.. START:main_content:0:1
| For a local experiment, append the package name to the build configuration. The leading space is required when appending
| to a space-separated list.

.. END:main_content:0:1

.. START:code:0:1:0

.. code-block:: console

   # In $BUILDDIR/conf/local.conf (temporary experiment)
   IMAGE_INSTALL:append = " <package-name>"
   # Build the full image target, not only the package recipe
   $ bitbake <image-target>

.. END:code:0:1:0

.. START:note:0:1:1

.. note::

   | **Best practice:** For a maintained product image, place the change in a custom image recipe or package group in a
   | custom layer rather than relying on a workstation-specific local.conf.

.. END:note:0:1:1

.. START:section:0:2
Confirm the package is included
===============================

.. END:section:0:2

.. START:list:0:2:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Wait for the image target to complete successfully.", "Open the new image manifest and search for the exact package name.", "Boot the image or update the target using the documented PHYTEC flashing method.", "On the target, run the application or check the installed file/service using the package documentation."]}

1. Wait for the image target to complete successfully.
2. Open the new image manifest and search for the exact package name.
3. Boot the image or update the target using the documented PHYTEC flashing method.
4. On the target, run the application or check the installed file/service using the package documentation.

.. END:list:0:2:0

.. START:code:0:2:1

.. code-block:: console

   $ grep -i '<package-name>' <image-manifest-file>
   # On target, examples (use the correct command/path for the package):
   $ command -v <program-name>
   $ ls -l <expected-file-path>
   $ systemctl status <service-name>

.. END:code:0:2:1

.. START:section:0:3
If the package is not present
=============================

.. END:section:0:3

.. START:table:0:3:0

.. csv-table:: Common Yocto Troubleshooting Symptoms
   :header: "Symptom", "What to check"
   :widths: 30, 70
   :align: center

   "No recipe found", "Check enabled layers and compatible branches; search using ``bitbake -s``; add a suitable layer or create a recipe if needed."
   "Recipe builds but package missing", "Confirm the correct package name, package splitting, ``FILES``, ``PACKAGES`` and output manifest."
   "Image build did not change", "Verify the intended image target/build directory and ensure that ``local.conf`` belongs to the active build."
   "Application runs on host but not target", "Check target architecture, shared libraries, runtime dependencies, execution permissions and configuration files."
   "Dependency resolution fails", "Inspect the first package-manager/rootfs error and add the correct ``RDEPENDS`` or install the required runtime package."

.. END:table:0:3:0

.. START:section:0:4
Make the change maintainable
============================

.. END:section:0:4

.. START:list:0:4:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Prefer a dedicated image recipe or package group for a product feature set.", "Keep temporary debug tools out of production images unless there is an explicit requirement.", "Check license and security implications before adding third-party software.", "Do not assume installing a package automatically enables its service; inspect its configuration and systemd/init integration."]}

- Prefer a dedicated image recipe or package group for a product feature set.
- Keep temporary debug tools out of production images unless there is an explicit requirement.
- Check license and security implications before adding third-party software.
- Do not assume installing a package automatically enables its service; inspect its configuration and systemd/init integration.

.. END:list:0:4:0

.. START:list:0:4:1

.. LIST_META: {"type": "bullet", "head": "Verification checklist", "items": ["The image target built successfully.", "The expected package appears in the new manifest.", "The actual image was deployed using the correct board procedure.", "The application/service works on the target, with its runtime dependencies present."]}

.. container:: spx-list-head

    **Verification checklist**

- The image target built successfully.
- The expected package appears in the new manifest.
- The actual image was deployed using the correct board procedure.
- The application/service works on the target, with its runtime dependencies present.

.. END:list:0:4:1

.. START:section:0:5
When to contact PHYTEC support
==============================

.. END:section:0:5

.. START:main_content:0:5
| If the steps do not resolve the issue, provide the exact SOM and carrier-board name/revision, BSP release/tag, MACHINE
| and DISTRO, modified layers/recipes, command executed, complete relevant build log, and steps already attempted.
| Redact passwords, access tokens, private keys and customer-sensitive information. Provide image target, package/recipe
| name, relevant manifest lines, rootfs/package-manager error and the BSP release.

.. END:main_content:0:5

Official references
~~~~~~~~~~~~~~~~~~~

**PHYTEC BSP Customization Documentation**

`Modifying the BSP – phyCORE-AM62x <https://docs.phytec.com/projects/yocto-phycore-am62x/en/latest/developingwithyocto/modifyBSP.html>`_

`Modifying the BSP – phyCORE-i.MX 7 <https://docs.phytec.com/projects/yocto-phycore-imx7/en/latest/developingwithyocto/modifyBSP.html>`_

**Yocto Project Reference**

`Yocto Project Reference Manual <https://docs.yoctoproject.org/ref-manual/>`_

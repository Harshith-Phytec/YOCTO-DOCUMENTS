Purpose and customer questions
==============================

``devtool`` provides a controlled workspace for modifying, building, testing
and exporting changes to a Yocto recipe. It helps avoid editing the source
fetched under ``tmp/work``, which can be regenerated during builds or cleaning
operations.

1. Check the current workspace
------------------------------

Run these commands inside the initialized PHYTEC build environment:

.. code-block:: sh

   devtool --help
   devtool status
   bitbake-layers show-layers

Confirm that the recipe exists and that your custom layer is enabled before
beginning.

2. Modify an existing recipe
----------------------------

Start a workspace for the recipe and check its status:

.. code-block:: sh

   devtool modify <recipe-name>
   devtool status

* Use the recipe name, not the ``.bb`` filename with its version or extension.
* After the command completes, locate the source under the build directory's
  workspace, typically ``workspace/sources/<recipe-name>``.
* Make a backup or commit a baseline before editing. Review existing patches
  and recipe metadata so you understand the source state.

Then inspect the source repository and your changes:

.. code-block:: sh

   cd "$BUILDDIR/workspace/sources/<recipe-name>"
   git status
   # Edit source files, then inspect the diff
   git diff

3. Build and test the change
----------------------------

Build the recipe in the workspace:

.. code-block:: sh

   devtool build <recipe-name>

Check the task summary and fix the earliest meaningful failure. If a target
test is supported, the workspace build may be deployed to a network-connected
board using the documented ``devtool deploy-target`` workflow. The target must
run compatible software and expose SSH. Do not use workspace deployment as a
production installation procedure.

.. code-block:: sh

   devtool deploy-target <recipe-name> root@<target-ip>
   # Only if supported and SSH is configured on the target

4. Export changes to a custom layer
-----------------------------------

#. Inspect and test the source diff. Stage and commit the intended changes in
   the workspace Git repository; do not include temporary files.
#. Run ``devtool finish`` with the target recipe and your own layer path.
   Review the resulting patch and ``.bbappend`` before committing it to the
   layer.
#. Reset or finish the workspace only after the changes are preserved in
   version control. Test the normal BitBake build without relying on the
   devtool workspace.

.. code-block:: sh

   git status
   git add <changed-files>
   git commit -m "Describe the recipe change"
   devtool finish <recipe-name> <path-to-meta-customer>
   bitbake-layers show-appends
   bitbake <recipe-name>

5. Common problems and checks
-----------------------------

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Symptom
     - What to check
   * - Recipe not found
     - Confirm the layer is enabled and use
       ``bitbake-layers show-recipes | grep <name>``.
   * - Source changes are not used
     - Check ``devtool status`` and the workspace source path. Avoid editing
       ``tmp/work`` or another checkout.
   * - Deploy-target fails
     - Check the target IP, SSH credentials, network reachability and target
       compatibility. Use a full image/update for changes that cannot be
       safely deployed this way.
   * - ``devtool finish`` does not include changes
     - Ensure the intended changes are committed in the workspace Git
       repository; inspect generated files and the diff.
   * - Build only works in workspace
     - Verify the ``devtool finish`` output, custom layer inclusion and
       ``show-appends``; build the recipe from the normal layer metadata.

Before you reset the workspace
------------------------------

``devtool reset <recipe-name>`` removes that recipe from the active workspace
and restores normal recipe handling. Review the current ``git status`` and
preserve any work first. Do not use reset as a generic fix for a build error.

Verification checklist
----------------------

* The recipe builds successfully with ``devtool``.
* The target test passes where applicable.
* Changes are committed and exported to the custom layer.
* The normal BitBake build uses the saved layer changes rather than the
  temporary workspace.

When to contact PHYTEC support
------------------------------

If these steps do not resolve the issue, provide the exact SOM and
carrier-board name/revision, BSP release/tag, ``MACHINE`` and ``DISTRO``,
modified layers/recipes, command executed, complete relevant build log, and
steps already attempted.

Redact passwords, access tokens, private keys and customer-sensitive
information. Provide ``devtool status``, the recipe name/version, workspace
Git diff/status, generated ``.bbappend``/patch files and the first relevant
task log.

Official references
-------------------

* PHYTEC: Modify the BSP - devtool workflow
* Yocto Project: Using the devtool command-line tool
* Yocto Project: devtool Quick Reference

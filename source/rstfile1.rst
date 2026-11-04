.. START:section:0:0
Developing and Testing Recipe Changes Using devtool
===================================================

.. END:section:0:0

Purpose and customer questions
------------------------------

| devtool provides a controlled workspace for modifying, building, testing and exporting changes to a Yocto recipe. It helps avoid editing
| the source fetched under tmp/work, which can be regenerated during builds or cleaning operations.

.. START:section:0:1
Check the current workspace
===========================

.. END:section:0:1

.. START:code:0:1:0

.. code-block:: console

   devtool --help
   devtool status
   bitbake-layers show-layers

.. END:code:0:1:0

| Run commands inside the initialized PHYTEC build environment. Confirm that the recipe exists and that your custom layer
| is enabled before beginning.

.. START:section:0:2
Modify an existing recipe
=========================

.. END:section:0:2

.. START:code:0:2:0

.. code-block:: console

   devtool modify <recipe-name>
   devtool status

.. END:code:0:2:0

.. START:list:0:2:1

.. LIST_META: {"type": "auto", "head": "", "items": ["Use the recipe name, not the .bb filename with version/extension.", "After the command completes, locate the source under the build directory workspace, typically workspace/sources/<recipe-name>.", "Make a backup or commit a baseline before editing. Review existing patches and recipe metadata so you understand the source state."]}

1. Use the recipe name, not the .bb filename with version/extension.
2. After the command completes, locate the source under the build directory workspace, typically workspace/sources/<recipe-name>.
3. Make a backup or commit a baseline before editing. Review existing patches and recipe metadata so you understand the source state.

.. END:list:0:2:1

.. START:code:0:2:2

.. code-block:: console

   cd "$BUILDDIR/workspace/sources/<recipe-name>"
   git status
   # Edit source files, then inspect the diff
   git diff

.. END:code:0:2:2

.. START:section:0:3
Build and test the change
=========================

.. END:section:0:3

.. START:code:0:3:0

.. code-block:: console

   devtool build <recipe-name>

.. END:code:0:3:0

| Check the task summary and fix the earliest meaningful failure. If a target test is supported, the workspace build may be
| deployed to a network-connected board using the documented devtool deploy-target workflow; the target must run
| compatible software and expose SSH. Do not use workspace deployment as a production installation procedure.

.. START:code:0:3:2

.. code-block:: console

   devtool deploy-target <recipe-name> root@<target-ip>
   # Only if supported and SSH is configured on the target

.. END:code:0:3:2

.. START:section:0:4
Export changes to a custom layer
================================

.. END:section:0:4

.. START:list:0:4:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Inspect and test the source diff. Stage and commit the intended changes in the workspace Git repository; do not include temporary files.", "Run devtool finish with the target recipe and your own layer path. Review the resulting patch/.bbappend before committing it to the layer.", "Reset or finish the workspace only after the changes are preserved in version control. Test the normal BitBake build without relying on the devtool workspace."]}

1. Inspect and test the source diff. Stage and commit the intended changes in the workspace Git repository; do not include temporary files.
2. Run devtool finish with the target recipe and your own layer path. Review the resulting patch/.bbappend before committing it to the layer.
3. Reset or finish the workspace only after the changes are preserved in version control. Test the normal BitBake build without relying on the devtool workspace.

.. END:list:0:4:0

.. START:code:0:4:1

.. code-block:: console

   git status
   git add <changed-files>
   git commit -m "Describe the recipe change"
   devtool finish <recipe-name> <path-to-meta-customer>
   bitbake-layers show-appends
   bitbake <recipe-name>

.. END:code:0:4:1

.. START:section:0:5
Common problems and checks
==========================

.. END:section:0:5

.. START:table:0:5:0

.. csv-table::
   :header: "Symptom", "What to check"

   "Recipe not found", "Confirm the layer is enabled and use bitbake-layers show-recipes | grep <name>."
   "Source changes are not used", "Check devtool status and the workspace source path; avoid editing tmp/work or another checkout."
   "Deploy-target fails", "Check target IP, SSH credentials, network reachability and target compatibility; use a full image/update for changes that cannot be safely deployed this way."
   "devtool finish does not include changes", "Ensure intended changes are committed in the workspace Git repository; inspect generated files and diff."
   "Build only works in workspace", "Verify devtool finish output, custom layer inclusion and show-appends; build the recipe from the normal layer metadata."

.. END:table:0:5:0

| **Before you reset the workspace**
| devtool reset <recipe-name> removes that recipe from the active workspace and restores normal recipe handling. Review the current
| git status and preserve any work first. Do not use reset as a generic fix for a build error.

**Verification checklist**

.. START:list:0:5:3

.. LIST_META: {"type": "bullet", "head": "", "items": ["The recipe builds successfully with devtool.", "The target test passes where applicable.", "Changes are committed and exported to the custom layer.", "The normal BitBake build uses the saved layer changes rather than the temporary workspace."]}

- The recipe builds successfully with devtool.
- The target test passes where applicable.
- Changes are committed and exported to the custom layer.
- The normal BitBake build uses the saved layer changes rather than the temporary workspace.

.. END:list:0:5:3

| **When to contact PHYTEC support**
| If the steps do not resolve the issue, provide the exact SOM and carrier-board name/revision, BSP release/tag, MACHINE
| and DISTRO, modified layers/recipes, command executed, complete relevant build log, and steps already attempted.
| Redact passwords, access tokens, private keys and customer-sensitive information. Provide devtool status, recipe
| name/version, workspace git diff/status, generated .bbappend/patch files and the first relevant task log.

| **Official references**
| https://docs.phytec.com/projects/yocto-phycore-imx7/en/latest/developingwithyocto/modifyBSP.html
| https://docs.yoctoproject.org/current/dev-manual/devtool.html
| https://docs.yoctoproject.org/ref-manual/devtool-reference.html

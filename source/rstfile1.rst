.. START:section:0:0
Overview
========

.. END:section:0:0

.. START:list:0:0:0

.. LIST_META: {"type": "bullet", "head": "Questions covered", "items": ["Why is my Yocto build failing with \"No space left on device\" or inode exhaustion?", "What are tmp, downloads and sstate-cache, and which data can be safely removed?", "What is the difference between bitbake clean, cleansstate and cleanall?", "How can I reuse downloads and sstate cache to speed up subsequent builds?", "How do I reduce the generated root filesystem/image size without removing required functionality?"]}

.. container:: spx-list-head

    **Questions covered**

- Why is my Yocto build failing with "No space left on device" or inode exhaustion?
- What are tmp, downloads and sstate-cache, and which data can be safely removed?
- What is the difference between bitbake clean, cleansstate and cleanall?
- How can I reuse downloads and sstate cache to speed up subsequent builds?
- How do I reduce the generated root filesystem/image size without removing required functionality?

.. END:list:0:0:0

.. START:list:0:0:1

.. LIST_META: {"type": "bullet", "head": " Before you start", "items": ["Record BSP release, build directory, host/container storage location, machine and image target.", "Stop BitBake before manually removing build data. Do not delete tmp, downloads or sstate-cache while a build is running or when another build shares those directories.", "Back up customer patches, custom layers,"]}

.. container:: spx-list-head

    **Before you start**

- Record BSP release, build directory, host/container storage location, machine and image target.
- Stop BitBake before manually removing build data. Do not delete tmp, downloads or sstate-cache while a build is running or when another build shares those directories.
- Back up customer patches, custom layers,

.. END:list:0:0:1

.. START:section:0:1
Check disk space, inodes and the actual Yocto paths
===================================================

.. END:section:0:1

.. START:code:0:1:0

.. code-block:: console

   # Host or container: check free space and inodes
   $ df -h
   $ df -i
   # After entering the initialized Yocto build environment:
   $ bitbake -e <image-name> | grep -E '^(TMPDIR|DL_DIR|SSTATE_DIR|DEPLOY_DIR_IMAGE|BUILDDIR)='
   # Check directory sizes (replace with the paths printed above)
   $ du -sh <TMPDIR> <DL_DIR> <SSTATE_DIR> 2>/dev/null

.. END:code:0:1:0

.. START:list:0:1:1

.. LIST_META: {"type": "bullet", "head": "", "items": ["tmp/TMPDIR contains recipe work directories, generated metadata and deploy output. It is normally rebuildable, but deleting it discards useful logs and intermediate work.", "DL_DIR stores downloaded source archives and Git mirror data. Keeping it avoids repeated network downloads.", "SSTATE_DIR stores reusable task output. Keeping it can significantly reduce rebuild time; deleting it forces more tasks to rebuild.", "When building inside Docker/Podman, check both container-visible paths and the host filesystem or volume that stores them. Docker storage usage can also be inspected with docker system df."]}

- tmp/TMPDIR contains recipe work directories, generated metadata and deploy output. It is normally rebuildable, but deleting it discards useful logs and intermediate work.
- DL_DIR stores downloaded source archives and Git mirror data. Keeping it avoids repeated network downloads.
- SSTATE_DIR stores reusable task output. Keeping it can significantly reduce rebuild time; deleting it forces more tasks to rebuild.
- When building inside Docker/Podman, check both container-visible paths and the host filesystem or volume that stores them. Docker storage usage can also be inspected with docker system df.

.. END:list:0:1:1

.. START:section:0:2
Choose the correct BitBake cleanup task
=======================================

.. END:section:0:2

.. START:table:0:2:0

.. csv-table:: BitBake cleanup commands
   :header: "Command", "What it removes / when to use"
   :align: center
   :class: align-center

   "bitbake -c clean <recipe>", "Removes the recipe work output from its work directory. Existing shared-state cache can still be reused on the next build. A reasonable first cleanup for a targeted recipe."
   "bitbake -c cleansstate <recipe>", "Removes recipe work output and its shared-state cache. Use only when stale/corrupt sstate is suspected or a rebuild without that recipe's sstate is specifically needed."
   "bitbake -c cleanall <recipe>", "Also removes downloaded source files for that recipe. Avoid as routine cleanup, especially with a shared DL_DIR or parallel builds. Prefer forcing fetch when the goal is simply to rerun the fetch task."
   "bitbake -f -c fetch <recipe>", "Forces the fetch task to run again without global cleanup."

.. END:table:0:2:0

.. START:note:0:2:1

.. note::

   | Do not start with cleanall or rm -rf. The Yocto Project cautions against routine cleanall use, particularly where download
   | directories are shared. A cleansstate operation against a shared SSTATE_DIR can also interfere with another build instance.

.. END:note:0:2:1

.. START:code:0:2:2

.. code-block:: console

   # Targeted examples (replace <recipe> with the actual recipe)
   $ bitbake -c clean <recipe>
   # Use only when required:
   $ bitbake -c cleansstate <recipe>
   # If the specific requirement is to retry source fetching:
   $ bitbake -f -c fetch <recipe>

.. END:code:0:2:2

.. START:section:0:3
Free space safely and preserve useful caches
============================================

.. END:section:0:3

.. START:list:0:3:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Check df -h and df -i first. If the filesystem is full, identify the largest directories with du; do not assume the Yocto build directory is the only consumer.", "Close active BitBake builds and identify whether DL_DIR or SSTATE_DIR is shared by other workspaces or users.", "Prefer targeted recipe cleanup. If the complete TMPDIR must be removed, ensure no build is running and understand that all task logs, work directories and generated deployment artifacts there will be lost.", "Keep downloads and sstate on persistent storage with enough capacity. Configure DL_DIR and SSTATE_DIR in a controlled build configuration when multiple builds need to share them; ensure concurrent access follows the build system's supported cache workflow.", "For container builds, use a persistent bind mount or volume for the source/build workspace and cache directories. Check host free space as well as container paths."]}

- Check df -h and df -i first. If the filesystem is full, identify the largest directories with du; do not assume the Yocto build directory is the only consumer.
- Close active BitBake builds and identify whether DL_DIR or SSTATE_DIR is shared by other workspaces or users.
- Prefer targeted recipe cleanup. If the complete TMPDIR must be removed, ensure no build is running and understand that all task logs, work directories and generated deployment artifacts there will be lost.
- Keep downloads and sstate on persistent storage with enough capacity. Configure DL_DIR and SSTATE_DIR in a controlled build configuration when multiple builds need to share them; ensure concurrent access follows the build system's supported cache workflow.
- For container builds, use a persistent bind mount or volume for the source/build workspace and cache directories. Check host free space as well as container paths.

.. END:list:0:3:0

.. START:section:0:4
Reduce image size and manage rootfs free space
==============================================

.. END:section:0:4

.. START:list:0:4:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Inspect the image recipe, IMAGE_INSTALL, IMAGE_FEATURES and package recommendations. Remove only packages confirmed unnecessary for the product; keep boot-critical firmware, kernel modules, network tools and diagnostics that the application requires.", "Review package splits and runtime dependencies. A large package may pull in additional libraries or recommends. Check package manifests and package data before changing dependencies.", "Use IMAGE_ROOTFS_EXTRA_SPACE when the target needs a defined amount of writable free space after image creation. IMAGE_ROOTFS_MAXSIZE can enforce a maximum rootfs size; the build fails when the computed image exceeds it.", "Remember that WIC partition sizes and layouts are also controlled by the BSP's .wks configuration. A rootfs-size setting alone may not change every partition or flash artifact."]}

- Inspect the image recipe, IMAGE_INSTALL, IMAGE_FEATURES and package recommendations. Remove only packages confirmed unnecessary for the product; keep boot-critical firmware, kernel modules, network tools and diagnostics that the application requires.
- Review package splits and runtime dependencies. A large package may pull in additional libraries or recommends. Check package manifests and package data before changing dependencies.
- Use IMAGE_ROOTFS_EXTRA_SPACE when the target needs a defined amount of writable free space after image creation. IMAGE_ROOTFS_MAXSIZE can enforce a maximum rootfs size; the build fails when the computed image exceeds it.
- Remember that WIC partition sizes and layouts are also controlled by the BSP's .wks configuration. A rootfs-size setting alone may not change every partition or flash artifact.

.. END:list:0:4:0

.. START:code:0:4:1

.. code-block:: bash

   # Inspect image sizing and package-related variables
   bitbake -e <image-name> | grep -E '^(IMAGE_INSTALL|IMAGE_FEATURES|IMAGE_ROOTFS_SIZE|IMAGE_ROOTFS_EXTRA_SPACE|
   IMAGE_ROOTFS_MAXSIZE|IMAGE_OVERHEAD_FACTOR)='
   # Example only: reserve 256 MiB additional rootfs space (value is KiB)
   IMAGE_ROOTFS_EXTRA_SPACE = "262144"
   # Example only: set a maximum rootfs size (value is KiB)
   # IMAGE_ROOTFS_MAXSIZE = "<maximum-size-in-KiB>"

.. END:code:0:4:1

.. START:caution:0:4:2

.. caution::

   | Do not copy the example sizes blindly. Choose values from the product’s flash/partition capacity, expected log/data
   | growth, update strategy and runtime requirements. Test the final artifact on the exact PHYTEC board.

.. END:caution:0:4:2

.. START:section:0:5
Common symptoms and corrective actions
======================================

.. END:section:0:5

.. START:table:0:5:0

.. csv-table:: Common symptoms and corrective actions
   :header: "Symptom", "What to check / action"
   :align: center
   :class: align-center

   "No space left on device", "Check df -h and identify the full mount with du. In containers, check the host volume/storage driver too."
   "No free inodes", "Check df -i. Large numbers of small files in work directories can exhaust inodes even when free GB remain."
   "Build is slower after cleanup", "Sstate or downloaded source data may have been removed. Preserve SSTATE_DIR and DL_DIR between builds where practical."
   "Build uses stale task output", "Inspect task signatures/logs and recipe metadata first. Use targeted clean/cleansstate only when the cause is understood."
   "Image exceeds partition limit", "Inspect image manifest, IMAGE_ROOTFS_MAXSIZE, IMAGE_ROOTFS_EXTRA_SPACE, IMAGE_OVERHEAD_FACTOR and the BSP .wks partition layout."
   "Container appears full but host has space", "Check Docker/Podman storage location, bind mounts, volume capacity and inode availability on the host filesystem."

.. END:table:0:5:0

.. START:section:0:6
Official References
===================

.. END:section:0:6

.. START:main_content:0:6
PHYTEC phyCORE-AM57x BSP Build Guide – Deployed Image Layout Example: `PHYTEC Documentation <https://docs.phytec.com/>`_

Yocto Project 5.2.4 Documentation – Clean, Cleansstate and Cleanall: `Yocto Project Documentation <https://docs.yoctoproject.org/5.2.4/>`_

Yocto Project Variable Reference – Image Sizing Variables: `Yocto Project Variable Reference <https://docs.yoctoproject.org/5.2.4/ref-manual/variables.html>`_

PHYTEC phyCORE-AM62x BSP Build Guide: `PHYTEC phyCORE-AM62x Documentation <https://docs.phytec.com/projects/yocto-phycore-am62x/en/latest/>`_

.. END:main_content:0:6

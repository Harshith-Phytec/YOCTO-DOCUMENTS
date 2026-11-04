.. START:section:0:0
**Finding BitBake Logs and Troubleshooting**
============================================

.. END:section:0:0

.. START:main_content:0:0
**Purpose** 

Locate the exact failing BitBake task, inspect its log, identify the likely root cause and collect the right evidence before
contacting PHYTEC support.

.. END:main_content:0:0

**Quick Troubleshooting Path** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Note the recipe and failed task in the BitBake error, for example my-recipe:do_compile.
2. Open the log path printed by BitBake, before cleaning or rebuilding.
3. Query the active paths from the same initialized build environment (Section 4).
4. Search the full log for the first real error. The final "task failed" line is often only a summary.
5. Fix the cause and rerun the normal target. Keep the log if the failure persists.


**Important Yocto Paths** 
~~~~~~~~~~~~~~~~~~~~~~~~~~

.. START:table:0:0:2

.. csv-table::
   :header: "Variab", "Meaning", "Common location"

   "TOPDIR", "Active build directory ", "Contains conf/ and usually tmp/"
   "TMPDIR", "Temporary build output tree", "Often TOPDIR/tmp; may be configured elsewhere"
   "WORKDIR", "Work directory of one recipe version", "Sources, patches and task working files"
   "T ", "Task log and run-script directory ", "Usually WORKDIR/temp; holds log.do_* and run.do_*"
   "S / B ", "Source / build directory", "Differ for out-of-tree builds"
   "D ", "Install staging directory ", "Destination of do_install before packaging"
   "DEPLOY_DIR_IMAGE", "Image output directory ", "Often TMPDIR/deploy/images/<machine>/; query the real value"

.. END:table:0:0:2

**Find the Active Build Paths** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Initialize the environment as described for your BSP, then query the recipe named in the error:

.. START:code:0:0:4

.. code-block:: python

   RECIPE=my-recipe-name
   bitbake -e $RECIPE | grep -E '^(PN|PV|MACHINE|TOPDIR|TMPDIR|WORKDIR|T|S|B|D)='

.. END:code:0:0:4

Typical layout (example only):

.. START:code:0:0:6

.. code-block:: python

   <build-dir>/
    conf/ # local.conf, bblayers.conf
    tmp/ # common TMPDIR
    log/cooker/<machine>/ # overall build logs
    work/<arch>/<recipe>/<ver>/ # recipe WORKDIR
    temp/ # T: log.do_*, run.do_*
    deploy/images/<machine>/ # common image output (location varies)

.. END:code:0:0:6

Note: Paths are configurable. Always use the values reported by bitbake -e and the path printed in the error, not an
assumed layout.

**Variable Meaning Common location** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Step 1** 

Open the path printed by BitBake
The failure summary names the recipe, task and log file. Start with that path. If log.do_compile is absent, use the versioned
file in the directory (for example log.do_compile.<pid>).

**Step 2

List and read the log** 

.. START:code:0:0:10

.. code-block:: python

   T_DIR=/path/shown/for/T
   ls -ltr $T_DIR # newest logs last
   less $T_DIR/log.do_compile # use the failed task
   tail -n 120 $T_DIR/log.do_compile
   PATTERN="ERROR:|fatal error:|undefined reference|configure: error"
   PATTERN="$PATTERN|No such file|Permission denied|No space left"
   grep -n -E "$PATTERN" $T_DIR/log.do_compile

.. END:code:0:0:10

log.do_<task> holds the task output and is the place to start. run.do_<task> holds the commands BitBake generated, useful to
check what was actually executed.

**Step 3** 

Search for logs if needed

.. START:code:0:0:13

.. code-block:: python

   find $TMPDIR/work -type f -name 'log.do_compile*' -print

.. END:code:0:0:13

Replace the pattern with the task you need (log.do_fetch*, log.do_rootfs*). Searching the whole work tree is slow; query T for
one recipe first. Parse failures happen before any task log exists, so check the console output and tmp/log/cooker/.

**Builds in Docker or Podman** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Inspect logs inside the container that produced the failure. Host and container paths differ unless the build directory is bindmounted. Copy logs out before removing a non-persistent container:

**Common Failures** 
~~~~~~~~~~~~~~~~~~~~

Find the first meaningful error in the log, then check:

.. START:table:0:0:17

.. csv-table::
   :header: "Stage or message ", "First checks"

   "Parse or configuration error (before any task)", "Parser output, local.conf, bblayers.conf, layer paths and syntax, release compatibility."
   "Nothing PROVIDES ...", "A recipe or provider problem, not a compile error. Check recipe names, enabled layers and release compatibility."
   "do_fetch ", "DNS, proxy and network, URL, branch, SRCREV, credentials, checksum."
   "do_patch", "Patch context, source version, and which patch failed"
   "do_configure", "Missing build dependencies or tools, configure/CMake options, cross-compilation settings"
   "do_compile / ExecutionError", "ExecutionError is only a summary. Read the first compiler or linker error in log.do_compile."
   "undefined reference ", "Linker issue: required libraries or objects not linked, or recipe dependencies missing."
   "No such file or directory", "A missing source, tool, header or path. In a container, check that the path exists inside it."
   "do_install / do_package, installed-vsshipped", "A file in ${D} is not assigned to a package. Check install paths and FILES; do not suppress QA without understanding it."
   "do_rootfs / image ", "The named missing runtime dependency, a package conflict, or a wrong image package selection."
   "No space left on device, permissions ", "Check df -h, df -i and permissions of TMPDIR, DL_DIR, SSTATE_DIR or the container storage"

.. END:table:0:0:17

**Retry or Clean a Recipe** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Recommended order: save the relevant log, fix the cause, rerun the normal target, and clean only for a specific reason.

.. START:table:0:0:19

.. csv-table::
   :header: "Action", "Command", "When to use"

   "Normal rebuild", "bitbake <recipe>", "Preferred after a fix; BitBake decides what to rebuild."
   "Force a task", "bitbake -c compile -f <recipe>", "Targeted diagnosis; not a general fix."
   "Clean recipe output", "bitbake -c clean <recipe>", "Removes the work output; save logs first."
   "Clean shared state too", "bitbake -c cleansstate <recipe>", "Only if stale sstate is suspected; can lengthen the build."

.. END:table:0:0:19

**Warning:**  Do not delete the whole tmp directory, downloads or the shared-state cache as a first step: it can remove
evidence and force expensive rebuilds. Avoid cleanall unless there is a specific reason for your release.

**Checklist Before Contacting PHYTEC Support** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Board/SOM and carrier-board revision; BSP/Yocto release and repository revisions.

Host OS, and Docker or Podman version if a container is used.

Exact BitBake command, recipe, failed task and the complete task log.

Active values of WORKDIR, T, TMPDIR, TOPDIR, if path discovery was part of the problem.

Recent custom layer, recipe, kernel, device-tree or configuration changes, and steps already tried.

Whether the failure also occurs with the unmodified PHYTEC reference BSP, if practical.

**Warning:** Before sharing logs, remove passwords, access tokens, private repository credentials, signing keys and
customer-sensitive data. Keep the full log locally.

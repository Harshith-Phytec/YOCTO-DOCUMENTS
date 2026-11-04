.. START:section:0:0
Quick troubleshooting path
==========================

.. END:section:0:0

.. START:list:0:0:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Read the complete BitBake error and note the failing recipe/task, commonly <recipe>:do_fetch.", "Open the exact log.do_fetch path printed in the error; identify the URL, repository, branch/revision, and first actionable error.", "Check access from the same environment that runs BitBake (host, Docker or Podman container).", "Verify SRC_URI, branch and SRCREV against the manifest and the recipe for the exact PHYTEC BSP release.", "Retry the fetch only after correcting the cause; do not delete the entire downloads cache or disable checksum checks as a first step."]}

- Read the complete BitBake error and note the failing recipe/task, commonly <recipe>:do_fetch.
- Open the exact log.do_fetch path printed in the error; identify the URL, repository, branch/revision, and first actionable error.
- Check access from the same environment that runs BitBake (host, Docker or Podman container).
- Verify SRC_URI, branch and SRCREV against the manifest and the recipe for the exact PHYTEC BSP release.
- Retry the fetch only after correcting the cause; do not delete the entire downloads cache or disable checksum checks as a first step.

.. END:list:0:0:0

.. START:section:0:1
How Yocto locates source files
==============================

.. END:section:0:1

.. START:main_content:0:1
The fetcher normally checks the local download cache (DL_DIR), then configured pre-mirrors (PREMIRRORS), the upstream source specified in SRC_URI, and configured mirrors (MIRRORS). Exact configuration can vary by BSP and build setup.

.. END:main_content:0:1

.. START:table:0:1:0

.. csv-table:: Table 1. Yocto source fetch locations and configuration
   :header: "Item", "Purpose", "What to check"
   :widths: 20, 35, 45
   :align: center

   "DL_DIR", "Local download cache", "Is the expected file already cached? Is the configured directory writable and accessible?"
   "PREMIRRORS", "Sources checked before upstream", "Is the mirror URL correct, reachable and current?"
   "SRC_URI", "Recipe source URL or SCM URL", "Can the URL be reached? Does the protocol match the source type?"
   "SRCREV / branch", "Pinned Git revision or branch", "Does the requested commit exist in the repository and is the customer permitted to access it?"
   "MIRRORS", "Fallback sources", "Are the configured fallback URLs reachable and serving the expected file?"

.. END:table:0:1:0

.. START:section:0:2
Inspect the failed recipe and retry the fetch
=============================================

.. END:section:0:2

.. START:main_content:0:2
Run these commands after initializing the build environment using the instructions for your exact PHYTEC BSP. Replace the placeholder with the recipe named in the error.

.. END:main_content:0:2

.. START:code:0:2:0

.. code-block:: console

   # Inspect source and fetch configuration
   RECIPE=<recipe-name>
   $ bitbake -e "$RECIPE" | grep -E '^(PN|PV|SRC_URI|SRCREV|DL_DIR|WORKDIR|T|PREMIRRORS|MIRRORS)='
   # Open the exact log.do_fetch path shown in the BitBake error
   $ less <path-to-log.do_fetch>
   # Retry the fetch task after checking/fixing the cause
   $ bitbake <recipe-name> -c fetch -f

.. END:code:0:2:0

Expected result: the fetch task completes successfully. If it fails again, keep the new log and compare the first meaningful error with the original one.

.. START:section:0:3
Common errors and corrective actions
====================================

.. END:section:0:3

.. START:table:0:3:0

.. csv-table:: Table 2. Common source fetch errors and corrective actions
   :header: "Error / symptom", "Likely cause", "Customer action"
   :widths: 25, 30, 45
   :align: center

   "Could not resolve host / name resolution failed", "DNS, VPN or container DNS issue.", "Check hostname resolution and whether the same URL works from the build environment."
   "Connection timed out / refused", "Firewall, proxy, VPN, blocked port or remote service issue.", "Verify network policy and approved proxy settings; retry after connectivity is restored."
   "Permission denied (publickey) / authentication failed", "SSH key, account permission or repository access is missing.", "Confirm access with the repository owner. Use the supported authentication method; never place tokens or passwords in recipe metadata."
   "Repository not found / HTTP 404", "Incorrect URL, moved repository, inaccessible private project or wrong manifest.", "Compare URL, manifest, branch/tag and access rights with the exact BSP release."
   "Unable to find revision / branch", "SRCREV or branch does not exist in the configured remote, or the wrong remote is used.", "Check the recipe and manifest. Use the release-pinned revision; do not replace it with an arbitrary latest commit."
   "Checksum mismatch / downloaded file is invalid", "Corrupt or truncated download, changed upstream file, or stale cache entry.", "Confirm the official source and checksum. Re-fetch the specific affected file only after confirming it is invalid; never disable checksum validation as a workaround."
   "No space left on device / write failed", "Download filesystem or container storage is full or read-only.", "Check df -h and df -i in the environment running BitBake; confirm DL_DIR permissions and free space."
   "Fetch works on host but fails in container", "Different DNS, proxy, certificates, credentials, mounts or network policy.", "Run the same connectivity tests inside the container and confirm needed CA certificates and approved credentials are available."

.. END:table:0:3:0

.. START:section:0:4
Repository initialization and sync errors
=========================================

.. END:section:0:4

.. START:list:0:4:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Verify the manifest URL, branch/tag and manifest filename against the instructions for the exact PHYTEC BSP release.", "Capture the first repo init or repo sync error; check DNS/network, proxy, credentials, disk space and manifest repository access.", "Do not switch branches or update layers independently: the manifest pins compatible revisions. Retry the documented sync workflow before deleting any source tree."]}

- Verify the manifest URL, branch/tag and manifest filename against the instructions for the exact PHYTEC BSP release.
- Capture the first repo init or repo sync error; check DNS/network, proxy, credentials, disk space and manifest repository access.
- Do not switch branches or update layers independently: the manifest pins compatible revisions. Retry the documented sync workflow before deleting any source tree.

.. END:list:0:4:0

.. START:note:0:4:1

.. note::

   git ls-remote may require authentication for private repositories. Do not paste private tokens, passwords, private keys or unredacted credential-bearing URLs into support tickets.

.. END:note:0:4:1

.. START:section:0:5
Mirror, offline and cache settings
==================================

.. END:section:0:5

.. START:main_content:0:5
Check the active values before editing local.conf:

.. END:main_content:0:5

.. START:code:0:5:0

.. code-block:: console

   bitbake -e <recipe-name> | grep -E '^(DL_DIR|PREMIRRORS|MIRRORS|BB_NO_NETWORK|BB_FETCH_PREMIRRORONLY)='

.. END:code:0:5:0

For intentional offline builds, confirm the sources exist in DL_DIR or an approved mirror.

BB_NO_NETWORK = "1" blocks network access. BB_FETCH_PREMIRRORONLY = "1" restricts fetching to pre-mirrors. Either can explain a fetch failure if set unintentionally.

Use only approved mirror/network settings. To prefetch all sources for an image target before building:

.. START:code:0:5:2

.. code-block:: console

   bitbake <image-name> --runall=fetch

.. END:code:0:5:2

.. START:section:0:6
Official references
===================

.. END:section:0:6

.. START:main_content:0:6
Yocto Project – Fetcher FAQ: `Yocto Project FAQ <https://docs.yoctoproject.org/5.2.4/ref-manual/faq.html>`_

Yocto Project – Fetching Sources: `BitBake Fetching Sources Manual <https://docs.yoctoproject.org/5.2.4/bitbake-user-manual/bitbake-user-manual-fetching.html>`_

PHYTEC – BSP Guide: `PHYTEC Documentation <https://docs.phytec.com/>`_

.. END:main_content:0:6

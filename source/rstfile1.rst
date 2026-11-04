.. START:section:0:0
**Yocto SDK Generation and Cross-Compilation**
==============================================

.. END:section:0:0

.. START:main_content:0:0
**Purpose and customer questions** 

The Yocto SDK provides a cross-compiler, target headers/libraries, a target sysroot and an environment setup script for
compiling applications on a host PC to run on a PHYTEC target. Generate or download an SDK that matches the target
image, architecture and BSP release.

.. END:main_content:0:0

**Generate or obtain the correct SDK** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Use a prebuilt SDK from the official PHYTEC release page where available, or build the SDK from the selected BSP.

Do not use an SDK created for a different MACHINE, image, libc configuration or BSP release unless the compatibility is
documented.

The exact installer name and output path vary by PHYTEC release.

.. START:code:0:0:1

.. code-block:: python

   # Run in the initialized BSP build environment
   bitbake <image-target> -c populate_sdk
   # Common PHYTEC layout example only; query the actual BSP if different
   ls "$BUILDDIR"/deploy-*/sdk/

.. END:code:0:0:1

 **Install and source the SDK**
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Locate the .sh SDK installer. Read its name and target architecture before running it.

2. Make the installer executable and install to a dedicated directory using the procedure from the matching PHYTEC SDK
guide.

3. In a new terminal session, source the environment-setup script installed with the SDK. PHYTEC advises separating SDK
use from the normal BSP build environment to avoid conflicting variables.

.. START:code:0:0:3

.. code-block:: python

   chmod +x <sdk-installer>.sh
   ./<sdk-installer>.sh -d <sdk-install-directory>
   source <sdk-install-directory>/environment-setup-<target>
   echo "$CC"
   which ${CC%% *}

.. END:code:0:0:3

Use the exact environment-setup filename created by the installer; its architecture/toolchain prefix differs by SDK. Sourcing
the script sets compiler, flags, sysroot and related variables for subsequent commands in that terminal.

**Cross-compile a simple application** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. START:code:0:0:6

.. code-block:: python

   # hello.c
   #include <stdio.h>
   int main(void) { puts("Hello from PHYTEC target"); return 0; }
   # After sourcing the SDK environment
   $CC -Wall hello.c -o hello
   file hello
   readelf -h hello

.. END:code:0:0:6

The file/readelf output should identify the intended target architecture, not the host PC architecture. Transfer the binary to a
writable directory on the target using the documented transport method, then run it on the board.

.. START:code:0:0:8

.. code-block:: python

   scp hello root@<target-ip>:/tmp/
   # On the target
   chmod +x /tmp/hello
   /tmp/hello

.. END:code:0:0:8

**Common errors and checks** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. START:table:0:0:10

.. csv-table::
   :header: "Symptom", "What to check"

   "command not found / host compiler used", "Confirm the SDK environment script was sourced in the current shell; inspect CC and PATH."
   "Exec format error on target", "Check `file` and `readelf -h`; binary architecture may not match the SoC."
   "Missing shared library", "Build against the matching SDK/sysroot and make sure the required runtime package is included in the target image."
   "No such file or directory although binary exists ", "Check target dynamic loader path using `readelf -l`; verify target libc/ABI compatibility."
   "SDK/image mismatch", "Use an SDK produced from the corresponding BSP image/release, or regenerate the SDK from the same build configuration."
   "Conflicting build variables", "Use a separate terminal for SDK compilation rather than sourcing the SDK over the initialized Yocto build shell."

.. END:table:0:0:10

**Additional guidance** 
~~~~~~~~~~~~~~~~~~~~~~~~

For libraries or large applications, use the project build system and pass the SDK-provided
CC/CXX/CPPFLAGS/LDFLAGS/sysroot instead of hardcoding host paths.

Use `populate_sdk_ext` only when an extensible SDK is specifically required and supported by the BSP.

If headers are available but link-time libraries are missing, check SDK contents and the target sysroot rather than copying
random host libraries.

For application integration into production images, maintain a Yocto recipe and custom layer; an SDK-built binary alone is not a
reproducible image customization.

**Verification checklist** 

SDK installer corresponds to the intended PHYTEC BSP/image.

Environment script is sourced in the active terminal.

Compiler and binary architecture match the target.

Application runs on the target and all runtime libraries are available.

**When to contact PHYTEC support** 

If the steps do not resolve the issue, provide the exact SOM and carrier-board name/revision, BSP release/tag, MACHINE
and DISTRO, modified layers/recipes, command executed, complete relevant build log, and steps already attempted.
Redact passwords, access tokens, private keys and customer-sensitive information. Share the BSP tag, image target, SDK
installer filename, environment-setup filename, output of `echo "$CC"`, `file`/`readelf` results and runtime error. Redact
credentials.

**Official references** 

PHYTEC: Install the SDK - phyCORE-AM62x

PHYTEC: Build the BSP and SDK installer

PHYTEC: Cross-compile Hello World

Yocto Project: SDK Manual - Scarthgap


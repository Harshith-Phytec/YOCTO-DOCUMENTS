.. START:section:0:0
Troubleshooting Boot Failures and Serial Console Issues
=======================================================

.. END:section:0:0

| **Purpose:**
| Help customers identify where a PHYTEC board stops during startup, verify the serial-console connection, and collect useful evidence before escalating a boot issue.

.. START:section:0:1
Quick troubleshooting path
==========================

.. END:section:0:1

.. START:list:0:1:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Record the exact board/SOM and carrier-board revision, BSP release, boot medium, recent changes and power-up behavior.", "Connect the documented debug UART and start capturing the console before powering or resetting the board.", "Identify the last visible boot stage: no output, ROM/bootloader, kernel startup, root filesystem mount, or userspace/login.", "Use the symptom table below. Avoid changing bootloader environment or flashing another image until the current state and logs are recorded."]}

1. Record the exact board/SOM and carrier-board revision, BSP release, boot medium, recent changes and power-up behavior.
2. Connect the documented debug UART and start capturing the console before powering or resetting the board.
3.  Identify the last visible boot stage: no output, ROM/bootloader, kernel startup, root filesystem mount, or userspace/login.
4. Use the symptom table below. Avoid changing bootloader environment or flashing another image until the current state and logs are recorded.

.. END:list:0:1:0

.. START:section:0:2
Verify the serial-console connection
====================================

.. END:section:0:2

.. START:main_content:0:2
Hardware safety: confirm the board manual’s debug connector, pinout and electrical levels. For a TTL UART, connect board TX to adapter RX, board RX to adapter TX, and GND to GND. Do not connect an RS-232 adapter or apply 5 V to a 3.3 V UART. Leave VCC disconnected unless the board documentation explicitly requires it.

.. END:main_content:0:2

Step A - Identify the host serial device
----------------------------------------

.. START:code:0:2:1

.. code-block:: console

   sudo dmesg | tail -n 30
   ls -l /dev/ttyUSB* /dev/ttyACM* 2>/dev/null

.. END:code:0:2:1

Unplug and reconnect the adapter and compare the output to identify the newly created device, such as /dev/ttyUSB0 or /dev/ttyACM0. The name can differ when multiple adapters are connected.

Step B - Check permissions and open the console
-----------------------------------------------

.. START:code:0:2:4

.. code-block:: console

   sudo usermod -aG dialout "$USER"
   # Log out and back in for the group change to take effect
   minicom -D /dev/ttyUSB0 -b 115200
   # Alternative, if screen is installed:
   screen /dev/ttyUSB0 115200

.. END:code:0:2:4

| 115200 baud, 8 data bits, no parity, 1 stop bit (8N1), and no hardware/software flow control are common settings in PHYTEC guides, but they are not universal. Use the exact settings specified for your board/BSP and terminal program.
| Replace /dev/ttyUSB0 with the device found above.

.. START:section:0:3
Find the stage where boot stops
===============================

.. END:section:0:3

.. START:main_content:0:3
.. csv-table:: 
   :header: "Observed symptom", "Checks and next action"
   :widths: 30, 70
   :align: left

   "No serial output at all", "Verify power, correct UART/USB connector, TX/RX/GND, host device node, terminal settings and documented console port. Try a cold power cycle only after starting log capture."
   "Unreadable or garbled characters", "Check baud rate, 8N1/flow-control settings, signal level and adapter wiring. Confirm the correct serial port is selected."
   "Bootloader prompt appears, then boot stops", "Record all bootloader output. Check boot source/boot switches, media detection, selected image and board-specific boot configuration. Do not change or save environment variables without the release-specific instructions."
   "Kernel starts, then hangs or panics", "Capture the full kernel output and panic/oops. Check whether the kernel image and DTB match the same BSP build; review recent kernel, device-tree and driver changes."
   "Kernel says root filesystem cannot be mounted", "Check the documented ``root=`` boot argument, storage device/driver support, partition layout and filesystem. Confirm that the image and boot configuration belong to the same BSP release."
   "Linux starts but no login prompt appears", "Check the documented kernel console parameter and whether a getty/login service is enabled for that serial port. If SSH/network access works, collect target logs."
   "Board repeatedly resets or loses output", "Check power supply/current capability, cables and reset behavior. Capture the point immediately before reset; look for watchdog messages, panic traces or brownout indications."

.. END:main_content:0:3

.. START:section:0:4
Capture a complete boot log
===========================

.. END:section:0:4

.. START:list:0:4:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Open the serial terminal and enable its “capture/log to file” option before powering on. In Minicom, use the capture-file command/menu for your installed version.", "Power-cycle or reset the board once, then wait until boot completes or the failure repeats. Save the entire log, including the first ROM/bootloader messages and the final error.", "If a bootloader prompt is available, capture read-only environment information only when supported by that bootloader. For U-Boot, `printenv` or `printenv bootcmd bootargs` may help; variable names and commands can differ.", "If Linux boots, collect `cat /proc/cmdline`, `dmesg`, and `journalctl -b` where available. These do not replace the complete serial log for earlier boot stages."]}

1. Open the serial terminal and enable its “capture/log to file” option before powering on. In Minicom, use the capture-file command/menu for your installed version.
2. Power-cycle or reset the board once, then wait until boot completes or the failure repeats. Save the entire log, including the first ROM/bootloader messages and the final error.
3. If a bootloader prompt is available, capture read-only environment information only when supported by that bootloader. For U-Boot, `printenv` or `printenv bootcmd bootargs` may help; variable names and commands can differ.
4. If Linux boots, collect `cat /proc/cmdline`, `dmesg`, and `journalctl -b` where available. These do not replace the complete serial log for earlier boot stages.

.. END:list:0:4:0

.. START:section:0:5
Useful checks after the system boots
====================================

.. END:section:0:5

.. START:code:0:5:0

.. code-block:: console

   cat /proc/cmdline
   dmesg | tail -n 150
   # On systemd-based images, if available:
   journalctl -b -p warning..alert

.. END:code:0:5:0

| If a build artifact may be incorrect, check the deploy directory from the active build environment and consult the exact BSP
| flashing guide. Do not flash a kernel, DTB, rootfs archive or update package as though it were a complete bootable image
| unless the PHYTEC documentation says so.

.. START:section:0:6
What to provide to PHYTEC support
=================================

.. END:section:0:6

.. START:list:0:6:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Exact SOM, carrier-board model/revision, BSP release/tag and relevant kernel/bootloader versions.", "Complete serial-console log from power-on to failure, plus a short description of the expected and actual behavior.", "Boot medium and boot-mode settings, power setup, host terminal/device name, baud/serial settings, and any LEDs or error indicators observed.", "The exact image/artifact flashed and whether the same board boots with the unmodified vendor-recommended image; list recent customizations."]}

- Exact SOM, carrier-board model/revision, BSP release/tag and relevant kernel/bootloader versions.
- Complete serial-console log from power-on to failure, plus a short description of the expected and actual behavior.
- Boot medium and boot-mode settings, power setup, host terminal/device name, baud/serial settings, and any LEDs or error indicators observed.
- The exact image/artifact flashed and whether the same board boots with the unmodified vendor-recommended image; list recent customizations.

.. END:list:0:6:0

| **References**
| https://docs.phytec.com/
| https://docs.phytec.com/projects/yocto-phycore-am64x/en/bsp-yocto-ampliphy-am64x-pd23.2.0/quickstart/
| https://docs.phytec.com/projects/yocto-phycore-am62ax/en/bsp-yocto-ampliphy-am62ax-pd24.1.2/bootingessentials/uart.html
| https://docs.yoctoproject.org/dev-manual/debugging.html

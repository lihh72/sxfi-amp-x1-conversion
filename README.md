# Creative SXFI AMP running Sound Blaster X1 firmware

This repository records a successful conversion of one Creative SXFI AMP to Sound Blaster X1 firmware, verified on Windows on 2 December 2026.

| Check | Before | After |
| --- | --- | --- |
| USB vendor and product ID | `041E:6007` | `041E:3286` |
| Firmware version | `2.01.08` (`80600027`) | `1.0.220525.1100` |
| Windows device name | Creative SXFI AMP | Sound Blaster X1 |

The X1 firmware version came from a device query. Windows also enumerated the X1 speaker and microphone endpoints. Playback, microphone recording, physical buttons, and rollback still need verification. This result applies to the unit tested.

## How the updater communicated with the device

The Windows updater connected to the AMP through its USB serial interface. The log shows it switching the device into recovery, transferring the embedded image, and completing both the firmware write and finalization with status `0x00000000`.

| Time on 2 December 2026 (WIB) | Evidence |
| --- | --- |
| 18:03:03 | The AMP acknowledged the restart into recovery. |
| 18:03:33 | The firmware write returned `0x00000000`. |
| 18:03:34 | Firmware finalization returned `0x00000000`. |
| 18:03:39 | Windows saw the device under the X1 USB ID `041E:3286`. |
| 18:03:58 | The updater reported that it could not reopen the serial port. |

The updater's final port error came after the X1 appeared. The updater was still looking for the original AMP identity, `041E:6007`. The independent firmware query after the restart reported `1.0.220525.1100`, confirming the X1 firmware was running on the tested device.

Creative documents firmware updates for the Sound Blaster X1 through the Creative App. [Creative App guide](https://support.creative.com/kb/ShowArticle.aspx?sid=200686)

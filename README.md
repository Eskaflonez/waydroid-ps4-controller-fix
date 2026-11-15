# PS4 DualShock 4 Controller on Waydroid

A tested workaround for a case where Waydroid can see a Linux input device in its input metadata, but the corresponding device node is missing from `/dev/input`. Creating the missing character-device node allowed Android to recognize a connected PS4 DualShock 4 controller as a gamepad.

> **Status:** Tested successfully on one Lenovo/Ubuntu/Waydroid setup. This is a configuration-specific workaround, not a guaranteed universal fix. The manual device-node creation may need to be repeated after a Waydroid container restart.

## Credit

- **Lead contributor and tester:** [@Eskaflonez](https://github.com/Eskaflonez)
- **Troubleshooting assistance:** ChatGPT

The discovery was made through hands-on testing on the system described below. ChatGPT assisted with diagnosis and documentation.

## Tested setup

- Laptop: Lenovo IdeaPad Slim 3 15ABR8
- Host OS: Ubuntu 26.04.1 LTS
- Android container: Waydroid, Android 13 (API level 33)
- Controller: Sony DualShock 4, shown by Linux as `Wireless Controller`
- USB/Bluetooth hardware ID reported by Linux: vendor `054c`, product `09cc`
- On the tested session, the controller's Linux input device was `/dev/input/event12`, character device major `13`, minor `76`

**Important:** Linux event numbers and major/minor values can differ between computers, controller connections, and boots. Do not blindly copy `event12`, `13`, or `76`; identify the values on your own system first.

## What was happening

The controller was paired and working on the Ubuntu host. Linux exposed it as an input device (including a joystick interface), and Waydroid's input metadata showed the controller. However, the corresponding device node `/dev/input/event12` was absent inside Waydroid.

The workaround manually created that missing character-device node inside the Waydroid container.

## 1. Confirm the controller works on the Linux host

Make sure the controller is already paired and connected to Ubuntu.

You can inspect Linux input devices with:

```bash
cat /proc/bus/input/devices
```

On the tested machine, the controller appeared as `Wireless Controller` with handlers including `event12` and `js0`.

If you have the joystick test utility installed, you can also run:

```bash
jstest /dev/input/js0
```

Move the sticks or press buttons and confirm that the values change. The exact `jsN` and `eventN` numbers may differ on your system.

## 2. Enable Waydroid udev/uevent properties

The following properties were enabled during testing:

```bash
waydroid prop set persist.waydroid.udev true
waydroid prop set persist.waydroid.uevent true
```

Then restart the Waydroid session:

```bash
waydroid session stop
waydroid session start
```

The properties were verified from the Waydroid shell:

```bash
sudo waydroid shell -- getprop persist.waydroid.udev
sudo waydroid shell -- getprop persist.waydroid.uevent
```

Both returned `true` on the tested setup.

## 3. Identify the device numbers inside Waydroid

Use the event number you identified on the host. In this example it is `event12`.

Inspect its sysfs information from inside Waydroid:

```bash
sudo waydroid shell -- cat /sys/class/input/event12/uevent
```

On the tested setup, the output included:

```text
MAJOR=13
MINOR=76
DEVNAME=input/event12
```

Check whether the device node is missing:

```bash
sudo waydroid shell -- ls -l /dev/input/event12
```

If the node already exists, do not create a duplicate. If it is missing, continue with the next step.

## 4. Create the missing character-device node

**Tested command on this specific setup:**

```bash
sudo waydroid shell -- mknod -m 666 /dev/input/event12 c 13 76
```

This command returned to the Ubuntu prompt without an error. It created `/dev/input/event12` inside Waydroid as a character device using major `13` and minor `76`.

For another setup, replace the event path, major number, and minor number with the values you identified in the previous steps. Do not use the example numbers unless they match your device.

### Permissions and security

The tested `-m 666` mode grants read/write permission to all users inside the container. Input devices can expose button presses and other input activity. Use this only if you understand the permission implications and trust the local environment. A more restrictive permission scheme may be preferable, but one was not tested as part of this workaround.

## 5. Verify that Android sees the controller

Run:

```bash
sudo waydroid shell -- getevent -lp
```

On the tested setup, the output listed:

- Device: `/dev/input/event12`
- Name: `Wireless Controller`
- Gamepad button codes including `BTN_GAMEPAD`, `BTN_EAST`, `BTN_NORTH`, `BTN_SOUTH`, `BTN_WEST`, `BTN_TL`, and `BTN_TR`
- Stick/axis codes including `ABS_X`, `ABS_Y`, `ABS_RX`, `ABS_RY`, and hat axes

This confirmed that Android could enumerate the controller as an input device.

## 6. Real-world test

After the workaround, the tester launched a first-person shooter in Waydroid and completed part of its tutorial. They reported being able to walk around with the weapon in hand, with smooth graphics and no noticeable lag during that test. The game title was not recorded.

## Known limitation: persistence

The manual `mknod` command creates a device node inside the running Waydroid container. The node may disappear when the container is stopped or restarted because device nodes under `/dev` are recreated.

**Automatic recreation at startup has not yet been implemented or verified for this project.** If the controller stops appearing after a Waydroid restart, re-check the event/major/minor values and repeat the creation step as appropriate.

## Contributing and feedback

If you test this on another Linux distribution, Waydroid version, or controller, please share:

- Host Linux distribution and version
- Waydroid and Android versions
- Controller model and connection type (Bluetooth or USB)
- The relevant input-device name and event/major/minor values (avoid sharing unrelated personal device information)
- Whether the controller appeared in `getevent -lp` and worked in an Android game

Please report what worked and what did not. This workaround has only been confirmed on the setup listed above.

---

*Documented November 2026.*

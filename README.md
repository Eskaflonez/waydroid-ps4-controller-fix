# PS4 DualShock 4 Controller Fix for Waydroid on Ubuntu

A tested workaround and automatic repair for making a Bluetooth-connected Sony DualShock 4 controller available to Android apps running inside Waydroid.

The original issue was that Linux and Waydroid could identify the controller through input metadata, while the corresponding character-device node was missing or had incorrect availability/permissions inside Android's `/dev/input`. Creating and permissioning the correct node restored controller input.

> **Project status:** The automatic repair has passed testing on the hardware/software configuration below, including game relaunch, a full Waydroid shutdown/restart, and a complete Ubuntu shutdown/reboot. This is a tested configuration-specific workaround, not a guarantee for every Linux computer, controller, or game.

## Credit

- **Lead contributor and hardware tester:** [@Eskaflonez](https://github.com/Eskaflonez)
- **Troubleshooting and documentation assistance:** ChatGPT

The investigation, configuration changes, and real-world testing were carried out on the machine described below.

## Tested hardware and software

### Host laptop

| Component | Tested configuration |
|---|---|
| Manufacturer / model | Lenovo IdeaPad Slim 3 15ABR8 |
| Lenovo machine type | 82XM |
| Processor | AMD Ryzen 7 5825U with Radeon Graphics |
| Graphics | Integrated AMD Radeon Graphics |
| Installed memory | 12 GiB RAM |
| Storage | 512 GB NVMe SSD |
| Host operating system | Ubuntu 26.04.1 LTS |
| Linux kernel | 7.0.0-43-generic |

### Android and controller

| Component | Tested configuration |
|---|---|
| Waydroid | 1.6.3 |
| Android | Android 13 (API level 33) |
| Controller | Sony DualShock 4 |
| Linux input name | `Wireless Controller` |
| Connection | Bluetooth |
| USB/Bluetooth vendor ID | `054c` |
| USB/Bluetooth product ID | `09cc` |
| Main input event on the tested machine | `event12` |
| Character-device major/minor | `13:76` |

**Important:** Linux event numbers and major/minor values can change between computers, controller connections, and boots. The automatic script searches for the input device by its reported name and reads the current major/minor values; do not assume another computer will use `event12`, `13`, or `76`.

The Bluetooth adapter's chipset was not separately identified during this test and is intentionally not guessed.

## What was happening

The controller was paired and working on the Ubuntu host. Linux exposed it as an input device, and Waydroid's input metadata listed the controller. However, the corresponding node inside the Android environment was not consistently available with the required permissions.

The manual workaround created the missing character-device node inside Waydroid. After confirming that this restored input, an automatic repair script and systemd timer were configured.

## Manual diagnosis and one-time repair

### 1. Confirm that Linux sees the controller

Pair and connect the controller to Ubuntu, then inspect the host input devices:

```bash
cat /proc/bus/input/devices
```

Find the `Wireless Controller` entry and note its event handler. On the tested machine, the main controller device was `event12`.

If the joystick test utility is installed, this can also confirm host-side input:

```bash
jstest /dev/input/js0
```

The exact `jsN` and `eventN` values may differ.

### 2. Enable the Waydroid udev/uevent properties

These properties were enabled during the original investigation:

```bash
waydroid prop set persist.waydroid.udev true
waydroid prop set persist.waydroid.uevent true
```

The values were verified from the Waydroid shell and both returned `true` on the tested setup:

```bash
sudo waydroid shell -- getprop persist.waydroid.udev
sudo waydroid shell -- getprop persist.waydroid.uevent
```

### 3. Inspect the input device numbers

Use the event number found on the host. The example below uses `event12`:

```bash
sudo waydroid shell -- cat /sys/class/input/event12/uevent
```

On the tested setup, the relevant values were:

```text
MAJOR=13
MINOR=76
DEVNAME=input/event12
```

Check whether the Android device node exists:

```bash
sudo waydroid shell -- ls -l /dev/input/event12
```

### 4. Create the node if it is missing

This is the one-time command that first restored controller access on the tested machine:

```bash
sudo waydroid shell -- mknod -m 666 /dev/input/event12 c 13 76
```

Only use those example numbers if they match the values reported by your own system. Do not create a duplicate if the node already exists.

### Permissions and security

Mode `666` grants read/write access to all users and processes inside the Android container. This broad permission was used for compatibility testing, but it is a security trade-off: applications with access to the input node may be able to observe controller input. A more restrictive permission model may be preferable; one was not validated in this project.

## Automatic repair

The repository includes the same script and systemd units used in the successful test:

- `waydroid-controller-fix` — locates the host input device named `Wireless Controller`, reads its current event/major/minor values, checks that Waydroid exposes the matching sysfs device, creates the Android node if missing, and applies mode `666`.
- `waydroid-controller-fix.service` — runs the repair script as a one-shot system service.
- `waydroid-controller-fix.timer` — starts a check shortly after boot and repeats it every 15 seconds.

The script does not start Waydroid or pair the Bluetooth controller. Waydroid must be running, and the controller must be connected to Ubuntu. The timer keeps checking, so it can detect the controller after Bluetooth is turned back on and the controller reconnects.

### Install the automatic repair

Download the three files from this repository, then run the following commands from the directory containing them:

```bash
sudo install -D -m 755 waydroid-controller-fix /usr/local/sbin/waydroid-controller-fix
sudo install -D -m 644 waydroid-controller-fix.service /etc/systemd/system/waydroid-controller-fix.service
sudo install -D -m 644 waydroid-controller-fix.timer /etc/systemd/system/waydroid-controller-fix.timer
sudo systemctl daemon-reload
sudo systemctl enable --now waydroid-controller-fix.timer
```

Check that the timer is enabled and active:

```bash
systemctl is-enabled waydroid-controller-fix.timer
systemctl is-active waydroid-controller-fix.timer
```

Expected output:

```text
enabled
active
```

To run one repair check immediately:

```bash
sudo systemctl start waydroid-controller-fix.service
```

The one-shot service normally returns to an inactive/dead state after it finishes; that is expected. The timer is what schedules repeated checks.

## Verification

List Android's input devices:

```bash
sudo waydroid shell -- getevent -lp
```

On the tested setup, the main controller appeared as `Wireless Controller` at `/dev/input/event12`, with gamepad button codes and stick/axis codes.

To watch live input events (the command continues running until interrupted):

```bash
sudo waydroid shell -- getevent -lt /dev/input/event12
```

Press controller buttons or move a stick. Changing event values indicate that Android is receiving live input. Press `Ctrl+C` to stop the test.

## Test results on the listed configuration

| Test | Result |
|---|---|
| Ubuntu detects the DualShock 4 | PASS |
| Waydroid enumerates the controller | PASS |
| Android receives live button/axis events | PASS |
| Controller navigates the Android home screen | PASS |
| Controller works during FPS gameplay | PASS |
| Controller continues working after game relaunch | PASS |
| Controller survives a full Waydroid shutdown/restart | PASS |
| Controller survives a complete Ubuntu shutdown/reboot | PASS |
| systemd repair timer is enabled and active | PASS |

### Game-specific menu behavior observed

In the tested FPS game, the controller could navigate the Android home screen and launch the game. The game's own opening/menu screens still required touchscreen taps. Once actual gameplay began, the controller operated the game successfully.

This menu behavior was observed in that game and should not be interpreted as a general Waydroid limitation.

## Scope and limitations

- The workaround has been verified on the single hardware/software configuration listed above.
- Other controller models, Linux distributions, Waydroid builds, and Android apps need independent testing.
- The script matches the exact Linux input device name `Wireless Controller`; controllers reporting a different name may need an adjustment.
- The timer does not power on Bluetooth, pair the controller, or launch Waydroid.
- Mode `666` is broad and should be reviewed for your own security requirements.
- Successful controller input in a game's gameplay does not guarantee that the same game supports controller navigation in its menus.

## Contributing and feedback

If you test this workaround on another system, please share:

- Laptop or computer model
- Linux distribution and kernel version
- CPU, graphics, and RAM
- Waydroid and Android versions
- Controller model and connection type (Bluetooth or USB)
- The controller's reported input-device name
- Whether Android lists the controller and whether live events appear
- Whether it survives game, Waydroid, and host reboots

Avoid posting unrelated personal device information. Please report both successful and unsuccessful results so compatibility can be documented accurately.

---

*Documented November 2026.*


---

## New initiative: PROJECT OPEN DEVICE

We are also advocating for a secure, official Android ownership-review pathway for legitimately acquired devices that remain protected by Factory Reset Protection (FRP). The goal is to support lawful device reuse, refurbishment, and recycling without weakening Android security or bypassing account verification.

**Read the proposal:** [PROJECT OPEN DEVICE — An Open Call for Fair Android Ownership Recovery](PROJECT-OPEN-DEVICE.md)

Community members, repair technicians, refurbishers, nonprofits, and recyclers are invited to contribute constructive feedback. Please do not post personal data, device identifiers, or FRP-bypass instructions.

Contact: [digitalroaches2@gmail.com](mailto:digitalroaches2@gmail.com)

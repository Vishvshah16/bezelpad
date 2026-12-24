# BezelPad

Change volume and brightness, copy, paste, cut and take screenshots from the edges of your Mac's touchpad.
Not affiliated with or endorsed by Apple.

![Where each gesture is on the touchpad](touchpad-map.png)

## Gestures

Hold the **right Command** key and slide on an edge, with one or two fingers.

| Edge | Slide | Does |
|---|---|---|
| Right | up / down | Volume up / down |
| Left | up / down | Brightness up / down |
| Top | right | Copy |
| Top | left | Paste |
| Top | down | Cut |
| Bottom | left or right | Screenshot of the whole screen |

The corners belong to volume and brightness.

## Install

1. Download the `.pkg` file from the [latest release](https://github.com/Vishvshah16/bezelpad/releases/latest) and open it.
2. macOS will say it can't verify the file, because BezelPad isn't registered with Apple yet. Click **Done**, not Move to Trash.
3. Open **System Settings → Privacy & Security** and scroll down to **Security**.
4. Next to the message about BezelPad, click **Open Anyway**. Confirm, and enter your Mac password if asked.
5. Follow the installer. BezelPad opens by itself and shows an icon in the menu bar.
6. Open **System Settings → Privacy & Security → Accessibility** and switch on **BezelPad**. The gestures work from then on.

If you don't see **Open Anyway**, open the `.pkg` file again and go back to Settings. The button only shows for about an hour.

To start BezelPad with your Mac, click its menu bar icon and choose **Open at Login**.

Needs macOS 13 or later and a Mac with Apple silicon (M1 or newer).

## Good to know

- BezelPad needs Accessibility permission to notice the right Command key, hold the pointer still during a gesture, and press the
  copy, paste, cut and screenshot shortcuts for you. It doesn't record what you type, and it never connects to the internet.
- Brightness only changes the built-in display.
- BezelPad uses parts of macOS that Apple doesn't document, so a macOS update could stop it working until BezelPad is updated.

## Report a problem

Use the [Issues](https://github.com/Vishvshah16/bezelpad/issues) page. You need a free GitHub account.

## License

Copyright © 2026 Vishva Shah. Free to download and use. Modification and redistribution are not permitted; see
[LICENSE](LICENSE).

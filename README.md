# BezelPad

Change volume and brightness, copy, paste, cut and take screenshots from the edges of your touchpad, on Mac and Windows.
Not affiliated with or endorsed by Apple or Microsoft.

Website: [bezelpad.vercel.app](https://bezelpad.vercel.app)

![Where each gesture is on the touchpad](touchpad-map.png)

## Gestures

Hold the **right Command** key on a Mac, or the **right Ctrl** key on Windows, and slide on an edge. The picture shows the Mac key;
the edges are the same on both.

| Edge | Slide | Does |
|---|---|---|
| Right | up / down | Volume up / down |
| Left | up / down | Brightness up / down |
| Top | right | Copy |
| Top | left | Paste |
| Top | down | Cut |
| Bottom | left or right | Screenshot of the whole screen |

The corners belong to volume and brightness.

## Install on Mac

Tested and working on a Mac with Apple silicon and macOS 27.

1. Download the `.pkg` file from the [latest release](https://github.com/Vishvshah16/bezelpad/releases/latest) and open it.
2. macOS will say it can't verify the file, because BezelPad isn't registered with Apple yet. Click **Done**, not Move to Trash.
3. Open **System Settings → Privacy & Security** and scroll down to **Security**.
4. Next to the message about BezelPad, click **Open Anyway**. Confirm, and enter your Mac password if asked.
5. Follow the installer. BezelPad opens by itself and shows an icon in the menu bar.
6. Open **System Settings → Privacy & Security → Accessibility** and switch on **BezelPad**. The gestures work from then on.

If you don't see **Open Anyway**, open the `.pkg` file again and go back to Settings. The button only shows for about an hour.

To start BezelPad with your Mac, click its menu bar icon and choose **Open at Login**.

Needs macOS 13 or later and a Mac with Apple silicon (M1 or newer).

## Install on Windows (beta)

The Windows version is new and hasn't been tested on a real laptop yet. Please [report](https://github.com/Vishvshah16/bezelpad/issues) anything that doesn't work.

1. Download the `.exe` file from the [latest release](https://github.com/Vishvshah16/bezelpad/releases/latest) and open it.
2. If Windows shows a SmartScreen warning, click **More info**, then **Run anyway**. It appears because the installer isn't code-signed yet.
3. Follow the installer. BezelPad shows an icon near the clock.

To start BezelPad with Windows, right-click its icon and choose **Start with Windows**.

Needs Windows 11, or Windows 10 version 1903 or later, a precision touchpad (most recent laptops have one) and a right Ctrl key.

## Good to know

- BezelPad never connects to the internet and doesn't record what you type.
- On a Mac, BezelPad needs Accessibility permission to notice the right Command key, hold the pointer still during a gesture, and press the
  copy, paste, cut and screenshot shortcuts for you.
- Brightness only changes the built-in display.
- On Windows, slide with one finger: with two, some apps may also scroll or zoom. Screenshots are saved in Pictures\\Screenshots.
- On Windows, gestures may not work while an app that runs as administrator is in front.
- BezelPad uses parts of macOS that Apple doesn't document, so a macOS update could stop it working until BezelPad is updated.

## Report a problem

Use the [Issues](https://github.com/Vishvshah16/bezelpad/issues) page. You need a free GitHub account.

## License

Copyright © 2026 Vishva Shah. Free to download and use. Modification and redistribution are not permitted; see
[LICENSE](LICENSE).

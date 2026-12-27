# How to put a custom watch face on a Xiaomi Smart Band 7

This is the whole process behind this project, from the stock face to the finished one on the band. It is written down exactly as it was done: one Xiaomi Smart Band 7 (the regular one, not the Pro), one Mac, one iPhone, in December 2026. Every step was tested on that band.

The example face is a fixed copy of Zepp's **Minimalist Big Numbers** (app id `166230001`), made by `make_face.py`. The steps are the same for any Band 7 face packed as a Zepp OS 1.0 zip.

## Read this before you start

- **Custom faces are unofficial.** Zepp does not support them and the band has no recovery button.
- **A bad face can freeze the band, but it rarely bricks it.** If the screen goes black and the menus still answer to swipes, only the face failed, and you can swipe back to your old one. In this project that happened twice out of four attempts, and both times the band recovered by picking the old face.
- **Keep the original face on the band** while you test. The face built here uses its own app id (`1012012`), so it installs next to the original instead of replacing it.
- **Never unpair or reset the band to fix a face.** Unpairing throws away the band's key and makes a new one.
- **The band's key is a password.** Anyone who has it and stands close to your band may be able to connect to it.

## What you need

- A Xiaomi Smart Band 7 already paired with Zepp Life
- A Mac or Windows PC with Chrome, Brave or another Chromium browser
- OronBox 1.3.0, free and open source: https://github.com/OronCanopy/OronBox
- A zip of a Band 7 watch face
- Your band's key

## Steps

1. **Get your band's key.** Follow [How to get your band's key](band-key.md). It is 32 characters, `0-9` and `a-f`. Keep it out of screenshots, chats and issues.
2. **Get the face you want to install.** For this project, run `python3 make_face.py`, which fetches Zepp's original face, changes only the hour digits, and writes `big-numbers.zip`. Pass `--original my.zip` to work from a file you already have instead of downloading.
3. **Check the zip before it goes near the band.** Unzip it and confirm three things: `app.json`, `app.js` and `watchface/index.js` sit at the top of the archive and not inside a folder; everything under `assets/` ends in `.png`; and `runtime.type` in `app.json` agrees with the code inside the zip. If `runtime.type` is `2`, the band loads only compiled `.bin` code, so a face that ships only `.js` files goes black. Leave `runtime.type` out, or set it to `0`, for plain `.js` code.
4. **Turn off the iPhone's Bluetooth.** Open **Settings -> Bluetooth** and switch it off. Otherwise the phone holds on to the band and OronBox cannot reach it. Turn it back on only after you are finished.
5. **Open OronBox.** Go through the welcome pages and read the terms. **Skip the sign-in** — the account is not needed and the key does the work.
6. **Connect the band.** Open **Devices**, click **Scan and add**, keep the band next to the computer, pick **Xiaomi Smart Band 7**, paste the key, and connect. **Install nothing yet.** Write down the battery level; below about 30% is a bad time to be sending a file.
7. **Pick the face file.** In OronBox, click the **+** under **Watchface** and choose the zip. OronBox reads the file and asks `Install <name>.zip (<size>)?` with no warnings. Nothing has reached the band at this point. If OronBox cannot see the file, copy the zip into your **Documents** folder first.
8. **Install it.** Answer yes, then keep your hands off the band and the computer until it finishes. It takes under a minute. Leave the band on the table, close to the computer, and do not swipe on it while the transfer runs.
9. **Check the band.** OronBox shows a checkmark and no error. Then press on the face, swipe to the new entry, and tap it. Watch it for a full minute: it must not freeze or restart. The face count in OronBox updates late, so a stale number there means nothing either way.
10. **Test both clock modes.** In 12-hour mode the hours 10 to 12 must show both digits, and in 24-hour mode 13 to 23 must show both digits. Switch modes in Zepp Life, which means closing OronBox first (Cmd + Q) and turning the iPhone's Bluetooth back on.
11. **Finish up.** Close OronBox so it lets go of the band, switch the iPhone's Bluetooth on, and open Zepp Life so steps and sleep sync again. Delete any copies of the zip you left in Documents.

## If the screen goes black

The menus still answer to swipes, so the band is alive and only the face failed.

- **Get back to the old face:** press and hold the black screen, swipe to your previous face, and tap it. If that does not work, pick a face in Zepp Life with the iPhone's Bluetooth on.
- **Then find the reason on your computer, not on the band.** In this project the first cause was `runtime.type: 2` in `app.json` next to a face that shipped only `.js` code; the second was two variables used by the original's readable code without ever being declared. Both look completely fine until the band loads them.
- **Do not unpair, reset, or re-flash anything.** Those change the key or replace working software, and neither fixes a face.

## What was tested

One Xiaomi Smart Band 7, on a Mac with OronBox 1.3.0 over Bluetooth, in December 2026. Four versions were installed on the real band: two showed a black screen, one worked in 12-hour mode only, and the last one worked in both modes. The band was never bricked and never needed a repair.

## Credit

- The original face and its design: Zepp Health
- OronBox, for installing faces from a computer: https://github.com/OronCanopy/OronBox
- The key method: the [Gadgetbridge project](https://gadgetbridge.org/basics/pairing/huami-xiaomi-server/)
- How Band 7 faces are packed: [ZMake](https://github.com/melianmiko/ZMake)

This is a hobby project. It is not linked to Xiaomi or Zepp.

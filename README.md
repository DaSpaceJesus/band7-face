# band7-face

A custom watch face for the Xiaomi Smart Band 7 (the regular one, not the Pro).

## Status

Working and tested on a real band. The band now runs a fixed copy of Zepp's **Minimalist Big Numbers** face that shows the whole hour in both 12-hour (1 to 12) and 24-hour (0 to 23) mode, where the original showed only the last digit.

## Guides

- [How to get your band's key](docs/band-key.md)
- [How to put a custom watch face on your band](docs/install-watchface.md) — the whole process, start to finish

## What was tried

| Version | Result on the band | Why |
|---|---|---|
| v1, v2 | Black screen. Menus still worked, so the band was not bricked | `app.json` had `runtime.type: 2`, which loads compiled `.bin` code, but the face shipped only `.js` code |
| v3 | Worked, but 13 and later showed as 1, 2, 3 | It was built for a 12-hour clock only |
| v4 | Works in both modes | It reads the hour format and has pictures for 10 to 23 |

## Good to know

- This is a hobby project. It is not linked to Xiaomi or Zepp.
- Installing custom watch faces is unofficial and carries some risk for your band.

# Private browser

`scripts/private-browser` starts Chromium in a private Xvfb + Openbox desktop
following the X11 reference, with a CDP port, and needs no approval because it
never touches the user's desktop or browser.

```bash
S=$(scripts/private-browser start [--profile NAME] [--size WxH] [URL])
source "$S/session.env"          # DISPLAY, XAUTHORITY for import / xdotool / xclip
"$S/cdp" list                    # chrome-cdp's cdp.mjs, bound to this browser
scripts/private-browser stop "$S"
```

Without `--profile` the profile lives in the session and is discarded. With
`--profile NAME` it persists in `~/.local/share/private-browser/profiles/NAME`, so
sites the user logged into there stay logged in. The user's own Chromium profile
stays out of reach: its cookies are sealed by the desktop keyring, which this
session cannot reach, and it is locked while the user's browser runs. When a site
needs a login, start the named profile, show the user a screenshot of the login
page, and act on their answers or have them scan a QR code from a screenshot.

An open debugging port makes Chromium set `navigator.webdriver`, which sites read to
decide on bot challenges, so the launcher turns off Blink's AutomationControlled
feature.

Use CDP to read the page: `snap` for the accessibility tree, `html`, `eval`, and
element rectangles to locate targets. Click and type with `xdotool` when the site
may check for real input events; CDP `click`/`type` are fine elsewhere. CDP
coordinates are CSS pixels inside the viewport; the window sits at the root origin, so add
the toolbar height (`eval 'outerHeight - innerHeight'`) to y before passing them
to `xdotool`.

Screenshots go in `$S/shots/`. Logs stay in `$S/` after stop.

# Input Leap

<!-- add badges: flatpak, snap, GitHub Actions -->

### Contact info:

- `#inputleap` on LiberaChat IRC network, for support with Input Leap.
- `#inputleap-dev` on LiberaChat IRC network, for discussing development of Input Leap.

### What is it?

Input Leap is software that mimics the functionality of a KVM switch, which
historically would allow you to use a single keyboard and mouse to control
multiple computers by physically turning a dial on the box to switch the machine
you're controlling at any given moment. Input Leap does this in software, allowing
you to tell it which machine to control by moving your mouse to the edge of the
screen, or by using a keypress to switch focus to a different system.

At the moment, Input Leap is not compatible with Synergy.

Input Leap needs to be installed on all machines that will share keyboard and
mouse.

### What's different?

Whereas Synergy has moved beyond its goals from the 1.x era, Input Leap aims to
maintain that simplicity. Input Leap will let you use your keyboard and mouse
from one computer to control one or more other computers.

Clipboard sharing is supported (**Note:** Not currently supported on Linux/Wayland).

That's it.

### Project goals

Hassle-free reliability. We are users, too. Input Leap was created so that we could
solve the issues we had with Synergy and then share these fixes with other
users.

Compatibility. We use more than one operating system and you probably do, too.
Windows, macOS, Linux, FreeBSD... Input Leap should "just work".

Communication. Everything we do is in the open. Our issue tracker will let you
see if others are having the same problem you're having and will allow you to
add additional information. You will also be able to see when progress is made
and how the issue gets resolved.

### Usage

1. Install and run Input Leap on each machine that will be sharing.
2. On the machine with the keyboard and mouse, make it the server.
3. Click the "Configure server" button and drag a new screen onto the grid for
    each client machine.
4. Ensure the "screen name" matches exactly (case-sensitive) for each configured
    screen -- the clients' Input Leap windows will tell you their screen names
    (just above the server IP).
5. On the client(s), put in the server machine's IP address (or use Bonjour/auto
    configuration when prompted) and "start" them.

You should see `Input Leap is running` on both server and clients.

You should now be able to move the mouse between all the screens as if they were
the same machine.

Note that if the keyboard's Scroll Lock is active then this will prevent the
mouse from switching screens.

To find information about configuring Input Leap look at the
[wiki](https://github.com/input-leap/input-leap/wiki)

### Contact & support

Please be aware that the *only* way to draw our attention to a bug is to create
a new issue in [the issue tracker](https://github.com/input-leap/input-leap/issues).

Always follow the template, it's there for a reason. Failure to do so will
inevitably result in a delay in the issue being fixed!

Please also see the IRC channels at the top of the README for other methods of
support.

### Contributions

At this time we are looking for developers to help fix the issues found in the
issue tracker.

Submit pull requests once you've polished up your patch and we'll review and
possibly merge it.

Most pull requests will need to include a release note.

See `doc/newsfragments/README.md` for documentation of how to do that.

## Distro specific packages

While not a comprehensive list, [repology](https://repology.org/project/input-leap/versions) provides a decent list of distro
specific packages.

[![Packaging status](https://repology.org/badge/vertical-allrepos/input-leap.svg)](https://repology.org/project/input-leap/versions)

<!-- TODO: Move the FAQ to the wiki, link here. Keep the README short and simple. -->

## Low-latency input

InputLeap coalesces mouse motion, writes each small message as a single
packet and, when both sides support it, sends mouse motion over an
encrypted UDP fast path. The server sends heartbeats over that path; if the
client stops acknowledging them, motion automatically falls back to TCP.
The fast-path session is pinned to the first client endpoint so a
multi-homed client or a VLAN failover cannot make the server alternate
between addresses. See [doc/low-latency.md](doc/low-latency.md) for the
design, the new options and WiFi tuning advice.

Windows-specific issues (Scroll Lock, clipboard after switching screens,
and the background service) are covered in
[doc/windows-troubleshooting.md](doc/windows-troubleshooting.md).

## Cross-device screenshots

Press `PrintScreen` or `Win+Shift+S` (Windows), `PrintScreen` (Linux), or
`Command+Shift+3` (macOS) while the pointer is on a connected client. InputLeap
captures that screen, sends the PNG back to the server and stores it in a
temporary cache that is pruned automatically. On the server's own screen the
native screenshot tool handles the shortcut; InputLeap does not intercept it.
See [doc/cross-device-screenshots.md](doc/cross-device-screenshots.md) for the
storage locations, retention rules and platform notes.

## Cross-device file transfer

While dragging a file, InputLeap shows a line on each screen edge that faces
another machine. Move the file onto the line and drop it: the file is sent to
the other machine's Downloads folder, and a small progress window appears on
both sides. Transfers work from server to client and from client to server.
Received payloads are released after the file is written, so a large drop does
not stay in memory. See [doc/file-transfer.md](doc/file-transfer.md) for the
details.

## FAQ - Frequently Asked Questions

**Q: Input Leap vs. barrier?**

> A: Input Leap is a fork of barrier, by **barrier's active maintainers**. See [issue #1414](https://github.com/input-leap/input-leap/issues/1414)
>    for more details. Currently, barrier is considered unmaintained.

**Q: Does drag and drop work on linux?**

> A: No *(see [#855](https://github.com/input-leap/input-leap/issues/855) if you'd like to change that)*

**Q: What OSes are supported?**

> A: The [most recent release](https://github.com/input-leap/input-leap/releases/latest) of Input Leap is known to work on:
>  - Windows 10, and 11
>  - macOS *(previously known as OS X or Mac OS X)*
>    - 10.12 and newer
>  - Linux
>  - FreeBSD
>  - OpenBSD

**Q: Are 32-bit versions of Windows supported?**

> A: No

__Q: Is it possible to use Input Leap on Mac OS X / OS X versions prior to 10.12?__

> A: No

**Q: How do I load my configuration on startup?**

> A: Start the binary with the argument `--config <path_to_saved_configuration>`


**Q: After loading my configuration on the client the field 'Server IP' is still empty!**

> A: Edit your configuration to include the server's ip address manually with
>
>```
>(...)
>
>section: options
>    serverhostname=<AAA.BBB.CCC.DDD>
>```

**Q: Are there any other significant limitations with the current version of Input Leap?**

> A: Currently:
>    - Input Leap currently has limited UTF-8 support; issues have been reported with processing various languages.
>      - *(see [#860](https://github.com/input-leap/input-leap/issues/860))*
>    - Clipboard sharing is not currently supported on Linux/Wayland.
>    - AltGr key combinations when Server is linux and client is Windows don't usually work out of the box. See [#100](https://github.com/input-leap/input-leap/issues/100) for a workaround
>
> The complete list of open issues can be found in the ['Issues' tab on GitHub](https://github.com/input-leap/input-leap/issues?q=is%3Aissue+is%3Aopen). Help is always appreciated.

## Changelog

Changes in this fork on top of upstream Input Leap, newest first.

### Unreleased

- **fix: keep the native screenshot shortcut on the server screen**
  `PrintScreen` and `Win+Shift+S` now reach the desktop screenshot tool when
  the pointer is on the server, instead of being consumed by InputLeap.
  Cross-device screenshots still work when the pointer is on a client.
- **fix: fall back to TCP when the UDP fast path stalls**
  The server now heartbeats the UDP session and the client acknowledges the
  newest sequence. If acknowledgements stop, motion falls back to TCP, which
  removes the cursor rubber-banding seen on lossy VLANs. Sessions are also
  pinned to the first client endpoint to stop multi-homed clients from
  alternating source addresses.
- **fix: release received file payloads after a drop**
  Large drag-and-drop payloads no longer stay in RAM after they are written
  to the destination directory.
- **fix: keep a small entry margin on secondary screens**
  Entering a client exactly on its edge made small jitter bounce straight
  back; the entry point is now a few pixels inside the screen.
- **fix: use virtual-screen coordinates for the Windows centre warp**
  The cursor is parked at the centre of the virtual desktop instead of the
  primary monitor, which avoids jumps on multi-monitor setups.
- **feat: cross-device file transfer**
  Dragging files onto the glowing screen-edge line sends them to the
  neighbouring machine's Downloads folder. Transfers work in both directions,
  verify the final size, avoid overwriting existing files and show progress on
  both machines. See [doc/file-transfer.md](doc/file-transfer.md).
- **feat: cross-device screenshots**
  Pressing `PrintScreen` (or `Win+Shift+S` / `Command+Shift+3`) now captures
  the active screen, transfers the PNG from the client to the server and
  stores it in a self-pruning cache (newest 50 files, 512 MiB, 7 days). See
  [doc/cross-device-screenshots.md](doc/cross-device-screenshots.md).
- **refactor: precompute X11 screenshot channel shifts**
  ([`74d9867`](https://github.com/Madinu18/input-leap/commit/74d98678)).
  The RGB conversion no longer searches for the channel shift for every
  pixel, which keeps full-HD and 4K captures fast.
- **fix: do not advertise screenshots on Wayland**
  ([`90316a9`](https://github.com/Madinu18/input-leap/commit/90316a93)).
  `EiScreen` cannot capture the compositor synchronously, so Wayland clients
  now leave `PrintScreen` to the compositor's own screenshot tool instead of
  accepting a request that must fail.
- **feat: capture screenshots on X11, Windows and macOS**
  ([`cd9f46d`](https://github.com/Madinu18/input-leap/commit/cd9f46de)).
  Native desktop capture plus a vendored single-header PNG encoder; no extra
  image dependency.
- **feat: add cross-device screenshot transfer protocol**
  ([`9c9cc57`](https://github.com/Madinu18/input-leap/commit/9c9cc57c)).
  A new `SSUP` option lets capable clients announce themselves; screenshots
  then stream back in 32 KB chunks without affecting older peers.
- **fix(wayland): guard portal input capture cleanup when unavailable**
  ([`5c0e588`](https://github.com/Madinu18/input-leap/commit/5c0e588a)).
  The `EI_EVENT_DISCONNECT` handler dereferenced `portal_input_capture_`
  outside the `HAVE_LIBPORTAL_INPUTCAPTURE` guard, so building with libei
  support failed against libportal 0.7.x (as shipped by Ubuntu 24.04).
  Regression introduced in `b7d1242c`.
- **fix(tests): include `net/FastPath.h` in `NetworkTests.cpp`**
  ([`2a6b2be`](https://github.com/Madinu18/input-leap/commit/2a6b2bef)).
  `Server` owns a `std::unique_ptr<FastPathServer>`, so destroying a
  `Server` requires the complete type. The test only saw the forward
  declaration and failed with *invalid application of `sizeof` to
  incomplete type*.

# IMGLAB Video Speed Control

**Smart video speed control with per-site memory, customizable keyboard shortcuts, and frame-by-frame stepping.**

IMGLAB Video Speed Control lets you adjust video playback speed across websites with a clean, draggable on-page controller or keyboard shortcuts. It remembers your preferred speed for each site, supports favourite-speed cycling, and lets you block websites where speed control is not appropriate or compatible.

## Features

### On-page speed controller

A minimal floating controller appears on supported videos:

`[ − ]  [ 1.50× ]  [ + ]  [ × ]`

- Drag the controller anywhere on the page.
- Use the minus and plus buttons to adjust playback speed.
- Double-click the speed display to switch instantly between **1×** and your preferred speed.
- Adjust the controller's opacity in the extension popup.

### Per-site speed memory

The extension remembers the last playback speed you used on each website and applies it automatically when you return.

For example, use **1.75×** on YouTube, **2×** on a lecture site, and **1×** when watching movies. Each site keeps its own preference.

### Customizable keyboard shortcuts

Control playback speed without reaching for the on-page controller. All speed-control shortcuts can be remapped from the extension popup.

| Default key | Action |
| --- | --- |
| `X` | Decrease speed |
| `C` | Increase speed |
| `Z` | Reset to 1× |
| `V` | Jump to preferred speed |
| `B` | Cycle through favourite speeds |
| `H` | Show or hide the overlay |
| `,` | Step backward one frame while paused |
| `.` | Step forward one frame while paused |

### Favourite-speed cycle

Create a list of frequently used speeds, such as **1.25× → 1.5× → 1.75×**. Press `B` to move through the list.

### Frame-by-frame stepping

On supported websites, pause a video and use the comma (`,`) and period (`.`) keys to move backward or forward one frame at a time. This is useful for reviewing movement, analysing footage, or locating a specific moment.

### Website block list

Some websites use custom video playback systems that may not work properly with speed controls. TikTok is one known example.

Add sites to the built-in block list to keep the extension out of the way. The popup includes suggested sites, and you can add your own custom domains at any time.

### Configurable playback settings

Use the extension popup to configure:

- Preferred playback speed
- Speed adjustment step size
- Minimum and maximum playback speeds
- Favourite speeds for cycle mode
- Controller opacity
- Keyboard shortcuts
- Blocked websites

Settings are saved using Chrome's built-in storage. When Chrome Sync is enabled, Chrome can synchronize supported settings across your signed-in Chrome browsers.

## YouTube compatibility

IMGLAB Video Speed Control is designed to work alongside YouTube's native keyboard controls.

On YouTube, the extension leaves **Space**, the **arrow keys**, **comma**, and **period** to YouTube. This preserves YouTube's own playback, seeking, progress-bar, and keyboard-interface behavior. The extension manages only its speed-control shortcuts on YouTube.

YouTube's single-page navigation is also supported. The overlay and playback-speed settings follow you as you move between videos, without requiring a page reload.

## Privacy

The extension does not use analytics or tracking and does not send browsing activity or video content to IMGLAB-operated servers. Settings are stored through Chrome's built-in storage. When Chrome Sync is enabled, Chrome may synchronize settings through Google's services.

Read the [Privacy Policy](./PRIVACY.md) for details.

## Part of the IMGLAB extension suite

IMGLAB Video Speed Control is part of the IMGLAB browser extension suite, alongside **IMGLAB Video Screenshot**, a simple way to capture frames from videos.

## Support

For bug reports, questions, or feature requests, open an issue in this repository. Replace `YOUR_GITHUB_USERNAME` below with the GitHub account or organization that owns the repository:

[Open a support issue](https://github.com/YOUR_GITHUB_USERNAME/imglab-video-speed-control/issues)

If you find the extension useful, you can also support its development:

- [Ko-fi](https://ko-fi.com/imglab)
- [Buy Me a Coffee](https://buymeacoffee.com/imglab)

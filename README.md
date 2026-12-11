# IMGLAB Video Speed Control

**Smart video speed control with per-site memory, customizable keyboard shortcuts, and frame-by-frame stepping.**

IMGLAB Video Speed Control lets you adjust playback speed on videos across the web using a clean, draggable on-page controller or keyboard shortcuts. It remembers your preferred speed for each website, supports favourite-speed cycling, and lets you block sites where speed control is not appropriate or compatible.

## Features

### On-page speed controller

A minimal floating controller appears on supported videos:

`[ − ]  [ 1.50× ]  [ + ]  [ × ]`

- Drag the controller anywhere on the page.
- Use the minus and plus buttons to adjust playback speed.
- Double-click the speed display to switch between **1×** and your preferred speed.
- Adjust the controller's opacity in the extension popup.

### Per-site speed memory

The extension remembers the last playback speed you used on each website and applies it automatically when you return.

For example, you can use **1.75×** on YouTube, **2×** on a lecture site, and **1×** when watching movies. Each site keeps its own preference.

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

Create a list of frequently used speeds, such as **1.25× → 1.5× → 1.75×**. Press `B` to move to the next speed in the list.

### Frame-by-frame stepping

On supported sites, pause a video and use the comma (`,`) and period (`.`) keys to move backward or forward one frame at a time. This is useful for reviewing movement, analysing footage, or locating a specific moment. On YouTube, these keys remain reserved for YouTube's own controls.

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

Your settings are saved using Chrome's built-in storage and synced across your Chrome browsers.

## YouTube compatibility

IMGLAB Video Speed Control is designed to work alongside YouTube's native keyboard controls.

On YouTube, the extension leaves **Space**, the **arrow keys**, **comma**, and **period** to YouTube. This preserves YouTube's own playback, seeking, progress-bar, and keyboard-interface behavior. The extension manages only its speed-control shortcuts on YouTube.

YouTube's single-page navigation is also supported. The overlay and playback-speed settings follow you as you move between videos, without requiring a page reload.

## Privacy

**No data collection. No analytics. No tracking. No external servers.**

Your settings are stored locally on your device using Chrome's built-in storage. The extension does not collect personal information or track your browsing activity.

For the full privacy policy, visit [imglab.net](https://imglab.net/).

## Part of the IMGLAB extension suite

IMGLAB Video Speed Control is part of the IMGLAB browser extension suite, alongside IMGLAB Video Screenshot, a simple way to capture frames from videos.

## Documentation

- [About IMGLAB Video Speed Control](https://imglab.net/en/imglab-video-speed-control-chrome-extension/)
- [User Guide](https://imglab.net/en/imglab-video-speed-control-user-guide/)
- [IMGLAB Website](https://imglab.net/)

## Support the project

If you find this extension useful, consider supporting its development:

- [Ko-fi](https://ko-fi.com/imglab)
- [Buy Me a Coffee](https://buymeacoffee.com/imglab)

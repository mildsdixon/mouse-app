# iPhone as a Physical Mouse for a MacBook Over Bluetooth

The lowest-risk plan is to avoid trying to make the iPhone appear to macOS as a standard Bluetooth HID mouse. With public iOS APIs, the practical path is an `iPhone app + Mac companion app` over Bluetooth Low Energy, where the Mac app moves the cursor and performs clicks locally.

Apple's BLE behavior matters here:

- iOS apps advertising in the background are limited.
- `CBPeripheralManager.startAdvertising` supports local name and service UUIDs, but background advertising behavior is constrained.
- On macOS, cursor movement and click simulation can be done from a local app using Quartz mouse events.

## Recommended Architecture

Build a two-app system:

- `iPhone app`: acts as the BLE peripheral and sends pointer input data.
- `Mac app`: acts as the BLE central, receives those messages, and injects mouse events into macOS.

This is much more realistic than trying to make the iPhone pair as a generic Bluetooth mouse.

## Product Goal

Turn the iPhone into a usable mouse/touchpad for a MacBook using Bluetooth, with:

- cursor movement
- left click
- right click
- scrolling
- drag support
- reconnect behavior

## Build Plan

### 1. Build the Mac app first

The Mac app should:

- scan for the iPhone over BLE
- connect to the iPhone app
- request Accessibility permission
- translate incoming messages into:
  - cursor movement
  - mouse down/up
  - scroll events
  - drag behavior

This de-risks the system early because macOS input injection is the part the user will actually feel.

### 2. Build the iPhone app as the BLE peripheral

The iPhone app should:

- use `CoreBluetooth`
- advertise one custom BLE service
- expose characteristics for:
  - `pointerDelta`
  - `buttonState`
  - `scrollDelta`
  - optional `deviceStatus`

The app only needs to communicate with your own Mac app, so a custom protocol is fine.

### 3. Start with touchpad mode, not motion mode

Use the iPhone screen like a trackpad:

- one-finger drag = move cursor
- one-finger tap = left click
- two-finger tap = right click
- two-finger drag = scroll
- press-and-hold + move = drag

This will be much easier to make precise and comfortable than using gyro-based control.

### 4. Define a tiny packet protocol

Send small BLE messages at roughly 30 to 60 Hz.

Suggested message types:

- `move(dx, dy)`
- `click(button, state)`
- `scroll(sx, sy)`
- `gesture(type)`
- `keepalive`

Keep packets compact and predictable to reduce latency and parsing overhead.

### 5. Add pairing and reconnect logic

The Mac app should:

- remember the selected iPhone peripheral
- reconnect automatically when possible
- show connection state clearly

The iPhone app should:

- expose a simple device name
- indicate whether a Mac is connected

### 6. Handle macOS permissions early

The Mac app will need Accessibility permission in order to control the cursor and send click events.

First-run flow should:

- explain why permission is needed
- direct the user to System Settings if access is not granted
- block input features until permission is available

### 7. Tune latency and feel

After the basic link works, improve usability with:

- cursor sensitivity control
- acceleration curve
- dead-zone filtering
- packet smoothing
- optional invert/natural scroll settings

This step is critical for making the app feel like a real input device instead of a demo.

### 8. Add optional motion mode later

Once touchpad mode works well, add an optional presentation mode using motion sensors:

- tilt to move cursor
- tap for click

This should be a secondary feature, not the default control mode.

### 9. Decide scope early

Choose one of these targets:

- `Prototype`: both apps open in foreground, manual connect
- `Polished app`: reconnect, settings, onboarding, better error states
- `Distribution-ready`: packaging, testing, and careful review of platform limitations

## Suggested Timeline

### Week 1

- create Mac app
- scan/connect over BLE
- test local cursor movement using fake input data

### Week 2

- create iPhone app
- implement touch surface
- send pointer deltas over BLE

### Week 3

- add clicks, scrolling, dragging
- add connection state and reconnect
- finish permission flow

### Week 4

- tune smoothing and sensitivity
- test latency and edge cases
- prepare packaging and documentation

## Biggest Risk

A true "pair the iPhone to the Mac like a normal Bluetooth mouse" experience is likely not the right target with public iOS APIs.

The realistic target is:

- custom BLE communication
- custom Mac companion app
- local event injection on macOS

## Good First Milestone

The best first milestone is:

"Move the Mac cursor from iPhone touch gestures over BLE with both apps open."

If that works smoothly, the rest of the mouse features are straightforward extensions.

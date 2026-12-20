# SpaceMouse Navigation for Blockbench

Smooth 6DoF viewport navigation in [Blockbench](https://www.blockbench.net) with 3Dconnexion SpaceMouse devices. The plugin uses the same 3DxWare navigation engine that Blender, Siemens NX and other CAD tools use.

## Features

- **Uses the 3DxWare driver's navigation.** Motion uses your 3DxWare settings and stays in sync with each frame Blockbench draws.
- **Rotates around the model under the view.** Hit-testing finds the part of the model at the view centre or the mouse pointer and rotates around it. A pivot marker shows the rotation point.
- **Works in every view.** Perspective, free orthographic, and locked side views. Rotating with the SpaceMouse in a side view picked with the X/Y/Z view gizmo unlocks it and switches to perspective, like dragging the gizmo, so you can turn the model right away. Pan and zoom keep the side view locked. You can turn this off in the plugin settings.
- **Driver features work.** Fit, named views (Front, Top, Right, …), and zoom toward the pointer.
- **Bind Blockbench actions to buttons.** Every Blockbench action appears in the 3Dconnexion Properties button editor.
- **Works alongside the mouse.** After SpaceMouse motion, normal mouse orbiting continues from the same spot without jumping.
- **Fallback without the driver.** If 3DxWare isn't running, the plugin reads the device directly through WebHID, with its own speed, smoothing and axis settings.

## Requirements

- Blockbench 4.0 or newer (desktop app; the web app in Chrome or Edge may also work)
- A 3Dconnexion SpaceMouse
- [3DxWare 10](https://3dconnexion.com/drivers/) for driver mode (recommended)

## Installation

1. Download [`spacemouse.js`](spacemouse.js).
2. In Blockbench, open **File → Plugins → Load Plugin from File** and pick `spacemouse.js`.
3. You should see "SpaceMouse: connected to 3DxWare". If not, use **View → Connect SpaceMouse**.

## Configuration

- **Driver mode:** with Blockbench in front, open **3Dconnexion Properties**. Blockbench appears as its own application, with settings for speed, rotation centre, lock horizon and buttons.
- **Plugin settings:** in **File → Plugins**, open SpaceMouse Navigation and go to its **Settings** tab. There you can choose the input mode (Auto, Driver only or Direct HID only), choose whether Fit and the named views frame all visible parts or only the selected parts, turn the pivot marker on or off, choose whether rotating unlocks side views and whether an unlocked view stays orthographic or switches to perspective, and tune the direct-mode speeds, deadzone, curve, smoothing, axis inversion and button actions.

## How it works

3DxWare 10 runs a local navigation server (`3DxNLServer`) that speaks WAMP v1 over a secure WebSocket on `127.51.68.120`. The plugin registers Blockbench as a navigation client.

1. The driver reads the camera, projection, model and selection bounds, and asks the plugin to hit-test the scene.
2. Once per animation frame, it writes back the new camera pose.
3. The plugin keeps Blockbench's orbit target on the view axis, so the editor's own camera controls stay in sync.

## Troubleshooting

- **No connection in driver mode.** Make sure 3DxWare 10 is running. Open the developer console (Help → Developer → Open Dev Tools) and look for `[SpaceMouse]` messages.
- **The view moves twice.** Set Input mode to "3DxWare driver only" so the direct HID path never starts.
- **The view is rolled or upside down.** In driver mode the plugin shows exactly the camera pose 3DxWare computes, so the controls always match what's on screen. Turn on *Lock horizon* in 3Dconnexion Properties to keep the view upright. Dragging with the mouse also levels the camera again, smoothly; a plain click never moves the view.

## License

[MIT](LICENSE) © 2026 Enes ÇALDIR

This project contains no 3Dconnexion SDK code. 3Dconnexion and SpaceMouse are trademarks of 3Dconnexion. This project is not affiliated with or endorsed by 3Dconnexion or Blockbench.

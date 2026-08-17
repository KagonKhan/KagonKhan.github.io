# Screenshots wanted for the particles page

Drop the files in this directory under these exact names and the placeholders in
`particles.md` / `README.md` will line up — each one is marked there with an
`<!-- SCREENSHOT: ... -->` comment saying where it goes. Un-comment the `![...]()`
line next to it once the file exists.

Launch with the hardware driver, or the frame rate in the shot will be a lie:

```sh
GALLIUM_DRIVER=d3d12 ./particles
```

| File | Shot | Why |
|---|---|---|
| `hero-splat-1m.png` | Splat pipeline, ~1M particles, attractor pulling a spiral or vortex. Panels visible but not covering the interesting part. | Landing page + top of the particles page. This is the one that has to sell it in one glance. |
| `tuning-panel.png` | The **Simulation Tuning** panel, close-cropped. Chunk slider at 1024 showing `16 KiB per chunk (fits L1d, 32 KiB)`, parallel toggle on, fused-pass timing visible. | Backs up the whole chunk-size section. The cache annotation is the detail worth showing. |
| `scene-bodies.png` | A `Frame` containing the particles, plus a `Segment` and a `Box` inside it being bounced off. Bounce factor high enough that trails are visible. | Shows the SDF bodies actually doing something — the frame containment especially. |
| `mode-points.png` | Same scene, **POINTS** mode. | Half of the pipeline comparison. Keep the camera and particle count identical to the splat shot. |
| `mode-splat.png` | Same scene, **SPLAT** mode. | Other half. The difference should be obvious side by side. |

## Optional, if any turn out well

| File | Shot |
|---|---|
| `docked-layout.png` | The full app with the ImGui dock layout — all panels, console at the bottom. Shows it's a real tool rather than a demo. |
| `emitter-burst.png` | High spawn rate with a short lifetime, mid-burst. |

## Notes

- Landscape, and don't shrink below ~1600px wide — the panel text has to stay readable.
- PNG. The particle field is high-frequency noise and JPEG destroys it.
- Crop off the desktop/window chrome.
- Turn off the ImGui metrics/debugger window unless the shot is specifically about frame cost.

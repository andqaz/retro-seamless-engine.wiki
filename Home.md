# RSE field guide

**Retro Seamless Engine 1.0.0 · Windows 11 x64**

Start with a game you already own. Choose one question and follow it through the pipeline.

1. [Install, add a game and choose a profile](https://github.com/andqaz/retro-seamless-engine/wiki/Getting-Started)
2. [Half-Life lab — five controlled comparisons](https://github.com/andqaz/retro-seamless-engine/wiki/Half-Life)
3. [Renderer selection and the frame pipeline](https://github.com/andqaz/retro-seamless-engine/wiki/Rendering)
4. [Surface reconstruction and geometry](https://github.com/andqaz/retro-seamless-engine/wiki/Materials-and-Geometry)
5. [Lighting, moving shadows and static receivers](https://github.com/andqaz/retro-seamless-engine/wiki/Lighting-and-Shadows)
6. [Widescreen cameras, mouse, keyboard and gamepads](https://github.com/andqaz/retro-seamless-engine/wiki/Display-and-Controls)
7. [Frame pacing and performance measurement](https://github.com/andqaz/retro-seamless-engine/wiki/Frame-Pacing)
8. [LAN diagnostics, backups and troubleshooting](https://github.com/andqaz/retro-seamless-engine/wiki/Recovery-and-Network)
9. [Build the Windows application](https://github.com/andqaz/retro-seamless-engine/wiki/Building)

### Which layer am I seeing?

```mermaid
flowchart TD
 A[Installed game] --> B[Game profile]
 B --> C[Launch configuration and input]
 B --> D[Optional preparation in a working copy]
 D --> E[Game engine]
 C --> E
 E --> F[Supported engine or API adapter]
 E --> G[Window capture]
 F --> H[Presentation]
 G --> I[RGB screen effects]
 I --> H
```

A feature can operate before launch, inside an engine adapter, or on the displayed frame. Comparing the input and output of the last step leaves earlier changes visible on both sides. Use two launches to measure the entire stack.

[Interactive demo](https://andqaz.github.io/retro-seamless-engine/) · [Source and license](https://github.com/andqaz/retro-seamless-engine)

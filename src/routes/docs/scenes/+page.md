---
title: Scenes
description: Create preset layouts for your live stream.
---

# Scenes

> Create preset layouts for your live stream.

A scene sets content that should be displayed permanently in the output, including setting a style, until the scene is changed or cleared. Scene content will remain even when you press Clear all. Normally you want to use scenes to simplify live streaming, so if you are not streaming from FreeShow you probably don't need to use scenes.

An [output style](./styles) is more powerful that a scene, and is what actually changes how output content looks, scenes just sets permanent backgrounds, overlays, and the selected output style.

Currently a scene has three specific features:

1. **Background media** is used to permanently set a Camera feed, screen capture or network stream input in the background.
2. **Output style** in a scene works like any output style normally does. Change layers in the output style to choose what the output shows. When no output style is chosen the scene will show no layers, including no text. Content added in the scene will show regardless of what layers are visible by the style.
3. **Overlays** is useful for having a permanent logo and other content in the scene.

:::admonition type=note
A Scene does not go on top of the output, it changes what content is visible in the output! Most of what a scene does can be done without scenes, but this simplifies the process a lot and gives a neat preview of how it will look.
:::

Right click a scene and choose "Specific outputs" so it only changes one output. A scene can be dragged onto any slide if you wish to trigger it from that slide like an action.

:::admonition type=tip
If you output slide content to an output with a scene that does not have the "Slide" layer on, it will still be outputted, but not visible. So it will display the moment you change to a scene with an output style that allows it. Also if a video is playing and you change to a scene without the video, the video will neatly fade out.
:::

## FAQ

-   **Why do I need scenes?**

    You might not need scenes, it depends on the use case. But normally you only need it if you are live streaming from FreeShow. Otherwise there are probably simpler ways of doing what you need to do, like using actions to change the output style, or locking overlays to get a permanent logo. Advantages of scenes are that the chosen content remains in the output, and the neat preview of how it's going to look.

-   **What is the difference between a scene and a style?**

    An output style is what actually changes how output content looks or what layers are outputted, scenes just sets permanent backgrounds, overlays, and the selected output style. So content can be displayed in an output without a scene or style, the style changes how it looks, and the scene changes what content is displayed, including the set output style.

-   **How to set a scene on only the live stream output?**

    You can right click any scene, choose "Specific outputs", and choose just one or a few outputs where the scene will be set.

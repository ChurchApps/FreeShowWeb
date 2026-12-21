---
title: Blackmagic
description: Send outputs to a Blackmagic Design DeckLink card over SDI or HDMI, also as separate fill and key.
---

# Blackmagic

> Send any output straight to a Blackmagic Design DeckLink card over SDI or HDMI. With a card that has a keyer, FreeShow can also send fill and key as two separate signals.

Some video switchers, recorders and screens are connected by SDI instead of to a computer screen. A DeckLink card lets FreeShow send its output there directly, without a converter.

You need the Blackmagic _Desktop Video_ driver installed. Each connector (or pair of connectors) on the card shows up as its own device. You can give them names in _Desktop Video Setup_, and FreeShow will show these names.

![Blackmagic settings of an output with device, display mode, pixel format and SDR](/images/docs/Blackmagic-Settings.webp "The Blackmagic settings of an output (device without a keyer)")

## Enabling the output

Go to **Settings > Outputs**, select an output and enable _Blackmagic_. Then choose the _Device_ and the _Display mode_.

The display mode is the resolution and frame rate, for example "1080p59.94". It should be the same as your switcher or screen uses.

The output will no longer open as a window on your computer. The picture goes directly to the card.

:::admonition type=tip
Connectors of the same card normally run at the same frame rate. When you add a new Blackmagic output, FreeShow suggests the display mode your other Blackmagic outputs already use.
:::

### Pixel format

You can keep the default _8-bit YUV_. _10-bit YUV_ gives smoother gradients, but needs more processing power.

## Fill and key

A switcher can put your lyrics or lower thirds on top of the camera picture using two signals:

-   **Fill** is the picture itself (the text, a bar behind it, a logo).
-   **Key** is a black and white picture telling the switcher what should be visible. White is visible, black is transparent and grey is semi-transparent.

FreeShow creates both from the transparency of the output.

### Preparing the card

The card has to know which two connectors to use. Open _Desktop Video Setup_, select the device and set _Connector mapping_ (in the _Connectors_ tab) to a pair, for example "SDI 1 & SDI 2". The first connector sends the fill, the second the key. Connect both to your switcher.

![Connector mapping in Desktop Video Setup set to a pair of SDI connectors](/images/docs/Blackmagic-Connector_mapping.webp "Choose a pair of connectors for fill and key")

### Enabling the alpha key

Choose an _Alpha key_ type on the Blackmagic output. It's only shown if the selected device supports keying. FreeShow then chooses the right pixel format automatically, so the pixel format option is hidden.

-   **Off**: a normal picture without key.
-   **Straight**: fill and key with straight alpha.
-   **Premultiplied**: fill and key with premultiplied alpha. Only shown if the card can send fill and key on separate connectors.

The alpha type has to match the keyer on your switcher. If your switcher has a "Pre Multiplied Key" option turned on, choose **Premultiplied**, otherwise **Straight**.

![Alpha key dropdown with Off, Straight and Premultiplied](/images/docs/Blackmagic-Alpha_key.webp "Choose the alpha key type")

:::admonition type=tip
Only bright semi-transparent areas show the difference, like a coloured bar behind the text or soft edges. If they look too bright or too dark on the switcher, the alpha type doesn't match. Try the other one.
:::

Some cards can only key internally: they put the graphics on top of the video coming into their own input and send one finished picture. FreeShow uses the card's internal keyer automatically in that case.

### Only showing what you want

Everything that is transparent in the output will be transparent on the switcher. Create a [style](./styles) for this output without a background, so only the text and graphics are visible. Semi-transparent items, like a bar behind the text, will be semi-transparent on the switcher too.

### Setting up the switcher

On the switcher, use a keyer (for example a downstream keyer) with the fill input as the _fill source_ and the key input as the _key source_. Set its pre-multiplied option to match the _Alpha key_ type in FreeShow, and put the key on air.

## Troubleshooting

-   **The key is black:** check that _Alpha key_ is not set to _Off_, and that the device uses a pair of connectors in _Desktop Video Setup_.
-   **No picture at all:** make sure no other program is using the card, and that the display mode is supported by your switcher. Updating the _Desktop Video_ driver can also help.
-   **Seeing what happens:** start FreeShow from a terminal to see its log. Lines starting with "[BMD]" are from the Blackmagic output, for example "keying enabled (external, premultiplied alpha)".

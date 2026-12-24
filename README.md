# Shadow Garden

Type words and watch flowers grow through the letters. One HTML file, no build step, no dependencies.

![Shadow Garden demo: typing grows flowers, a slider resizes the words, palettes recolor the page, and Poster mode animates the words](docs/demo.gif)

## Run it

**[Open the live app](https://omkarshirole.github.io/shadow-garden/)**, or clone the repo and open `index.html` in a browser.

```sh
git clone https://github.com/omkarshirole/shadow-garden.git
```

## Type mode

| Do this | What happens |
| --- | --- |
| Type | Letters appear and flowers grow from them |
| Space | Cuts the stem of the letter before it |
| Arrow keys, Home, End, or a click on the words | Moves the cursor, so you can edit anywhere |
| Backspace or Delete | Withers the letter before or after the cursor |
| Enter or Clear | Clears the garden. Undo stays available for 8 seconds |
| Drag the size slider up or down | Makes the words bigger or smaller. Double-click it to reset |
| Pick a swatch | Changes the palette, and every button recolors to stay readable |
| Save PNG or Save SVG | Downloads a still |

Your words, flowers, colors and size are saved in your browser, so they're still there after a refresh.

## Poster mode

Turn up to 40 characters into a looping animation.

- Four aspect ratios: 1:1, 4:5, 9:16 and 16:9
- Motion presets such as Breathe, Grow & wither, Typed, Gust and Pulse
- 18 palettes, or your own five colors
- Copy link gives you an address that opens the same garden for anyone
- Export as MP4, WebM or a zip of PNG frames at 30 fps

MP4 export needs a browser with WebCodecs video encoding, such as a recent Chrome or Edge. Other browsers can use WebM or PNG frames.

## Accessibility

Controls work with a keyboard and have labels for screen readers. The interface follows your system settings for reduced motion, reduced transparency and higher contrast. With reduced motion on, flowers rest instead of swaying, and a poster plays once when you pick a motion.

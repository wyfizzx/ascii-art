# ascii-art

Turn any photo into ASCII art you can put on your GitHub profile.

**[Try it in your browser](https://wyfizzx.github.io/ascii-art/)** (nothing to install)

| Before | White | Color |
| --- | --- | --- |
| <img src="examples/before.png" width="260" alt="Pixel drawing of a moon over mountains and a lake"> | <img src="examples/white.svg" width="260" alt="The same drawing as white ASCII art"> | <img src="examples/color.svg" width="260" alt="The same drawing as colored ASCII art"> |

## Features

- Choose a photo or drag one onto the page
- Adjust the detail, contrast and brightness
- Use white letters or keep the photo's colors
- Black or transparent background
- Your photo stays on your computer and is never uploaded

## How to use it

1. Open the [converter](https://wyfizzx.github.io/ascii-art/), or download `index.html` and open it.
2. Choose a photo. Clear subjects on dark backgrounds work best.
3. Adjust the sliders and click **Download ascii.svg**.
4. Upload `ascii.svg` to your repo and add this to your README:

```html
<img src="./ascii.svg" width="600" alt="Describe your picture here">
```

## How it works

1. The photo is shrunk so that each pixel becomes one character.
2. The brightness of each pixel is measured.
3. Dark pixels become light characters like `.` and `~`, and bright pixels become heavy ones like `M` and `#`.
4. The characters are saved as text in an SVG image, so it stays sharp at any size.

It's one HTML file with plain JavaScript and no libraries.

## Credits

Built by [wyfizzx](https://github.com/wyfizzx) with help from Claude.

## License

[MIT](LICENSE)

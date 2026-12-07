# photobooth

A simple, elegant online photobooth. Take photos with your camera or upload your own, change the look live, and download the result as a PNG.

Everything runs in your browser. There is no account, no server and no upload: your photos never leave your device.

The whole app is one file, `photobooth.html`.

## Features

- **Camera or upload.** Shoot with a 3-second countdown, or drag and drop pictures onto the page.
- **Live preview.** The finished layout updates as soon as you change any option.
- **Layouts.** Strip (4 vertical), Collage (2×2), Polaroid (1 photo) and Film (4 across with sprocket holes).
- **Filters.** None, Sepia, Noir, Faded, Vivid, Warm, Cool and Dreamy. Filters apply after you shoot, so you can switch freely.
- **Effects.** Grain and vignette toggles.
- **Frames.** 8 frame colors and 3 styles: Plain, Rounded and Outlined.
- **Caption.** Optional text of up to 28 characters, plus an automatic date.
- **Download.** A high-resolution PNG (2× the on-screen size), named after the layout.
- **Light and dark.** Follows your system setting.

## Quick start

1. Open `photobooth.html` in a modern browser.
2. Pick **Camera** or **Upload**.
3. Choose a layout, filter, frame and style.
4. Press **Start** (camera) or add pictures (upload).
5. Press **Download** when all frames are filled.

### Using the camera

Press **Turn on camera** and allow access when the browser asks. The camera needs a secure context, so it works on `https://` pages and on `localhost`. It may not work when you open the file directly from disk in some browsers. In that case, serve the folder locally:

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000/photobooth.html`.

### Using uploads

- Drag pictures onto the drop area, or click it to choose several at once. They fill the empty frames in order.
- Click any frame in the preview to replace that one picture.
- Pictures are scaled down to at most 1600 px on the long side, then center-cropped to fit each frame.

## Project structure

```
photobooth.html   HTML, CSS and JavaScript in one file
README.md         this file
```

## How it works

- Photos are stored unfiltered. The preview and the download are drawn onto a `<canvas>`, with the chosen filter applied at draw time. This is why filters can change after shooting.
- Layouts are defined in the `geom()` function as a list of photo slots (`[x, y, width, height]`) plus a canvas size. To add a layout, add a branch there and an entry in the `LAYOUTS` object, which maps each layout to its photo count.
- Filters are CSS filter strings in the `FILTERS` object. Frame colors are in `FRAMES`.
- The camera preview is mirrored, and captured photos are mirrored to match it.

## Customizing

| To change | Edit |
| --- | --- |
| Filters | `FILTERS` |
| Frame colors | `FRAMES` |
| Layouts and sizes | `LAYOUTS` and `geom()` |
| Countdown length | the `for (var k=3; ...)` loop in `run()` |
| Output resolution | `S` (the scale factor, default 2) |
| Colors and fonts | the CSS variables at the top of the `<style>` block |

## Browser support

Works in current Chrome, Edge and Firefox. Safari does not support canvas filters, so a downloaded image may come out without the filter even though the live preview shows it. Rounded frames use `roundRect`, and fall back to square corners where it isn’t available.

## Privacy

Photos are processed locally and are not sent anywhere. Nothing is saved between visits.

## Credits

Inspired by the idea of vintage photobooth sites such as mysketchbooth.com and lensbooth.app . This is an independent project and shares no code or branding with it.

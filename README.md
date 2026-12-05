# mandel

Mandelbrot explorers.

- `mandel.py` – draws the Mandelbrot set with tkinter.
- `rubberband.py` – same, with rubber-band zoom.
- `index.html` – browser version. Open the file in any modern browser; no build step or server needed.

## Browser version

Controls in the side panel:

- **Fractal**: Mandelbrot or Julia, power *n* in z<sup>n</sup> + c, Julia constant
- **Iteration**: max iterations, escape radius
- **Colour**: palette (including the original `mandel.py` colours), smooth colouring, density, offset, inside colour
- **View**: edit the bounds directly, keep aspect ratio, render resolution
- Zoom out, back, reset, save as PNG

Mouse and keys:

- Drag a box to zoom in (as in `rubberband.py`)
- Scroll wheel zooms at the cursor; double-click zooms in, Shift+double-click zooms out
- Alt/Option-click picks that point as the Julia constant
- `+` / `-` zoom, `Backspace` goes back, `r` resets

The current view and settings are kept in the URL, so you can bookmark or share a view.

# Amer Karim Optics Calculator

Geometric optics for secondary-school physics: thin lenses, spherical mirrors, refraction, and the lens maker equation, with a ray diagram.

## What it does

- **Image in a lens or mirror:** object distance and focal length in, image distance `di`, magnification `m`, and whether the image is real or virtual, upright or inverted, magnified or reduced. A ray diagram is drawn to scale with the focal points, the object and the image.
- **Refraction:** Snell's law `n1 sin t1 = n2 sin t2`, the critical angle for total internal reflection (with a clear message when the light goes the other way), and the speed of light in each medium.
- **Lens maker:** `1/f = (n - 1)(1/R1 - 1/R2)`, and whether the lens is converging or diverging.

## Files

| File | Purpose |
|---|---|
| `index.html` | the page (Arabic, right to left) |
| `lib.js` | the optics: lens/mirror equation, lens maker, Snell, critical angle |
| `test.js` | Node tests: textbook cases plus 500 random images and 300 reversibility checks |

## Tests

```
node test.js
```

Checks the converging lens at 3f, the object inside the focal length (virtual, magnified), the diverging lens, the object at 2f, a mirror with `f = R/2`, the lens maker on two lenses, Snell's law both ways, total internal reflection, and the critical angle. Then 500 random lens positions for the lens equation and the magnification sign rules, and 300 air-glass-air reversibility checks.

## Live

https://amerkarim114-hab.github.io/Amer-Karim-Optics-Calculator/

## Author

Amer Karim. Unofficial student tool.

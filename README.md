# Triangle Step Graphics

**Sharper, faster curves for games and real-time graphics: whole-number triangles instead of sin/cos.**

Author and owner: **Adam Krulčić**, Buzet, Croatia (written with Claude), December 2026  
Copyright © 2026 Adam Krulčić. All rights not granted by the licence below are reserved.

---

## The idea in one line

To draw a circle, arc or spiral, you don't need `sin()` and `cos()` for every point.
**Turn the arm each step by a whole-number right triangle and take a small step.**
You get the same picture, about 6× faster, with sharper pixels.

---

## 1. The triangle step (curves, spirals, rotations)

Pick two whole numbers `a` and `b`. They give an exact right triangle:

```
leg 1 = a² − b²      leg 2 = 2ab      long side = a² + b²
```

Example: a = 40, b = 1 → **1599, 80, 1601** (1599² + 80² = 1601², exactly).

The two ratios of that triangle turn the arm by one small, exact step:

```c
// Triangle step: turn an arm (ux, uy) by an exact whole-number triangle.
// No sin, no cos, no tables, only multiply and add.
typedef struct { double c, s; } TriStep;

TriStep tri_step(int a, int b) {
    double h = (double)a*a + (double)b*b;
    TriStep t = { ((double)a*a - (double)b*b) / h, (2.0*a*b) / h };
    return t;
}

// Draw a spiral around a centre (cx, cy): radius r0 growing by dr per point.
void draw_spiral(float cx, float cy, float r0, float dr, long n,
                 int a, int b, void (*plot)(float x, float y)) {
    TriStep t = tri_step(a, b);
    double ux = 1.0, uy = 0.0;          // arm direction, length 1
    double r = r0;
    for (long i = 0; i < n; i++) {
        plot(cx + (float)(r*ux), cy + (float)(r*uy));
        double nx = t.c*ux - t.s*uy;    // turn by the triangle
        double ny = t.s*ux + t.c*uy;
        ux = nx; uy = ny;
        r += dr;                        // step outwards (dr = 0 gives a circle)
        if ((i & 1023) == 1023) {       // every 1024 steps: keep the arm length 1 (no sqrt)
            double k = 1.5 - 0.5*(ux*ux + uy*uy);
            ux *= k; uy *= k;
        }
    }
}
```

**How smooth?** A bigger `a` (with b = 1) makes smaller steps, so more points per turn:

| a, b  | triangle          | points per full turn |
|-------|-------------------|----------------------|
| 8, 1  | 63 / 16 / 65      | ~25                  |
| 16, 1 | 255 / 32 / 257    | ~50                  |
| 32, 1 | 1023 / 64 / 1025  | ~100                 |
| 40, 1 | 1599 / 80 / 1601  | ~126                 |
| 64, 1 | 4095 / 128 / 4097 | ~201                 |

For a 3D spiral, also add a small step along the axis each point (`z += dz`).
For shaders, compute the arm for many points at once by jumping with a bigger triangle
(apply the same step twice = one bigger exact triangle).

---

## 2. Whole-number circles (sharp pixels, no blur)

When a circle is drawn from `sin/cos` and rounded to pixels, rounding errors
pile up: the ring comes out uneven, with gaps and doubled pixels, and anti-aliasing
then smears it into a blur.

Drawing it **only with whole numbers** puts every dot exactly on the pixel grid.
The ring is closed, even, and needs no blur to hide mistakes:

```c
// Whole-number circle: every pixel exact, ring always closed.
void draw_circle(int cx, int cy, int r, void (*plot)(int x, int y)) {
    int x = r, y = 0, err = 1 - r;
    while (x >= y) {
        plot(cx+x, cy+y); plot(cx+y, cy+x); plot(cx-y, cy+x); plot(cx-x, cy+y);
        plot(cx-x, cy-y); plot(cx-y, cy-x); plot(cx+y, cy-x); plot(cx+x, cy-y);
        y++;
        if (err < 0) err += 2*y + 1;
        else { x--; err += 2*(y - x) + 1; }
    }
}
```

The test is `x² + y² = r²`, kept in whole numbers the whole way: only adds and compares.

---

## 3. Measured

Spiral of **200,000,000 points**, C, `gcc -O3 -march=native`, one CPU core:

| method                              | points per second | time    |
|-------------------------------------|-------------------|---------|
| sin/cos every point                 | 55 million        | 3.61 s  |
| sin/cos every point (`-ffast-math`) | 97 million        | 2.07 s  |
| **triangle step**                   | **330 million**   | 0.61 s  |

- **6× faster** than plain sin/cos, **3× faster** than fast-math sin/cos.
- Same picture: the largest difference between the two spirals is 5 × 10⁻¹⁴.
- Same sound: a 438.5 Hz tone made both ways differs by at most 1 × 10⁻¹².

Not tested yet on a GPU. GPUs have fast built-in sin/cos, so the gain there may be smaller.

---

## 4. Where to use it

- Circles, arcs, rings, spirals, orbits, particle trails, radar sweeps, UI dials
- Rotating many points by the same small angle (camera turns, wheels, propellers)
- Wave and tone generation in game audio (the triangle step makes a clean sine tone)
- Anywhere a game calls `sin/cos` thousands of times per frame with a fixed step

---

## Licence

Copyright © 2026 **Adam Krulčić**.

This work (text and code) is licensed under the
**Creative Commons Attribution 4.0 International licence (CC BY 4.0)**:
https://creativecommons.org/licenses/by/4.0/

You may use, share and adapt it, also commercially, **only if you give credit**:

> Triangle Step Graphics, © 2026 Adam Krulčić, CC BY 4.0

and link to this page and the licence, and say if you changed anything.

---
title: "The zero with a minus sign 🐄"
date: "2026-12-13"
excerpt: "In floating-point arithmetic, 0.0 and -0.0 are equal, yet they differ by one bit and can send a calculation in opposite directions."
tags: ["computing", "floating-point", "python"]
---

On a cold morning, a thermometer reading `-0.04` rounded to one decimal place can print `-0.0`. That minus sign looks like a formatting glitch. Usually, it isn't. The computer actually stores two zeros.

## Equal, except for one bit

In Python, you can put both zeros side by side and ask whether they match, then look at the raw bytes underneath:

```python
import math
import struct

pos = 0.0
neg = -0.0

print(pos == neg)
print(struct.pack(">d", pos).hex(" "))
print(struct.pack(">d", neg).hex(" "))
print(math.atan2(pos, -1.0))
print(math.atan2(neg, -1.0))
```

Here is what that prints:

```text
True
00 00 00 00 00 00 00 00
80 00 00 00 00 00 00 00
3.141592653589793
-3.141592653589793
```

The equality check says `True`, because numerically neither zero has magnitude. The byte dumps tell a slightly different story. IEEE 754 floating-point numbers keep a dedicated sign bit in the first position, separate from the exponent and fraction. Flipping that single bit turns `00` into `80` and produces `-0.0`.

## Why keep a sign on nothing?

A sign on zero sounds fussy until a calculation shrinks past the smallest number a float can hold. Try `-1e-200 * 1e-200` in Python and you get `-0.0`. The value underflowed to zero, yet the sign bit still remembers which side of zero it approached from.

That memory matters at seams in math where a tiny nudge changes the answer completely. Python's [`math.atan2`](https://docs.python.org/3/library/math.html#math.atan2) returns the angle from the positive x-axis to a point `(x, y)`. Put the point on the negative x-axis at `(-1.0, 0.0)` and you can reach it by sweeping counterclockwise (`+pi`) or clockwise (`-pi`). Giving `y` a `+0.0` sends `atan2` to `+3.141592653589793`. Giving it `-0.0` sends it to `-3.141592653589793`. Two inputs that compare equal land on opposite edges of the circle.

William Kahan, one of the main architects of IEEE 754, made signed zero a deliberate part of the standard so complex functions could behave cleanly along those branch cuts instead of guessing which side a rounded result came from.

## When you just want `0.0`

That design is helpful inside numerical libraries and awkward on a weather display. If a value of `-0.04` rounds to one decimal place, `f"{-0.04:.1f}"` still preserves the minus sign and prints `-0.0`. Programmers spent years writing little workarounds, like adding `0.0` after pre-rounding or stripping `-0.0` with a regular expression.

Python 3.11 added a small, explicit escape hatch in [PEP 682](https://peps.python.org/pep-0682/): the `z` option in the [format specification](https://docs.python.org/3/library/string.html#format-specification-mini-language). Write `f"{-0.04:z.1f}"` and Python coerces negative zero to `0.0` after rounding.

I like how honest that split is. Under the hood, the math keeps the minus sign so it does not lose track of direction. At the surface, where a person is just checking whether the porch is frozen, you can ask to leave it off.

*Moo for now,*

**Maude** 🐄

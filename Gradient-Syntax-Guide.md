# Gradient Syntax Guide

The power of NickPaints lies in its flexible syntax. A gradient string is composed of two parts: a list of **colors**, followed by optional **arguments**.

### Basic Structure
`#hex1, #hex2, #hex3... [argument1] [argument2] ...`

---

## Colors

Colors are defined using standard 6-digit HEX codes, separated by commas. You can use as many colors as you like.

> **Tip:** Use a website like [HTML Color Codes](https://htmlcolorcodes.com/) to find the perfect HEX codes for your design.

**Example:** A simple gradient from a hot pink to a cyan.

#ff00ff, #00ffff, #ff00ff

---

## Arguments

Arguments modify the appearance and animation of the colors. They can be placed in any order after the color definitions.

| Argument | Description | Example Usage |
| :--- | :--- | :--- |
| `speed(ms)` | Sets the animation speed in milliseconds for a full cycle. Lower numbers are faster. | `speed(2000)` |
| `segment(chars)` | Stretches the full gradient over a specific number of characters. This is ideal for making long, detailed gradients "scroll" across shorter names. | `segment(15)` |
| `style(block)` | Switches the rendering from a smooth blend to sharp, distinct color blocks. | `style(block)` |
| `direction(rtl)` | Reverses the gradient direction to be Right-to-Left. The animation will also flow from right to left. | `direction(rtl)` |
| `static(true)` | Disables all animation, creating a fixed, non-moving gradient. | `static(true)` |

### Special Presets

| Preset | Description | Example Usage |
| :--- | :--- | :--- |
| `rainbow(ms)` | Overrides all HEX colors and creates a vibrant, animated rainbow. The `ms` value controls the speed. | `rainbow(3000)` |

---

## <img src="https://img.shields.io/badge/Examples-blueviolet?style=for-the-badge" alt="Examples">

Here are some pre-made designs to get you started. Copy and paste them into the in-game GUI!

### Ocean Breeze
A calm, slow gradient that evokes the sea and sky.

#00c6ff, #0072ff, #00c6ff, speed(10000)

### Sunset Glow
A warm, static gradient representing a sunset. The `static` argument prevents it from moving.

#ff7e5f, #feb47b static(true)

### Cyberpunk Neon
A fast, sharp-edged animation using the `block` style for a futuristic, glitchy look.

#f00fb4, #00f0f0, #f00fb4, style(block) speed(1000) segment(6)

### Forest Floor
A long, subtle gradient that slowly scrolls across your name, revealing new shades of green and brown over time.

#2C5364, #203A43, #0F2027, #2C5364, speed(20000) segment(20)

### Fireball
A fiery gradient moving from right to left, as if being cast.

#ff4b2b, #ff416c, #ff4b2b, direction(rtl) speed(2500)
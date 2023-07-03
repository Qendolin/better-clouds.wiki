# Categoies

## Common

### Presets

- [Shader Preset](#shader-preset)
- [Preset Title](#preset-title)

### Generation

- [Size XZ](#size-xz)
- [Size Y](#size-y)
- [Spacing](#spacing)
- [Sampling Scale](#sampling-scale)
- [Distance](#distance)

### Appearance

- [Enabled](#enabled)
- [Opacity](#opacity)
- [Opacity Factor](#opacity-factor)

### Shaders

- [Iris Support](#iris-support)
- [Gamma](#gamma)
- [Day Brightness](#day-brightness)
- [Night Brightness](#night-brightness)
- [Sun Path Angle](#sun-path-angle)

---

## Generation

### Visual

- [Random Placement](#random-placement)
- [Fuzziness](#fuzziness)
- [Sparsity](#sparsity)
- [Y-Range](#y-range)
- [Y-Offset](#y-offset)
- [Spacing](#spacing)
- [Sampling Scale](#sampling-scale)
- [Shuffle](#shuffle)

### Performance

- [Distance](#distance)
- [Chunk Size](#chunk-size)

---

## Appearance

### Geometry

- [Size XZ](#size-xz)
- [Size Y](#size-y)
- [Scale Falloff Minimum](#scale-falloff-minimum)
- [Travel Speed](#travel-speed)
- [Wind Factor](#wind-factor)

### Visibility

- [Enabled](#enabled)
- [Opacity](#opacity)
- [Opacity Factor](#opacty-factor)
- [Opacity Exponent](#opacty-exponent)
- [Fade Edge](#fade-edge)

### Color

- [Color Variation Factor](#color-variation-factor)
- [Gamma](#gamma)
- [Day Brightness](#day-brightness)
- [Night Brightness](#night-brightness)
- [Saturation](#saturation)
- [Tint](#tint)

---

## Performance

### Generation

- [Spacing](#spacing)
- [Chunk Size](#chunk-size)
- [Distance](#distance)
- [Sparsity](#dparsity)
- [Fuzziness](#fuzziness)
- [Shuffle](#shuffle)

### Technical

- [Use Persistent Buffers](#use-persistent-buffers)

---

## Shaders

### General

- [Iris Support](#iris-support)
- [Cloud Override](#cloud-override)

### Presets

- [Selected Preset](#selected-preset)
- [Preset Title](#preset-title)

### Color

- [Gamma](#gamma)
- [Day Brightness](#day-brightnes)
- [Night Brightness](#night-brightness)
- [Saturation](#saturation)
- [Tint](#tint)

### Technical

- [Sun Path Angle](#dun-path-angle)
- [Sunrise Start Time](#sunrise-start-time)
- [Sunrise End Time](#sunrise-end-time)
- [Sunset Start Time](#sunset-start-time)
- [Sunset End Time](#sunset-end-time)
- [Upscale Resolution Factor](#upscale-resolution-factor)
- [Use Iris FBO](#use-iris-fbo)
- [Write Depth](#write-depth)

---

# Entries

### Chunk Size

How many clouds are generated at once

### Cloud Override

Render clouds regardless of the shader pack settings

### Color Variation Factor

How much the color of individual cloud cubes changes dynamically

### Day Brightness

The brightness during daytime

### Distance

A factor of the regular view distance

### Enabled

Enable/Disable Better Clouds

### Fade Edge

How far along the view distance clouds start to fade out

### Fuzziness

How well defined the outline of clouds are

### Gamma

Affects the brightness and contrast
Negative values represent 1/γ

### Iris Support

Render clouds when shaders are active

### Night Brightness

The brightness during nighttime

### Opacity

The opacity of an individual cloud cube

### Opacity Exponent

Affects how quickly the maximum opacity is reached

### Opacity Factor

The final opacity is scaled by this factor

### Preset Title

The title of the preset

### Random Placement

Random offset to the individual cloud cubes

### Sampling Scale

Affects the detail frequency

### Saturation

Intensifies or reduces color vibrancy

### Scale Falloff

How big clouds appear at the edge of the view distance

### Shuffle

Can improve some visual issues and z-fighting

### Shader Preset

See [Presets](https://github.com/Qendolin/better-clouds/wiki/Presets)

### Size XZ

The width of an individual cloud cube

### Size Y

The height of an individual cloud cube

### Spacing

Horizontal distance between individual cloud cubes

### Sparsity

Removes this percentage of individual cloud cubes

### Sun Path Angle

Tilt of the sun/moon rotation axis, for compatibility with shaders that support this option

### Sunrise End Time

When the day brightness has full effect

### Sunrise Start Time

When the day brightness begins to have an effect

### Sunset End Time

When the night brightness has full effect

### Sunset Start Time

When the night brightness begins to have an effect

### Tint

Adjusts the color of the clouds

### Travel Speed

How fast the clouds travel across the sky

### Upscale Resolution Factor

The resolution that is used for upscaling, for compatibility with shaders that use TAAU (Upscaling)

### Use Persistent Buffers

Reduces memory allocation

### Use Iris FBO

Don't turn this off unless you are experiencing crashes

### Wind Factor

How much the size of individual cloud cubes changes dynamically

### Write Depth

Required by certain shader effects

### Y-Offset

Adjusts the y level of the clouds

### Y-Range

Vertical distance between individual cloud cubes

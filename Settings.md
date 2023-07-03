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

| 0% | 100% |
|----|------|
| ![0%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_color_variation_0-lg.webp) | ![100%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_default-lg.webp) |

### Day Brightness

The brightness during daytime

### Distance

A factor of the regular view distance

### Enabled

Enable/Disable Better Clouds

### Fade Edge

How far along the view distance clouds start to fade out

| 10% | 50% |
|----|------|
| ![10%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_fade_edge_10-lg.webp) | ![50%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_fade_edge_50-lg.webp) |

### Fuzziness

How well defined the outline of clouds are

| 0% | 70% | 100% |
|----|-----|------|
| ![0%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_fizziness_0-lg.webp) | ![70%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_fizziness_70-lg.webp) | ![100%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_default-lg.webp)

### Gamma

Affects the brightness and contrast
Negative values represent 1/γ

### Iris Support

Render clouds when shaders are active

### Night Brightness

The brightness during nighttime

### Opacity

The opacity of an individual cloud cube

| 5% | 33% | 66% |
|----|-----|-----|
| ![5%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_opacity_5-lg.webp) | ![33%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_opacity_33-lg.webp) | ![66%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_opacity_66-lg.webp)

### Opacity Exponent

Affects how quickly the maximum opacity is reached

#### Exponent 0.5

| 5% | 33% | 66% |
|----|-----|-----|
| ![5%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_opacity_5-exponent_0.5-lg.webp) | ![33%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_opacity_33-exponent_0.5-lg.webp) | ![66%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_opacity_66-exponent_0.5-lg.webp)

#### Exponent 1.0

| 5% | 33% | 66% |
|----|-----|-----|
| ![5%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_opacity_5-exponent_1-lg.webp) | ![33%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_opacity_33-exponent_1-lg.webp) | ![66%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_opacity_66-exponent_1-lg.webp)

#### Exponent 2.0

| 5% | 33% | 66% |
|----|-----|-----|
| ![5%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_opacity_5-exponent_2-lg.webp) | ![33%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_opacity_33-exponent_2-lg.webp) | ![66%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_opacity_66-exponent_2-lg.webp)

### Opacity Factor

The final opacity is scaled by this factor

#### With Opacity 66%

| 20% | 50% | 80% |
|-----|-----|-----|
| ![20%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_opacity_66-factor_20-lg.webp) | ![50%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_opacity_66-factor_50-lg.webp) | ![80%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_opacity_66-factor_80-lg.webp)

### Preset Title

The title of the preset

### Random Placement

Random offset to the individual cloud cubes

#### With fuzziness 0%

| 0% | 100% |
|----|------|
| ![0%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_fuzziness_0-random_placement_0-lg.webp) | ![100%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_fizziness_0-lg.webp) |

### Sampling Scale

Affects the detail frequency

| 25% | 50% | 100% | 200% | 400% |
|-----|-----|------|------|------|
| ![25%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_sampling_scale_0.25-lg.webp) | ![50%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_sampling_scale_0.5-lg.webp) | ![100%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_default-lg.webp) | ![200%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_sampling_scale_2-lg.webp) | ![400%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_sampling_scale_4-lg.webp)

### Saturation

Intensifies or reduces color vibrancy

| 0% | 100% | 200% |
|----|-----|-----|
| ![0%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_saturation_0-lg.webp) | ![100%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_saturation_100-lg.webp) | ![200%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_saturation_200-lg.webp)

### Scale Falloff

How big clouds appear at the edge of the view distance

| 0% | 25% | 100% |
|----|-----|-----|
| ![0%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_scale_falloff_0-lg.webp) | ![25%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_default-lg.webp) | ![100%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_scale_falloff_100-lg.webp)

### Shuffle

Can improve some visual issues and z-fighting

### Shader Preset

See [Presets](https://github.com/Qendolin/better-clouds/wiki/Presets)

### Size XZ

The width of an individual cloud cube

| 16 | 24 | 32 | 64 |
|----|----|----|----|
| ![16](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_default-lg.webp) | ![24](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_size_xz_24-lg.webp) | ![32](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_size_xz_32-lg.webp) | ![64](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_size_xz_64-lg.webp)

### Size Y

The height of an individual cloud cube

| 8 | 16 | 32 |
|---|----|----|
| ![8](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_default-lg.webp) | ![16](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_size_y_16-lg.webp) | ![32](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_size_y_32-lg.webp) |

### Spacing

Horizontal distance between individual cloud cubes

| 2 | 8 | 16 |
|--|----|----|
| ![2](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_spacing_2-lg.webp) | ![8](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_spacing_8-lg.webp) | ![16](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_spacing_16-lg.webp) |

### Sparsity

Removes this percentage of individual cloud cubes

| 0% | 50% | 80% |
|----|-----|-----|
| ![0%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_default-lg.webp) | ![50%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_sparsity_50-lg.webp) | ![80%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_sparsity_80-lg.webp) |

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

| #ffa0a0 | #a0ffa0 | #a0a0ff |
|----|-----|-----|
| ![ffa0a0](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_tint_ffa0a0-lg.webp) | ![a0ffa0](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_tint_a0ffa0-lg.webp) | ![a0a0ff](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_tint_a0a0ff-lg.webp) |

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

| 0% | 100% |
|----|------|
| ![0%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_wind_factor_0-lg.webp) | ![100%](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_default-lg.webp) |

### Write Depth

Required by certain shader effects

### Y-Offset

Adjusts the y level of the clouds

| -64 | 0 | 64 |
|-----|---|----|
| ![-64](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_y_offset_-64-lg.webp) | ![0](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_default-lg.webp) | ![64](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_y_offset_64-lg.webp) |

### Y-Range

Vertical distance between individual cloud cubes

| 0 | 64 | 128 |
|---|----|-----|
| ![0](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_y_range_0-lg.webp) | ![64](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_default-lg.webp) | ![128](https://raw.githubusercontent.com/Qendolin/better-clouds/1.20/assets/config_screenshots/config_y_range_128-lg.webp) |

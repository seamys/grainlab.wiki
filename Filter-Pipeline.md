# Filter Pipeline

Every image processed by GrainLab passes through 8 filter stages applied in a fixed order. Understanding this order helps when crafting presets or adding new effects.

---

## Processing Order

```
ToneCurve → ColorGrade → Fade → Halation → Bloom → Grain → Vignette → LightLeak
```

Defined in [`src/filters/pipeline.ts`](../src/filters/pipeline.ts):

```ts
applyToneCurve(result, params.toneCurve)
applyColorGrade(result, params.colorGrade)
applyFade(result, params.fade)
applyHalation(result, params.halation)
applyBloom(result, params.bloom)
applyGrain(result, params.grain)
applyVignette(result, params.vignette)
applyLightLeak(result, params.lightLeak)
```

The pipeline always operates on a **copy** of the source `ImageData`, so the original pixel data is never mutated.

---

## Stage-by-Stage Explanation

### 1. Tone Curve (`toneCurve.ts`)
**Runs first** — adjusts luminosity at the pixel level before any color work.

A simplified 3-point spline maps input luminance to output luminance separately for shadows, midtones, and highlights. Because it operates in luminance space, it doesn't introduce color casts.

**Why first?** Establishes the correct tonal foundation that all subsequent stages build on.

---

### 2. Color Grading (`colorGrade.ts`)
Applies the broadest set of color and tonal adjustments:

- **Exposure** — multiplicative brightness scaling.
- **Temperature / Tint** — shifts the white balance in the blue-yellow and green-magenta axes.
- **Saturation / Contrast** — HSL-based saturation and contrast curve.
- **Highlights / Shadows** — roll-off adjustments on bright and dark tones.
- **Midtone / Shadow / Highlight RGB offsets** — per-channel additive color toning (powers the Advanced color wheels in the UI).

**Why second?** Major color and tonal shaping should happen before optical effects (halation, bloom) that depend on having correct luminance values.

---

### 3. Fade (`fade.ts`)
Lifts the black point to simulate the look of aged or cross-processed film. Implemented as a simple linear remap: `out = in * (1 - intensity) + blackLift`.

**Why here?** Fade alters the baseline black level. Optical effects that spread light (halation, bloom) must see the final lifted blacks, not the pre-fade originals.

---

### 4. Halation (`halation.ts`)
Simulates the red glow that appears around bright areas on film, caused by light bouncing off the film base. A luminance threshold selects bright pixels; a Gaussian-style blur spreads the selected color outward and blends back additively.

**Why before Bloom?** Halation is a more subtle, directional effect. Running it before bloom means bloom can optionally amplify the halation glow if both are active.

---

### 5. Bloom (`bloom.ts`)
Similar to halation but produces a larger, softer, color-neutral glow. Applies a wide Gaussian blur to pixels above a luminance threshold and composites the result back with a soft-light blend.

**Why before Grain?** Grain is additive noise that should sit on top of the final luminance, not be blurred by bloom.

---

### 6. Grain (`grain.ts`)
Generates pseudo-random per-pixel noise. Supports:

- **Luminance grain** — monochromatic noise.
- **Color variance** — independent per-channel (R/G/B) noise to simulate color grain found in fast film stocks.
- **Shadow boost** — amplifies grain in dark areas.
- **Highlight reduction** — suppresses grain in bright areas.

**Why near the end?** Grain is a surface-level texture that should not influence any of the optical effects above. It should sit on top of the fully graded image, just like physical film grain sits on top of the dye layers.

---

### 7. Vignette (`vignette.ts`)
Darkens (or lightens) the edges of the frame using a radial gradient mask. The `feather` parameter controls how gradually the mask transitions. The `color` parameter blends between black and white so the vignette can be used to burn or dodge edges.

**Why before LightLeak?** The vignette establishes the edge exposure. Light leaks are then composited on top, allowing them to burn through or interact with the vignette in a natural way.

---

### 8. Light Leak (`lightLeak.ts`)
Composites a colored gradient originating from one of the four corners onto the image, simulating film exposed to stray light. Blended additively so it brightens the image in the leak area.

**Why last?** Light leaks are an overlay — they should sit on top of everything, including grain and vignette, just as physical light leaks occur after all photochemical processes.

---

## Thread Model

During **preview** rendering, the pipeline runs on the **main thread** using the browser's 2D Canvas API so the result appears immediately.

During **export** (single or batch), the pipeline is offloaded to a **Web Worker** (`filter.worker.ts`) using `OffscreenCanvas`. This keeps the UI fully responsive even when processing large, high-resolution images.

---

## Working with `ImageData`

Every filter function has the same signature:

```ts
function applyXxx(imageData: ImageData, params: XxxParams): void
```

Filters mutate `imageData.data` (a `Uint8ClampedArray`) **in place**. The pipeline passes the same `ImageData` object from stage to stage. Clamping to `[0, 255]` is handled automatically by `Uint8ClampedArray`.

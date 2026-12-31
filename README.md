# Film-look LUTs for Analogue

Fourteen `.cube` LUTs that give photos from the [Analogue](https://apps.apple.com/app/analogue/id6748702405) iPhone camera app the color and tone of classic film stocks and print processes. There are seven looks, each in a **soft** and a **hard** shadow version.

These are reconstructions "in the style of" each stock, built by adjusting color and tone to match the stock's known character and then tuned on real Analogue frames. They are not measured from real film.

## Previews

Each sheet shows three photos with Analogue's Neutral look and then with each LUT applied.

**Soft shadow versions**

![Contact sheet of the soft shadow versions](previews/contact-sheet-soft.jpg)

**Hard shadow versions**

![Contact sheet of the hard shadow versions](previews/contact-sheet-hard.jpg)

## The looks

| Files | Represents | Era | Character |
|---|---|---|---|
| `technicolor-soft.cube`<br>`technicolor-hard.cube` | Three-strip Technicolor dye-transfer prints | 1930s to 1960s | Teal-leaning skies, golden highlights, cool shadows, pure reds. The most stylized of the set. |
| `cibachrome-soft.cube`<br>`cibachrome-hard.cube` | Cibachrome (later Ilfochrome) prints made from slides | 1960s onward | The highest contrast and saturation here, with clean, neutral whites. |
| `kodachrome-original-soft.cube`<br>`kodachrome-original-hard.cube` | The original Kodachrome slide film | Before 1961 | Warm overall, dark blue skies, deep reds, heavy greens. |
| `kodachrome-x-soft.cube`<br>`kodachrome-x-hard.cube` | Kodachrome-X slide film | 1962 onward | Contrasty and saturated, with a strong blue sky. |
| `slide-soft.cube`<br>`slide-hard.cube` | A projected Kodachrome II-style slide | 1960s | The gentlest of the set: cool, dark greens and rich pinks without extra punch. The other Kodachrome looks were built from this one. |
| `ektachrome-e100vs-soft.cube`<br>`ektachrome-e100vs-hard.cube` | Kodak Ektachrome E100VS slide film | Late 1990s to 2000s | Warm and vivid, with strong reds and yellows and a deep blue sky. |
| `fortia-sp-soft.cube`<br>`fortia-sp-hard.cube` | Fujichrome Fortia SP slide film | Mid-2000s | The most saturated color here, with a magenta lean and a violet-blue sky. |

Dates are approximate.

## Importing into Analogue

First get the `.cube` files onto your iPhone. Download them from this page (or use **Code > Download ZIP** and unzip it) and save them to the Files app.

Then import each one, either way:

**From inside Analogue**

1. Tap the preset name next to the gallery thumbnail to show the presets row.
2. Tap **+** at the end of the row to open your library.
3. Tap **My Presets**, then **Import LUT**, and pick a `.cube` file.
4. Under **LUT Type**, select **Creative**.
5. Tap **Save**.

**From the Files app**

1. Touch and hold the `.cube` file.
2. Tap **Open with** and choose Analogue.
3. Under **LUT Type**, select **Creative**.
4. Tap **Save**.

Check the LUT type before saving: if **Conversion** is selected, switch it to **Creative**. If you already saved one as Conversion, edit that LUT, change its **LUT Type** to **Creative**, and save again.

The same screen has a **Display Name** field if you want a friendlier name. Imported LUTs appear under **My Presets**. These steps follow the [Analogue presets documentation](https://analoguecapture.com/docs/1.7/presets/) for version 1.7; check there if the app has changed.

### Why Creative and not Conversion

Analogue offers two LUT types on import:

- **Conversion** is for LUTs that expect log input (Apple Log or Fujifilm F-Log2) and do the conversion to Rec.709 themselves.
- **Creative** is for LUTs that expect a normal Rec.709 image. Analogue converts Log to Rec.709 first and then applies the LUT.

Every LUT in this repo expects Rec.709 input, so it must be imported as **Creative**. Imported as Conversion, a LUT here would be applied to flat Log footage it was never designed for, and the result will look wrong.

## Soft and hard versions

The two versions of a look have the same color and the same midtones and highlights. They differ only in how dark the shadows go.

- **Soft** keeps shadows open. Deep shadows are a little darker than the original image, and everything from the lower midtones up is slightly brighter.
- **Hard** makes shadows dense, closer to a projected slide. Anything in the darker third of the image is pulled down substantially.

Typical change in brightness, in stops, by how bright a tone was before the LUT:

| Version | 5% | 10% | 20% | 30% | 50% |
|---|---|---|---|---|---|
| Soft | -0.7 | -0.2 | +0.2 | +0.3 | +0.6 |
| Hard | -2.1 | -1.8 | -1.0 | 0.0 | +0.6 |

These figures are for `technicolor`. The other looks are within a few tenths of a stop, except that `slide` runs slightly brighter in the shadows.

Which to use:

- **Soft** for backlit subjects, shade, interiors, overcast light, and any shot you exposed on the dark side. It is the safer everyday choice.
- **Hard** for evenly lit scenes where you want deep, slide-like shadows.
- Avoid combining **hard** with deliberate underexposure. The LUT already darkens the lower tones, so the two together turn daylight into dusk.

Both versions follow the brightness of Analogue's own Neutral look through the midtones and highlights, so a shot exposed by eye with Neutral will come out at a similar brightness with these.

## Things to know

- **Skin and near-neutral tones run warm.** Pale skin, sand and beige walls shift toward peach or gold, most of all in `technicolor`.
- **White objects in open shade pick up a blue cast**, because the looks add saturation and some tint the shadows cool.
- **`technicolor` shifts every blue toward teal**, not only sky. Blue clothing and water lean the same way.
- **Very saturated subjects can clip.** A bright red flower or a neon sign may flatten into a single patch of color.
- **No grain.** A LUT only remaps color, so film grain is not part of these looks.

## Technical details

- Format: 3D `.cube`, 33 x 33 x 33 (one of the two sizes Analogue imports, the other being 65), input and output range 0 to 1.
- Input and output: Rec.709 (display-referred), matching what Analogue hands to a Creative LUT.
- Tuned on iPhone frames captured with Analogue using an identity LUT as the reference.

## License

MIT. Use these however you like. See [LICENSE](LICENSE).

## Credits

Made for personal use by Matt Swann with Claude. Not affiliated with or endorsed by Kodak, Fujifilm, Technicolor, Ilford or the makers of Analogue. Film and process names are used only to describe the look each LUT aims for.

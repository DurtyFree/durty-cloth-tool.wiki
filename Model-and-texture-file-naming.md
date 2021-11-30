# Resolve meta data by name
The tool tries to automatically resolve model and texture meta data from the file name. Correct meta data is important to properly add new models. 
If the tool is not able to resolve some of the needed meta data information, from the filename, it will automatically prompt you with a dialog to set it manually:
<br><br><img src="https://cloth.durty.dev/assets/img/graphics/static/app-auto-resolve.png" width="500">

## Model (drawable) meta data is as following:
- Cloth Type (Prop or Component)
- Drawable Type (`lowr`, `uppr`, `head`, `feet` ...)
- Has skin tone data (`_r` or `_u` suffix)

# Component & Prop file names
Example file name: `accs_000_u`<br>
This will be resolved to the first (`_000_`) undershirt (`accs_` [component of type 8]), without any specific skin tone data (`_u`).

If you want to change the automatic resolving of this specific model drawable type, to for example a top (`jbib_` [component of type 11]), rename the file to: `jbib_000_u`.

## Always change related texture file names too
Textures for a specific model can be named like `accs_diff_000_a_uni` for our example above. If you change the drawable type of the model, all related textures have to be renamed too in order to match it properly: `jbib_diff_000_a_uni`

# Texture file names
Example texture file name: `accs_diff_000_a_uni`<br>
This will be resolved to the first texture variation (`_a_`) of the first undershirt (`_000_` of `accs_` [component of type 8]) model. `diff_` indicates its a diffuse texture and `_uni` indicates its a universally useable texture.

## Changing the position / id of the texture variations
The game supports **up to 26 texture variations** for each cloth model, the letters `a` - `z` indicate the position / id of the texture.
Examples:<br>
`accs_diff_000_a_uni` would be the first texture (id = 0)<br>
`accs_diff_000_b_uni` would be the second texture (id = 1)<br>
`accs_diff_000_c_uni` would be the third texture (id = 2)<br>
This goes up to the letter z `accs_diff_000_z_uni` (id = 25)
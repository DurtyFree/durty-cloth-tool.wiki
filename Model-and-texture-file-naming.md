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
This will be resolved to the first (`_000_`) undershirt (`accs` [component of type 8]), without any specific skin tone data (`_u`).

If you want to change the automatic resolving of this specific model drawable type, to for example a top (`jbib` [component of type 11]), rename the file to: `jbib_000_u`.

## Always change related texture file names too
Textures for a specific model can be named like `accs_diff_000_a_uni` for our example above. If you change the drawable type of the model, all related textures have to be renamed too in order to match it properly: `jbib_diff_000_a_uni`
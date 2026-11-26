---
name: brand-and-preview
description: Set a Hypr Markets terminal's brand name, colours, logo, favicon and social image, then show the person a live preview. Use when the user wants to change how their trading terminal looks.
---

# Brand and preview

## Steps

1. Read the current brand with `get_config` (`section: "brand"`).
2. Change name and colours with `update_config`, for example
   `{"changes": {"brand": {"name": "Acme", "colors": {"primary": "210 90% 50%"}}}}`.
   Colours are HSL triplets ("hue saturation% lightness%"). Objects merge; arrays and single values replace.
3. Upload images with `upload_asset`:
   - `kind`: `logo`, `favicon` or `og` (the social sharing image)
   - `dataBase64`: the file bytes in base64, without a `data:` prefix
   - formats: PNG, JPEG, WebP or ICO, up to 512 KB
   Do not try to set `brand.logoUrl` or `brand.faviconUrl` directly: the server owns those fields.
4. Call `preview` and give the person the URL. It shows the draft on the terminal itself and expires after a short time.
5. Iterate until the person is happy, then run `validate`.

Nothing here goes live on its own. Changes reach traders only after the person approves publishing.

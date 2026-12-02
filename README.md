# aadhavashishkumar.vip

"Coming in 2027" holding page. Static HTML, no frameworks, no trackers.

## Files
- `index.html` the page (CSS and JS inside)
- `CNAME` contains exactly `aadhavashishkumar.vip`
- `images/aadhav-wide.jpg` hero banner (16:9, 1280×720, under 250 KB, EXIF removed)
- `images/aadhav-og.jpg` link preview (1200×630, under 200 KB, EXIF removed)

## Photo prep (if you swap the photo)
1. Crop to 16:9, resize to 1280×720 (or 1600×900), compress under 250 KB.
2. Strip metadata: `exiftool -all= aadhav-wide.jpg`
3. Make the 1200×630 version the same way for `aadhav-og.jpg`.
4. If you change the framing, adjust `object-position` on the `.photo img` rule in `index.html` so his face is never cropped.

Privacy checklist before uploading any photo:
- No school uniform, badge or logo
- No street signs, house numbers, vehicle plates or recognisable local landmarks
- No sponsor or business logos
- No other people's faces (crop out or blur)
- Metadata removed (check with `exiftool photo.jpg`)

## Deploy
1. Create a public GitHub repo named `aadhavashishkumar.vip` and upload `index.html`, `CNAME` and the `images` folder.
2. Settings, then Pages: deploy from the `main` branch, root.
3. Set custom domain `aadhavashishkumar.vip` and tick Enforce HTTPS once available.
4. At the registrar add A records for `@` to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`, and a CNAME for `www` to `<github-username>.github.io`.
5. After deploy, share the link in a messaging app to test the preview. Previews are cached, so re-test if you change the image.

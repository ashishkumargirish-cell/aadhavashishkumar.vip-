# Aadhav Ashish Kumar — Coming Soon 2027

A lightweight, single-page holding site for GitHub Pages. No frameworks, forms, analytics, trackers or third-party JavaScript.

## Files to upload


```text
aadhavashishkumar.vip/
├── index.html
├── CNAME
├── README.md
└── images/
    └── aadhav.jpg
```

**Important:** Add Aadhav's parent-approved portrait as `images/aadhav.jpg` before publishing. The HTML and social preview are already configured to use that exact path. The portrait file is not included in this starter package because it must be Aadhav's real, parent-approved photo; do not substitute an unrelated child's image or a generated likeness.

Prepare the image:
- Crop it to a square portrait; the page displays it as a circle.
- Resize to around 600 × 600 pixels and compress to JPEG under 300 KB.
- Remove EXIF/location metadata before upload. For example, with ExifTool: `exiftool -all= -overwrite_original images/aadhav.jpg`
- Check the exported file is still named exactly `aadhav.jpg`.

## Publish on GitHub Pages

1. Create a **public** GitHub repository named `aadhavashishkumar.vip`.
2. Upload `index.html`, `CNAME`, `README.md` and the `images` folder containing `aadhav.jpg` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose branch `main` and folder `/ (root)`, then save.
5. Under **Custom domain**, enter `aadhavashishkumar.vip` and save if it is not already populated from `CNAME`.
6. After DNS verification and certificate provisioning, enable **Enforce HTTPS**.

## DNS records at the domain registrar

Create these records (remove conflicting parking/forwarding records):

| Type | Host / Name | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `<github-username>.github.io` |

Replace `<github-username>` with the GitHub account username that owns the repository. Some registrars expect the CNAME target to end with a dot; follow that registrar's instructions. DNS changes and HTTPS provisioning can take time.

GitHub's current reference: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

## Notes

- The countdown targets `2027-01-01T00:00:00+13:00` (New Zealand daylight time).
- The countdown switches to “Launching soon. Watch this space!” at zero.
- The page respects `prefers-reduced-motion`.
- The social preview image points to `https://aadhavashishkumar.vip/images/aadhav.jpg`. Social platforms may cache previews; refresh their preview cache after the site is live if needed.
- Before publishing, review the public page and photo for personal details. The page intentionally does not publish a school, date of birth, street address, phone number or email address.

# Dr. Kallol media assets

Source-matched images and content manifests, grouped by module.

Raw base: https://raw.githubusercontent.com/AbdullahAlMaksud/drhskallol-monorepo/codex/media-assets/public

- `public/about/`: profile image and original biography
- `public/services/<slug>/`: procedure images and full service content
- `public/articles/`: original article images and source links
- `public/gallery/`: the 13 original gallery images and captions
- `public/videos/<youtube-id>/`: video thumbnails
- `public/videos/index.json`: original video titles and YouTube links (the source videos are hosted on YouTube; no video binaries are copied)
- `public/publications/`: all 5 publication, 1 research and 13 presentation entries
- `public/asset-manifest.json`: source URLs and SHA-256 checksums

The app stores relative media keys. Change NEXT_PUBLIC_IMAGE_BASE_URL (and server IMAGE_BASE_URL) to point to a future Cloudflare Worker while keeping those keys unchanged.

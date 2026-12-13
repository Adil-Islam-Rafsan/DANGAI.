# DANGAI — Website starter

A responsive, orange / black / off-white anime edit website built from your supplied reference images. The page is intentionally self-contained: **all CSS and JavaScript are inside `index.html`**. There is no separate `.js` file to run on your iPhone.

## Files

- `index.html` — the entire website (HTML + embedded CSS + embedded JavaScript)
- `content/videos.json` — the separate video library you update whenever you add an edit
- `assets/images/` — DANGAI logo and the supplied artwork used by the site

## Add a new edit

1. Upload your video to a video host that gives you a direct MP4/HLS playback link, or use an authorized video embed URL with a compatible player setup.
2. Put its thumbnail image in `assets/images/`.
3. Open `content/videos.json` and add a new object before the final `]`, separating objects with a comma.
4. Fill in the fields. Example:

```json
{
  "id": "edit-004",
  "title": "Final Getsuga",
  "anime": "Bleach",
  "character": "Ichigo Kurosaki",
  "category": "Bleach",
  "thumbnail": "assets/images/final-getsuga.jpg",
  "video": "https://YOUR-VIDEO-HOST/YOUR-VIDEO.mp4",
  "description": "A short description of the edit."
}
```

Use a unique `id` for every edit. The `video` value must be a real, browser-playable video URL. The site does not upload or store video files itself.

## Publish with GitHub Pages

1. Create a GitHub repository named `dangai` (or another name you prefer).
2. Upload the contents of this `DANGAI` folder so `index.html` is at the repository root.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Open the Pages URL it provides.

After updating `videos.json` or adding images, commit the changes and refresh the published site.

## iPhone note

You do not need to open or run a JavaScript file. Open `index.html` in Safari for a local preview if your iOS version permits it, or publish the folder with GitHub Pages and visit the website URL. Some iPhone file previews block loading the separate JSON file; the embedded demo cards still show. The separate `videos.json` loads normally when served from GitHub Pages.

## Important limitations

- GitHub Pages is static hosting. It cannot receive video uploads from a website admin form or act as a private upload server.
- This starter has a working HTML5 video player, but the sample entries have empty video URLs until you add your own hosted videos.
- Only publish artwork and video edits that you own, have permission to use, or are otherwise licensed to publish. DANGAI is an independent fan project and is not affiliated with the official Bleach rights holders.

# Photo Studio — Progressive Web App

Photo Studio is a browser-based batch photo tool. It can be installed as an app, follows your device’s light or dark appearance automatically, and keeps its application files available offline after the first online visit. It imports static and animated GIFs and can export processed photos as animated GIF files.

## Publish on GitHub Pages

1. Create a GitHub repository for the app.
2. Upload **the contents of this folder** to the repository root. `index.html`, `manifest.webmanifest`, `sw.js` and the `icons` folder must sit at the top level as shown below.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select your main branch and the `/(root)` folder, then save.
5. Open the GitHub Pages HTTPS URL once the deployment is ready.

```text
index.html
manifest.webmanifest
sw.js
icons/
  icon-192.png
  icon-512.png
```

The manifest and service worker use relative paths, so both a user/organization site and a project site (for example, `https://username.github.io/photo-studio/`) are supported.

## Enable offline use

- The app shell (HTML, manifest and icons) is cached automatically on the first online visit.
- For offline use of **GIF export, HEIC, CR2 and DNG**, open Photo Studio while online and click **Prepare offline support** once. This caches the GIF decoder, GIF encoder and worker, the HEIC converter, the RAW decoder module and its WebAssembly binaries on that device.
- Once the cache preparation has completed, disconnect from the internet and reload the page to test offline mode.

The GIF, HEIC and RAW decoder/encoder libraries are downloaded from jsDelivr the first time offline support is prepared. The service worker caches them locally; the photo files themselves are never sent to a server. GIF files can still be imported and previewed by the browser without preparing the extra libraries, but animated GIF export and HEIC/RAW decoding require the relevant assets to be cached or an internet connection.

## Print sizes and PDF export

Available centimetre print presets include 9 × 13 cm, 10 × 15 cm, 13 × 18 cm, A4 and A3, plus original pixel dimensions and a custom size. Switch the Print size unit to **Pixels (px)** for exact 1920 × 1080 (Full HD), 3840 × 2160 (4K UHD) or custom pixel dimensions. The pixel canvas dimensions remain exact; portrait photos automatically use the corresponding portrait orientation. The DPI setting still controls the physical white-border thickness and the resulting PDF page dimensions. Choose **PDF (all photos in one document)** under Image File Format to export the processed batch as one multi-page PDF, with one photo per page. PDF pages use the selected print dimensions and DPI; for Original size, page dimensions are derived from the image pixel dimensions and selected DPI. Choose **PDF (mosaic — multiple photos per sheet)** to fit as many complete photos as possible onto one sheet. The sheet can be A5, A4, A3, A2, US Letter, US Legal or a custom size; the app automatically chooses portrait or landscape orientation. Mosaic export requires a fixed print size rather than Original size.

## GIF import and export

GIF files, including animated GIFs, can be imported. Choose **GIF (preserve animation)** as the output format to apply the selected print size and border to every animation frame and export an animated GIF. Frame delays and the source GIF's loop setting are retained; GIFs without a loop extension play once. Still images are exported as single-frame GIFs. Other output formats use the first frame of an animated GIF. Large animations are limited to protect browser memory; reduce the frame count or dimensions if the app reports that an animation is too large.

## Appearance

The interface automatically follows the device or browser setting for light and dark appearance. Change your system appearance setting and Photo Studio switches with it; there is no separate theme setting to manage.

## Install

On supported browsers, use the **Install app** button when it appears. On iPhone/iPad, open the site in Safari, use **Share → Add to Home Screen**. The browser only offers installation after the site has been served from HTTPS and its PWA requirements are met.

## Updating the app

When you publish a new version, change `CACHE_VERSION` in `sw.js` whenever you publish another update (for example, from `photo-studio-v9` to `photo-studio-v10`). The new service worker will install a fresh app-shell cache and remove the previous Photo Studio cache after activation.

## Privacy

All image processing runs locally in the browser. The service worker only caches the app files and the GIF, HEIC and RAW decoder/encoder libraries; it does not upload selected photos.

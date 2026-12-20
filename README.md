# Image Code — Secret Image Encoder & Decoder

Turn any image into a secret Base64 text code, send the code to anyone, and
decode it back into the image on this page.

## How it works

1. **Module 01 — Image → Code:** choose, drop or paste an image. It becomes a
   long secret code that you can copy or download as a `.txt` file.
2. **Send the code** by chat, email or any message app, along with the link
   to this page.
3. **Module 02 — Code → Image:** the receiver opens the page, pastes the code
   (or uploads the `.txt` file), and the image appears. It can be downloaded
   or opened full size.

## Features

- Two clear modules: Encode and Decode
- Drag & drop, click to choose, or paste an image with Ctrl+V
- Optional "Make the code shorter" mode (resize + compress) for easy sending
- Decoder accepts full `data:image/...;base64,` codes and plain Base64,
  including URL-safe Base64, missing padding, and extra spaces or line breaks
- Download the code as `.txt`, download the decoded image
- Works on mobile and desktop, no build step, single `index.html`

## Privacy

Encoding and decoding happen 100% inside the browser. No image or code is
uploaded to any server.

Honest note: Base64 hides an image as text; it is not password encryption.
Anyone who has the code and this page can decode it, so share codes only
with people you trust.

## Run locally

Open `index.html` in any browser. That is all.

## Deploy on GitHub Pages

Push `index.html` and this `README.md` to the repository, then in the repo go
to **Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save**.
The live link will be `https://ahadworksspace.github.io/image_decodeproject/`.

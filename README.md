# QR Code Generator All

A free, fast QR code generator that runs entirely in your browser. No server, no sign-up, no data leaves your device.

## Features

- **Input types:** Text, Link/URL, Phone, Email, Wi-Fi
- **Live preview:** the QR code updates as you type
- **Customization:** foreground and background colour, error correction level (L/M/Q/H), quiet zone, size (128–1024 px)
- **Download:** PNG and SVG
- **Responsive:** works on mobile and desktop, supports light and dark mode
- Includes How to use, Common use cases and FAQ sections for SEO

## Usage

1. Download or clone this repository.
2. Open `index.html` in your browser.

No build step is needed. To host it, upload `index.html` to GitHub Pages, Netlify, Vercel or any web host.

## Tech

- HTML, CSS, vanilla JavaScript
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) v1.4.4 (loaded from cdnjs)

## Testing checklist

1. Scan the generated code with a phone camera and confirm the data is correct.
2. Check that the downloaded PNG and SVG are sharp.
3. Test the input and download buttons on both mobile and desktop.

## Note

Downloads use the standard browser download. Inside Claude artifacts it uses the artifact download API automatically.

## License

MIT

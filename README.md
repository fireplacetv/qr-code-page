# QR Code Generator

A simple, fast QR code generator for URLs, Wi-Fi networks, contacts, email, phone numbers, SMS messages, and plain text. Perfect for event tickets, registration links, guest Wi-Fi, or business cards.

**Live:** https://fireplacetv.github.io/qr-code-page/

## Features

- 🎯 Generate QR codes for any URL
- 📶 Other QR code types: Wi-Fi, contact (vCard), email, phone, SMS, and plain text
- 🎨 Styles: rounded or dotted modules, rounded or circular corners, custom colors, size, and margin, with a live preview
- 📝 Support for URLs with existing query parameters
- 🔗 Generate shareable links to QR codes
- 📋 Copy-to-clipboard functionality
- 🎨 Clean, modern UI with examples
- ⚡ Fast, client-side generation (no server required)

## Usage

### Web Interface

Visit the live site and use the form to generate QR codes:
https://fireplacetv.github.io/qr-code-page/

1. Choose a QR code type (Website URL, Plain Text, Wi-Fi Network, Contact, Email, Phone Number, or SMS Message)
2. Fill in the fields for that type
3. Optionally pick a style (dots, corners, colors, size, margin) and check the live preview
4. Click "Generate QR Code Link"
5. Click "Get QR Code" to view the PNG or "Copy Link" to share it

### Direct URL Encoding

You can also directly encode a URL as a query parameter:

```
https://fireplacetv.github.io/qr-code-page/?url=<encoded-url>
```

The `url` parameter must be URL-encoded. Use these character replacements:

| Character | Encoding |
|-----------|----------|
| `:` | `%3A` |
| `/` | `%2F` |
| `?` | `%3F` |
| `=` | `%3D` |
| `&` | `%26` |
| `#` | `%23` |

### Examples

**Simple URL:**
```
?url=https%3A%2F%2Fexample.com
```

**URL with parameters:**
```
?url=https%3A%2F%2Fdomain.com%3Ffirst_option%3Dabc%26second_option%3Ddef
```

**Event registration:**
```
?url=https%3A%2F%2Fevents.example.com%2Fregister%3Fticket_id%3DTICKET_001
```

### Other QR Code Types

The `url` parameter can hold any text, not just a website. The form builds these for you, or you can write them yourself:

| Type | Text to encode |
|------|----------------|
| Wi-Fi | `WIFI:T:WPA;S:<network>;P:<password>;;` (use `T:nopass` and omit `P:` for open networks, add `H:true;` for hidden ones) |
| Contact | A vCard: `BEGIN:VCARD` … `END:VCARD` |
| Email | `mailto:<address>?subject=<subject>&body=<message>` |
| Phone | `tel:<number>` |
| SMS | `SMSTO:<number>:<message>` |
| Plain text | Any text |

In Wi-Fi values, escape `\`, `;`, `,`, `:` and `"` with a backslash.

**Wi-Fi network:**
```
?url=WIFI%3AT%3AWPA%3BS%3AGuestNetwork%3BP%3Awelcome123%3B%3B
```

**Contact (vCard):**
```
?url=BEGIN%3AVCARD%0AVERSION%3A3.0%0AN%3ADoe%3BJane%3B%3B%3B%0AFN%3AJane%20Doe%0AEMAIL%3Ajane%40example.com%0AEND%3AVCARD
```

**Phone number:**
```
?url=tel%3A%2B15551234567
```

### Styles

Add any of these parameters after `url` to change how the code looks. Anything missing or invalid falls back to the default.

| Parameter | Values | Default |
|-----------|--------|---------|
| `dots` | `square`, `rounded`, `dots` | `square` |
| `corners` | Shape of the three large corner squares: `square`, `rounded`, `circle` | `square` |
| `fg` | Foreground color as hex, without `#` | `000000` |
| `bg` | Background color as hex, without `#` | `ffffff` |
| `size` | Image width and height in pixels, 100–1000 | `300` |
| `margin` | Blank border around the code, in modules, 0–10 | `4` |

Keep dark dots on a light background with strong contrast. Many scanners can't read light-on-dark or low-contrast codes, and the form warns about both.

**Blue rounded dots with circular corners:**
```
?url=https%3A%2F%2Fexample.com&dots=rounded&corners=circle&fg=1a73e8
```

## How It Works

- When you visit the page without a `url` parameter, it displays documentation and a form
- When you visit with a `url` parameter, it generates and displays a QR code PNG
- The QR code is encoded client-side with the [QRCode.js](https://davidshimjs.github.io/qrcodejs/) library, then drawn onto a canvas by the page itself to apply the style options
- ZIP file downloads use [JSZip](https://stuk.github.io/jszip/)

## Technical Details

- **No backend required** — runs entirely in the browser
- **No tracking** — all processing happens client-side
- **No dependencies** — external libraries are loaded from CDN
- **Responsive design** — works on mobile, tablet, and desktop

## Privacy

**You can trust this page to generate QR codes privately:**

- ✅ All QR code generation happens client-side in your browser
- ✅ No data is sent to any server (no API calls or form submissions)
- ✅ No telemetry, analytics, or tracking code
- ✅ Tokens and URLs never leave your device
- ✅ Downloads are local (blob URLs, no server involvement)

**Minor caveats:**
- External libraries are loaded from CDN (Cloudflare) — this creates visible network requests in browser history
- Network observers could see you're using this tool but not what QR codes you generate
- The QR code's content travels in the `?url=` part of the link, so it is sent to GitHub Pages when the link is opened and is saved in browser history. Keep that in mind before sharing links that contain Wi-Fi passwords

**Bottom line:** Safe for private token generation and event management workflows. All sensitive data stays on your device.

## Deployment

This project is deployed to GitHub Pages automatically via GitHub Actions on every push to `main`.

See `.github/workflows/static.yml` for the deployment configuration.

## Libraries

- [QRCode.js](https://davidshimjs.github.io/qrcodejs/) - QR code generation
- [JSZip](https://stuk.github.io/jszip/) - ZIP file creation (for bulk downloads)

## License

Open source. Feel free to use, modify, and distribute.

## Contributing

Contributions are welcome! Feel free to fork, make improvements, and submit pull requests.

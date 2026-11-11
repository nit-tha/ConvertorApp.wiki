# Welcome to the Multi Converter Tool Wiki 🔧

Documentation for the Multi Converter Tool - a browser-based collection of conversion, formatting, and developer utility tools. Just open it in your browser, nothing to install.

## 🌐 Quick Start

**Live Application:** [https://nit-tha.github.io/ConvertorApp/](https://nit-tha.github.io/ConvertorApp/)

**Repository:** [https://github.com/nit-tha/ConvertorApp](https://github.com/nit-tha/ConvertorApp)

## 🧭 Navigation Overview

The tool is organized into 8 main sections:

| Section | Purpose | Key Tools |
|---------|---------|-----------|
| **Query Formatter** | Text processing & epoch conversion | Word/character counter, comma & quote manipulation, duplicate removal, epoch time calculator, human date ⇄ epoch |
| **Conversion Suite** | General conversions & developer utilities | Hex/Text, Binary Lab, Base64, Finance Lab, Web Lab, API Key generator, Color picker, JWT decoder, Regex tool, PassCraft (passwords), Markdown ⇄ HTML, Date→Epoch, Duplicate Finder, CSV/TSV processor, Excel Flow, Image/Video Processor |
| **Block Conversion** | XML processing | XML validator, XML to Block XML, JSON to XML |
| **JSON Conversion** | JSON & query utilities | Query to JSON, URL encoder/decoder, XML to JSON, JSON validation |
| **Content Comparer** | Text comparison | Side-by-side diff with line & word-level highlighting |
| **Code Formatter** | Code formatting | Multi-language beautifier & minifier with auto-detect |
| **Testcase Builder** | Test case management | Text-to-pipe format, Excel test case template export |
| **Geo Sight** | Geographic tools | Address-to-coordinates lookup, map visualization, GeoJSON converter |

## 🎯 Key Features at a Glance

| Tool Category | Primary Functions | Best For |
|---------------|-------------------|----------|
| **Time & Date** | Epoch conversion, date generation, timezone handling | Timestamp processing, test data creation |
| **Text Processing** | Case conversion, character analysis, duplicate detection | Data cleaning, format standardization |
| **Visual & Media** | Image/video compression, color conversion, format transformation | Asset optimization, design workflows |
| **Security & Encoding** | Base64, JWT, password generation, API keys | Security testing, authentication workflows |
| **Financial & Numeric** | Bank & investment calculators, number-base & bitwise toolkit | Loan/EMI/SIP planning, base conversion, bitwise operations |
| **Geographic** | Address geocoding, coordinate conversion, GeoJSON export | Location data processing, mapping applications |

## 🔄 Recent Updates

### Version 2.1.95 Highlights
- **📱 Mobile Layout**: On phones the epoch row and tool tabs stay pinned, tap the epoch to copy it, 🌍 toggles the timezones, and tools need far less scrolling. The desktop layout is unchanged
- **📲 Install as App**: Add it to your home screen (Android: Chrome menu → Install app; iPhone: Safari Share → Add to Home Screen). Opens full-screen and works offline after the first visit
- **🎨 New Look**: New app icon and link-preview artwork

### Also Recently Added
- **🧮 Finance Lab** and **🔢 Binary Lab**: Bank & investment calculators and a number-base & bitwise toolkit (v2.1.94)
- **🌐 Web Lab**: Mini HTML/CSS/JS playground with live preview, plus a standalone Range Counter tool (v2.1.93)
- **🎬 Video Processing**: In-browser video compression, trim, and resolution presets inside the Processor tab (v2.1.92)
- **📊 Excel Flow**: Bulk text/row transformation utility for spreadsheet-style data wrangling (v2.1.92)

## 🎯 Who Is This For?

Common users include:
- **Web Developers** working with APIs, timestamps, and data formatting
- **Software Engineers** needing quick conversions during development
- **QA Engineers** creating test data and comparing outputs
- **DevOps Engineers** working with configurations and deployments
- **Anyone** who regularly works with data transformations

## 🔧 Technology Stack

- **Frontend**: Pure HTML5, CSS3, and JavaScript (ES6+) - no frameworks, no build step
- **Codebase**: Modular by design - styles under `css/`, logic split under `js/dist/` obfuscated.
- **Icons**: Font Awesome for consistent iconography
- **Hosting**: GitHub Pages (free static hosting)
- **Architecture**: Client-side only - no custom backend server
- **Installable (PWA)**: Web app manifest + service worker for home-screen install and offline use

## 🔒 Privacy & Security

- **Local Conversions** - All conversion/formatting tools process your input entirely in the browser; that data is never sent to any server
- **Third-Party Requests** - Geo Sight's address lookups call the public OpenStreetMap Nominatim API; Font Awesome and Clippy.js load from third-party CDNs; the site uses Google Analytics (cookies + usage data per Google's policies)
- **Session-Only** - Locally processed data is cleared when the browser closes, aside from saved preferences (theme, etc.) in local storage

See the [README](https://github.com/nit-tha/ConvertorApp#-privacy--security) for the full breakdown.

## 📱 Browser Compatibility

Built with standard HTML5, CSS3, and ES6+ JavaScript - works in any current version of Chrome, Firefox, Safari, or Edge. Video processing depends on the browser's supported codecs/formats, so output options may vary by browser. On phones it switches to a touch-friendly layout and can be installed to the home screen.

## 🤝 Community & Support

### Stay Updated
- ⭐ Star the repository to show your support
- 👀 Watch for updates and new features
- The tool is actively maintained with regular updates including new features, bug fixes, and performance improvements

---

**Author:** [Nitin Thakur](https://github.com/nit-tha)

**License:** Free to use, not free to reuse - this tool is free to use in your browser, but the source is for reference only, not for copying into other projects. See [LICENSE](https://github.com/nit-tha/ConvertorApp/blob/main/LICENSE) for full terms. © 2026 Nitin Thakur. All rights reserved.

*Last updated: November 2026*

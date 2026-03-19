# Mermaidr

A live Mermaid diagram editor and viewer that runs entirely in your browser.

## Why

I needed to share a rendered Mermaid flowchart with someone. Every tool I found either required signing up for a "free" plan, wanted me to create an account, or sent my diagram data to some server. I just wanted to paste my Mermaid code, see it rendered, and share a link. So I built this.

## How it works

- Everything runs client-side. There is no server, no backend, no database, no analytics, no cookies, no tracking. Your diagrams never leave your browser.
- Shared links encode the diagram directly in the URL hash using deflate compression. The recipient's browser decompresses and renders it locally. No data is stored or transmitted to any server.
- Privacy heaven.

## Features

- Two-pane editor: source on the left, live preview on the right
- Pan and zoom the rendered diagram (mouse, scroll wheel, touch, pinch)
- Collapsible source pane
- Shareable links with compressed diagram data in the URL
- Mobile-friendly tabbed interface with native share sheet support
- Copy rendered SVG to clipboard
- No signup, no account, no server, no nonsense

## Usage

Open `index.html` in a browser. That's it.

Or visit [mermaidr.dudesoft.app](https://mermaidr.dudesoft.app).

### URL parameters

- `?source=N` -- set the source pane width in percent (0-100). Use `?source=0` to hide the source pane entirely, useful for sharing view-only links.

## Tech

Single HTML file plus a bundled `mermaid.min.js`. No build step, no dependencies to install, no external requests. Compression uses the native browser Compression Streams API.

JavaScript is required. Rendering Mermaid diagrams in the browser can't be done with HTML alone without involving a server -- and this app has no server on purpose.

## License

MIT

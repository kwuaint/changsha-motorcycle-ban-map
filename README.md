# Changsha Motorcycle Ban Map

An interactive Tencent Maps overlay of the motorcycle-restricted area in central Changsha, China.

## Live site

https://kwuaint.github.io/changsha-motorcycle-ban-map/

## Files

- `index.html` — a standalone, single-file page ready to run on GitHub Pages or any static host. Chinese UI and labels.
- `changsha-motorcycle-ban-map.html` — the original archive copy.

## Boundary data

- The boundary follows the 19 roads named in the official notice and is closed into a polygon at each road junction.
- Road centrelines come from OpenStreetMap and were converted from WGS-84 to GCJ-02 so that they align with the Tencent Maps basemap. Geometry is embedded in the page; no routing service is called at runtime.
- The result is a technical reconstruction, not a legal definition. On-site signs and the latest notice from the Changsha traffic police take precedence.

## Hosting note

`index.html` is self-contained: it has no WorkBuddy placeholders and no workspace injection script. It uses a public Tencent Maps JS API demo key for the basemap. For production or high-traffic use, replace `key=` in the GL JS script URL with your own Tencent Maps browser key and configure its domain whitelist for your host.

# Changsha Motorcycle Ban Map

An interactive Tencent Maps overlay of the motorcycle-restricted area in central Changsha, China.

## Files

- `changsha-motorcycle-ban-map.html` — the complete single-file page. Its user interface and labels are in Chinese, as in the original version.

## Boundary data

- The boundary follows the 19 roads named in the official notice and is closed into a polygon at each road junction.
- Road centrelines come from OpenStreetMap and were converted from WGS-84 to GCJ-02 so that they align with the Tencent Maps basemap. Geometry is embedded in the page; no routing service is called at runtime.
- The result is a technical reconstruction, not a legal definition. On-site signs and the latest notice from the Changsha traffic police take precedence.

## Hosting note

The file is kept byte-for-byte identical to the published version. It still contains the WorkBuddy workspace placeholders `__WB_HTTP_PORT__` and `__WB_TMAP_SECRET__`, and a WorkBuddy page injection script. If you serve it outside WorkBuddy, replace those placeholders with your own Tencent Maps service configuration to enable map features.

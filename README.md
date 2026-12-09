# gafas

Web Apps for Meta Ray-Ban Display glasses (developer preview), served with GitHub Pages.

- `index.html`: hub listing every app.
- `roma/`: Rome walking route for Wed 9 Dec 2026, one stop per screen. Pinch starts in-app navigation: an arrow and the straight-line distance to the stop, from the phone's location (`navigator.geolocation`) and the glasses' compass (`deviceorientationabsolute`). Left/right swipes change the stop.

## Design rules

- The display is 600 × 600 and see-through: black reads as transparent, so use bright text on black, big type, one idea per screen.
- Input comes from the Neural Band or the temple touchpad. Support arrow keys, focusable buttons and swipes.
- No microphone or camera access. Pages must be served over HTTPS.
- Every page needs `<meta name="mrbd-web-app-capable" content="yes">`, a description and a real title. Custom UI uses a fixed 600 × 600 `#root` centered in the body.
- A web app cannot start Meta's own turn-by-turn navigation (no documented API), so navigation is built in the page.
- Everything here is public: no personal, money or health data.

Official docs: https://wearables.developer.meta.com/docs/develop/webapps (also searchable through the MCP server at https://mcp.developer.meta.com/wearables).

## Add an app to the glasses

1. Turn on Developer Mode in the Meta AI app.
2. Devices → the Display glasses → App connections → Web Apps → Add a Web App, then paste the page URL.

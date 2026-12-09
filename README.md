# gafas

Web Apps for Meta Ray-Ban Display glasses (developer preview), served with GitHub Pages.

- `index.html`: hub listing every app.
- `roma/telefono.html`: phone page (not for the glasses). Per stop, a share-sheet button with the place's Google Maps short link (maps.app.goo.gl), the same thing Google Maps shares; pick Meta AI and navigation starts on the glasses. A `meta-ai://promptresponse?prompttext=…&enableautosend=true` deep link (seen in Instagram's Android code) only types the request into the Meta AI chat, so it was dropped.
- `roma/prueba.html`: glasses test of which link types, if any, hand off to Meta's navigation. On 9 Dec, options 1–6 (Google Maps, geo:, google.navigation:, Apple Maps) did nothing on the glasses.
- `roma/`: Rome walking route for Wed 9 Dec 2026, one stop per screen. Pinch starts navigation: on the walking route to the stop it shows a heading-up mini map and the next turn ("En 70 m, gira a la izquierda por …"); off the route it falls back to a straight arrow. Routes are precomputed from OpenStreetMap (routing.openstreetmap.de, foot profile) between public points, so the wearer's position is never sent anywhere. Location polls `getCurrentPosition` every 4 s next to `watchPosition`, because on the glasses a watch ignores `timeout` and never reports a stuck fix.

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

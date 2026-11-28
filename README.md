# GeoVision Field Collector

Design field data forms, share them by link, QR code or poster, and collect points, lines and areas from any phone browser. Records go to your own Google Sheet (photos to your Google Drive) or to your own server.

**Open the app:** https://rgiq2024.github.io/GeoVision-Field-Collector/

## What it does

- **Design:** 15 question types (text, number, date, yes/no, single and multiple choice, dropdown, rating, slider, photo, signature and more), required questions, hints, defaults, min/max limits, conditional questions, drag to reorder, 7 templates, live phone preview.
- **Location:** point, line or area, from GPS with an accuracy check or by tapping the map; streets or satellite basemap.
- **Share:** link, QR code and printable poster. No app store; collectors can add it to the home screen and it works offline.
- **Real time:** records go to your Google Sheet via a generated Apps Script, photos to Google Drive. The live map refreshes every 5 seconds to 5 minutes.
- **Offline:** collectors export GeoJSON or CSV from the phone; "Import files from phones" merges them and skips duplicates.
- **Privacy:** the form link holds only the form and a submit token. The key for reading records stays in your browser and in your script.

## Sign-in and roles

Everyone who opens the designer signs in with a login ID and password. Collectors never sign in: form links, QR codes and the phone app work without an account.

| | Admin | Analyst |
| --- | :---: | :---: |
| Design, edit and delete forms | ✓ | – |
| Connect sheets and change keys (Destination tab) | ✓ | – |
| Add people and set roles (People tab) | ✓ | – |
| Share links, QR codes and posters | ✓ | ✓ |
| Watch the live map | ✓ | ✓ |
| Import and export records | ✓ | ✓ |

On first visit, choose where accounts and forms live:

- **Google Sheet workspace (for a team).** GeoVision generates a script; paste it into a new Google Sheet's Apps Script, deploy it as a web app (Execute as: Me, Who has access: Anyone) and paste its address back. Then create the first admin. The sheet gets a **Users** tab (passwords stored only as salted hashes) and a **Forms** tab. Admins add people in the **People** tab and send them the sign-in link it shows. Forms already in your browser are copied into the workspace when you create the first admin.
- **This computer only.** Accounts and forms stay in this browser. Good for one person; others can't sign in from their own computers.

Roles are enforced by the workspace script, not just hidden in the page. New people get a temporary password and must choose their own at first sign-in. Five wrong passwords lock that login ID for 15 minutes. Switching someone off or giving them a new temporary password signs them out everywhere. The workspace always keeps at least one active admin.

## Phone apps

Android and iPhone apps live in [`mobile/`](mobile/README.md). Each push builds an installable Android APK and publishes it on the [Releases page](https://github.com/rgiq2024/GeoVision-Field-Collector/releases/latest). The iPhone app needs an Apple Developer account to sign; see the mobile README.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: designer on desktop, form on phones (`#f=…` links) |
| `sw.js` | Offline support (caches the app, libraries and viewed map tiles) |
| `manifest.json`, `icon-*.png` | Home-screen install |

Forms are saved in the browser you design them in. Use the same browser for the live map, since it holds each form's read key.

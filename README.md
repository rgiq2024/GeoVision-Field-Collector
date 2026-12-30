# GeoVision Field Collector

Design field data forms, share them by link, QR code or poster, and collect points, lines and areas from any phone browser. Records go to your own Google Sheet (photos to your Google Drive) or to your own server.

**Open the app:** https://rgiq2024.github.io/GeoVision-Field-Collector/

## What it does

- **Design:** 15 question types (text, number, date, yes/no, single and multiple choice, dropdown, rating, slider, photo, signature and more) plus a **QR / payment** element: upload a PhonePe, Google Pay, Paytm or bank QR picture (GeoVision reads the code and shows a clean copy) or type UPI details, and collectors see the QR with the payee, amount, a Copy UPI ID button and a Pay with a UPI app button, and an **AI photo ID** element: collectors take a photo and the phone finds the objects in it with **YOLOv8n** object detection, draws a box around each one and counts them (80 COCO kinds such as people, vehicles, birds, animals, potted plants and everyday objects). For things COCO doesn't know, such as tree species, mangroves or leaf types, plug in your own trained YOLOv8 model (exported with `yolo export format=tfjs`) or teach the app by example photos. Alerts play a sound, vibrate or notify when chosen objects are found. Everything runs on the device with TensorFlow.js (models in `models/`), so it works offline after the first download, required questions, hints, defaults, min/max limits, conditional questions, drag to reorder, 7 templates, live phone preview.
- **Location:** point, line or area, from GPS with an accuracy check or by tapping the map; streets or satellite basemap.
- **Share:** link, QR code and printable poster. No app store; collectors can add it to the home screen and it works offline.
- **Real time:** records go to your Google Sheet via a generated Apps Script, photos to Google Drive. The live map refreshes every 5 seconds to 5 minutes.
- **Offline:** collectors export GeoJSON or CSV from the phone; "Import files from phones" merges them and skips duplicates.
- **Privacy:** the form link holds only the form and a submit token. The key for reading records stays in your browser and in your script.

## Phone apps

Android and iPhone apps live in [`mobile/`](mobile/README.md). Each push builds an installable Android APK and publishes it on the [Releases page](https://github.com/rgiq2024/GeoVision-Field-Collector/releases/latest). The iPhone app needs an Apple Developer account to sign; see the mobile README.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: designer on desktop, form on phones (`#f=…` links) |
| `sw.js` | Offline support (caches the app, libraries and viewed map tiles) |
| `manifest.json`, `icon-*.png` | Home-screen install |

Forms are saved in the browser you design them in. Use the same browser for the live map, since it holds each form's read key.

## Licences of the AI models

- `models/yolov8n_web` is **YOLOv8n by Ultralytics, licensed AGPL-3.0**. Using it is fine in an open-source app like this public repository. If you make the app closed-source or sell it, you need an Ultralytics Enterprise licence or a different model. `.github/workflows/fetch-yolo.yml` rebuilds it.
- `models/mobilenet_v2_050_224` is MobileNet v2 by Google (Apache-2.0), used for “Recognise by example photos”.

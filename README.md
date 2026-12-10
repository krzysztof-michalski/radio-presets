# Radio station descriptors for Bose SoundTouch preset buttons

Bose shut down the SoundTouch cloud service on 6 May 2026, which disabled the
physical preset buttons 1-6: each button stored a TuneIn station id that the
speaker had to resolve through Bose's servers.

The firmware still has a source called `LOCAL_INTERNET_RADIO` that needs no
cloud account. A preset of that source holds the URL of a small JSON file like
the ones in this repository; the speaker fetches it when the button is pressed
and plays the stream itself. Nothing is installed on the speaker and no server
runs at home - these static files are enough.

## Descriptor format

```json
{
  "audio": {
    "isRealtime": true,
    "hasPlaylist": false,
    "streamUrl": "http://example.org/stream.mp3"
  },
  "imageUrl": "",
  "name": "Station name",
  "streamType": "liveRadio"
}
```

## Storing a preset

```bash
curl -X POST http://<speaker-ip>:8090/storePreset \
  -H "Content-Type: application/xml" \
  -d '<preset id="1"><ContentItem source="LOCAL_INTERNET_RADIO" type="stationurl"
       location="https://raw.githubusercontent.com/<user>/<repo>/main/radio-zet.json"
       sourceAccount="" isPresetable="true"><itemName>Radio ZET</itemName></ContentItem></preset>'
```

## Notes

- The descriptor may be served over HTTPS; verified on a SoundTouch 10 and a
  SoundTouch 20, firmware 27.0.6.
- The **stream** inside it should be plain HTTP. This firmware plays HTTP
  streams reliably, while HTTPS streams are commonly reported not to play.
- The speaker follows HTTP redirects in the stream URL.
- Stream URLs can be found in the public directory at <https://radio-browser.info>.

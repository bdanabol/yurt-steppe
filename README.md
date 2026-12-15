# Yurt Steppe

A living photograph of a Kazakh yurt on the rainy steppe, rendered live in WebGL from one still image,
a depth map and a few short generated video clips.

**Open it:** serve this folder over HTTP (for example with GitHub Pages) and open `index.html`.

## What you can do
- **Light orb** — drag it around the yurt; scroll (or use the Depth slider) to move it nearer or farther.
  It relights the surfaces it faces and casts screen-space shadows.
- **Lights** — stove fire and door; *All off* / *Relight* switch them one by one.
- **Weather** — rain, fog, wind (the chimney smoke follows it), darkness, lightning, a calm or rapid river.
- **Camera** — None / Photo / CCTV / Film looks; move the mouse or tilt your phone to look from the side.
- **Play the scenario** — an ~85 s tour of every effect in order.

## Run locally
```
python3 -m http.server 8000
```
then open http://localhost:8000.

## Files
- `index.html` — the whole scene (shader, controls, audio)
- `plate.jpg`, `depth.png` — the photo and its depth map
- `assets/` — video clips, their masks, still frames and sound

# WillsCut

A premium one-page website for **WillsCut**, a mobile barber in Lagos, Nigeria. The centrepiece is a live 3D cordless clipper that visitors can take apart and put back together.

The whole site is a single static file, `index.html`. There is no build step and no server.

## What is on the page

- **Hero**: the 3D clipper on a slow clockwise turntable that pauses once you scroll.
- **Services**: haircuts (including carve and dye, barb and dye, and plain cuts), beard dressing, haircut and beard dressing, locking and relocking dreads, and hair and scalp treatment (dandruff, ringworm, dry scalp, bumps, lice).
- **Craft**: "Your cut matters most." Press **Take a closer look** to see the clipper in an exploded view, and **Put it back together** to reassemble it. The model is a reference, not the exact clipper used on clients.
- **Privacy**: client photos are never shown. A short styling video, shared with permission, plays instead.
- **Booking**: areas covered, availability, and WhatsApp, call and email buttons.
- **Studio**: credit to DevWillsTech.

## Tech

- Plain HTML, CSS and JavaScript in one file
- [Three.js](https://threejs.org/) r160, loaded from a CDN with an import map
- The styling video is embedded in the page so the file works on its own
- A loading screen holds the page until the 3D scene has drawn its first frame
- Respects "reduce motion" settings (the turntable is switched off)
- Built mobile first

## Run it locally

Open `index.html` in a browser. It needs an internet connection the first time, to fetch Three.js.

If a browser blocks anything when opened as a file, serve the folder instead:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages

1. Put `index.html` (and this README) in a repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. The site goes live at `https://<your-username>.github.io/<repository>/` after a minute or two.

It also deploys unchanged to Vercel, Netlify or any static host.

## Editing your details

Contact and booking details sit in one settings block near the top of the script in `index.html`:

```js
window.SITE = {
  whatsapp: '',   // international format, digits only
  phone: '',
  email: '',
  address: '',
  hours: '',
  photos: []
};
```

Change the values there and the buttons update. Leave `address` empty, because WillsCut is a mobile service and has no shop.

## Notes

- The 3D clipper model, the Explore / Reassemble behaviour and the turntable are approved as they are. Change them only on purpose.
- No client photos, reviews or prices are shown on the site.

## Credits

Designed and built by **Williams Sadiq**, [DevWillsTech](https://devwillstech-portfolio.vercel.app/).

© WillsCut. All rights reserved.

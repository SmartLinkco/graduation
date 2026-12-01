# graduation

Personal, interactive graduation invitations for **Stephen Gyan Bimpong**:
BSc Computer Science, Ghana Communication Technology University (GCTU), Saturday 12 December 2026.

Live page (once GitHub Pages is on): https://smartlinkco.github.io/graduation/

## How the links work

Each guest gets their own link, and the page greets them by name on a sealed envelope that they tap to open.

| Link | What the guest sees |
|---|---|
| `…/graduation/?=Ruby+Kumi+Mensah` | Ceremony invitation for Ruby Kumi Mensah |
| `…/graduation/?=Ruby+Kumi+Mensah&party=1` | Ceremony **and** the invite-only after-party at Rubies Cuisine |
| `…/graduation/` | Generic invitation ("Honoured Guest") |

`?name=Ruby+Kumi+Mensah` also works. Spaces in names must be written as `+` or `%20`, or WhatsApp will cut the link off at the first space.

### Link builder

Open **`/graduation/links.html`**, paste one guest per line (add `+` after a name to include the after-party), and you get each guest's link, a ready-written message, and a **Send on WhatsApp** button.

## Settings

At the top of the `<script>` in `index.html`:

```js
const CONFIG = {
  whatsapp: "",   // e.g. "233244123456": RSVP buttons message this number
  rsvpBy: "",     // e.g. "Tuesday, 8 December"
  dressCode: "",  // e.g. "Smart casual · white & gold" (after-party)
  ceremonyEnds: "12:00",
  partyEnds: "18:00"
};
```

Blank values are hidden from guests instead of showing a placeholder.

## Features

- Envelope-opening intro with the guest's name
- Live countdown to 9:00 AM, 12 December 2026
- Ceremony at the GCTU Forecourt, plus the after-party (2:00 PM, Rubies Cuisine, Achiaman) only for guests whose link has `&party=1`
- Add to calendar (Google Calendar or .ics for Apple/Outlook, with a 1-day reminder)
- Google Maps directions to both venues
- One-tap RSVP (accept or decline) via a pre-written WhatsApp message
- WhatsApp link preview image (`og-image.png`)

## Publishing

Repo **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**. The site is live at the address above within a minute or two.

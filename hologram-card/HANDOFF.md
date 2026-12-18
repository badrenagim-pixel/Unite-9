# Hologram business card: handoff for the website

This note is for adding the card to **https://www.vanccierdesign.com/card** as a hidden page.
Everything that goes online is in the folder **`hologram-card/site`**. Nothing else in
`hologram-card` is needed by the website (the other folders are the working files used to make
the videos and pictures).

## 1. Files in `hologram-card/site`

| File | Size | What it is |
|---|---|---|
| `index.html` | 15,611 bytes | **The page.** Everything else is loaded by it. |
| `media/standing.mp4` | 388,414 bytes | **The video:** the silent full-body hologram loop (wave and smile, then standing) that plays when the page opens (MP4, for iPhone/Safari and most phones) |
| `media/standing.webm` | 571,271 bytes | The same loop in WebM, a backup format for browsers that can't play MP4 |
| `media/greeting.mp4` | 568,152 bytes | **The greeting:** full-body hologram with the spoken hello, played by "Tap to hear me" (MP4, has sound) |
| `media/greeting.webm` | 760,550 bytes | The same greeting in WebM (backup format, has sound) |
| `media/standing-calm.mp4` | 328,110 bytes | Calm version of the loop (no glitches or flicker), used automatically on phones set to reduce motion |
| `media/standing-calm.webm` | 511,019 bytes | The calm loop in WebM |
| `badre-nagim.vcf` | 50,805 bytes | **The contact file,** downloaded by "Save contact" (includes the round contact photo) |
| `icons/linkedin.png` | 3,867 bytes | **Logo:** LinkedIn, official white [in] logo, only resized |
| `icons/instagram.png` | 28,486 bytes | **Logo:** Instagram, official gradient glyph, only resized |
| `icons/facebook.png` | 8,820 bytes | **Logo:** Facebook, official primary logo, only resized |
| `icons/yelp.svg` | 4,711 bytes | **Logo:** Yelp's official favicon, unchanged |
| `fonts/Inter-400.woff2` | 23,664 bytes | Font (Inter, regular), stored locally |
| `fonts/Inter-700.woff2` | 24,356 bytes | Font (Inter, bold), stored locally |

**Total: 14 files, 3,288,135 bytes (about 3.3 MB).**

Keep the folder layout exactly as it is (`media/`, `icons/`, `fonts/` next to `index.html`):
the page finds its files using these relative paths.

## 2. Outside web addresses the page loads

**None.** The page loads no fonts, scripts, libraries, trackers or analytics from other websites.
Every font, video and logo comes from the `site` folder itself.
(The four social logos are *links* to other sites, but nothing is loaded from those sites until
someone taps one.)

## 3. Settings the host needs

1. **Serve the page at `/card/` with a trailing slash.** Because the page uses relative paths
   (for example `media/standing.mp4`), `https://www.vanccierdesign.com/card` must redirect to
   `https://www.vanccierdesign.com/card/`, or the files must sit where `/card/media/...` resolves.
   Without this, the videos, logos and contact file won't be found.
2. **Contact file type:** send `badre-nagim.vcf` with the header
   `Content-Type: text/vcard; charset=utf-8`. With the wrong type, some phones show the file
   as text instead of offering "Add to contacts".
3. **Other file types:** `.mp4` → `video/mp4`, `.webm` → `video/webm`, `.woff2` → `font/woff2`,
   `.svg` → `image/svg+xml`, `.png` → `image/png`, `.html` → `text/html; charset=utf-8`.
4. **Video "range requests" must be on.** iPhones only play MP4 videos if the server can send
   part of a file on request (HTTP byte ranges, `Accept-Ranges: bytes`). Most hosts do this
   already, but please check.
5. **https only.** The page must load over https.
6. **Keep it hidden (recommended):** don't link `/card/` from the site menus or sitemap, and ask
   search engines not to list it, either by adding
   `<meta name="robots" content="noindex">` to the page's `<head>` or by sending the header
   `X-Robots-Tag: noindex`. (The page doesn't include this yet. Add it only if Badre agrees.)
   Hidden doesn't mean private: anyone with the link or QR code can open it.

## 4. Every link on the page, exactly as written

| Link | Address in the page |
|---|---|
| Phone | none on the page (the phone number is only inside the contact file) |
| Email | none on the page (the email is only inside the contact file) |
| WhatsApp | none |
| Save contact | `badre-nagim.vcf` |
| LinkedIn | `https://www.linkedin.com/in/badre-nagim/` |
| Instagram | `https://www.instagram.com/vanccierdigitaldesign/` |
| Facebook | `https://www.facebook.com/profile.php?id=61570745183481` |
| Yelp | `https://www.yelp.com/biz/vanccier-digital-design-foxborough-3` |

The social links open in a new tab (`target="_blank" rel="noopener noreferrer"`).

**Inside the contact file** (`badre-nagim.vcf`): name Badre Nagim; company Vanccier Digital
Design; title Founder; work phone `+1-617-642-9314`; work email `contact@vanccierdesign.com`;
website `https://www.vanccierdesign.com/`; the same LinkedIn, Instagram, Facebook and Yelp links
as above, plus X `https://x.com/VanccierDesign` (X is in the contact file but not on the page);
and the round photo.

**Yelp note:** the card uses `https://www.yelp.com/biz/vanccier-digital-design-foxborough-3`
(on the page and in the contact file). The website footer uses a different one,
`https://www.yelp.com/biz/vanccier-foxborough`. Nothing has been changed yet; Badre will check
which one is correct.

## 5. Privacy check: what was found, and what was changed

Every file in `site` was checked: the page text, the contact file, the file names, and the hidden
details inside the videos, logos, fonts and the contact photo.

- **No** Social Security or other ID numbers, bank or card numbers, passwords, PINs, API keys,
  secrets, date of birth or home address.
- **No** computer user names or folder paths in any file.
- **No** location details in any photo or video. The videos only record the name of the free
  software that made them (`Lavf60.16.100`, `libx264`, `libvpx-vp9`, `libopus`): no device,
  place or date. The contact photo has no hidden details (the original photo's date and its
  "Screenshot" label were removed in prompt 4). The logos and fonts carry no hidden details.
- **No** other people: the videos and photo show only Badre, and the voice is a computer voice
  (Piper, "northern English male" voice, licence CC-BY-SA 4.0) saying words Badre wrote.
- **Public on purpose, approved by Badre:** the work phone `+1-617-642-9314` and work email
  `contact@vanccierdesign.com` in the contact file.
- **To double-check:** the Facebook link is a `profile.php?id=` link, which Facebook uses for
  both personal profiles and some business pages. If it's a personal profile, strangers who
  save the card can find it.
- **Changed:** nothing. There was nothing to remove.

Outside `site`, the original `hologram-card/photo.jpg` still carries its date (8 March 2026) and
a "Screenshot" label (no location, no device). It isn't part of the website.

## 6. Unfinished, or to check on a real phone

- [ ] **The page isn't online yet.** Another session will add it to
      `https://www.vanccierdesign.com/card/`.
- [ ] **Test on a real iPhone and a real Android phone:** the loop starts by itself with no sound;
      "Tap to hear me" plays the greeting **with sound**; the yellow "Save contact" button glows
      when the voice says "Save Contact" (about 6.5 seconds); the greeting blends back into the
      loop.
- [ ] **Save contact:** tap it and check that your name, title, phone, email, links and round
      photo appear correctly in your contacts.
- [ ] **Logos:** tap each one and check it opens the right page. LinkedIn, Instagram and Facebook
      couldn't be opened from the build computer; only their addresses were checked.
- [ ] **Yelp:** decide which Yelp link is correct (see section 4).
- [ ] **Facebook:** confirm the link is your business page, not your personal profile.
- [ ] **Voice:** listen to how the computer voice says "Badre Nagim" and "Vanccier".
- [ ] **"Tap to hear me"** disappears after the greeting plays, as asked in prompt 3. It doesn't
      come back unless the page is reloaded.
- [ ] **Reduce motion:** with "reduce motion" on in your phone's settings, the scan lines, flicker
      and dust should switch off.
- [ ] **Next steps after it's live:** the QR code (prompt 6) and the NFC card.

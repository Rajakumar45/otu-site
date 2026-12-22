# Our Tiny Universe — website

Public website for **Our Tiny Universe**, a private space for two people: end-to-end encrypted chat plus 25 real-time games, shipped to Android.

**Live site: [rajakumar45.github.io/otu-site](https://rajakumar45.github.io/otu-site/)**

This repo holds the static pages served over GitHub Pages — the landing, pricing and download pages, plus the privacy policy, terms and account-deletion pages required for the Play Store. The app itself is a separate codebase.

## About the app

- **End-to-end encrypted chat** — X25519 key exchange with XSalsa20-Poly1305; messages are encrypted on the device, so the server never sees plaintext
- **25 real-time games** to play together
- Built with **React Native · Expo · TypeScript · Supabase · Postgres**

## Pages in this repo

| File | Page |
| --- | --- |
| `index.html` | Landing |
| `pricing.html` | Pricing |
| `download.html` | Download / install |
| `privacy.html` | Privacy policy |
| `terms.html` | Terms of service |
| `delete-account.html` | Account deletion request |

Static HTML, no build step — GitHub Pages serves the folder as-is (`.nojekyll`).

---

Built by Raja Kumar in Bangalore

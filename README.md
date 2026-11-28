# CLEAR

Resident hub: contacts, services and documents, one tap away.

- `index.html` is the whole site.
- `vault.json` is the content, encrypted with the resident passcode. Nothing readable is stored in this repository.
- `assets/home.jpg` is the picture fixed behind the home page. Each category page uses `assets/<category id>.jpg` (`contacts.jpg`, `services.jpg`, `documents.jpg`). A missing picture falls back to the home one, then to a stand-in. Pictures are not encrypted. The home page also shows each category's picture as a photo chapter further down. `FOCUS` in `index.html` says which part of each picture stays in view when a screen crops it.

## Changing the content

Content lives in a `content.json` file that is never committed.

    node tools/vault.mjs open "passcode" > content.json    # get the current content
    node tools/vault.mjs seal content.json "passcode"      # write a new vault.json

Sealing with a different passcode changes the passcode for everyone.

Each item can have `title`, `note`, `icon`, `phone`, `whatsapp`, `email`, `url`, `linkLabel` and `urgent`. An item with only an `email` (or only a `url`) opens straight away when tapped. Each section has `id`, `kind`, `icon`, `title`, `blurb` and `items`.

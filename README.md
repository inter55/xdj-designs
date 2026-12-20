# XDJ Mod Studio designs

Screen looks, colour themes and own screen designs for the modded XDJ-700,
shared by DJs. Browse and use them in **XDJ Mod Studio > Community**.

A share is a tiny text file (a few hundred bytes): colour numbers, a layout
and the words the author typed. No code, no pictures, no music, nothing from
anyone's computer. The app draws every preview itself from those numbers.

## Sharing your design

1. In XDJ Mod Studio: **Community > Share your look** (or Look > Share this
   look). Give it a name; your DJ name is optional.
2. **Save share file**, then **Send it in**: it opens the submission form
   here. Attach the `.xdjshare` file.
3. Every submission is checked by hand before it appears in the gallery.

Remixes keep the original author's credit automatically.

## Not accepted

Logos or brand names, anything that looks like another product, offensive
names, and copies of someone else's design without the remix credit.

## For the maintainer

    python tools/community_check.py DESIGNS_FOLDER --add submitted.xdjshare [--pick]

checks the file with the app's own rules, stores it, updates `index.json`
(`--pick` = pick of the week). The check also runs on every pull request.

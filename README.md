# Nathan Dell creator portfolio

Live site: https://nathandell.vercel.app

The repository is linked to Vercel. A push to `main` deploys the site.

## Current state
This is a responsive, scrollable one page portfolio for brand teams and creative producers. It has five sections: hero, work, about, services, and contact.

- The look is simple and editorial, inspired by travel UGC creator portfolios: a soft off white paper background, black ink, and white card surfaces. There is no dark mode and no orange accent.
- Playfair Display (serif) carries the headings and display lines, Manrope (sans) carries body and UI text, and Caveat (handwriting) marks small section labels. All three are bundled in `assets/fonts` with their OFL licence files.
- The hero reads “Nathan’s Portfolio” with a small “UGC creator · London” label above it. The role line, niche line, social links, and two buttons sit below. The portrait is a stack of three polaroid style placeholder frames.
- The header stays sticky. When the visitor scrolls down it shrinks a little and gets a soft, glassy paper surface. At the top of the page it returns to normal. The section links highlight the section in view.
- The niche is travel and outdoors. The About section contains Nathan’s confirmed copy: London, UK; travel and outdoors; POV and trend led videos, conversation driven scripts, and hooks that stop the scroll.
- The Services section lists the four formats already named in the About copy: organic brand content, hook led TikToks and Reels, product demos and reviews, and paid ad creative. It adds no prices, numbers, or clients.
- Visible page copy has no dashes. Compound words use two words, such as “Short form”, “trend led”, “conversation driven”, and “hook led”.
- The portrait frames and the fifteen work slots are still clearly marked placeholders. The slots fill a 5 by 3 grid on desktop (5 across, 3 rows). The grid drops to 3 columns below 900px and 2 below 680px, so the tiles stay small on phones. Clicking a slot opens a preview dialog that says no clip is added yet. Client, result, and testimonial sections are omitted until there is real content for them.
- Social and email links come from `PORTFOLIO_LINKS` in `index.html`. Instagram and email are active. TikTok stays inactive in place until Nathan creates an account. The email is `contact@nathandell.co.uk`.
- Email links open with a subject and a short brief template. Edit `EMAIL_SUBJECT` and `EMAIL_BODY` next to `PORTFOLIO_LINKS` in `index.html` to change the prefilled text. The template asks for brand, deliverable, deadline, and budget range.
- `assets/images/warm-grain-pattern.png`, `assets/images/dark-contact-wave.gif`, `assets/images/dark-contact-wave.png`, and `assets/fonts/space-grotesk-latin-variable.woff2` are left from the earlier design and are no longer used by the page.

## Still to add
1. Add Nathan’s portrait or strongest vertical video still to replace the hero placeholder frames.
2. Replace the fifteen work slots with real clips or thumbnails and approved project details.
3. Add Nathan’s TikTok URL to `PORTFOLIO_LINKS.tiktok` when the account exists.

Do not invent client names, results, testimonials, view counts, or experience claims.

## Editing notes
- The design tokens and component styles are in the `<style>` block near the top of `index.html`. `--paper`, `--paper-soft`, `--card`, `--ink`, `--ink-soft`, and `--line` set the palette. `--font-display`, `--font-body`, and `--font-hand` set the typefaces.
- Replace the content inside a `.polaroid__image` frame with an `<img>` of the same shape to show a real photo.
- Replace the placeholder content inside a `.work-card__media` element with a real vertical clip or thumbnail. Update its tag, title, and caption text at the same time. The grid takes 5 per row on desktop, so add slots in fives to keep full rows. Row 2 uses the diagonal placeholder pattern and row 3 shifts it the other way.
- Change the single `PORTFOLIO_LINKS` object in the script to update Instagram, TikTok, and email in one place. Use full `https://` profile URLs and a plain email address. Leave a value blank until it is confirmed.
- Keep visible copy free of dashes. Use two separate words for compound terms.

## Run locally
Open `index.html` directly, or serve the folder with `python3 -m http.server 4173 --bind 0.0.0.0`.

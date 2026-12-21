# Nathan Dell creator portfolio

Live site: https://nathandell.vercel.app

The repository is linked to Vercel. A push to `main` deploys the site.

## Current state
This is a responsive, scrollable one page portfolio for brand teams and creative producers. It has four sections: hero, work, about, and contact.

- The hero starts directly with “Nathan Dell.” as the first element. There is no orange dot and no “UGC creator” label above the name. The header wordmark, footer, and page title still include “UGC creator”.
- The About section contains Nathan’s confirmed copy: London, UK; FMCG, tech, travel and lifestyle; POV and trend led videos, conversation driven scripts, and hooks that stop the scroll.
- Visible page copy has no dashes. Compound words use two words, such as “Short form”, “trend led”, “conversation driven”, and “hook led”.
- Light and dark appearance follows the visitor’s system setting. The header moon/sun button saves the chosen theme in `localStorage` under `nathan-portfolio-theme`. A reload keeps that choice. A small script in the head applies the saved theme before first paint to prevent a flash of the wrong theme.
- The portrait frame and the fifteen work slots are still clearly marked placeholders. The slots fill a 5 by 3 grid on desktop (5 across, 3 rows). The grid drops to 3 columns below 900px and 2 below 680px, so the tiles stay small on phones. Client, result, and testimonial sections are omitted until there is real content for them.
- Social and email links come from `PORTFOLIO_LINKS` in `index.html`. Instagram and email are active. TikTok stays inactive in place until Nathan creates an account.
- Light mode keeps paper section surfaces and a solid dark Contact panel. Dark mode extends the grain texture behind the page except for Contact, which uses the supplied wave GIF with its white strokes recolored to the texture orange. The GIF is extended into a synchronized mirrored 2x2 tile and repeated at its native 896px size. Reduced motion users see a still.
- The “Contact Nathan” button stays solid orange. Warm orange is the only accent, sampled from the supplied texture. The grain gradient image is rotated to landscape for the header and footer.

## Still to add
1. Add Nathan’s portrait or strongest vertical video still to replace the hero placeholder.
2. Replace the fifteen work slots with real clips or thumbnails and approved project details.
3. Add Nathan’s TikTok URL to `PORTFOLIO_LINKS.tiktok` when the account exists.

Do not invent client names, results, testimonials, view counts, or experience claims.

## Editing notes
- The design tokens and component styles are in the `<style>` block near the top of `index.html`. `--accent` sets the texture matched orange used by the “Contact Nathan” button and other accents. `assets/images/warm-grain-pattern.png` is the landscape texture for the header, footer, and dark page backdrop. `assets/images/dark-contact-wave.gif` is the orange recolored, mirrored 2x2 extension of the uploaded animation. Its matching `.png` still is used for reduced motion preferences.
- Duplicate a `.work-card` article to add a real vertical clip. Update its `data-slot`, accessible title and detail IDs, and visible project information. The reusable native dialog already handles the preview interaction. The grid takes 5 per row on desktop, so add slots in fives to keep full rows. Row 2 uses the diagonal placeholder pattern and row 3 uses the accent tint.
- Change the single `PORTFOLIO_LINKS` object in the script to update Instagram, TikTok, and email in one place. Use full `https://` profile URLs and a plain email address. Leave a value blank until it is confirmed.
- Email links open with a subject and a short brief template. Edit `EMAIL_SUBJECT` and `EMAIL_BODY` next to `PORTFOLIO_LINKS` in `index.html` to change the prefilled text. The template asks for brand, deliverable, deadline, and budget range.
- The header moon/sun button toggles between light and dark and saves the choice in `localStorage`. Clear site data or remove the `nathan-portfolio-theme` key to return to the system setting.
- Keep visible copy free of dashes. Use two separate words for compound terms.
- Tune the hero social row in `:root`:
  - `--hero-social-gap` sets the exact spacing between targets. `--hero-social-hit-size` sets their tap area.
  - `--hero-tiktok-icon-width` and `--hero-instagram-icon-width` set each visible icon width.
  - `--hero-email-width` allocates the remaining surname row width to the pill. `--hero-email-min-width` sets its minimum when it wraps.
  - `--hero-social-icon-size`, `--hero-email-font-size`, `--hero-email-padding`, and `--hero-email-border-width` adjust shared icon height and pill styling.
  - JavaScript measures the row against the rendered “Dell.” line.
- The Space Grotesk variable font is bundled locally. Its license is in `assets/fonts/SPACE-GROTESK-LICENSE.txt`.

## Run locally
Open `index.html` directly, or serve the folder with `python3 -m http.server 4173 --bind 0.0.0.0`.

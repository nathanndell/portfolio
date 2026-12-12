# Nathan Dell — creator portfolio

## First-pass plan
- Build one responsive, scrollable page for brand teams and creative producers.
- Keep the information architecture lean: hero, work, about, contact. Use numbered section labels and vertical-media frames as structural cues from the supplied reference notes, without copying Leo Gibson’s branding, copy, or exact page treatment.
- Keep the visual system deliberately provisional, with warm orange as the single primary accent, until Nathan’s own identity and footage arrive. Do not invent client names, results, testimonials, location, or niche.

## Current state
The page is a high-fidelity layout skeleton. Video and portrait areas are visibly marked placeholders; the about details and email/social destinations are not supplied yet. The hero stays name-first and warm orange is the only accent, sampled from the supplied texture. That grain-gradient image is rotated to landscape for the header and footer. In dark mode, that texture extends behind the page except for Contact, which uses the supplied wave GIF with its white strokes recolored to the texture orange. The GIF is extended into a synchronized mirrored 2x2 tile and repeated at its native 896px size to fill Contact without enlarging the artwork; reduced-motion users see a still. Light mode keeps its paper section surfaces and solid dark Contact panel. The “Contact Nathan” CTA remains solid orange. Light/dark appearance follows the visitor’s system setting; the header moon/sun control applies an unsaved test override, and a reload restores the system theme. Client, result, and testimonial sections are omitted as requested until there is real content for them.

## Replace before publishing
1. Add Nathan’s portrait or strongest vertical video still.
2. Replace the three work slots with real clips/thumbnails and approved project details.
3. Add Nathan’s niche, location, and on-camera style to the about section.
4. Add Nathan’s real Instagram URL, TikTok URL, and email address in `PORTFOLIO_LINKS` in the script. The social links under his name and the closing email CTA use those values.

## Editing notes
- The design tokens and component styles are in the `<style>` block near the top of `index.html`. `--accent` sets the texture-matched orange used by the “Contact Nathan” button and other accents; `assets/images/warm-grain-pattern.png` is the landscape texture for the header, footer, and dark page backdrop. `assets/images/dark-contact-wave.gif` is the orange-recolored, mirrored 2x2 extension of the uploaded animation; its matching `.png` still is used for reduced-motion preferences.
- Duplicate a `.work-card` article to add a real vertical clip. Update its `data-slot`, accessible title/detail IDs, and visible project information; the reusable native dialog already handles the preview interaction.
- Change the single `PORTFOLIO_LINKS` object in the script to update Instagram, TikTok, and email in one place. Use full `https://` profile URLs and a plain email address; leave values blank until confirmed.
- The header moon/sun button temporarily toggles between light and dark for visual checks. It does not save a preference; reload the page to resume following the operating-system theme.
- Tune the hero social row in `:root`:
  - `--hero-social-gap` sets the exact spacing between targets; `--hero-social-hit-size` sets their tap area.
  - `--hero-tiktok-icon-width` and `--hero-instagram-icon-width` set each visible icon width.
  - `--hero-email-width` allocates the remaining surname-row width to the pill; `--hero-email-min-width` sets its minimum when it wraps.
  - `--hero-social-icon-size`, `--hero-email-font-size`, `--hero-email-padding`, and `--hero-email-border-width` adjust shared icon height and pill styling.
  - JavaScript measures the row against the rendered “Dell.” line.
- The Space Grotesk variable font is bundled locally; its license is in `assets/fonts/SPACE-GROTESK-LICENSE.txt`.

## Run locally
Open `index.html` directly, or serve the folder with `python3 -m http.server 4173 --bind 0.0.0.0`.

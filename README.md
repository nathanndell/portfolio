# Nathan Dell — creator portfolio

## First-pass plan
- Build one responsive, scrollable page for brand teams and creative producers.
- Keep the information architecture lean: hero, work, about, contact. Use numbered section labels and vertical-media frames as structural cues from the supplied reference notes, without copying Leo Gibson’s branding, copy, or exact page treatment.
- Keep the visual system deliberately provisional and neutral until Nathan’s own identity and footage arrive. Do not invent client names, results, testimonials, location, or niche.

## Current state
The page is a high-fidelity layout skeleton. Video and portrait areas are visibly marked placeholders; the about details and email/social destinations are not supplied yet. Client, result, and testimonial sections are omitted as requested until there is real content for them.

## Replace before publishing
1. Add Nathan’s portrait or strongest vertical video still.
2. Replace the three work slots with real clips/thumbnails and approved project details.
3. Add Nathan’s niche, location, and on-camera style to the about section.
4. Add Nathan’s real Instagram URL, TikTok URL, and email address in `PORTFOLIO_LINKS` in the script. The black links under his name and the closing email CTA use those values.

## Editing notes
- The design tokens and component styles are in the `<style>` block near the top of `index.html`.
- Duplicate a `.work-card` article to add a real vertical clip. Update its `data-slot`, accessible title/detail IDs, and visible project information; the reusable native dialog already handles the preview interaction.
- Change the single `PORTFOLIO_LINKS` object in the script to update Instagram, TikTok, and email in one place. Use full `https://` profile URLs and a plain email address; leave values blank until confirmed.
- Tune the hero social row in `:root` using `--hero-social-icon-size`, `--hero-social-hit-size`, `--hero-social-gap`, `--hero-email-font-size`, and `--hero-email-padding`. Its width is set to the measured “Dell.” line width.
- The Space Grotesk variable font is bundled locally; its license is in `assets/fonts/SPACE-GROTESK-LICENSE.txt`.

## Preview controls
The collapsed “Preview settings” panel at the bottom lets you switch the hero order and accent color. Choices persist in this browser. These are review controls, not claims about Nathan’s final brand.

## Run locally
Open `index.html` directly, or serve the folder with `python3 -m http.server 4173 --bind 0.0.0.0`.

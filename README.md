# Trading Boost Academy — complete frontend

A lightweight static website: no backend, database, build pipeline, or dependencies. Includes English/Arabic, responsive glass navigation, the full homepage, trading account guide, academy/about/community sections, 20-question FAQ, closing CTA, account introduction route, compact contact wizard and WhatsApp handoff.

## Open locally

Install Node.js if needed. Extract the ZIP first. Double-click **Start-Website.cmd**, then open **http://localhost:4173**. Alternatively run `npm start` from this folder. Keep the terminal open while previewing. `npm run check` validates JavaScript syntax.
The included server is only a local preview tool; it is not an application backend. You may also open index.html directly, but clipboard support is more reliable on localhost/HTTPS.

## Publish

Upload index.html, config.js, faq-data.js, locales.js, app.js, all CSS files and the assets folder to a static host. No build is required. On GitHub Pages, place those files at the publishing folder's root; hash-based routes work on project sites without rewrite rules. Do not upload only index.html. You can omit server.mjs, package.json, Start-Website.cmd and this README from production.

This package has NOT replaced the existing live website. No repository or hosting account was provided.

## Add your logo and Gmail address

Edit config.js:
- Put a transparent light SVG logo in assets/, then set `logo: 'assets/your-logo.svg'`.
- Replace `email: null` with your actual email address. Until then the email icon is inactive and marked Soon.

## Add the three videos

The actual videos were not provided, so their slots explain that tutorials are being prepared. No broken video requests or fake player controls are shown.

1. Copy NEW CRM SIGN UP.mp4 into assets/videos/; set the FIRST videos entry's src to 'assets/videos/NEW CRM SIGN UP.mp4'.
2. Copy Deposit New CRM.mp4 there; set the SECOND src to 'assets/videos/Deposit New CRM.mp4'.
3. Copy Withdraw New CRM.mp4 there; set the THIRD src to 'assets/videos/Withdraw New CRM.mp4'.

Optional poster and captions values accept relative image and WebVTT file paths. Videos are created only after a user clicks play, with preload=none, native controls and playsinline. Playing one pauses others. Use fast-start MP4 encoding and a suitable bitrate to keep CRM interface text legible. Video playback cannot be verified until actual assets are added.

## Contact behavior

The four steps collect name, phone, email, experience; Send appears only on Review your details. Default country prefix +961 is editable. Full numbers beginning with + or 00 are accepted without adding a second +961 prefix. Input fonts are 16px to avoid iPhone focus zoom; user pinch zoom stays enabled. Contact values remain in memory and are preserved during language switches, not saved to local storage. Only language preference is persisted.

Final Send opens the user's prepared message to +96170227460 in WhatsApp. The user still presses Send inside WhatsApp. A copy-message fallback is available after opening. No messages were sent during testing. The two account-page links use the exact external URL provided by the owner, including its signup token; configure accountUrl if that destination changes.

## Design notes

No hero or footer spheres. Background replacement graphics are reserved for the owner's future instructions. Text branding is temporary until the SVG is supplied. Motion is restrained and respects reduced-motion preferences. The footer uses one continuous page surface and the full Risk warning disclaimer.

The academy curriculum and benefits are the proposed content from the design. Owner-supplied business claims are preserved. Before publication, reconcile the FAQ statement that deposits/withdrawals have no fees with the earlier broker notice about applicable fees, and confirm the supplied support/third-party broker descriptions. No unsupported performance statistics were added.

## Checks completed

- JavaScript syntax checks.
- Browser inspection of English desktop and Arabic phone layouts.
- Mobile layouts at 360px and 390px: no horizontal page overflow observed.
- Required-name validation and all four form steps, correct +961 number on review, Send only on review.
- Switching form to Arabic preserves entered values.
- All five FAQ tabs and all 20 English answers exercised.
- Account route and exact equality of its two external destinations checked without opening a financial account.
- Header transparent at top and glass after scroll checked visually.
- No console errors observed during checked flows.
- Mobile input computed font size 16px. Actual iPhone Safari and on-device keyboard/zoom testing still recommended.

## Source organization

config.js — destinations, asset slots, email
locales.js — English/Arabic interface and Arabic FAQ
faq-data.js — supplied English FAQ
app.js — rendered sections, navigation, FAQ, contact, media and motion
base.css — header, hero and guide foundation
site.css — final styling, section layouts, mobile form, RTL and motion
footer.css / faq.css — footer and FAQ visual foundations

## Latest video upload configuration

Video sources are now enabled and point directly inside assets/ (not assets/videos/):
- assets/NEW CRM SIGN UP.mp4 — Step 01
- assets/Deposit New CRM.mp4 — Step 02
- assets/Withdraw New CRM.mp4 — Step 03
Upload these files with exact spelling and capitalization. The videos are not included in this ZIP. Until uploaded, playing a tutorial will show the video-loading error and support link. This configuration supersedes the earlier src:null and assets/videos setup instructions.

## Latest mobile video and color fix

The tutorial containers now have explicit 100% widths, min-width:0, bounded 16:9 aspect ratios, clipped rounded boundaries and an absolutely positioned play button with no fixed minimum height. Actual video uses object-fit:contain. The older navy/blue-glow palette and gold eyebrow accents are restored, background dots are removed, and primary buttons remain white. Replace site.css on GitHub to apply this update. Clear the browser cache or hard-refresh after GitHub Pages finishes deployment.

## Latest section placement and mobile FAQ update

The Trading Account Guide now appears only on the Start Trading account page, directly above Ready to start trading. The phone hero heading scales around 30–36px. On phones the FAQ uses inline expandable answers directly under their own questions; desktop retains the split question/answer layout. All five category labels wrap without truncating Community. Browser-checked at 390px: guide ordering correct, FAQ expansion works, Community fully within viewport, no horizontal page overflow, and no console errors observed.

## Current video folder (latest instruction)
All three sources now use assets/videos/ with exact filenames: NEW CRM SIGN UP.mp4, Deposit New CRM.mp4, Withdraw New CRM.mp4. This supersedes the earlier assets/ root configuration. Replace config.js on the published site and upload the MP4 files into assets/videos/.

## Latest button palette
Primary actions use the electric-blue gradient (#3781FC → #1951FC) with white text. Secondary hero/closing actions, header Get in touch, mobile-menu Get in touch, community CTA and contact Back/Cancel use white with dark text. Language controls remain subtle glass controls.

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

## Compact CTA sizing
Phone hero Get started / Explore our Academy buttons now use content width, 14px text, 12px vertical padding and a 44px minimum touch height instead of full-width oversized pills. Community CTA uses matching compact sizing. The closing Ready to Start Your Gold Trading Journey card is capped at 960px and centered on desktop.

## Supplied logo configured
The production logo is assets/trading-boost-logo.svg (white artwork). The alternate assets/trading-boost-logo-blue.svg contains the blue-and-white artwork. Both are derived from the owner's SVG exports with transparent outer whitespace trimmed via the SVG viewBox; artwork paths are unchanged. config.js now sets logo to assets/trading-boost-logo.svg. Upload the SVG file as an ordinary file inside assets, not as a ZIP. AI and EPS source files are not needed on the website. The original SVG exports are also included for reference. Responsive dimensions are in site.css.

## Latest logo, account layout and phone prefix
Logo enlarged to 230px desktop header and 300px footer with responsive mobile dimensions. All three tutorial slots measure exactly 16:9. Account page order is now Ready to start trading first, then Your Trading Account Guide. Step 2 includes assets/lebanon-flag.svg before the editable +961 field; the Lebanon flag hides when a different country code is entered. Browser checks confirmed the page order, logo width and 16:9 dimensions.

## Latest owner correction
Lebanon flag removed from the form. Country code remains editable and prefilled +961. Logo increased again: 290px desktop header, 360px footer, and 195–220px on typical phone/tablet widths with smaller-screen safeguards. This overrides earlier logo sizes and flag instructions.

## Latest navigation refinement
Logo increased to 320px desktop, 240px tablet and 215px typical mobile (190px on narrow phones); footer logo 400px maximum. Navigation vertical padding reduced and logo height bounded to keep the bar slimmer. Scrolled glass surface is lighter blue-gray with a brighter fine border; top-of-page header remains transparent. Latest rules are at the end of site.css.

## Stable mobile viewport
Mobile native scrollbar chrome is hidden; normal vertical touch scrolling remains enabled. Header logo now shrinks within the space remaining beside language/menu controls. Phone page containers and media are width-bounded; horizontal overflow is clipped, with an older-browser fallback. User pinch zoom is not disabled.

## Darker navbar and coordinated logo dimensions
The scrolled header is dark navy again. Previous logo width changes were limited by older fixed height/max-height rules and mobile flex constraints. Latest selectors override both width and height constraints: desktop navbar logo 290px wide at its natural aspect ratio, responsive logo fills available mobile header width, footer wordmark 440px desktop and up to 380px mobile. Header at the page top remains transparent. Refresh cached CSS after publishing.

## Floating brand symbol
The supplied favicon SVG contains both a symbol and leftover BOOST lettering. The production assets/trading-boost-icon.svg retains only the owner's symbol group, preserving its original blue gradients and cropping transparent padding. It now replaces the previous spheres as subtle floating artwork behind the hero and footer. Decorative layers are pointer-events:none and aria-hidden, with reduced-motion support and bounded phone positioning. The favicon uses the same isolated symbol. Upload app.js, site.css, assets/trading-boost-icon.svg and assets/favicon.svg. Existing small header/footer wordmark sizes remain unchanged.

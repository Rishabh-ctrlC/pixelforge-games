# PixelForge — NEON//DODGE first-game publishing checklist

## A. Product and quality
- [ ] Confirm the game title, short description, instructions and age-appropriate content.
- [ ] Test on Chrome, Firefox and Edge; test desktop and mobile layouts.
- [ ] Test keyboard, touch and pointer controls.
- [ ] Check pause/restart, collisions, scoring, best-score persistence and game-over flow.
- [ ] Check that audio (if added) can be muted and does not autoplay unexpectedly.
- [ ] Check performance, loading time, responsive scaling and browser-console errors.
- [ ] Test a fresh session and a repeat session; verify no broken state after restart.
- [ ] Replace temporary visuals/audio with original or properly licensed assets.
- [ ] Prepare a clear 16:9 thumbnail, screenshots, title and concise description.

## B. CrazyGames submission
- [ ] Create a developer account at https://developer.crazygames.com/.
- [ ] Read the current technical, content, quality and monetization requirements.
- [ ] Use the developer portal's QA/preview tools before submitting.
- [ ] Upload the HTML5 game build and requested promotional assets.
- [ ] Complete the Basic Launch requirements first; Basic Launch is a limited test and does not enable monetization.
- [ ] If selected for Full Launch, complete the required full implementation and QA, including CrazyGames SDK integration as specified by current docs.
- [ ] Use the CrazyGames SDK for platform ads; do not inject a separate ad network into that portal build.
- [ ] Review analytics and player feedback; improve retention and fix issues before resubmission.

Official documentation: https://developer.crazygames.com/sdk

## C. Website and own distribution
- [ ] Replace `hello@pixelforge.example` in the website with a real contact email.
- [ ] Publish the studio website using GitHub Pages or another static host.
- [ ] Add a privacy policy before adding analytics, advertising, or any data collection.
- [ ] Keep the portfolio site and each portal-specific game build separate if SDK or platform requirements differ.
- [ ] Do not assume GitHub Pages traffic itself creates ad revenue. Monetization requires an approved ad programme and compliance with its policies.

## D. Release tracking
- [ ] Record submission date, version number and review feedback.
- [ ] Track visits, game starts, average playtime, completion/restart rate and returning players where platform analytics are available.
- [ ] Keep a changelog and retain a tested backup of every submitted build.

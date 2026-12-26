# Site review, 2026-12-25

## Summary

This site described a different app: a December calendar with one built-in character, a one-time purchase and no account. The app in the App Store and Google Play makes picture books from a photo of a toy or pet, needs a sign-in to make books, and has a monthly plan. The home and support pages now match the store listings and savoredroots.com. The old privacy page on this site is **still wrong**. It is legal text, so it is only proposed below.

The largest open problem is in the shop: an Android parent who opens `savoredroots.com/app?src=share` lands on the shop home page, which has no Google Play link.

Checked on 2026-12-26 (UTC): this site in Chromium at 375×667 and 1280×800, light and dark, and at 200% root text size; the live shop at phone size; both store listings. Not checked: a real phone, a screen reader, the app itself, or the deployed GitHub Pages copy of these changes (nothing was deployed). App facts below come from the store listings and the live shop.

## This site

| # | Finding | Page | Why it costs a parent | Fix | State |
|---|---------|------|-----------------------|-----|-------|
| 1 | Described a December calendar app, not the picture-book app | Home | Wrong product; a parent cannot tell what the app does | New page about books on the child's interests | Fixed |
| 2 | No link to the app or either store | Home | No way to get the app | "Get the app" to `savoredroots.com/app?src=share`, plus App Store and Google Play links | Fixed |
| 3 | Android parents are not served by `/app` (shop item S1) | Home | Button leads to a page without Google Play | Direct Google Play link next to the button | Fixed here; shop fix proposed |
| 4 | Support page gave wrong steps (one-time purchase, December doors, no account) | Support | Cannot cancel, restore or delete an account | Rewritten from the live shop support page; Android steps included | Fixed |
| 5 | Support email differed from the store listing (`support@ownerswitch.com`) | Support | Mail may go to the wrong place | `info@savoredroots.com` | Fixed; owner to confirm |
| 6 | Privacy page says no data, no account, no photos, no AI. All four are false for the listed app | Privacy | Destroys trust; a parent may share a photo believing it stays on the phone | Proposed text P1. Site links now point to the current policy | **Open** (legal) |
| 7 | iOS 26 requirement not stated | Home | A parent with an older iPhone cannot install and does not know why | Stated by the App Store link | Fixed |
| 8 | No price, renewal, or "no free trial" information | Home | Surprise at the paywall | Price section, same amounts as the shop | Fixed |
| 9 | No statement about AI, photos or mistakes | Home | Parent cannot judge safety | "What parents should know" | Fixed |
| 10 | Long email addresses made Support and Privacy scroll sideways at 200% text (486 px on a 375 px screen) | Support, Privacy | Hard to read with large text | Words now wrap | Fixed |
| 11 | Navigation links were under 44 px high | All | Hard to tap | 44 px targets | Fixed |
| 12 | Lowest text contrast was 4.6:1 | All | Harder to read | Now 5.75:1 or more (light), 7.49:1 (dark) | Fixed |
| 13 | Title was only the name; no canonical, share image or structured data | Home | Weak search result and link preview | Added. Structured data states only listing facts; no ratings | Fixed |
| 14 | No sitemap or "not found" page | All | Dead end on a bad link | `sitemap.xml`, `404.html`. A `robots.txt` has no effect under a project path | Fixed |
| 15 | This site and savoredroots.com both answer for "Savored Roots" | All | A parent can land on the lesser copy | Owner decides (O1) | Open |

### Before and after

| Page | Before | After |
|------|--------|-------|
| Home | Name and December text. No button, no store link, no image. About 2 KB | Headline on the child's interests, button in the first 667 px, price, both stores, example art. About 33 KB, no scripts that run, no outside requests |
| Support | December app help; 200% text scrolls sideways | Help for the real app; no sideways scroll |
| Privacy | 200% text scrolls sideways; old policy | Same words; new shared style fixes the scroll. **Still the old policy** |

## Shop (savoredroots.com): proposed changes only

The live theme is behind the `main` branch of `savored-roots-shopify`. `main` already says "iPhone and Android" and sets the Play link; the live pages say "iPhone".

| # | Finding | Page | Why it costs a parent | Exact change | State |
|---|---------|------|-----------------------|--------------|-------|
| S1 | `/app` sends Android to the home page; `data-play-store-url` is empty and no page shows Google Play | /pages/app, all | Android parent cannot get the app from the site | Publish current `main`. In the theme editor set App smart link → Google Play URL and Books home → Google Play link to `https://play.google.com/store/apps/details?id=com.thorton.savoredroots`, and turn on "App is live on Google Play". Then open `/app?src=share` on an Android phone | Proposed |
| S2 | Outcome claim "Picture books that help your child learn to read" | Home | An unproven promise lowers trust | `sections/books-home.liquid:19` → `Picture books about what your child loves` | Proposed |
| S3 | "Why it works" and "A great reader starts with…" imply proof | Home | Same | Lines 67–68 → `Why we make them` and `A book about something they love` | Proposed |
| S4 | Organization logo sent to search engines is an old snack-shop drawing of a person holding other companies' products | Home | Search may show a picture unrelated to the app | `snippets/structured-data-organization.liquid:20`: point to a PNG of the book mark used in the header; delete `assets/logo.webp` if unused | Proposed |
| S5 | Structured data offers a site search, but search shows the closed-shop notice | Home | Untrue data | In the same snippet, delete the `potentialAction` block | Proposed |
| S6 | Structured data says iOS only (live) | Home | Untrue for Android | Fixed by S1; also add `or Google Play` to the visible FAQ answer, which `main` already does | Proposed |
| S7 | At 200% text the menu button is pushed off the screen (right edge 460 px on 390 px) | All | A parent with large text cannot open the menu | In `sections/header.liquid`: `.site-header__name { white-space: normal; min-width: 0 }` and `.site-header__brand { min-width: 0 }`; `.site-header__menu-toggle { flex-shrink: 0 }`. Test again | Proposed, untested |
| S8 | iOS 26 requirement not stated | Home, FAQ | Install fails without a reason | Under the badges: `iPhone needs iOS 26 or later.` | Proposed |
| S9 | Home does not say the photo goes to an AI provider (the store listings do) | Home | Parent learns it late | Add to the safety list: `<li><strong>Your photo.</strong> It is sent to our story service and an AI provider to draw the character, then deleted.</li>` | Proposed |
| S10 | Sign-in and cancel text names Apple only | Home, FAQ, About | Android parent cannot find how to cancel | Line 102: `A parent signs in with Apple, Google or an email address. Then:`. Where it says "cancel … in your Apple ID settings", add `or in Google Play` | Proposed |
| S11 | Search descriptions for Support, Privacy and Terms are the page body cut at 320 characters | Those pages | Unclear search result | Set in Shopify admin: Support `Help with the Savored Roots app: books, photos, billing and your account.` Privacy `What Savored Roots collects, who processes it and how to delete it.` Terms `The terms for using the Savored Roots app.` | Proposed |
| S12 | Sitemap lists the blog and a collection, which the theme's own robots rules block | sitemap.xml | Search can show dead pages | Hide the `news` blog and `frontpage` collection in Shopify admin | Proposed |
| S13 | Home loaded about 5 MB on a phone in Chromium; about 3.4 MB was Shopify checkout scripts, on a shop that sells nothing | Home | Slow and costly on mobile data | Turn off accelerated checkout (Shop Pay and wallet buttons) in admin, then measure again. Cause not confirmed | Proposed |

The store links, legal pages and navigation links found on the live pages opened. `/pages/gift` returns 404 (the page is a draft; nothing on those pages links to it). `/apps/app-link/hit` returns 404, so visit counts are not recorded, as `docs/app-smart-link.md` says.

## Legal and privacy text: proposals only

**P1. This site, `privacy/index.html`.** Replace the policy body with a pointer, and change the description to `The current Savored Roots privacy policy.`

```html
<h1>Privacy policy</h1>
<p>The current Savored Roots privacy policy is at <a href="https://savoredroots.com/pages/privacy">savoredroots.com/pages/privacy</a>.</p>
```

**P2. Shop Terms of Use** name Apple only for payment.
- `Payment is charged to your Apple ID when you confirm the purchase.` → `Payment is charged to your Apple ID or Google Play account when you confirm the purchase.`
- After the Apple cancel steps add: `On Android: Google Play, Payments and subscriptions, Subscriptions.`
- `Payments are processed by Apple. A refund that is approved is paid by Apple under Apple's rules.` → `Payments are processed by Apple or Google Play. An approved refund is paid by Apple or Google Play under their rules.`

**P3. Shop privacy policy** says it covers savoredroots.com, but does not mention the website's contact form, Shopify, or cookies. Add a "Website" section that states what the store platform and contact form collect. A lawyer or the owner should confirm the facts first.

## Store listings and the site say different things

| Topic | Listing | Site or shop |
|-------|---------|--------------|
| Name | Google Play: "Savored Roots: Learn to Read" (an outcome claim) | "Savored Roots" |
| Use | Apple subtitle: "Bedtime books for your plush" | Books about interests, toy or pet; the shop's claim checks exclude "bedtime" |
| Terms | App Store description links Apple's standard terms | Google Play links savoredroots.com/pages/terms |
| Devices | App Store: iPhone only, iOS 26 or later | Shop does not state the version |

## The owner must decide

1. **O1.** Keep this GitHub Pages site, or retire it and forward to savoredroots.com? Both store listings already point to savoredroots.com.
2. **O2.** Apply P1 (recommended now), P2 and P3.
3. **O3.** Is `info@savoredroots.com` the only support address?
4. **O4.** Change the Google Play name and the Apple subtitle?
5. **O5.** Confirm that the free sample works without an account on iPhone. The shop and Google Play say so; the App Store description does not mention it.

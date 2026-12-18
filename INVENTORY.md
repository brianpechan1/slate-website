# Inventory of the current site

Taken 17 December 2026, before any design work. Sources: the live pages (rendered in a browser and fetched raw), public DNS, and the Slate Growth Partners account in GoHighLevel (funnel and website list).

## 1. How the domain is set up today

The domain's DNS is at Namecheap (`dns1/dns2.registrar-servers.com`). These are the records visible publicly. The full Namecheap record list gets saved separately right before go-live, because a public lookup can't show everything (URL-redirect records, for example).

| Host | Type | Points to | What it does | At go-live |
|---|---|---|---|---|
| `@` (root) | A | `162.159.140.166` | GoHighLevel website | **Change** → GitHub Pages' four IPs |
| `www` | CNAME | `sites.ludicrous.cloud` | GoHighLevel; 301-redirects to the root | **Change** → `brianpechan1.github.io` |
| `cal` | CNAME | `sites.ludicrous.cloud` | GoHighLevel booking page | Keep |
| `terms` | CNAME | `brianpechan1.github.io` | SMS terms pages (repo `sms-terms`) | Keep |
| `@` | MX | `1 smtp.google.com` | Gmail for info@ | Keep |
| `@` | TXT | `v=spf1 include:_spf.google.com ~all` | SPF | Keep |
| `@` | TXT | `google-site-verification=…` | Google verification | Keep |
| `google._domainkey` | TXT | DKIM key | Gmail signing | Keep |
| `_dmarc` | TXT | `v=DMARC1; p=none; rua=…` | DMARC | Keep |

No AAAA or CAA records on the root.

`cal.` uses the same GoHighLevel host as `www.` but has its own record, so switching `www` won't affect the booking link. Checked today: https://cal.slategrowthpartners.com/scheduler and `/book` both return 200.

## 2. Every path served on the root domain

From GoHighLevel's own list of the sites attached to the domain, and confirmed by loading each path. A sweep of 50 common paths (privacy, terms, contact, thank-you, book, apply, etc.) all returned 404.

| Path | What it is | Plan |
|---|---|---|
| `/` | Homepage ("Home" step of the website) | New homepage |
| `/home` | Same homepage, served under the website's base path | Redirect to `/` |
| `/start` | Same homepage; the nav's "Home" link points here | Redirect to `/` |
| `/about-us` | About page | Keep the path: either a real About page or a redirect to the homepage's founder section (decided in Phase 2) |
| `/blog-997244` | Empty blog template ("No blogs found"); linked from the About page nav | Redirect to `/` |
| `/example-lp` | **Demo ad funnel**: a sample sector landing page for an example advisory firm, with a lead form | **FLAG**: see §3 |
| `/example` | Same demo landing page (the funnel's base path) | **FLAG** |
| `/questionnaire-legal` | Demo funnel step 2: "3 quick questions before scheduling your call" | **FLAG** |
| `/booking-legal` | Demo funnel step 3: calendar booking | **FLAG** |

There's **no privacy policy or terms page on the root domain**, and no form on the main site links to one. So no privacy or terms page has to be recreated at an old URL. (Whether the new site should add a simple `/privacy` page anyway is a question for Checkpoint 1.)

A second, unpublished copy of the demo funnel (`/legal`) has no domain attached and doesn't load.

## 3. Flag: the demo funnel will break at go-live

Four paths on the root domain (`/example-lp`, `/example`, `/questionnaire-legal`, `/booking-legal`) run a working demo of the system: sector ad landing page → screening questions → booking. If these links have gone out in one-pagers, emails or sales calls, they'll return GitHub's 404 once the root points to GitHub Pages.

A static copy can't stand in: the form and the calendar need GoHighLevel to work. **Recommended fix, with no DNS change needed:** in GoHighLevel, move the demo funnel onto the `cal.slategrowthpartners.com` domain, which already points to GoHighLevel. The new site then keeps a tiny redirect page at each of the four old paths, sending visitors to the same path on `cal.` (for example `/example-lp` → `https://cal.slategrowthpartners.com/example-lp`). Old links keep working and the demo keeps its live form and calendar. **CONFIRM with Brian** before go-live.

## 4. Current content (all being replaced)

- **Page title** still says "Digital Growth Engine for Service Businesses", and the meta description says "service businesses". That's left over from an earlier positioning.
- **Homepage sections:** hero ("Build A More Predictable Pipeline Of Qualified Sellers") → 3 problems → what we build (3 cards) → founder blurb → why us (3 points) → "What we'll cover" call → pilot → FAQ (4) → closing CTA.
- **About page** repeats most of the homepage. Its raw HTML also contains leftover template text about "automation technology" that isn't visible but is still in the page source.
- **Proof claims on the live site:** "8 years … 300+ businesses … independent operators to national franchises, PE-backed groups, and public companies." The brief says **9 years** now, so the new site will use 9.
- **Buttons are dead.** On the homepage, "Build Your Seller Pipeline" and all three "Request a Conversation" buttons do nothing when clicked: no link, no popup, no scroll. Nothing on the current site links to the booking page.
- **Images:** about 20 images, most of them ChatGPT/AI renders plus a portrait next to the founder blurb. Per the brief, every one goes. Whether the portrait is a real photo of Brian is a Checkpoint 1 question.

## 5. Brand assets kept

**Logo:** `assets/brand/logo-original.png`, 1254×454 PNG on a transparent background. It's the white wordmark version, made for dark backgrounds.

- **Mark:** an isometric "S" and "P" built from white strokes, with one blue stroke (the P's stem) ending in an upward arrow.
- **Wordmark:** "SLATE" in a high-contrast serif, a thin vertical rule, and "GROWTH PARTNERS" in a wide-tracked geometric sans.
- **Quality:** it's a raster file with visible edge artifacts (a faint outline or emboss around the letters). That will look soft on high-resolution screens. **Plan:** redraw it as a clean SVG that matches the shapes exactly, in light and dark versions. If an original vector file (SVG, AI, EPS or PDF) exists, use that instead (ask at Checkpoint 1).

**Social image:** `assets/brand/og-image-current.png`, 1254×1254, the logo centred on navy. It'll be replaced by a 1200×630 share image built from the SVG.

**Color palette** (sampled from the logo files):

| Role | Hex | Source |
|---|---|---|
| Deep navy (background) | `#00121E` (range `#000C1E`–`#001224`) | Share image background |
| Logo blue (accent) | `#005BDA` | Blue stroke in the mark |
| Off-white (logo strokes) | `#F6F6F6` | Wordmark and mark |

Other colors on the current site, which aren't brand colors: a brighter button blue `#157EFB`, near-black `#1C1C1C`, and a pale blue-grey `#DEE6EE`. The new palette builds tints and shades from the three logo colors above.

**Fonts:** none are kept. The current site uses Poppins (headings), Hind and Lato (body), and Roboto (default). The logo itself is raster, so there are no font files to carry over. The new type system is up for redesign. It should sit well beside the logo's serif-plus-wide-sans pairing.

## 6. Go-live checklist (from this inventory)

1. Save every Namecheap record (screenshot and text) before changing anything.
2. Change only the root `@` A records (→ `185.199.108.153`, `.109.153`, `.110.153`, `.111.153`) and `www` CNAME (→ `brianpechan1.github.io`).
3. Add `CNAME` file `slategrowthpartners.com` to this repo; set the custom domain in Pages; turn on Enforce HTTPS once the certificate is issued.
4. Before switching: demo funnel moved to `cal.` (§3) and redirect stubs in place for `/home`, `/start`, `/about-us` (if not a page), `/blog-997244`, and the four demo paths.
5. After switching, prove: Gmail send/receive for info@, `cal.slategrowthpartners.com/scheduler` loads, `terms.slategrowthpartners.com` client paths load, and `www` → root works over HTTPS.
6. Optional cleanup in GoHighLevel afterwards: detach the root domain from the old website so GoHighLevel stops trying to serve it. This is cosmetic, and DNS decides what visitors see.

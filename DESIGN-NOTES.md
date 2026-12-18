# Design Notes: What Credible B2B Sites Do

Research for the Slate Growth Partners site rebuild. Fourteen sites were studied across three groups. Method: I read each homepage's text and pulled font families from its CSS. I could not see rendered pages, so type scale, exact colors, spacing and motion are not measured here. Where a point below is an inference, it is marked *(inferred)*. The point is to learn principles, not to copy looks.

---

## Group 1: Modern fintech / software

### Stripe: stripe.com
- Typeface is Söhne (variable), a neutral grotesque, with a mono face for code. One family does nearly all the work.
- Hero is a plain claim: "Financial infrastructure to grow your revenue." Section heads are full sentences ending in periods.
- Proof is big numbers with units: $1.9T volume, 135+ currencies, 99.999% uptime.
- Case-study cards give customer name, headline result, supporting metrics and products used.
- Product UI is drawn as illustrated mockups: a checkout form, a usage meter, a fraud panel with risk scores. The interface is the imagery.
- Nav is four top-level items plus Pricing and Sign in. Primary CTA is short ("Start now"); "Contact sales" is secondary.
- Take for Slate: show the product doing its job in code-drawn UI, and put numbers next to what they measure.

### Linear: linear.app
- Copy is the design. Hero: "Where your teams plan, build, and review software." Section heads use a "Label. Sentence." pattern.
- A numbered four-step flow (Intake, Plan, Build, Review) explains the process before any feature list.
- Proof is spare: one count (50,000+ companies) and four named quotes with name, title and company.
- CTA pairs repeat the same two actions throughout: Get started plus Request a demo. Text links use an arrow ("Learn more→").
- Font family could not be read from the CSS I pulled. Dark, dense, tightly spaced product UI is my recollection, not something I verified.
- Take for Slate: explain the process as a short numbered sequence and repeat one consistent CTA pair.

### Ramp: ramp.com
- Pairs Lausanne (a display face) with IBM Plex Sans and Plex Mono for body and data.
- Hero is a short two-clause line: "Time is money. Save both." The CTA is an email field plus a button, so the first action is one input.
- Proof comes in layers: customer count (100,000+), money saved, logo strip, testimonial rows with company logos.
- Visuals are product screenshots, diagrams and a stippled globe. Nothing resembles stock photography.
- Take for Slate: make the first action tiny (one field or one button) and stack several proof types, not one.

### Mercury: mercury.com
- The most editorial of the group. Arcadia (sans display) plus Tiempos (serif) plus IBM Plex Mono for small data.
- Hero: "Radically different banking." The statement is short and slightly opinionated.
- Stat row: 450K+ entrepreneurs, 1 in 3 startups, $20B+ monthly volume.
- Product is shown as illustrations and short animations such as stacking cards and an invoice flow, not screenshots.
- Founder portraits sit with pull quotes. They look like documentary portraits, not stock *(inferred from alt text)*.
- Take for Slate: a serif plus a sans plus a mono for numbers gives warmth without losing precision.

### Attio: attio.com
- Inter and Inter Display for UI and heads, Tiempos Text for accent copy, JetBrains Mono for data.
- Stats row is specific and slightly odd: 30M tool calls a month, 2.6B API requests, 15M emails synced a day. Odd precise numbers feel real.
- Features alternate headline, one or two sentences and a realistic app mockup. Mockups include a CRM table with scores and owner avatars, deal cards with dollar amounts, and a chat panel.
- Numbered tabs (Build pipeline, Convert leads, and so on) walk through the work in order.
- Case study card leads with one metric: "83% faster lead triage."
- Take for Slate: mock the real screens (lead table, screening answers, booked call) with realistic data, since that is the proof.

### Vercel: vercel.com
- Geist Sans and Geist Mono, a house family. Mono is used for labels and code.
- Text-only proof in the copy: "cut serverless spend 90%," "90M+ weekly npm downloads." Each number names its source.
- A terminal block works as a CTA, so the call to action is the product itself.
- Restraint is the signal: very few words per section, minimal decoration *(partly inferred; I read text only)*.
- Take for Slate: a house type system with a mono face for data is more distinctive than any illustration.

---

## Group 2: Premium professional-services and investment firms

### Hg: hgcapital.com
- Single custom-feeling grotesque, F37 Bolton, used for everything.
- Headlines are short and declarative: "Shaping businesses that go further."
- Proof sits inline in prose: "60+ companies," "25 years," deal sizes like "$390M." Portfolio appears as company tiles.
- Dated content feed (DD.MM.YY, read time, category tags) shows the firm is active.
- Weak spot: some stock-style and office photography appears *(from image names/alt text)*. The typography carries more than the photos.
- Take for Slate: dates and read times on every piece of content signal a living firm.

### Thrive Capital: thrivecap.com
- Built with Framer. Inter body text and Fragment Mono for labels.
- Nearly empty homepage: name, one descriptor line, one "Info" link. Confidence through omission.
- No proof on the page at all. The reputation does the work.
- Take for Slate: Slate cannot borrow the omission (it has no reputation yet), but it can borrow the discipline: one idea per screen, nothing decorative.

### General Catalyst: generalcatalyst.com
- Serif (Newsreader) for headlines, grotesque (Schibsted Grotesk) for text, plus a custom narrow sans. Serif-led headlines read as editorial.
- Stats row with an as-of date on every figure: "$43B+ assets," "900+ portfolio companies," dated 9.30.25. The date is a trust cue.
- Content cards carry a category label and a numeric counter.
- No hard-sell CTA; the nav does the work.
- Take for Slate: put an "as of" date on every number. It shows the number is maintained and real.

### Lazard: lazard.com
- The CSS I could read was generic (Helvetica/system), so the type is likely conventional *(inferred)*.
- Hero is a long, dense statement about "three global businesses, one commitment." Authority comes from age: "more than 175 years."
- Plain text links ("Read More") rather than button CTAs.
- Weak spot: auto-advancing news carousel with pause controls. It is heavy and generic.
- Take for Slate: age and scale cannot be borrowed; specificity can. A long vague tagline is the trap, so keep Slate's hero short and concrete.

---

## Group 3: Lower-middle-market M&A boutiques and banks

**Honest read: the category is mostly weak.** Most sites are template builds with skyline or handshake photography, unquantified superlatives, and no real deal data. The best one below is only good by comparison.

### Windsor Drake: windsordrake.com
- Inter and Hanken Grotesk plus a Newsreader serif. A serif-and-sans pairing is already ahead of most of the category.
- Hero: "The sell-side advisor for founders." Clear audience, clear side of the table.
- Credibility through constraints: "fewer than twenty mandates a year," "never represented an acquirer against a client," response within one business day.
- Named senior bankers with specific prior employers; a research index with a DOI and a stated median multiple (9.8x vs 12.1x).
- CTAs are triaged by the owner's situation: got an unsolicited offer, considering a sale, want a valuation.
- Weak spots: city skyline photos, no named deals, and the research is self-published.
- Take for Slate: sort visitors by their situation, and state limits and rules the firm will not break.

### Fultonbridge: fultonbridge.com
- Playfair Display, Poppins and Raleway: three families, which looks unconsidered.
- Hero "Sophisticated Advice. World-Class Execution." is a pair of empty superlatives.
- Good bones in the proof: founded 2000, $10B+ total, over half of work from repeat clients, named deals with known counterparties.
- Fails on execution: placeholder "Lorem ipsum" text on cards, leftover template menus, a 2023 copyright, skyline and handshake images.
- Take for Slate: nothing wrecks trust faster than unfinished copy. Proof with names beats adjectives, but only if the page is finished.

### Lincoln International: lincolninternational.com
- Larger, upper-middle-market firm, included as the large-firm corporate baseline. Fonts not captured.
- Specific proof: named PE sponsors on deals, a quarterly index (LPMI), investor-relations filings, regulatory disclosures (FINRA BrokerCheck).
- Weak spots: "consistently ranked as a top global M&A advisor" with no source, no volume figures, stock-like candid meeting photos, and a heavy consent overlay.
- Take for Slate: show your disclosures and compliance links openly; they look like confidence.

### Harris Williams: harriswilliams.com
- Uses a Didot-style serif in places. A logo-tile carousel is the main visual.
- Only number is "over 30 years." Logos repeat with no deal detail, and there is no labeled primary CTA (contact is an icon).
- Take for Slate: a logo wall with no context is not proof. Show roles, sizes and outcomes, or show nothing.

---

## Patterns across the best

1. **One idea per section.** A short headline, one or two sentences, one visual. Density comes from stacking many of these, not from crowding any one.
2. **Headlines make a claim in plain words**, usually under ten words, often a full sentence with a period.
3. **Numbers carry units and a source or date.** "$43B+ ... 9.30.25" beats "billions in value."
4. **Odd, specific numbers beat round ones.** 2.6B, 83%, 9.8x read as measured.
5. **The product, or the work, is the imagery.** Mockups of real screens with realistic data replace photography.
6. **Two or three type families, with a clear job each:** a sans for UI and body, a serif for emotional headlines, a mono for data and labels.
7. **Color is restrained.** Mostly neutral with one accent used for actions and a few highlights *(inferred from palette references; I did not measure colors)*.
8. **A tiny, repeated call to action.** One primary action, one quiet secondary, the same wording every time.
9. **Constraints signal quality.** Limits on mandates, rules about conflicts, and stated response times make a small firm look selective.
10. **A numbered process** answers "what happens after I click?" in three or four steps.
11. **Named people and named outcomes.** Name, title, company, or a stated result beats an anonymous testimonial.
12. **Dated, active content.** Dates on stats and posts show the firm is live and the figures are maintained.

## Traps to avoid

- Stock photos, skylines, handshakes, glass towers, "candid" team shots.
- Icon-grid feature walls: six identical icon-plus-two-line cards.
- Unquantified superlatives: "world-class," "top ranked," "unparalleled."
- Gradients, glows and abstract shapes used only for decoration.
- Logo walls with no deal detail, or repeated logos that make the list look small.
- Placeholder text, template leftovers, stale copyright years.
- Three or more display typefaces.
- Auto-advancing carousels.
- A hero tagline that could apply to any firm.
- Hidden or icon-only contact path.
- Invented testimonials, case studies or numbers. Use real ones or leave the slot out.

---

## Implications for an M&A seller-origination firm

**Proof with real numbers**
- Use only figures Slate can defend. Show each with a unit, a period and an as-of date, for example cost per qualified conversation, qualified-to-booked rate, or time from ad click to calendar booking. Where there is no data yet, show the method instead of a made-up result.
- Place the number beside what it measures, in large type, with one line of small text under it saying how it is counted.
- Name a screening rule in the number's caption (for example, the revenue band the owner was screened against) so the number reads as a definition, not a claim.

**Code-drawn UI as proof**
- **Mock sector ad:** a drawn Meta-style ad under the client's own brand and a sector-specific line, with the "Learn more" button.
- **Screening questions:** a drawn form showing revenue, ownership and business-type questions, with one answer selected and a pass or hold state. This explains the filter better than prose.
- **Calendar booking:** a drawn week view with a qualified owner's slot landing on the advisor's calendar, with a status chip such as "Qualified, booked."
- Use fictional but plausible data and label it "Illustrative." Do not imply a real client or owner.
- Draw these in HTML and CSS or inline SVG so they stay sharp, small and accessible.

**Type and spacing defaults to start from** *(starting points, not measurements from the sites)*
- Pairing: a serif for the hero and key statements, a neutral sans for body and UI, a mono for numbers, dates and labels.
- Hero around 56 to 72px on desktop with tight line-height (about 1.05 to 1.15). Body 17 to 18px at line-height 1.5 to 1.6. Hero should be at least three or four times body size.
- Line length 60 to 75 characters for body, shorter for headlines.
- Spacing on an 8px base. Section padding roughly 96 to 160px vertical on desktop. Keep one alignment edge down the page.
- Color: near-white or deep ink background, one text color, one muted gray, one accent for buttons and key figures. Nothing else.
- Motion: fade and short translate on scroll-in (200 to 400ms), number count-ups at most once, and a respect for `prefers-reduced-motion`. No carousels or parallax.
- Nav: five items or fewer, one clear primary CTA, such as "Book a call," always visible.
- Sort visitors by situation, as Windsor Drake does, if there are two audiences (advisors who want to hire Slate versus anyone else).

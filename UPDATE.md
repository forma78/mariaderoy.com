# UPDATE.md — mariaderoy.com

Handoff notes for whoever maintains the site (you or your Claude). Read this before editing `index.html`.
Last update: 20 December 2026.

---

## 0. Before you start: always work on the live version

The live site has parts that older copies don't have. If an update starts from an old copy, those parts get lost and have to be put back by hand. (This happened again with the 19 December update; see 20 December below.)

1. **Start from the current site files.** Ask Theo for the latest folder (or take the files that were last published). Never continue from an older download.
2. **Keep these parts as they are**, even if they look unused in a local preview:
   - the form sending code (`WEB3FORMS_KEY`, `FORM_ENDPOINT`, `function send(`) and the hidden `class="hp"` fields in both forms. Without them the forms only open the visitor's email app;
   - the button in `#book`: `id="payBtn"`, `id="payNote"`, and `STRIPE_LINK` / `BOOKING_URL` in the script;
   - the Thank you page `<main id="page-thanks">` and `'thanks'` in `var PAGES=` (Stripe sends buyers to `/?paid=1`, which opens it).
3. **Price and booking:** the site says **$990**. Every "Book your audit" button (home, menu, audit page, essays, project cards) goes straight to the Contact form, with the topic "Business audit" selected (`href="#contact" data-topic="Business audit"`, or `../../#contact` on essay pages). `STRIPE_LINK` is empty: the old Stripe link charges $550. If a $990 link is added, only the button in `#book` (`id="payBtn"`) switches to it.
4. **Hosting is Vercel, not Netlify.** Theo publishes the site (GitHub → Vercel). The Netlify notes below don't apply; on Vercel `robots.txt`, `sitemap.xml`, `llms.txt` and `/thoughts/<slug>/` work as plain files with no extra config.
5. **Hand over** the whole folder and say in one line what changed (or add an entry to section 1 below).

---

## 1. What changed in this version

### 20 December 2026 (2): booking buttons, favicon

- **Every "Book your audit" button now opens the Contact form directly**, with "Business audit" selected. Before, they went to the audit page, then to the price box, then to the form. This covers home, the menu, the audit page, the Work with me page, the Thoughts page, the project cards and all 8 essays.
- **Favicon:** the MD monogram was already live, but browsers kept showing the old gold "M" from their cache. The icon links now end in `?v=20261220`, so browsers fetch the new icon. If the icon changes again, change that number in every icon link (`index.html`, `thoughts/*/index.html`, `404.html`).
- New `favicon.ico` (16, 32, 48 px) in the site root, for Google and browsers that ask for it by default. `404.html` now has the same icon links as the other pages.

### 20 December 2026: merged into the live site

- The 19 December folder was made from a copy without the live site's forms and payment parts. They are put back: form sending, the `#book` button and the Thank you page (section 0, point 2).
- On the Thank you page, "Brand Audit" now reads "Business audit".
- `STRIPE_LINK` is empty for now (section 0, point 3).
- Removed from the server: `img/aeste-*.jpg` and the HOLIC guideline slides (`holic-01`, `-colour`, `-logo`, `-marks`, `-pattern`, `-type`). Nothing uses them any more.

### 19 December 2026 (5): menu with 6 items

- **Main menu:** Start here · Work with me · Business audit · About me · Thoughts · Contact.
  - "Select works" is removed. Works are already shown on the home page and on Work with me.
  - "Work with me" moved up to second place.
- **Footer menu** keeps Select works: Start here · Work with me · Business audit · About me · Select works · Thoughts · Speaking · Contact.
- **Changed on all pages:** `index.html` and the 8 `thoughts/*/index.html`. Upload `index.html` and the whole `thoughts/` folder.

### 19 December 2026 (4): Select works moved down on Work with me

- **Work with me, new order:**
  1. Hero.
  2. Offer (Launch / Scale).
  3. What's inside (How I work + strategy screens).
  4. **Select works**, moved here.
  5. Testimonial.
  6. Recommendation.
- Select works now fills the gap between the strategy screens and Kimberly's testimonial.
- **Files changed:** `index.html` only.

### 19 December 2026 (3): Work with me in two offers, "How I work", card heights

**Work with me**
- **Hero:** the heading is "Work *with me*" again. Subtitle: "I help founders launch and scale brands."
- **Order:** hero → Select works → offer → What's inside → testimonial → recommendation.
- **The offer is now 2 cards instead of 3** (`.svc-grid.svc2`):
  - **01 · Launch:** "A brand people choose from day one". Two groups:
    - Strategy: research, personas, positioning and offer, pricing and break-even.
    - Launch: brand identity and website, launch plan and channels.
  - **02 · Scale:** "Steady sales, month after month". Two groups:
    - Promotion: content plan, social and influencers, paid campaigns, partnerships.
    - Sales · a remote sales team: scripts, lead handling, CRM and pipeline, sales calls, monthly targets and reporting.
- **The strategy screens section (`#guide`)** now has the kicker "What's inside" and the heading "How I *work*". The text reads: "As a partner, not just a contractor. Every project is structured and systematic: we research first, build the strategy, and then implement it together." Below it:
  - three steps: 01 Research, 02 Strategy, 03 Implementation;
  - a note about the real project;
  - the two strategy reels.

**Essay cards: equal image heights**
- Images in essay cards are now positioned absolutely inside the 4:5 frame (`.case figure img{position:absolute;inset:0}`). In Safari on iPhone the image could push the frame to its own height, so the cards had different heights.
- This applies to the home carousel and the Thoughts page.
- **Files changed:** `index.html` only.

### 19 December 2026 (2): Work with me order, even carousel cards

- **Work with me, new order:**
  1. Hero: kicker "Launch · Scale", heading "I help launch and *scale* brands".
  2. Select works.
  3. Services, with a new "Services" kicker and the id `#wwm-services`.
  4. Strategy screens.
  5. Testimonial.
  6. Recommendation.
- **Home carousel ("04 · Thoughts"):** cards now appear with a fade only. The 14px rise is gone, so neighbouring cards no longer look different in height or position while they animate in.
- **Files changed:** `index.html` only.

### 19 December 2026: shorter About me

- **Home page, "02 · About me":** the section is shorter.
  - Removed: the large line "The consumer has changed. Most offers haven't.", the "Today's consumer…" paragraph, "That is what I help founders rebuild." and the expertise list (Positioning / Offer and pricing / Trust / Customer research).
  - The text now ends on "…It's that simple."
  - Next come the countries (now with a hairline above them) and the sector chips.
- **Files changed:** `index.html` only.

### 16 December 2026: new About me text

- **Home page, "02 · About me":** the two paragraphs under the stats are replaced by Maria's new text:
  - Hi, I'm Maria.
  - 10 years and 110+ brands in 11 countries.
  - The intersection of marketing, sales and consumer psychology.
  - "It has to be trusted".
  - A large line: "The consumer has changed. Most offers haven't." ("Most offers haven't." in gold). It uses the new `.about-big` style.
  - The new-consumer paragraph.
  - "That is what I help founders rebuild."
- The heading, stats, expertise list, countries and sectors are unchanged.
- **`llms.txt`:** the summary now includes the intersection line and the "consumer has changed" idea.
- **Files changed:** `index.html` and `llms.txt`.

### 15 December 2026 (6): soft appear effect on home essay cards

- In "04 · Thoughts" on the home page, each card fades in and rises 14px as it comes into view, whether you scroll down the page or swipe the carousel. Cards that appear together are staggered by 90 ms. This is a light effect, with no rotation or scaling.
- When returning from an essay (`/#cases`), the cards are shown at once, without the animation.
- With "reduce motion" turned on in the phone's settings, there is no animation.
- **Files changed:** `index.html` only.

### 15 December 2026 (5): no flicker when going back from an essay

- **The problem:** going back from an essay reloaded the home page. It scrolled smoothly from the top through every section ("03 · Select works" flashed by), and the "How to get chosen" heading faded in again.
- **Now "← Back"** goes straight to where the essay was opened from:
  - `/#cases` (home carousel). The page lands there instantly, with no fade, and the carousel shows the same card that was clicked.
  - `/#thoughts` (Thoughts page).
- **The same applies to any link to a home section** (e.g. `/#about`): the page lands on it instantly, without scrolling through the page.
- **Files changed:** `index.html` and the 8 `thoughts/*/index.html`.

### 15 December 2026 (4): "Back" on essay pages

- On essay pages, the "← All thoughts" link at the top is now "← Back". It returns to the page and scroll position the reader came from, for example the home carousel.
- If the essay was opened directly (from LinkedIn, search, etc.), "← Back" goes to the home page, section "04 · Thoughts" (`/#cases`).
- **Files changed:** the 8 `thoughts/*/index.html`. Upload the whole `thoughts/` folder.

### 15 December 2026 (3): flat essay carousel, faster essay opening

- **Home page, "04 · Thoughts":**
  - The cards no longer rotate in 3D or shrink at the sides. They now slide flat left and right with snap, like the other card rows.
  - On desktop you can drag them with the mouse. A drag doesn't open a card; a click does.
- **Faster opening:**
  - As soon as a finger or the cursor is on a card, the essay page starts loading in the background (`<link rel="prefetch">`). The first essay is prefetched 1.5 s after the home page loads.
  - On essay pages the cover image is preloaded with high priority.
- **Files changed:** `index.html` and all 8 `thoughts/*/index.html`. Upload `index.html` and the whole `thoughts/` folder.

### 15 December 2026 (2): essay pages, clickable cards, MD favicon

**Essays now have their own URLs**
- Each of the 8 essays is a separate static page at `thoughts/<slug>/index.html`:
  - /thoughts/get-found-get-chosen/
  - /thoughts/revenue-per-employee/
  - /thoughts/gen-z-vs-millennial-brands/
  - /thoughts/anthropic-ipo-trust/
  - /thoughts/the-50-50-rule/
  - /thoughts/fibre-is-the-new-protein/
  - /thoughts/moncler-vs-uniqlo/
  - /thoughts/pretty-gets-noticed-trusted-gets-bought/
- Each page has its own title, description, canonical, Open Graph image (the essay cover), and Article + Breadcrumb JSON-LD.
- **Upload the whole `thoughts/` folder.** Netlify serves `/thoughts/<slug>/` from the folder's `index.html` with no extra config. If there is a SPA catch-all redirect, make sure it does not catch `/thoughts/*`.
- The embedded essays were removed from `index.html`, which went from 166 KB to 117 KB.
- Old links like `mariaderoy.com/#case-03` still work: they redirect to the new page.
- `sitemap.xml` lists all 8 essay URLs. In `llms.txt`, all essay links now point to the site.
- **To add essay 09:** add it to `index.html` as `<main id="page-case-09" class="page article" hidden>…</main>`, add `'09': '<slug>'` to `SLUGS` in `build_essays.py` and run `python3 build_essays.py` (the script is in the chat, not in the zip). Or ask Claude.

**Essay cards**
- The whole card (image, title, text) now opens the essay, not just the small "Read" link. This applies on the home page carousel and on the Thoughts page.

**Favicon**
- A new Swiss-style MD monogram: the right stem of the M is the stem of the D, and the M has vertical stems. Cream letters on a black square.
- New files in the site root: `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`. They replace the inline SVG favicon.

### 15 December 2026: anonymised slides, link preview, SEO and GEO

**Important:** `index.html` now carries the full `<head>` (title, description, canonical, Open Graph, Twitter, JSON-LD, favicon). Upload it as is. There is no need to add meta tags by hand any more.

**Strategy slides (Work with me and Business audit)**
- All 16 slides were re-rendered from the source PDFs with the client's identity removed:
  - the brand name is replaced with "Client";
  - the founder's name and the Instagram handles of the persona prototypes are removed;
  - the persona's logo is replaced with a grey placeholder;
  - the supplier name and the phone number in the footer are removed.
- The files were renamed `img/aeste-*.jpg` → `img/strategy-*.jpg`. **Delete the old `img/aeste-*.jpg` from the server.**
- The window labels now read `Client_brand_strategy.pdf` and `Client_strategy_2027.pdf`.

**Link preview**
- `img/og.jpg` (2400×1260) has been replaced. Same layout as before, with a new caption:
  - 01 · I help businesses get chosen
  - 02 · Sales = Attention × Trust
- After deploying, refresh the cache:
  - LinkedIn Post Inspector: linkedin.com/post-inspector
  - Facebook Sharing Debugger: developers.facebook.com/tools/debug

**SEO**
- **Title:** "Maria DeRoy — Brand strategist. I help businesses get chosen".
- **Description:** rewritten for the new positioning.
- **Canonical:** `https://mariaderoy.com/`.
- **Robots:** `max-image-preview:large`.
- **Open Graph and Twitter:** full set, including `twitter:image`.
- **Favicon:** an "MD" monogram as inline SVG.
- **`sitemap.xml`:** new file in the site root.

**GEO (AI search)**
- **JSON-LD in the head:**
  - Person (Maria, Brussels, sameAs Instagram / LinkedIn / Substack);
  - ProfessionalService with 4 offers (Business audit $990, Brand launch, Promotion, Remote sales team);
  - WebSite;
  - FAQPage (the 5 audit questions).
- **`robots.txt`:** allows all crawlers, including GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, PerplexityBot and Google-Extended. It also points to the sitemap.
- **`llms.txt`:** a plain-text summary of who Maria is, her services and the 8 essays with links, for AI assistants.

**Netlify check:** after deploying, these should open as files and not redirect to the home page:
- https://mariaderoy.com/robots.txt
- https://mariaderoy.com/sitemap.xml
- https://mariaderoy.com/llms.txt

If a SPA redirect (`/* /index.html 200`) catches them, add explicit rules for these three files above it.

### 14 December 2026 (2): Work with me services
- **Three service cards** (`.svc-grid.svc3`, three columns on desktop) replace "Brand launch / Rebranding":
  1. **Brand launch:** "A brand people choose from day one". Research, audiences, positioning and offer, pricing and break-even, launch plan.
  2. **Promotion:** "Getting found by the right people". Communication strategy, social media and influencers, paid campaigns, partnerships, monthly targets.
  3. **Remote sales team:** "A sales team without hiring one". Scripts, lead handling, CRM and pipeline, sales calls, weekly conversion reports.
- **Hero subtitle:** "From launch to steady sales: I build the brand, bring in the customers and help you turn them into buyers."
- **Recommendation line** at the bottom of the page now reads "…before you invest in a launch, promotion or sales."
- **Page order is unchanged:** services → Select works → strategy screens → testimonial → recommendation.

### 14 December 2026
- **"Expertise" is renamed "About me"** in the menu, the footer and the home kicker "02 · About me". The section id `#about` is unchanged.
- **Menu:** Start here · Business audit · About me · Work with me · Select works · Thoughts · Contact.

### 13 December 2026 (late, 3): business slides instead of guidelines
- **New images:** `img/aeste-biz-*.jpg`, 8 slides from the AESTE 2027 strategy deck: summary, persona, positioning, price audit, market by origin, geography, break-even and key steps. They are 16:9 and use the `.rec.r169` reel.
- **Audit page, "What you receive" (`#inside`):** now shows this business reel (file label `AESTE_strategy_2027.pdf`). The note reads "44 slides · audiences, competitors, prices, geography, break-even and launch plan".
- **Work with me, `#guide`:** the heading is now "Brand and business strategy".
  - Reel 01 is still the brand side (archetype, voice, visual code).
  - Reel 02 is now the business side and replaces the HOLIC guidelines reel. The guidelines are no longer shown on the site.
  - HOLIC images are still used in the HOLIC project card in Select works.

### 13 December 2026 (late, 2): audit paths
- **"Two paths, one audit"** on the audit page now shows "Starting a business" and "Growing a business". They replace "Business" and "Personal brand".
- **The FAQ answer to "Who is the audit for?"** is updated to match: founders and small business owners, whether starting or growing.

### 13 December 2026 (late): Business audit, case 08 from Substack
- **The audit is renamed "Business audit"** everywhere (it was "Get Chosen audit"). Labels and the page title use "Business audit"; running text uses "business audit".
- **Price.** The big price in the offer box shows `<s class="was">$1,590</s> $990`, with `.price .was` styled at the end of `<style>`. Every other CTA says $990.
- **Case 08** now uses Maria’s Substack text and images.
  - Cover: `img/case08.jpg`, the "so, which one?" newspaper photo. It replaces the dark typographic graphic, which was almost invisible on the dark Thoughts page.
  - Body images: `img/sub/c08-02…06.jpg`. The Substack header (c08-01) is skipped because the cover already shows the photo.

### 13 December 2026 (evening): cases 07–08, Get Chosen audit, consistency pass
- **New essays, two pages:**
  - `#case-07` "$47M per head". Text is from Maria's Substack Google Doc. The cover is `img/case07.jpg`; the body images are `img/sub/c07-01…04.jpg`.
  - `#case-08` "Get found. Get chosen.". Written from the Case 08 backup outline, since no Substack article exists yet. The cover is `img/case08.jpg`, a typographic graphic.
  - Both are added to the home carousel and the Thoughts page, the counter now reads 01 — 08, and the router array includes '07' and '08'.
  - Prev/next order: 08 → 07 → 06.
- **Brand audit is renamed "Get Chosen audit"** everywhere: menu, footer, audit page title, offer box, CTAs, the contact form topic and the Work with me recommendation line. The audit hero kicker is now "Sales · Trust · Positioning", and the lead text is sales-focused.
- **Price is now $590** in all three places (search `$590`).
- **Consistency fixes:**
  - The "Hi, I’m Maria" block under every essay now reads "a brand strategist with 10 years in marketing and sales. I help businesses get chosen…".
  - Card links read "Read →".
  - The newsletter line is "Real cases on how brands get chosen".
  - The audit tools cloud (`var W`) now lists positioning, offer and pricing, trust signals, customer journey and messaging.
  - The offer list has "Offer, pricing and messaging feedback" and "Trust signals across the customer journey".
  - The contact intro mentions the Get Chosen audit, a project or a talk.
  - Bug fix: a missing `</div>` after the about block on new essay pages caused horizontal overflow on mobile.
- **Menu:** Start here · Get Chosen audit · Expertise · Work with me · Select works · Thoughts · Contact.

### 13 December 2026
- **Teaching is renamed Speaking.**
  - Page id `page-speaking`, route `#speaking`. The old `#teaching` route still opens the same page.
  - New hero: "Talks, workshops & guest lectures".
  - Three cards: Talks & keynotes (new) / Guest lecturer / Team workshops.
  - Topics are now sales-focused.
  - The footer, the contact form topic ("Speaking") and the home line "I also give talks, workshops and guest lectures" are updated to match.
- **"How I help" is renamed "Start here"** in the menu, footer, hero button and the home kicker "01 · Start here". To avoid a duplicate, the closing section kicker is now "06 · Next step".
- **"Essays" is renamed "Thoughts" everywhere.** That covers the menu, the footer, "04 · Thoughts" on home, the Thoughts page, "All thoughts →" and "← All thoughts".
- **Menu:** Start here · Brand audit · Expertise · Work with me · Select works · Thoughts · Contact.

### 12 December 2026 (final menu)
- **Menu and footer:** How I help (`#how`) · Brand audit · Expertise (`#about`) · Work with me · Select works (`#works`) · Essays (`#thoughts`) · Contact.
- **Home section kickers:** "01 · How I help", "02 · Expertise", "03 · Select works", "04 · Essays". The hero ghost button now reads "How I help".
- **"Blog" is renamed "Essays" everywhere.** That covers the home section, the essays page, "All essays →" and "← All essays".
- This replaces the menu labels from the previous entry (The method / About me / Projects / Blog).

### 12 December 2026 (final, menu + Work with me order)
- **Menu:** The method (`#how`) · Brand audit · About me (`#about`) · Work with me · Projects (`#works`) · Blog · Contact.
  - These labels are also used in the footer and in the home section kickers: "01 · The method", "02 · About me", "03 · Projects".
  - The hero ghost button now reads "The method".
- **Work with me page, new order:**
  1. Hero.
  2. The two service cards, followed by the "Every project is scoped…" note and the "Start a project" button.
  3. Select works (`#works-wwm`).
  4. Screens / reels (`#guide`).
  5. Kimberly's testimonial, now in its own section `#wwm-kind`.
  6. The "start with a brand audit" recommendation.

### 12 December 2026 (final): Russian version removed
- `ru/index.html` is removed. The site is English only.
- These are also gone from `index.html`: the EN/RU switch in the header, the English/Русский switch in the footer, the `hreflang` links in `<head>` and the language-switch script.
- If `/ru/` was already deployed on Netlify, delete it there too. You can also add a redirect `/ru/* / 301` in `_redirects`.
- The older notes below about the Russian version are kept for history only.

### 12 December 2026 (night, later)
- **AI, TELL ME! is removed from the site completely.** That means the partner line under "How it works" and the mention in the Expertise bio.
- **"How I help" is renamed "How it works"** in the hero button, the section kicker (`#how`), the menu and the footer. RU: «Как это работает».
- **The menu again includes "Work with me"** (`#work-with-me`). RU: «Работать со мной».
  Menu order: How it works · Brand audit · Expertise · Work with me · Works · Blog · Contact.

### 12 December 2026 (night): focus on "Get chosen" only

"Get found" (AI visibility) belongs to AI, TELL ME!, the agency where Maria is a partner. It is not Maria's own service. Her own service is sales: helping businesses get chosen. The home page now reflects this.

**Home**
- **Hello:**
  - EN: "Hello, you’ve landed on Maria’s website. I help businesses get chosen. I turn interest into sales by building trust around your product." Buttons: Book your audit, How I help.
  - RU: «Друзья, всем привет! На связи Мария. Я помогаю бизнесу продавать: чтобы выбирали именно вас.»
- **01 How I help** (`#how`):
  - The equation "Sales = Attention × Trust", with Trust highlighted, plus the line "Trust is the part I work on".
  - Two static boxes, `.fix-grid`: "Sounds familiar?" (symptoms) and "What I fix" (positioning, offer and pricing, trust, customer research).
  - The CTA "Book your brand audit · $990".
  - One line pointing to AI, TELL ME! for "need to be found first?".
- **The swipe cards** (`.duo`, `#get-found`, `#get-chosen`) are removed. Their CSS and the JS block (it exits early when `#duo` is absent) are still in the file and harmless.
- **02 Expertise:**
  - Headline "10 years of helping brands get chosen".
  - The bio is sales-focused, with AI, TELL ME! mentioned once as a partnership.
  - The AI visibility row is gone from the expertise list.
- **04 Blog:** "How to get chosen", described as notes on sales. The blog page has the same title.
- **06 Start here:** a single CTA, "Want to get chosen more often?", leading to the brand audit, plus "Write to me".
- **Menu:** How I help · Brand audit · Expertise · Works · Blog · Contact (changed later, see above).
- **Contact:** "AI visibility" is removed from the form topics and from the intro line.

**Russian version.** `ru/index.html` is built from the same structure. New strings are translated in Maria’s tone, not literally.

### 12 December 2026 (late): home rebuilt around "Get found / Get chosen"

**New home structure** (same in EN and RU):

| # | Section | id | Contents |
|---|---|---|---|
| | Hello | `.hello` | Eyebrow "Hello, you’ve landed on Maria’s website." (RU: «Друзья, всем привет! На связи Мария.»), H1 "I help businesses grow by getting found and getting chosen.", one-line subtitle, buttons to the two cards. |
| 01 | How I help | `#how` | The equation "Sales = Attention × Trust", then two swipeable cards: `#get-found` (AI visibility monitoring, CTA to `#contact` with the topic preselected) and `#get-chosen` (brand audit $990, CTA to `#audit`). |
| 02 | Expertise | `#about` | Photo, "10 years in marketing and sales", stats, short bio, expertise list (`.xp-list`), countries, sectors. This replaces the old About, Expertise, How I think and Experience sections. |
| 03 | Select works | `#works` | Unchanged. |
| 04 | Blog | `#cases` | Was "Thoughts". |
| 05 | Kind words | `#kind-words` | Unchanged. |
| 06 | Start here | `#ways` | Two big links: AI visibility monitoring and Brand audit. |
| | Subscribe | `#subscribe` | Unchanged. |

**How the cards work**
- The swipe cards are `.duo` / `.duo-card`, with arrows and dots under them. The script is near the end of the file: search for `duo cards`.
- Mouse drag works on desktop, and touch swipe uses native scroll-snap.
- Any link with `data-topic="AI visibility"` preselects that topic in the contact form.

**Menu**
- Menu: Get found · Get chosen · Brand audit · Expertise · Works · Blog · Contact.
- Footer: also links to Work with me and Teaching.
- "Thoughts" is renamed "Blog" everywhere. The `#thoughts` id is kept, so old links still work.

**Russian version**
- `ru/index.html` has been rewritten in Maria’s own tone, so it is no longer a literal translation.
- The card names in Russian are «Вас находят» and «Вас выбирают».

**Open**
- Maria will send her education line (master’s degree) for the Expertise block.
- She will also send captions for the project cards.
- The Work with me page is still the old "launch / rebranding" version.

### 12 December 2026 (evening): Russian version at /ru/

- **New file:** `ru/index.html`, the full Russian version of the site. It includes all pages and all six essays.
  - The structure, ids and hash routes are the same as the English site.
  - Image paths point one level up (`../img/...`).
  - Left in English on purpose: source titles in the essays (they are article titles), the project names, and the text inside the essay images, which are pictures.
- **Language switch:**
  - "EN · RU" sits in the header, next to the Menu button. "English · Русский" sits in the footer.
  - The current section is kept when switching languages, so `/#case-03` opens `/ru/index.html#case-03`. A small script at the end of each file does this.
  - The links are written as `ru/index.html` and `../index.html` so they also work in the artifact preview. On Netlify you can change them to `/ru/` and `/` if you prefer.
- **hreflang:** `<link rel="alternate" hreflang="en|ru">` tags were added to `<head>`. They point to https://mariaderoy.com/ and https://mariaderoy.com/ru/.
- **Contact form topics** (both languages) are now Brand audit / AI visibility / Teaching / Something else. "Brand launch" and "Rebranding" are gone, to match the new positioning.

**Important:** the two files are independent copies. Any change to content or design must be made in **both** `index.html` and `ru/index.html`.
- `ru/index.html` was serialised by an HTML parser, so attribute order differs from the English file. Search by text or id, not by exact attribute strings.
- RU-only CSS overrides (larger hero width, smaller headline sizes for longer Russian words) are at the end of `<style>` in `ru/index.html`.

### 12 December 2026: new positioning, "Be chosen. Be found."

- **Positioning.** The site now speaks to founders, with two practices:
  - **Be chosen:** positioning, offer, trust and sales, grounded in consumer behaviour.
  - **Be found:** AI visibility (AEO/GEO), as a partner at AI, TELL ME! (aipleasetellme.com).
  - Brand launch and identity are no longer offered as a service. DeRoy Group appears only as experience in About.
- **Hello section:** eyebrow line "Brand strategy for founders · 110+ brands · 11 countries", H1 "Be chosen. Be found.", a short intro and the CTAs "Book your audit" and "How I can help".
- **02 What I do** (`#expertise`) now holds two practice cards, `#chosen` and `#found`, each with an entry product. The four expertise cards are gone, and Teaching is a single line under the two cards.
- **08 Work together:** the cards are now Brand audit, AI visibility diagnostic and Workshops.
- **Menu and footer:** About · Be chosen · Be found · Brand audit · Work with me · Thoughts · Teaching · Contact.
- **Brand audit price:** now **$990**, in three places (the Be chosen card, the audit page button and the big price in `#book`).
- **About:** the text is rewritten to match. It now reads "worked with 110+ brands" (not "launched") and includes the partner link to AI, TELL ME!

### 1 December 2026

**Structure**
- The home page is now about Maria (personal brand), not about the audit. Sections are numbered 01–08.
- The Brand Audit moved to its own page: `/#audit` (menu item "Brand audit").
- All six essays are embedded as pages, so they can be read on the site: `/#case-01` … `/#case-06`.

**Content**
- New home sections:
  - **02 Expertise** has four cards. 01 Brand strategy & positioning, 02 Consumer behaviour & research, 03 Launch & growth, 04 Teaching.
  - **03 How I think**: Observe → Explain → Hypothesise → Act.
- **Brand audit price** was $590 at that point (now $990, see above).
- **Essays 01–06** use Maria's final Substack texts, exported from her Google Docs, with all their images (35 files in `img/sub/`). Things left out of the essays:
  - the "Hi, I'm Maria" card, because the site already shows an about block under every essay;
  - the P.S. lines and "subscribe" lines, which are Substack-only.
- **Essay sources:** academic references now have DOI links.
- **Contact page:** email `mmafiarty@gmail.com`, plus Instagram @mariaderoy_ and LinkedIn in/mariaderoy.

**Design**
- Section spacing is tighter: 72px on desktop and 48px on mobile, down from 96px.
- The `.pnote` line on Work with me is now left-aligned.

---

## 2. Files

```
index.html      the entire site: HTML + CSS + JS in one file, no build step
img/            site images
img/sub/        essay images: cNN-KK.jpg (NN = case number, KK = order in the essay)
README.md       publishing on Netlify, where to change common things
UPDATE.md       this file
```

No framework, no dependencies. Fonts are Inter and Space Mono from Google Fonts.

---

## 3. How the page works

**Routing**
- Hash-based. Every "page" is a `<main class="page" hidden>` inside `index.html`.
- The router is near the end of the file. Search for `var PAGES=`:
  ```js
  var PAGES={'thoughts':'page-thoughts','work-with-me':'page-work-with-me','teaching':'page-teaching','contact':'page-contact','audit':'page-audit'};
  ['01','02','03','04','05','06'].forEach(function(n){PAGES['case-'+n]='page-case-'+n});
  ```
- A hash that is the id of an element inside a page (for example `#book` or `#faq`) opens that page and scrolls to the element.
- Anything else shows the home page, `<main id="top">`.
- **When you add an essay, add its number to that array.**

**CSS**
- The CSS is layered. The original stylesheet comes first. Then comes a "Swiss" override block starting around `:root{--bg:#ffffff…`, which sets Inter/Space Mono, no italics, left alignment and neutral colours. Small fixes are appended at the end of `<style>`.
- Later rules win, and many overrides use `!important`. Add new CSS at the **end** of `<style>`.
- The gold accent is `--red` (it was red before, hence the name): `#A86F23` in light mode, `#E2B466` in dark mode.
- Dark mode is `:root[data-theme="dark"]`, toggled by the moon button.

**Animations and behaviour**
- Elements with `.reveal` fade in on scroll (IntersectionObserver adds `.in`).
- `.rec` blocks are the auto-scrolling "screen recording" reels (AESTE and HOLIC). Clicking a reel pauses it.
- Project tiles (Select works) are built from the JS array `var P=[...]`. One shared modal, `#pm`, sits at body level and opens for both mosaics (home and Work with me).

**Config variables** (near the end of the file)
- `CONTACT_EMAIL='mmafiarty@gmail.com'`, shown on the Contact page.
- `WEB3FORMS_KEY`: access key from web3forms.com. The contact form and Subscribe email Maria directly through it.
- `FORM_ENDPOINT`: FormSubmit fallback, used only if there is no Web3Forms key. It is slow, so after 6 seconds the visitor sees "sent".
- `SUBSCRIBE_URL='https://mariaderoy.substack.com'`, offered only if sending fails.
- `STRIPE_LINK`: the Stripe Payment Link behind "Book your audit" in `#book`. Empty means the button opens the Contact form. `BOOKING_URL`: the Calendly link on the Thank you page.

---

## 4. Page map

**Home (`<main id="top">`)**, in order:

| Section | id |
|---|---|
| Cover | `.cover` |
| Hello | `.hello` |
| 01 About | `#about` |
| 01 How I help | `#how` (equation, `.fix-grid`, audit CTA) |
| 03 How I think | `#method` |
| 04 Experience | `#map` |
| 05 Select works | `#works` |
| 06 Thoughts (carousel) | `#cases` |
| 07 Kind words | `#kind-words` |
| 08 Work together | `#ways` |
| Subscribe | `#subscribe` |

**Other pages**

| Page | id | Contents |
|---|---|---|
| Brand audit | `#page-audit` | `#brand-audit`, `#for-you`, `#meaning`, `#inside`, `#book`, `#faq` |
| Thoughts | `#page-thoughts` | all essays as cards |
| Essays | `#page-case-01` … `#page-case-06` | one page per essay |
| Work with me | `#page-work-with-me` | services, testimonial, `#guide` (reels), `#works-wwm`, link to the audit |
| Teaching | `#page-teaching` | |
| Contact | `#page-contact` | |
| Thank you | `#page-thanks` | after Stripe payment (`/?paid=1`): Calendly button |

---

## 5. How to add a new essay (Case No. 07)

1. **Images.** Put the cover in `img/` (e.g. `img/case07.jpg`). Put the essay images in `img/sub/` as `c07-01.jpg`, `c07-02.jpg` and so on.
   - Essay images are 1456×816 Substack slides. Save them as JPG (quality ~84).
   - Skip the "Hi, I'm Maria" slide.

2. **Article page.** Copy the whole `<main id="page-case-06" …>…</main>` block, paste it **above** it, and change:
   - `id="page-case-07"`
   - in `.meta`, the case number and tag
   - `<h1>`, `.art-sub` and the `.art-by` mechanism line
   - `.art-cover` image
   - the `.art-body` content (format below)
   - the sources list `<details class="art-src">`
   - the "Read on Substack" link, pointing to the post URL
   - `.art-nav`: 07 links to `#case-06` on the right. Also update case 06's nav so its left side links back to `#case-07`.

   Format for the `.art-body` content:
   ```html
   <figure class="art-fig slide"><img src="img/sub/c07-01.jpg" alt="Case No. 07, image 1" loading="lazy"></figure>
   <h2>Section heading</h2>
   <p>Paragraph…</p>
   <blockquote class="art-q">Closing line.</blockquote>
   ```

3. **Router.** Add `'07'` to the array in `PAGES` (section 3).

4. **Cards.** Add a `.case` card at the top of **both** lists:
   - the home carousel, `#cases .gallery`
   - the Thoughts page, `#page-thoughts .lib-grid`

   Copy an existing card. Change the image, `.cm` labels, `<h3>`, the one-line `<p>`, `<p class="mech">Mechanism: …</p>` and `href="#case-07"`.

5. **Counter.** Update the "01 — 06" counter in the `#cases` `.meta` line.

Maria's source texts are Google Docs on her Drive, named like "Case 06: … (Substack)". They are also saved as Markdown in her Claude Project as "Case 0N - … - site essay.md".

---

## 6. Common edits

| What | Where |
|---|---|
| Audit price | search `$990` (4 places, plus the struck-through `$1,590`) |
| Contact email | `CONTACT_EMAIL=` |
| Substack link | `SUBSCRIBE_URL=` |
| Social links | search `instagram.com/mariaderoy_` and `linkedin.com/in/mariaderoy` (contact page + footer) |
| Projects / tiles | `var P=[` (name, tags, text, images, `site`, `insta`) |
| Practice cards | `#expertise .prac-grid` (`#chosen`, `#found`) |
| Menu | `#menu .menu-links` |
| Footer nav | `footer .fnav` |

---

## 7. Open items

- [ ] **"Read on Substack" for case 06.** It points to the Substack homepage. Replace it with the post URL once published.
- [ ] **UCLA Anderson Review source** (case 06) has no link yet.
- [ ] **Case 02 sources** (Uniqlo, Breuninger) link to the shops' homepages. Replace them with product URLs if available.
- [ ] **Project tiles:** add `site` / `insta` links in `var P=[`.
- [ ] **Permissions to show client work:** AESTE strategy excerpts, HOLIC guidelines, Kimberly's (StoryHeart) testimonial.
- [x] **Forms:** the contact form and Subscribe email Maria through Web3Forms (since 1 Dec 2026).
- [ ] **Stripe link for $990:** create it and put it in `STRIPE_LINK`.
- [ ] **Email address:** consider one on the own domain, e.g. hello@mariaderoy.com, once the domain is connected.

---

## 8. Checks before publishing

- Open `index.html` locally and click through every menu item and `/#case-01` … `/#case-07`.
- Check mobile width (~390px) and dark mode.
- Make sure every `img/…` path in the HTML exists. Paths are case-sensitive on Netlify.
- Deploy: the site is published by Theo (GitHub → Vercel). Send him the folder; don't publish it anywhere else.

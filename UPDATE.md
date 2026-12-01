# UPDATE.md — mariaderoy.com

Handoff notes for whoever maintains the site (you or your Claude). Read this before editing `index.html`.
Last update: 1 December 2026.

---

## 0. Before you start: always work on the live version

The live site has parts that older copies don't have. If an update starts from an old copy, those parts get lost and have to be put back by hand.

1. **Start from the current site files.** Ask Theo for the latest folder (or take the files that were last published). Never continue from an older download.
2. **Keep these parts as they are**, even if they look unused in a local preview:
   - the SEO block in `<head>`: `<title>`, `description`, `canonical`, `og:*`, `twitter:card`, favicon link;
   - the Stripe button in `#book`: `id="payBtn"`, `id="payNote"`, and `STRIPE_LINK` / `BOOKING_URL` in the script;
   - the Thank you page `<main id="page-thanks">` and `'thanks'` in `var PAGES=` (Stripe sends buyers to `/?paid=1`, which opens it);
   - the form sending code (`WEB3FORMS_KEY`, `FORM_ENDPOINT`, `function send(`) and the hidden `class="hp"` fields in both forms;
   - `img/og.jpg` (social preview) and `favicon.svg`.
3. **Price:** the audit is **$550**, matching the Stripe payment link. Don't change it on the site alone; the Stripe link has to change too.
4. **Hand over** the whole folder and say in one line what changed (or update section 1 below).

---

## 1. What changed in this version

**Structure**
- The home page is now about Maria (personal brand), not about the audit. Sections are numbered 01–08.
- The Brand Audit moved to its own page: `/#audit` (menu item "Brand audit").
- All six essays are embedded as pages, so they can be read on the site: `/#case-01` … `/#case-06`.

**Content**
- New home sections:
  - **02 Expertise** has four cards. 01 Brand strategy & positioning, 02 Consumer behaviour & research, 03 Launch & growth, 04 Teaching.
  - **03 How I think**: Observe → Explain → Hypothesise → Act.
- **Brand audit price:** $550 (Maria's draft said $590; it stays $550 to match the Stripe link). It appears in two places: the big price in `#book` and the "Book your audit — $550" button. All other CTAs say "Book your audit" with no price.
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
README.md       maintainer notes (in Russian): publishing, settings, forms, payments
UPDATE.md       this file
```

No framework, no dependencies. Fonts are Inter and Space Mono from Google Fonts.

---

## 3. How the page works

**Routing**
- Hash-based. Every "page" is a `<main class="page" hidden>` inside `index.html`.
- The router is near the end of the file. Search for `var PAGES=`:
  ```js
  var PAGES={'thoughts':'page-thoughts','work-with-me':'page-work-with-me','teaching':'page-teaching','contact':'page-contact','audit':'page-audit','thanks':'page-thanks'};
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
- `CONTACT_EMAIL='mmafiarty@gmail.com'`: shown on the Contact page.
- `WEB3FORMS_KEY`: access key from web3forms.com. When set, the contact form and Subscribe email Maria directly.
- `FORM_ENDPOINT`: FormSubmit fallback used while there is no Web3Forms key. It is slow, so after 6 seconds the visitor sees "sent".
- `SUBSCRIBE_URL='https://mariaderoy.substack.com'`: offered only if a subscription fails to send.
- `STRIPE_LINK`: the Stripe Payment Link behind "Book your audit" in `#book`. `BOOKING_URL`: the Calendly link on the Thank you page.

**Forms**
- Contact sends an email titled `mariaderoy.com · <topic> · <name>`; replying answers the visitor.
- Subscribe sends `New subscriber · mariaderoy.com` with the address. Nothing is stored on the site.

---

## 4. Page map

**Home (`<main id="top">`)**, in order:

| Section | id |
|---|---|
| Cover | `.cover` |
| Hello | `.hello` |
| 01 About | `#about` |
| 02 Expertise | `#expertise` |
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
| Contact | `#page-contact` | email, socials, contact form |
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
| Audit price | search `$550` (2 places); the Stripe link must match |
| Contact email | `CONTACT_EMAIL=` |
| Substack link | `SUBSCRIBE_URL=` |
| Social links | search `instagram.com/mariaderoy_` and `linkedin.com/in/mariaderoy` (contact page + footer) |
| Projects / tiles | `var P=[` (name, tags, text, images, `site`, `insta`) |
| Expertise cards | `#expertise .exp-grid` |
| Menu | `#menu .menu-links` |
| Footer nav | `footer .fnav` |

---

## 7. Open items

- [ ] **"Read on Substack" for case 06.** It points to the Substack homepage. Replace it with the post URL once published.
- [ ] **UCLA Anderson Review source** (case 06) has no link yet.
- [ ] **Case 02 sources** (Uniqlo, Breuninger) link to the shops' homepages. Replace them with product URLs if available.
- [ ] **Project tiles:** add `site` / `insta` links in `var P=[`.
- [ ] **Permissions to show client work:** AESTE strategy excerpts, HOLIC guidelines, Kimberly's (StoryHeart) testimonial.
- [ ] **Web3Forms key:** create one at web3forms.com for mmafiarty@gmail.com and put it in `WEB3FORMS_KEY` (faster, more reliable form sending).
- [ ] **Email address:** consider one on the own domain, e.g. hello@mariaderoy.com, once the domain is connected.

---

## 8. Checks before publishing

- Open `index.html` locally and click through every menu item and `/#case-01` … `/#case-07`.
- Check mobile width (~390px) and dark mode.
- Make sure every `img/…` path in the HTML exists. Paths are case-sensitive on the server.
- Check that everything in section 0 is still there.
- Deploy: the site is published from Theo's computer (GitHub → Vercel). Send him the folder; don't publish it anywhere else.

# Decision log

Newest first. Add an entry when you make a structural decision.

## 2026-12-18 — Article series for the second edition

- Asked by the author: he is writing a second edition and wants to promote it as a new
  edition with articles that make CTOs, technical decision makers and engineers react
  and buy the book.
- **Nine articles** chosen by the author out of twelve proposals, published every two
  weeks on Tuesdays from 2027-01-12, around a launch article on the release day of
  edition 2 (J). Dropped by the author: VMware to KubeVirt, AI/GPU workloads, Cyber
  Resilience Act. Plan, briefs and promotion: `claude/docs/edition-2-articles.md`.
- **Drafts stay in `content/drafts/`** until the author has reviewed them, even when
  complete: they speak in his first person and must match his experience. They are
  checked by building them temporarily from `content/fr/`.
- **No claim about edition 2** until the author describes its contents: articles only
  reuse what the site copy already says about the book.
- The first article (ingress-nginx to Gateway API) is drafted; it reuses the
  `logo-kubernetes.webp` illustration until the illustrator provides one.

## 2026-11-17 — The site styles the Sender forms

- Asked by the author: the newsletter and contact forms looked foreign to the site
  (Roboto, black button, pink border, a box inside the site's card, English texts).
- **The site sets the look, Sender keeps the content.** Sender's iframe is same-origin
  (`about:blank` written by `universal.js`), so `site.js` loads
  `assets/css/sender-forms.css` inside it: site fonts (self-hosted), slate/teal colours,
  16 px inputs (no iOS zoom), visible focus, no box of its own. This replaces the
  previous choice of styling the forms in the Sender designer, which cannot use the
  self-hosted fonts nor match the site precisely. Texts, fields, consent, success
  message and redirect are still edited in Sender.
- Progressive enhancement: without `site.js`, or if Sender changes its markup, the form
  shows Sender's own look. No extra third-party request.
- The contact form's one-line "Message" input becomes a `<textarea>` (same name: Sender
  serializes every `[name]` and validates textareas). Labels are tied to their fields
  and autofill is allowed for email and names.
- Newsletter section: the paragraph is shortened and the benefits become a checklist
  (`newsletter_text`, `newsletter_points` in `partials/i18n.html`). Contact page: the
  author's portrait, name and job open the left column.
- Recommended Sender texts were given to the author (newsletter: first name + email,
  title "Rejoignez les connaisseurs de Kubernetes", button "Recevoir mon chapitre
  gratuit", redirect to `/fr/bienvenue`; contact: first name, email, message). The cards
  reserve the height of the forms with those texts.

## 2026-11-17 — Contact form on a dedicated page

- Asked by the author: embed the Sender.net contact form `eXDyBl` (same Sender account
  as the newsletter, so the snippet already loaded by `base.html` renders it).
- **Dedicated page `/fr/contact`** (`content/pages/fr/contact.rst`, template
  `contact.html`) rather than a section of the landing page: the landing page keeps its
  conversion structure, and the contact form does not compete with the buy button and
  the newsletter. Linked from the footer ("Formulaire de contact") and the FAQ intro.
  Not in the header navigation, which is kept for the book.
- **`noindex, follow`**: like `/fr/bienvenue`, it is a utility page with little text
  (thin content for search engines); it stays crawlable through its links.
- **One form per language** (`SENDER_CONTACT_FORMS`), like `SENDER_FORMS`.
- The email address stays visible next to the form (and in a `<noscript>` fallback):
  the site must work without JavaScript.
- The form's fields, texts, look and confirmation are set in the Sender form designer.

## 2026-11-17 — Newsletter moves to Sender.net

- Asked by the author: the newsletter (free chapter, then about one email a month on
  Kubernetes news and the book) is hosted by Sender.net instead of EmailOctopus.
- **Embedded form** (`sender-form-field` div) rather than a hand-made HTML form: it is
  Sender's documented integration, and the Sender API needs a secret key that must not
  be exposed in a static site.
  The form's look, fields, consent text, double opt-in and redirect are set in Sender.
- **Snippet in `<head>` on every page**, as Sender documents it, so a popup form can
  also be published from Sender without touching the site.
- **One form per language** (`SENDER_FORMS`), so French and English readers land in
  separate groups when the English edition comes out.
- **EmailOctopus removed** from the site once the Sender ids were provided (account
  `3708bb29a72388`, French form `egJR9l`). Its contacts are to be imported into Sender.
- **Reserved height**: Sender renders the form in an iframe sized by Sender; the card
  reserves that height (`partials/newsletter.html`) to avoid a layout shift. The form's
  look (font, colours, border, texts) is set in the Sender form designer, not by the site.

## 2026-11-11 — Claude may update `main`

- Asked by the author: once a change meets the definition of done, Claude
  fast-forwards `main` to its working branch (no force-push, no history rewrite).
- Reason: `main` must hold the sources of the live site. The 2026-11-10 deployment was
  built from sources that were never committed and had to be reconstructed from
  `gh-pages`.

## 2026-11-11 — Product structured data: reviews and aggregateRating

- **Context**: Search Console first reported "Multiple reviews without aggregateRating
  object" on the home page. A deployment of 2026-11-10 (from sources never committed)
  removed the `review` list, which made Google report "Missing field review" and
  "Missing field aggregateRating" instead.
- **Decision**: the `Book`+`Product` keeps the testimonials as `review` and gets an
  `aggregateRating` computed in `home.html` from the same `testimonials` list
  (ratingValue = the five stars displayed on each testimonial, reviewCount = number of
  testimonials). Nothing comes from Amazon or another site, so the structured data
  still mirrors the page. `make check` fails when a `Product` lacks `offers`, `review`
  or `aggregateRating`, or when the aggregate does not match the reviews.
- **Recovered from the 2026-11-10 deployment** so the next build does not revert them:
  the offer's `shippingDetails` (free, instant delivery in the store's country, for
  ebooks only; `BOOKS[lang].country`) and "Livraison immédiate et gratuite" in the buy
  box.

## 2026-11-07 — SEO overhaul and redesign

- **Kindle only.** The book is sold only as a Kindle ebook on Amazon.fr (author's answer).
  The old "version PDF" wording of the offer was wrong and was removed.
- **No affiliate tag** for now (author's answer). Supported via `AMAZON_ASSOCIATE_TAG`.
- **English edition: structure only.** i18n plumbing is ready (`BOOKS`, `HOME_PAGES`,
  UI strings, hreflang), no English page is published (author's answer).
- **Moderate redesign** (author's answer): same identity (mountains, teal, logo, book
  visuals), conversion-oriented landing page, amber buy button.
- **Upcover template removed.** The pre-compiled template CSS, icon fonts, sliders and
  demo images (15.7 MB of theme files, ~975 KB loaded on every page, and demo HTML
  pages that were being published) were replaced
  by a custom theme (`themes/theartofkubernetes`) built with Tailwind CSS v4.
- **Compiled CSS is committed** so that Pelican builds (and deployments) need no Node.
- **URLs kept**: article slugs and the `/fr/<slug>` scheme are unchanged;
  `/fr/bienvenue` kept for the newsletter flow. Canonical form is extensionless.
- **Thin pages removed**: tag, category, author, archive pages and the empty
  `/fr/kubernetes-autoscaler` placeholder are no longer generated.
- **Sitemap as a template** instead of the `pelican-sitemap` plugin, so sitemap URLs match
  canonical URLs and exclude `noindex` pages.
- **Home page is a Pelican page** (`content/pages/fr/home.rst` saved as `index.html`) so
  future language versions are linked with hreflang automatically.
- **Images**: originals are never modified; optimized derivatives are generated by
  `scripts/make_images.py`. Only template demo images and byte-identical duplicates
  (theme copies of `BackgroundBook.jpg/.webp` and `logo-kubeedge.png`, still present in
  `content/images/`) were deleted.
- **Docs location**: rules in `claude/rules/` (imported by `CLAUDE.md` with `@`), docs in
  `claude/docs/`, as requested by the author.
- **French typography** handled by a filter (no-break spaces) rather than by hand.
- **PDFs not indexed**: `/assets/` is disallowed in `robots.txt`.

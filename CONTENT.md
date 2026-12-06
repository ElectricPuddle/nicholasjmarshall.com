# Content updates

This site is static HTML, CSS, and a few placeholder folders. Every editable content block is wrapped in comment markers so a content change stays isolated and easy to review.

## Content block markers

Use this pattern:

```html
<!-- CONTENT:START id="journey-entry-ey" -->
<section>
  <h2>Example heading</h2>
  <p>Editable copy goes here.</p>
</section>
<!-- CONTENT:END id="journey-entry-ey" -->
```

- The `id` must be unique for the block.
- Only edit the markup inside the start and end markers.
- Keep the surrounding page structure intact.

## Journey entry template

Copy this template into a page and update the text inside the block:

```html
<!-- CONTENT:START id="journey-entry-template" -->
<article class="timeline-item">
  <div class="timeline-marker" aria-hidden="true"></div>
  <div class="timeline-content">
    <h2>Organization Name</h2>
    <p class="meta-line">City, ST • Role • Start Year to End Year</p>
    <ul class="list-block">
      <li>[PLACEHOLDER] Outcome-focused result one.</li>
      <li>[PLACEHOLDER] Outcome-focused result two.</li>
    </ul>
  </div>
</article>
<!-- CONTENT:END id="journey-entry-template" -->
```

## Home content blocks

The Home page has four editable blocks in `index.html`. Keep each block's ID and surrounding page structure unchanged; edit only its marked content. The LinkedIn profile is confirmed. Do not add a personal email address unless Nicholas explicitly approves it for publication.

### Home hero (`home-hero`)

Update the positioning and introductory copy, the two call-to-action labels and destinations, or the LinkedIn link text and confirmed destination:

```html
<!-- CONTENT:START id="home-hero" -->
<p class="eyebrow">Technical product owner</p>
<h1 id="home-title">Nicholas J. Marshall</h1>
<p class="hero-headline">Turning technology into <span>meaningful outcomes.</span></p>
<p class="lead">Technical product owner who turns customer needs into shipped software, backed by a computer science degree and hands-on engineering experience.</p>
<div class="cta-group" role="group" aria-label="Primary actions">
  <a class="button primary" href="journey.html">View my journey</a>
  <a class="button secondary" href="https://www.linkedin.com/in/nicholas-marshall4615">Connect on LinkedIn</a>
</div>
<p><a href="https://www.linkedin.com/in/nicholas-marshall4615">LinkedIn</a></p>
<!-- CONTENT:END id="home-hero" -->
```

The shared navigation and Home contact-card email links are outside editable blocks and remain placeholders. Do not edit them in a content-only update; resolving them requires a separate markup change before launch.

### Home introduction cards (`home-about`, `home-journey`, `home-contact`)

Each card has a section label, heading, and editable paragraph. Preserve its unique ID and keep unconfirmed text marked with `[PLACEHOLDER]`.

```html
<!-- CONTENT:START id="home-about" -->
<p class="section-label">About me</p>
<h2>Short about heading.</h2>
<p>[PLACEHOLDER] Short about copy.</p>
<!-- CONTENT:END id="home-about" -->

<!-- CONTENT:START id="home-journey" -->
<p class="section-label">My journey</p>
<h2>Short journey heading.</h2>
<p>[PLACEHOLDER] Short journey copy.</p>
<!-- CONTENT:END id="home-journey" -->

<!-- CONTENT:START id="home-contact" -->
<p class="section-label">Let's connect</p>
<h2>Short contact heading.</h2>
<p>[PLACEHOLDER] Short contact copy.</p>
<!-- CONTENT:END id="home-contact" -->
```

## Placeholder rule

Any text that is not confirmed from the project brief starts with the exact string `[PLACEHOLDER]` so it can be found quickly in a search. This applies especially to short bio copy, home callouts, skills, awards, and timeline outcomes.

## Tests

After any content change, run `npm test` from the repo root. The default suite runs the static HTML checks and the Playwright browser checks for layout, navigation, accessibility, and keyboard behavior.

- If `tests/static/structure.test.mjs` fails, the page markup is out of spec (missing page title, missing CSP meta tag, wrong nav structure, or broken skip-link setup).
- If `tests/static/content.test.mjs` fails, a content block is missing its required metadata or a Journey entry is not shaped correctly.
- If `tests/static/privacy.test.mjs` fails, the repo contains a phone number or browser-storage usage that should not be published.
- If `tests/static/external.test.mjs` fails, a page uses an unapproved external URL or an inline CSP-breaking attribute.
- If `tests/static/links.test.mjs` fails, an internal page or asset link is broken.
- If `tests/browser/*.spec.mjs` fails, the layout, tap targets, accessibility, or keyboard behavior regressed.

The required markup for a Journey entry is:

```html
<!-- CONTENT:START id="journey-entry-template" -->
<article class="timeline-item">
  <div class="timeline-marker" aria-hidden="true"></div>
  <div class="timeline-content">
    <h2>Organization Name</h2>
    <p class="meta-line">City, ST • Role • Start Year to End Year</p>
    <ul class="list-block">
      <li>[PLACEHOLDER] Outcome-focused result one.</li>
      <li>[PLACEHOLDER] Outcome-focused result two.</li>
    </ul>
  </div>
</article>
<!-- CONTENT:END id="journey-entry-template" -->
```

## Header and footer duplication

The header and footer are duplicated on every page on purpose because this site has no build step. The markup is intentionally repeated to keep the pages simple, static, and easy to preview locally.

## Local preview

Open `index.html` directly in a browser, or from the repo root run `python3 -m http.server` and open the local address shown in the terminal.

# VAJMCC Website

A 7-page static site (Home, About, Academics, Admissions, News, Alumni, Contact) —
plain HTML/CSS/JS, no build step, no server, no cost.

## Put your logo in
Replace `assets/logo-placeholder.svg` with your own file, **keeping the same
filename** (`logo-placeholder.svg`) — every page already points to it, so a
same-name swap updates the whole site at once. If your logo is a `.png` or
`.jpg` instead, rename it to `logo-placeholder.svg`'s spot won't work directly —
just also do a find-and-replace of the filename across the `.html` files.

## Replace placeholder content
Search each page for the yellow "Placeholder" notes and the boxes marked
`[date]` / `[campus address]` / `[contact number]`. These mark program details,
dates, and contact info I didn't have confirmed — swap in VAJMCC's real
figures before publishing.

## Host it for free, forever
**Recommended: GitHub Pages** — free static hosting with no time limit, a
custom `vajmcc.github.io` URL out of the box, and support for a real domain
later if the college ever buys one.

1. Create a free GitHub account at github.com if you don't have one.
2. Create a new repository (e.g. `vajmcc-website`) — public.
3. Upload every file in this folder into that repository (drag-and-drop
   works on github.com, or use `git push` if you're comfortable with git).
4. In the repo, go to **Settings → Pages**.
5. Under "Build and deployment", set Source to **Deploy from a branch**,
   branch `main`, folder `/ (root)`. Save.
6. GitHub gives you a live URL in a minute or two:
   `https://<your-username>.github.io/vajmcc-website/`

That's it — no card, no expiry, no plan to renew.

**Alternative:** Cloudflare Pages or Netlify work the same way (connect the
GitHub repo, both free forever on the hobby tier) and are worth it later if
you want a custom domain with automatic HTTPS and slightly faster global
loading.

## Wiring up the contact form
The form on `contact.html` doesn't send anywhere yet — a static site can't
receive email on its own. Two free options:
- **Formspree** (formspree.io free tier): sign up, get a form endpoint,
  change the `<form id="contact-form">` tag to
  `<form action="https://formspree.io/f/yourFormId" method="POST">` and
  remove the JS interceptor in `js/main.js`.
- **Google Forms**: build an equivalent form in Google Forms and link/embed
  it instead — simplest if you don't want to touch code.

## Structure
```
index.html         Home
about.html          About
academics.html      Academics
admissions.html      Admissions
news.html            News
alumni.html          Alumni
contact.html         Contact
css/style.css        All styling (colors, type, layout)
js/main.js            Mobile nav + contact form handling
assets/logo-placeholder.svg   Swap this for your real logo
```

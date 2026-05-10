# Kresna — Portfolio

Personal portfolio website. Vibe Coder & Digital Tools Builder.

**Live:** https://kresna-portfolio-fygboraf.devinapps.com

## Stack

Plain HTML, CSS, and a tiny JS file for scroll reveal — no build step, no dependencies.

```
index.html      # markup
styles.css      # design system + layout
script.js       # IntersectionObserver scroll reveal
assets/         # images (profile photo, project thumbnails)
```

## Run locally

```bash
python3 -m http.server 8765
# open http://localhost:8765
```

## Deploy

Any static host works — Netlify drop, Vercel, Cloudflare Pages, GitHub Pages,
or `framer publish` after copying the design into Framer.

## Customization

- **Colors:** CSS custom properties in `:root` (`styles.css`). Main accent is `--green: #1b4332`.
- **Content:** edit text directly in `index.html`.
- **Projects:** each project is an `<article class="card">` in the `#work` section.
- **Skills marquee:** edit the `.marquee-group` `<span>` list in `index.html`. Both groups must
  match (the second one is `aria-hidden` and exists only to make the loop seamless).
- **Profile photo / project thumbnails:** drop replacements into `assets/` with the same filenames.

## Sections

1. Navbar — sticky, profile avatar + nav + Hire Me CTA
2. Hero — badge, headline, sub, two CTAs
3. Skill strip — auto-scroll marquee
4. Work — 2-column grid of project cards
5. About — photo + bio + skill pills
6. Services — 3-card grid
7. Contact CTA — dark green section with email button + socials
8. Footer

## Credits

Design inspired by [heyna.design](https://heyna.design).

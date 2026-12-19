# Library of Morenita

**Folded into Morenita Technology, December 2026.** The Library is no longer a
separate site. It lives on the Morenita Technology site:
https://libraryofmorenita-hub.github.io/muses-of-morenita/#/library

This repo now holds a redirect page at the root and the old prototype under
`archive/`, kept for anything worth salvaging.

## Why it came down

The prototype's homepage presented a demo user profile and three magazine
issues that were never written, two of them marked published, which is a
credibility problem on a public page. Its Supabase backend was paused in
September 2026 to free a free-tier slot, so every page that loaded data hung
on its spinner.

## The Netlify site is separate

`library-of-morenita.netlify.app` is a Netlify deployment that appears to be
disconnected from this repo, so nothing committed here takes it down. That
has to be done in Netlify: delete the site, or unlink the subdomain.

## Where the Library lives now

- Essays and thought questions: the Library section of the Morenita Technology
  site, at `#/library`.
- Drafting, sources and reading: the Library of Morenita project page in
  Morenita Internal, which holds the writing desk and the reading room.

The rule that keeps the Library distinct from the Studio: a project story is
about a thing being built and belongs to its project. An essay is about a
question and belongs here. If someone who never heard of Morenita could read
it and get something out of it, it is an essay.

---

## The old prototype, for reference

A digital archive, curriculum curator, and study space for artists, thinkers, and makers rooted in culture.

## Pages (now under `archive/`)

| File | Description |
|------|-------------|
| `index.html` | Main archive, My Issues, Portfolio — the home hub |
| `idea-web.html` | D3.js force-directed idea constellation |
| `academy.html` | Learning tracks + ambient study space with WebAudio |
| `builder.html` | Magazine builder / issue creator |

## Getting Started in VS Code

1. Open this folder in VS Code: `File → Open Folder`
2. Install recommended extensions when prompted (Live Server, Prettier)
3. Right-click `index.html` → **Open with Live Server**
4. Navigate between pages using the top nav

## Navigation Map

```
index.html  ──┬──→  idea-web.html
              ├──→  academy.html
              ├──→  builder.html
              └──→  index.html#collections (My Issues)
                    index.html#profile (Portfolio)
```

## Shared Design System

All pages share:
- **CSS variables** defined in `:root` — edit colors in one place
- **Grid-aware energy banner** — adapts imagery/animations to grid load
- **Typography**: Cormorant Garamond (display) · EB Garamond (body) · Figtree (UI)
- **Color palette**: Cream · Sienna · Sage · Gold · Ink

## Adding Articles to the Idea Web

In `idea-web.html`, find the `ARTICLES` array and add:
```js
{
  id: 'a15',
  type: 'article',
  title: 'Your article title',
  excerpt: 'One sentence description.',
  tags: ['philosophy', 'africa', 'resistance'],  // use taxonomy tags
  readTime: '10 min'
}
```

## Tag Taxonomy

`philosophy` · `africa` · `diaspora` · `fashion-history` · `textiles` · `herbalism` · `beauty-ritual` · `art-history` · `music` · `literature` · `architecture` · `spirituality` · `science` · `resistance` · `feminism` · `nature`

## Roadmap

- [ ] Article writing interface (write directly in-app)
- [ ] Persistent save state (localStorage / backend)
- [ ] Mobile responsive nav
- [ ] Print-ready PDF export from builder
- [ ] Real drag-and-drop in magazine builder
- [ ] User auth + profile backend

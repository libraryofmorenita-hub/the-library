# Library of Morenita

**Retired, December 2026.** This site was a prototype and is no longer live.
Everything on it now redirects to the Library on the Morenita Technology
site: https://libraryofmorenita-hub.github.io/muses-of-morenita/#/library

Two reasons it came down. The homepage presented a demo user profile and
three magazine issues that were never written, which is a credibility
problem on a public page. And its own Supabase backend was paused in
September 2026 to free a free-tier slot, so every page that loads data
hangs instead of failing.

The redirect lives in `_redirects` and is a 302, so the decision is
reversible. The files below are kept for reference and for anything worth
salvaging into the new Library.

---

A digital archive, curriculum curator, and study space for artists, thinkers, and makers rooted in culture.

## Pages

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

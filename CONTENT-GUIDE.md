# 'Tis but a Flesh Wound — Content Cheat Sheet

## Adding a New Post (3 steps every time)

---

### STEP 1 — Copy the right template

| What you're writing | Template to copy | Save it as |
|---|---|---|
| Short story | `stories/TEMPLATE-new-story.html` | `stories/your-title.html` |
| Think piece | `think-pieces/TEMPLATE-new-think-piece.html` | `think-pieces/your-title.html` |
| Poem | `poems/TEMPLATE-new-poem.html` | `poems/your-title.html` |

Name the file with hyphens, all lowercase. Example: `stories/the-last-summer.html`

**Important:** Never use `.html` in any `<a href>` link. Vercel serves clean URLs,
so links should look like `../stories/dirt` not `../stories/dirt.html`.

---

### STEP 2 — Fill in the template

Open the file in VS Code and change these things:

1. `<title>YOUR TITLE HERE` → your actual title
2. `<meta name="description"` → one sentence description
3. `<div class="article-eyebrow">` → Story / Think Piece / Poem
4. `<h1 class="article-title">YOUR TITLE HERE` → your actual title
5. `Mon DD, YYYY` → the date (e.g. `Mar 25, 2026`)
6. Paste your content between the `<div class="article-content">` tags
7. Wrap every paragraph in `<p>` tags
8. Update the two Related cards at the bottom to point to real posts

---

### STEP 3 — Add it to the archive index

Open the matching archive file and add a new entry **at the top** of the list:

**For a story** → open `stories/index.html`, add inside `.archive-list`:
```html
<a href="your-title" style="display:block; color:inherit;">
  <div class="archive-item">
    <div>
      <div class="archive-item-genre">Story</div>
      <div class="archive-item-title">Your Title Here</div>
    </div>
    <div class="archive-item-date">Mar 25, 2026</div>
  </div>
</a>
```

Same pattern for think-pieces and poems — just open the right index file.
Note: no `.html` on the href.

---

## Formatting Reference

### Pull quote (highlighted line)
```html
<div class="pull-quote">Your best line from the piece.</div>
```

### Section break ornament
```html
<div class="ornament">· · ·</div>
```

### Subheading inside an article
```html
<h2>Your Subheading</h2>
```

### Poem stanzas (disables drop cap)
```html
<div class="article-content no-drop-cap">
  <p style="font-style: italic; line-height: 2.2;">
    First line.<br>
    Second line.
  </p>
</div>
```

---

## Pushing to GitHub (every time you add a post)

```bash
cd ~/Desktop/flesh-wound-blog
git add .
git commit -m "Add: YOUR POST TITLE"
git push
```

Vercel auto-deploys within 30 seconds of every push.

---

## File Structure Reference

```
flesh-wound-blog/
├── index.html                            ← Homepage
├── vercel.json                           ← Deployment config (cleanUrls: true)
├── css/style.css                         ← All styles
├── js/main.js                            ← Progress bar, scroll effects, footer year
├── stories/
│   ├── index.html                        ← Stories archive
│   ├── TEMPLATE-new-story.html           ← Copy this for every new story
│   ├── dirt.html
│   └── greatest-beer-run.html
├── think-pieces/
│   ├── index.html                        ← Think pieces archive
│   ├── TEMPLATE-new-think-piece.html     ← Copy this for every new think piece
│   ├── rip-charlie-kirk.html
│   ├── ai-fatigue.html
│   ├── beauty.html
│   ├── betrayal.html
│   ├── dear-representatives.html
│   ├── evil.html
│   ├── horror.html
│   ├── in-pursuit-of-good.html
│   ├── justice.html
│   └── on-the-shortness-of-life.html
├── poems/
│   ├── index.html                        ← Poems archive
│   ├── TEMPLATE-new-poem.html            ← Copy this for every new poem
│   └── untitled-jan-2023.html
└── about/
    └── index.html                        ← Edit this to update your about page
```

---

## URL Structure

With `cleanUrls: true` in vercel.json, every page is served without `.html`:

| File | Live URL |
|---|---|
| `index.html` | `yourdomain.com` |
| `stories/dirt.html` | `yourdomain.com/stories/dirt` |
| `think-pieces/beauty.html` | `yourdomain.com/think-pieces/beauty` |
| `poems/untitled-jan-2023.html` | `yourdomain.com/poems/untitled-jan-2023` |

**Never use `.html` in `<a href>` links.** Use `../stories/dirt` not `../stories/dirt.html`.

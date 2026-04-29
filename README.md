# Mother's Day Around the World — Lightning Talk

A 10-minute, 3-presenter lightning talk built on [RevealJS](https://revealjs.com).
12 countries · 18 slides · ~33 seconds per slide.

## Run it

The simplest path:

```bash
open index.html
```

For cleaner asset loading (recommended when actually presenting):

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

No `npm install`, no build step — RevealJS is loaded from a CDN.

## Keyboard shortcuts

| Key | What it does |
|-----|--------------|
| `→` / `Space` | Next slide |
| `←` | Previous slide |
| `S` | **Speaker notes window** (pop-out with timer + next-slide preview) |
| `F` | Fullscreen |
| `ESC` | Slide overview (grid view) |
| `B` | Black out the screen (between presenters) |

## Presenter assignments

| Part | Topic | Slides | Presenter |
|------|-------|--------|-----------|
| 1 | Traditions & Rituals (🇲🇽 🇪🇹 🇹🇭 🇮🇳) | 3–7 | A |
| 2 | Foods & Gifts (🇯🇵 🇫🇷 🇬🇧 🇺🇸) | 8–12 | B |
| 3 | Surprising Customs (🇷🇸 🇧🇴 🇳🇵 🇻🇳) | 13–17 | C |

Opening (1–2) is Presenter A. Closing (18) is Presenter C.

Each presenter's last slide includes a `→ hand off to [Name]` cue in the speaker notes.

## Before presenting

1. **Replace presenter names.** Search `index.html` for `Presenter A`, `Presenter B`, `Presenter C` and swap in real names.
2. **Test the deck online.** Open it once with internet enabled — images load from Unsplash. If any image fails, the slide degrades gracefully to a colored background + flag emoji.
3. **Press `S` to test speaker notes.** Pop-out window should show bullets, pronunciation hints, and handoff cues.
4. **Time a dry run.** Aim for ~3 min per part + 1 min buffer.

## Pronunciation cheat sheet

| Term | Pronunciation |
|------|---------------|
| Las Mañanitas (Mexico) | lahs mah-nyah-NEE-tahs |
| Antrosht (Ethiopia) | ahn-TROHSHT |
| Fête des Mères (France) | fet day mehr |
| Materice (Serbia) | mah-TAIR-eet-seh |
| Mata Tirtha Aunsi (Nepal) | MAH-tah TEER-tah OWN-see |
| Lễ Vu Lan (Vietnam) | lay voo lahn |

## Editing content

All slides live inline in `index.html`. Each slide is a `<section>` element with an `<aside class="notes">` block for speaker notes. To swap a country, edit the corresponding `<section>` — the layout is data-driven by CSS classes (`.country`, `.divider`, `.hook`, `.title-slide`, `.closing`).

To swap an image, replace the URL inside `background-image: url('…')` (country slides) or `data-background-image` (full-bleed slides). Unsplash and Wikimedia Commons direct URLs both work.

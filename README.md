# Quant's Bookshelf

A curated, filterable reading list for quantitative finance — finance, mathematics, statistics & ML, programming, and career — by Martin Tonikyan, PhD.

Live: https://martintg1.github.io/quants-bookshelf/

## Features

- Search by title, author, or your own notes; filter by category, difficulty, tag, and shelf; sort by title, author, category, difficulty, your rating, or last update.
- Filtered views are reflected in the URL, so any view can be shared.

### My Reading (personal tracker)

Every book has a **+ Add to my shelf** button. Tracking is stored only in the visitor's browser (`localStorage`), with no account and no server.

| Action | How |
|---|---|
| Add a book / plan to read | Status **Want to read**; tick **Up next** to prioritize it |
| Track progress | Status **Reading** with a 0–100% progress slider (shown as a badge and bar on the cover) |
| Finish or drop | Status **Finished** (with a finish date) or **Dropped** |
| Review and rate | 1–5 stars plus free-text notes; notes are searchable |
| Yearly goal | **Set goal** shows progress and whether you're ahead of or behind pace |
| Stats | Counts per status, average rating, and a daily reading streak; click a tile to filter |
| Activity | **Recent activity** shows a timestamped history of shelf changes |
| Export / import | JSON (full backup, re-importable), CSV (spreadsheet), or TXT (readable summary) |

## The list

122 books across six categories:

| Category | Books |
|---|---:|
| Finance | 44 |
| Mathematics | 26 |
| Statistics and Machine Learning | 19 |
| Programming | 13 |
| Industry — General | 11 |
| Career | 9 |

## Files

- `index.html`: the site (GitHub Pages serves it at the root).
- `bookshelf.html`: a redirect to `/`, so old `/bookshelf.html` links still work. It
  forwards any query string and hash, so shared filtered views survive the redirect.

## Editing the list

Book data lives in the `books` array in the page's script. Each entry has `title`, `author`, `tags`, `category`, `difficulty`, and either an `asin` (Amazon affiliate link and cover lookup) or a `url`.

Use the **10-character ASIN / ISBN-10**, not a 13-digit ISBN. Amazon's `/dp/` endpoint
only accepts the 10-character form; the page converts a `978…` ISBN-13 when it has to,
but ISBN-10 is what both the product link and the cover lookup want.

Covers are fetched by ASIN from Amazon's image server, falling back to Open Library by
ISBN, then to a generated title card — so a book with no cover art still renders cleanly.
A book can override both with its own `cover: "https://…"`.

When adding a book, check that `https://www.amazon.com/dp/<asin>/` actually resolves
before committing; a wrong check digit silently produces a 404 affiliate link.

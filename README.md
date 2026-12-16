# Albumboxd

**A Letterboxd-style diary for albums.** Log what you listen to, rate it in half stars, write a few lines. Credits, cover art and context are fetched for you.

No account, no server, no build step. It's one HTML file, and your diary stays in your own browser.

**→ [Open Albumboxd](https://mehmetemreak.github.io/albumboxd/)** · then hit *Try with sample data* to look around.

<!-- Add a screenshot here once the site is live:
![Albumboxd: album grid](docs/screenshot.png)
-->

---

## Why

Streaming apps remember what you played but not what you thought about it. Albumboxd is a small, private place to keep that: one entry per album, with a rating, a heart and a note, plus the credits so you can follow producers, labels and scenes from one record to the next.

It started as a personal ritual (one album a day, each chosen by following a thread from the last one) and grew into something anyone can use.

## Features

- **Album grid.** Your log as a wall of covers, with search and sort by day, date, rating or release year.
- **Album pages.** Blurred cover backdrop, your rating, ♥ and note, credits (producers, label, engineers), tracklist with ★/♥ per track, a Wikipedia summary and filtered highlights.
- **Diary.** Month-by-month list, Letterboxd style.
- **Stats.** Totals, streaks, rating distribution, top genres and artists, decades, albums per month.
- **Bilingual.** Türkçe / English, picked from your browser and changeable in Settings.
- **Optional modules** (Settings → Modules):
  - *Mood tracking*: valence/arousal, productivity, anxiety and low-mood fields, with correlations against ratings.
  - *Ritual*: day counter, surprise *wildcard* days that break the chain, intent field, chain view.
  - *Auto backup*: downloads a JSON backup every 7 entries.
- **Genius annotations** (optional) through your own free Cloudflare Worker.

## Where the data comes from

| What | Source |
|---|---|
| Credits, tracklist, genres, label | [MusicBrainz](https://musicbrainz.org) |
| Cover art | [Cover Art Archive](https://coverartarchive.org) |
| Context and highlights | [Wikipedia](https://en.wikipedia.org) |
| Song annotations (optional) | [Genius](https://genius.com) via your own proxy |

No AI is involved, so nothing is made up: everything shown is linked to its source. Highlights are picked by keyword matching (editable in Settings), not by meaning.

## Write-ups with your own AI (optional)

Albumboxd itself never calls an AI. If you'd like a deeper write-up of an album, ask the assistant you already use (Claude, ChatGPT, Gemini…) and paste its answer into the album's **Long note / analysis** field. This is the prompt I use; fill in the brackets.

```text
I just listened to [ALBUM] by [ARTIST] ([YEAR]). My quick reaction: [YOUR NOTE].

Write a short analysis of this album in plain text (no markdown), about 400–600 words, in these five sections with these exact headings:

ERA & CONTEXT: where the artist was at the time, the scene and what was happening around the record.
LINEAGE: what it grew out of and what it went on to influence. Name specific artists and records.
MUSICAL ANATOMY: production, arrangement, sound; the people behind it (producer, engineer, key players).
LYRICAL WORLD: recurring themes and images. Paraphrase; quote no more than a few words of any lyric.
BEHIND THE SCENES: recording stories and trivia that are actually documented.

Then one line starting with "MY TAKE:" that responds to my reaction: agree or push back, with a reason.

Rules:
- Only state facts you are confident are documented. If you are unsure, say "unverified" or leave it out. Never invent quotes, dates, chart positions or anecdotes.
- Name where a claim comes from when you can (an interview, a book, the liner notes).
- Don't reproduce lyrics.
```

Want a next listen? Add this line to the same chat:

```text
Suggest ONE album to listen to next that connects to this one through a concrete link (same producer, shared session players, label or scene, a sample or cover, a stated influence). Name the link and explain it in two sentences. If you can't verify a link, pick a different album.
```

AI answers can still be wrong, so check anything surprising against the MusicBrainz and Wikipedia links on the album page.

## Your data

- Everything lives in your browser's `localStorage`. Nothing is sent anywhere except the lookups above.
- **Clearing your browser data clears your diary.** Use *Settings → Export* regularly; the site reminds you after 7 days.
- Exports can contain mood/health fields if you use that module. Don't commit them to a public repo.

## Run your own copy

You don't need to: the hosted page works for everyone, and each visitor's diary is separate. If you want your own:

1. Fork this repo.
2. *Settings → Pages → Deploy from a branch → `main` / root.*
3. Open `https://<your-username>.github.io/albumboxd/` after a minute or two.

Or just download `index.html` and open it locally.

## Genius annotations (advanced, optional)

Genius doesn't allow direct browser requests (CORS), so a tiny proxy sits in between. About 10 minutes, free:

1. Create an API client at [genius.com/api-clients](https://genius.com/api-clients) and copy the **Client Access Token**.
2. In Cloudflare: *Workers & Pages → Create → Start with Hello World*, paste the contents of [`worker.js`](worker.js), deploy.
3. In the worker's *Settings → Variables and Secrets*, add a secret named `GENIUS_TOKEN` with your token.
4. In Albumboxd: *Settings → Genius proxy*, paste your worker URL.

Tip: your worker answers anyone who knows its URL. To keep your Genius quota to yourself, change `Access-Control-Allow-Origin` in `worker.js` from `*` to your own site's origin.

## Architecture notes

- Single `index.html`: HTML, CSS and vanilla JS. No framework, no dependencies, no build.
- Hash routing (`#/`, `#/diary`, `#/stats`, `#/album/<id>`), so it works on GitHub Pages without config.
- MusicBrainz allows ~1 request/second; logging an album takes ~3–4 s.
- Data has a schema version. Older diaries are migrated automatically, and an untouched copy of the pre-migration data is kept under `album-rituel:pre-v3-backup`.
- Day numbers are stored with each entry, so deleting one doesn't renumber the rest.

## Türkçe özet

Albumboxd, albümler için bir Letterboxd. Dinlediğini logla, yarım yıldızla puanla, ♥ ve not ekle. Künye MusicBrainz'den, kapak Cover Art Archive'dan, bağlam Wikipedia'dan otomatik gelir. Hesap ve sunucu yok: veri tarayıcında kalır, düzenli olarak *Ayarlar → Dışa aktar* ile yedekle. Ruh hâli takibi ve günlük ritüel (gün sayacı, wildcard, zincir) Ayarlar'dan açılan opsiyonel modüller. Derin analiz için yukarıdaki hazır prompt'u kendi yapay zekana ver, çıktıyı albümün *Uzun not / analiz* alanına yapıştır.

## License

[MIT](LICENSE)

# Contributing

This directory indexes history and archaeology creators by **the period and the
place their videos are about** — not by upload date. Everything below follows
from that.

## The one thing only you can do

A machine can establish most of a row. It cannot establish what a video is
*about*.

| Filled in automatically | You supply |
| --- | --- |
| channel id, creator name, video title, upload date, format, thumbnail | `year_start`, `year_end`, `era`, `places` |

The left column is read from the platform itself — the channel's own canonical
link, its feed, the oEmbed endpoint, and whether a video id resolves under
`/shorts/`. None of it is typed by hand, and none of it is guessed.

The right column is a judgement about content. That is the whole value of this
directory, it is why a bot does not fill it in unsupervised, and it is why your
contribution matters more than its size suggests.

## Four ways in, easiest first

### 1. Index something the sweep already found

Every Monday a job sweeps all 72 channels and lists uploads that are not in the
index. They appear in each creator's profile panel on the site under **Latest
uploads**, each with an **+ index** link that opens a submission form with the
video URL already filled in. All you add is the period and the place.

This is the most useful thing you can do here. There are several hundred waiting,
and the backlog is the real constraint on the directory — not discovery.

### 2. Open an issue

Two forms, linked from the foot of the sidebar on the site:

* **[Add a creator](../../issues/new?template=add-channel.yml)** — a channel URL
  or `@handle`, a language, a one-line focus.
* **[Add a video or reel](../../issues/new?template=add-video.yml)** — a video
  URL plus the period and place it covers. YouTube and TikTok both work.

A bot picks the issue up, checks it against the platform, and **opens a pull
request** for a human to review. If it cannot verify something it says so on the
issue, naming exactly what failed, and editing the issue retries it. It refuses
anything it cannot confirm rather than guessing.

### 3. Send a pull request

Edit the CSVs and run the validator first:

```bash
python3 tools/validate.py          # referential integrity, coordinates, spans
python3 tools/geocode.py "Lerna, Argolis, Greece"
```

CI runs the same validator on every pull request, and the site will not deploy
if it fails.

### 4. Add a whole channel's back catalogue

```bash
python3 tools/refresh_feeds.py --deep --csv >> data/videos.csv
```

`--deep` reads the channel's videos and shorts tabs. Without it you see only the
latest 15 uploads, which is how a back catalogue stays invisible. That writes
skeleton rows with the period and place blank and `verified=no`; fill them in and
run the validator. Do not leave blank rows in a pull request.

## Checking your work

Filters are in the URL, so you can link straight to what you changed:

```
?from=-1300&to=-1100&place=mycenae,troy
?creator=map-men&fmt=youtube
?profile=lets-dig-again
```

Handy in a pull request description — reviewers can see the effect rather than
read the diff.

## Licence

Contributions to `data/` go out under **CC BY 4.0**, and code under **MIT**. See
[LICENSE](LICENSE). The videos themselves stay their creators' copyright; this
directory links to them and reproduces titles for identification.

## What gets listed

**Yes:**

* Creators whose subject is the human past and who talk about identifiable
  periods and places.
* Any language. The directory is not English-only, and non-English creators are
  actively wanted — titles stay in the original language, because that is what
  you would search for.
* Any format. Reels, Shorts and TikToks are first-class here, not an afterthought.
* Institutional channels (a museum, a national archaeology body) as well as
  individuals.

**No:**

* Channels with no datable subject — pure commentary, reaction, or news about the
  present.
* Content presenting pseudo-archaeology as fact. Debunking *of* it is welcome and
  well represented.
* A channel whose identity cannot be established. One submission was declined
  partly on these grounds: it named a real presenter, but no handle without a
  numeric suffix existed for her. This directory attributes work to named
  people, so an unverifiable identity is disqualifying on its own.

Every rejection is written up as a closed issue labelled
[`declined`](../../issues?q=label%3Adeclined), with the evidence and the clause
it falls under. Four so far. Each one also names who already covers the same
subject properly, because the objection is always to the claims, never to the
topic — Göbekli Tepe, the Sphinx, Atlantis and precolonial Africa are all in the
directory, covered by archaeologists.

**Judgement calls** get recorded rather than hidden. If a period is your reading
rather than something the video states, say so in `notes`. If a place stands in
for a whole region, say that too. Roughly a tenth of the index has no place at
all, because the subject genuinely has no single site — those items filter by
time but never appear on the map, and that is correct behaviour, not a gap.

## What `verified` means

`verified=yes` means the **link, title, creator and upload date** are confirmed
against the platform. It does **not** mean anyone watched the video to check the
period and place. Those stay editorial, which is exactly why a human reviews
every bot-opened pull request.

## TikTok, Instagram and Facebook

TikTok permalinks can be submitted like YouTube ones: its oEmbed endpoint needs
no key and rejects a fabricated id, so the bot can verify a link a human
supplies.

What no public API offers is **discovery**. TikTok has no per-account feed —
`tiktok.com/@user/rss` is the app shell, not a feed — so a creator's catalogue
cannot be swept the way `tools/refresh_feeds.py --deep` sweeps YouTube. TikTok's
own Display API only reads the account that authorised your app, and the
Research API needs an approved application. Meta's reel permalinks are behind a
login wall entirely.

So for a short-form-first creator: record their profile on the creator row, and
add items one permalink at a time. It is manual by necessity, not by choice.

## Adding a place

Places live once in [`data/places.csv`](data/places.csv) and are referenced by id,
so coordinates are not repeated across twenty videos about Pompeii.

```csv
id,name,lat,lon,country,wikidata
lerna,Lerna,37.5583,22.7167,Greece,Q1362321
```

Do not type coordinates from memory — that is how a marker ends up in the wrong
county. Look them up:

```bash
python3 tools/geocode.py "Lerna, Argolis, Greece"
```

`wikidata` is optional — leave it blank rather than guessing a Q-number.

## Removing yourself

If you are a creator and would rather not be listed, open an issue saying so and
we will remove the rows. No justification needed.

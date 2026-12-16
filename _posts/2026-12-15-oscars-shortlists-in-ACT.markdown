---
layout: post
title: "A Shortlist Is Not a Nomination."
subtitle: "The Academy announced its 99th Oscars shortlists. ACT knew the difference before the data existed, then broke in exactly the place that difference creates."
date: 2026-12-15
tags: [ai, claude, "product development", hcgi, oscars]
thumbnail-img: /assets/img/posts/act-shortlist-sq.jpg
cover-img: /assets/img/posts/act-shortlist-header.jpg
share-img: /assets/img/posts/act-shortlist-og.jpg
excerpt: "The Academy's 99th Oscars shortlists landed today: twelve categories, 170 titles, none of them nominees. Getting them into ACT the same day meant checking where the data really comes from, keeping a weaker claim weak, and catching a tab that vanished in the only window it exists for."
---
*This post is a dispatch in the ACT development series on [The Geek Speaks](https://thegeekspeaks.io), out of order because the Academy doesn't wait for my publishing schedule.*

- Part 1: ["I Was the Conductor. AI Was the Orchestra."](https://thegeekspeaks.io/lauch-of-act/)
- Part 2: ["The Stage Was Built Before the First Note."](https://thegeekspeaks.io/act-the-infrastructure/)
- Part 3: ["Every Player Had to Audition First."](https://thegeekspeaks.io/act-the-data/)

Today the Academy told the world who's still in contention for a dozen categories —
Documentary, International Feature, the below-the-line crafts like Score, Sound, and
Visual Effects — weeks before the real nominations narrow the field in January.
Twelve categories, 170 titles between them. None of them are nominees. All of them
are close.

I wanted that list inside [Awards Ceremony Tracker](https://awardsceremonytracker.com)
the same day it existed. Which meant answering a question before writing a line of
the feature: where does this data actually come from?

## No, checking the API schema isn't optional.

The instinct is to assume the same pipeline that handles real nominations handles
this too — OscarBase, the free API that's carried every real Oscar nomination back
to 1927 without a hiccup. It doesn't. Its own `Nomination` schema has exactly one
flag: `winner`, true or false. No concept of a shortlist stage at all. That's not a
guess; that's reading the schema directly.

The Academy's own official database was the next candidate, and it's walled off the
same way it's walled off every other automated attempt at it: a 403 from Akamai,
every time, no matter how the request is dressed up. Same finding as every earlier
post in this series — a claim that data exists somewhere isn't the same as data you
can actually use.

What was left: a single trade journalist's own writeup, published the day of the
announcement, transcribed by hand into the app. Not glamorous. Correct, and the only
thing that was actually true that day — which, this far into the series, is the
whole pattern. Manual entry isn't the fallback here. It's the plan, same as it's
been for every ceremony where the automated version doesn't hold up.

## Keeping a weaker claim weak.

The harder design question wasn't where the data comes from. It's what happens to
it once it's in.

A shortlisted film isn't a nominated film. It's earlier, weaker, and — for anything
but the title-only crafts — anonymous: the Academy doesn't name a shortlisted
*person* even in a category like Score, where every real nomination eventually goes
to a composer. Folding shortlist entries into the same table as real nominations
would have quietly upgraded every one of them the moment real nominations land in
January and have to coexist with the shortlist data already sitting there.

So they don't share a table. A shortlist entry is film-only, kept in its own place,
built so it can never be read as a nomination by anything downstream — not the gaps
list, not the coverage dashboard, not the prediction tracking the whole app exists
to support. The distinction isn't a UI label. It's a different claim, structurally,
all the way down.

## The bug was the feature, breaking itself.

Here's the part I want to be straight about. The whole point of a shortlist tab is
to be useful in the gap between "the shortlist exists" and "real nominations exist"
— that exact window, today, is the only time it matters. I turned it on, checked it
myself, and it wasn't there.

The tab's visibility check had been written to look at the same real-nomination
count every other ceremony tab uses to decide whether it has anything to show. For
the Oscars, right now, that count is zero — the real nominations don't land until
January. So the one tab that exists *specifically* for the zero-real-nominations
window was checking for real nominations before it would show up. It disappeared in
the only moment it was supposed to appear.

Found it the way every real bug in this series gets found: by actually using the
thing, the day it mattered, not by trusting that tests passing meant the feature
worked. The tests were green. The feature was invisible. Both were true at once,
which is exactly why "the tests pass" and "it works" stay two different sentences
in every post in this series.

## What came after, unprompted.

Once the export existed — a Letterboxd-importable list of what you haven't seen
yet, for one ceremony, one season — a more interesting ask showed up on its own:
not just my own gaps, the *whole slate*. Every real nominee, watched or not, one
clean list, ready to become the definitive import for anyone else who wants it.
That's a different use case than "help me catch up" — it's "let me be the source" —
and it's gated to the one account that's actually asking for it, checked on the
server, not just hidden behind a UI toggle someone could route around.

The same switch now exists for the shortlist, worded carefully enough that nothing
it generates ever calls a shortlisted film "nominated." A distinction that started
as a database design choice turned into a sentence-level rule, enforced everywhere
the text gets generated.

## What this means for you.

None of this shipped because a ticket said "handle ambiguous data correctly." It
shipped because every claim — an API's schema, a walled-off database, a visibility
check that looked right until it ran on the one day it mattered — got checked
against what was actually true instead of what should have been true. That's the
same discipline whether the stakes are an awards app or a system a few million
people depend on: find out what's actually there, keep a claim the strength it
actually earned, and go look the day it matters, not the day it's convenient.

If you're weighing whether an AI-built feature is trustworthy enough to ship, that's
the real test — not whether it compiles, whether someone used it for real, the day
it counted. [Email me](mailto:robbie@hcgi.io) if you're working through that same
question for your own product.

## The receipts.

- **12** Oscar shortlist categories tracked, the day they were announced
- **170** shortlisted titles, **168** matched to a real film (98.8%). The two that
  didn't are both *Wuthering Heights*, whose title on TMDB has curly quotes baked in.
  Reported as unresolved, not forced
- **0** — real Oscar nominations in the system right now; the exact gap this
  feature exists for
- **1** real bug, caught by using the feature the same day the news did, not by a green test suite
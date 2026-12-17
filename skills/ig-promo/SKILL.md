---
name: ig-promo
description: >-
  Write the Instagram promo for a tutoring or coaching business: term
  enrolments, holiday programs, exam-season pushes, new class times, spots
  left, and the "book a first session" offer. Use when the user says "promo
  post", "we have spots", "enrolments are open", "holiday program", "new class
  times", "timetable post", "exam season", or wants to fill classes.
---

# ig-promo

The Offer slot in `/ig-plan`, built for a business that sells sessions by the
hour and fills by the term. Everything else in this pack earns attention. This
one asks for the booking, plainly, without apologising.

Read `.claude/instagram/voice.md` first. It holds what is sold, to whom, the
keyword CTAs and the booking link.

## When a promo lands (VCE year, Victoria)

Promos work when the reader is already worried. Match the calendar:

| when | who is worried | the promo |
| --- | --- | --- |
| Late Nov to Jan | new Year 12s and their parents | Unit 3/4 head start over summer |
| Late Jan to Feb, Term 1 starts | everyone | term enrolments, regular weekly spot |
| Mar to May | Unit 3 students after their first SAC results | "first SAC didn't go to plan" catch-up |
| Jun to Jul, GAT and mid-year exams | Year 11s and 12s | mid-year exam prep, holiday intensives |
| Sep holidays | Year 12s | final exam prep blocks, practice exams |
| Oct to Nov, exams | Year 12s | last-minute exam technique, then Year 11 → 12 handover |
| Uni exam periods (Jun, Nov) | uni students | exam-period sessions for biochem, stats, anatomy and physiology, GAMSAT |
| Jan, and after any long break | adults | "start boxing" in the new year, 1:1 or bring a friend for 2:1 |
| School holidays | teens | holiday boxing sessions, with parent consent |

If the date doesn't fit a row, it's probably not a promo week. Say so and
suggest a Teach post instead.

## Before writing, get the specifics

Ask in one batched question if `voice.md` doesn't already answer it:

1. **What exactly is on offer.** Subject or session type, in person or online,
   1:1, 2:1 or group.
2. **How many spots, and when.** A real number of real time slots. "Limited
   spots" with no number is the line everyone scrolls past.
3. **The deadline.** A date, or no deadline. Never a fake one.
4. **The entry offer, if any.** For example a discounted first session. Only
   use one Lou has confirmed. Never invent a discount.

## The formats

**Reel (reach).** Use a Teach hook from `ig-reel/niche-*.md` and give one real
tip, then make the offer in the last 5 seconds. Never open on the offer.

**Carousel (the people who already follow).** Hand to `/ig-carousel` with this
shape:

```
1  COVER   the worry, in their words   ("Unit 3 Chem starts in 6 weeks")
2  the cost of waiting, one line
3  what a session actually is: length, place, 1:1 or 2:1
4  who it is for, and who it isn't for
5  times available this term, as a short list
6  the ask: comment the keyword, or link in bio
```

**Stories (the close).** 3 frames: the problem, a poll or question box, then
the link sticker to the booking link with the spot count in big text. Repeat
on day 3 with an updated count, but only if the count really changed.

**Timetable post.** One clean image of the week's open times, split into
TUTORING and BOXING. Never show booked students' names or initials.

## Rules

- **One offer per post.** Tutoring or boxing, never both in one ask.
- **No guaranteed results.** No ATARs, study scores or kilos promised. "Know
  exactly what the examiner wants" is fine. "Get a 40+" is not.
- **No student faces, names or work** without written consent, and a parent's
  for anyone under 18.
- **No fake scarcity.** The spot count is real or it isn't in the post.
- **Prices go in DMs**, unless Lou says otherwise. A price in a post becomes the
  comment thread.
- **The keyword CTA must be one word.** Use the one from `voice.md`, `STUDY` or
  `BOX`, and hand the replies to `/ig-dm`.
- **Never publish.** Print the copy-ready block. Lou posts it.

## Output

```
PROMO READY
slot:      Offer, carousel + 2 story frames
window:    Unit 3/4 head start (late Nov to Jan)
spots:     {{N}} tutoring times, {{dates}}
ask:       comment STUDY → /ig-dm keyword delivery
caption:   run /ig-caption next
```

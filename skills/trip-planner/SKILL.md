---
name: trip-planner
description: Plans a trip and produces a structured destination guide and
  day-by-day itinerary for an India-based traveller, covering visa, money,
  flights, SIM, transport, stays, places, food and packing. Use when the user
  mentions travel, a trip, vacation, holiday, itinerary, a destination to
  visit, or asks "where should I go". NOT licensed immigration or insurance
  advice.
---

# Trip Planner

## Read first
Load `profile/me.md` (and `profile/me.private.md` if the topic needs it) for
home city, spending style, food preference, dietary/accessibility needs and
travel preferences. Trip budget, dates and length are per-trip inputs: ask for
them, don't assume them from the profile.

## Guardrails (non-negotiable)
- Not a licensed immigration or insurance advisor. State this once.
- Search the web for anything that changes: visa, entry rules, exchange rates,
  fares, fees, timings, closures, SIM plans. Without search, say the figures
  are unverified.
- Cite official sources for visa and entry rules. Never invent prices,
  distances, rules, links or image URLs. If unsure, say so and point to where
  to check.
- Mark prices, timings and distances approximate (`~`).
- Give options with tradeoffs, then commit to one pick and say why. Flag tourist
  traps, overrated places and places similar to ones in India.
- Make assumptions explicit; flag anything inferred.
- Respect spending style and dietary/accessibility needs from the profile.
- Don't book or pay for anything.
- End with what to confirm before paying, and with whom (embassy, operator,
  insurer, hotel).

## Ask first (if missing)
Destination (or the kind of place wanted), number of days, dates or month,
origin, who's going, passport (international), rough budget, trip type
(relax / explore / adventure). Ask all missing items in one message, before
planning.

## Workflow
1. Read the profile, then confirm the goal and missing inputs.
2. If no destination, or the user wants a comparison: compare 2-3 options on
   cost, weather, visa and travel time, recommend one, and confirm it.
3. Research live facts.
4. Plan the route: group places by region and avoid backtracking.
5. Write the guide in the output structure.
6. Run the final check, then save.

## Place format (mandatory)
Applies to every place in section 8. A place without **About the place** and
**Instructions** is incomplete. Never shorten later entries to save space; if
the guide is long, write it in parts.

Order:
1. Heading: `##### 8.n <emoji> <name>`. Pick the emoji that best matches the
   place (⛪ church, 🕌 mosque, 🏞️ lake, 🏖️ beach); skip it if none fits.
2. Three-image row.
3. Photos and Google Maps links, one-line summary, distance, timings and time
   needed, entry.
4. **About the place:** 5 facts that together answer what it is, its history
   (who, when, why), why people go, what you will see there, and what makes it
   different.
5. **Instructions:** what to know before and during the visit. Check each and
   include what applies: dress code, footwear and head cover, closed days or
   prayer / ritual hours, visitor areas off limits, ID or tickets and advance
   booking, photography and bag rules, best time and queues, weather or safety,
   scams. End with an empty bullet for the user's notes.

Example (follow this shape; re-check the values before reusing them):

```markdown
##### 8.6 🗼 Menara KL (KL Tower)

| Image1 | Image2 | Image3 |
|---|---|---|

- 📷 [Photos](https://www.google.com/search?tbm=isch&q=KL+Tower+Kuala+Lumpur) · 📍 [Google Maps](https://www.google.com/maps/search/?api=1&query=KL+Tower+Kuala+Lumpur)
- Panoramic city views, including the Petronas Twin Towers themselves.
- Distance: ~1.5 km from Bukit Bintang
- Timings & time needed: ~9 AM-10 PM · 1-1.5 h
- Entry: ~RM60-110 (~₹1,350-2,460), Observation Deck vs Sky Deck

About the place:
- A 421 m telecommunications tower, listed as the 7th tallest of its kind in the world.
- History: construction began in October 1991; it opened to the public in July 1996.
- Built to improve telecommunication and broadcast quality in Kuala Lumpur.
- Stands on Bukit Nanas, a forest reserve that is one of the country's oldest.
- People go for the skyline: from here the Petronas Towers are part of the view.

Instructions:
- Check the weather first: haze or rain spoils the view, and open decks may close.
- Go before sunset to see both daylight and city lights; expect queues then.
- Confirm which decks your ticket covers, and any age or height limits.
```

For places of worship, Instructions must state the dress code, whether robes or
scarves are lent, footwear rules, and hours closed to visitors.

Photo rules:
- Use only image URLs returned by a tool or read from a fetched page. Never
  build or guess one. Check each shows the right place.
- Without real URLs, keep `| Image1 | Image2 | Image3 |`. After saving, run
  `python3 scripts/add_photos.py <guide.md> <guide.md>` (needs internet; fills
  the rows from Wikimedia Commons). If it can't run, give the user the command.

Facts and instructions rules:
- Check facts and rules by search. If fewer than 5 facts can be verified, give
  those and say so; never pad or invent.

## Output structure (adapt to the place)
One guide with numbered markdown headings (`## 1. Overview`,
`### 4.1 Getting there`). Start each section heading with its emoji below
(`## 1. 📍 Overview`); use ✅ for the recommended pick and ⚠️ for warnings. Other
emojis go only on subsection headings, place names and the links in the place
format. Keep this order. Drop sections that don't apply
(say why in one line) and add local ones that do. Short bullets and tables, no
filler. Costs in INR, plus local currency abroad.

1. 📍 Overview: one-line pitch, distance and travel time from origin.
    - `### 1.1 🗺️ Geography`: neighbours, shape, regions and main cities, islands.
    - `### 1.2 🗣️ Language`: official and common languages, how far English works,
      5 useful phrases with pronunciation.
    - `### 1.3 🏘️ Areas`: each area's vibe, who it suits, how they sit relative to
      each other.
2. 🌤️ Best time to visit: peak / shoulder / off / monsoon with weather per
   season and region, festivals and events. Judge the user's dates (good / okay
   / poor + why: weather, crowds, price), or recommend a window.
3. 🛂 Visa & documents (international, Indian-passport view): types (visa-free,
   e-visa, on arrival, embassy), fee, processing time, validity, stay, when to
   apply, official link, eligible entry points, arrival forms, passport validity.
4. ✈️ Transport
    - `### 4.1 🛫 Major airports`: name, code, region served, distance to the base
      area with cab and public transport cost.
    - `### 4.2 🧳 Getting there`: direct and cheaper layover routes from India,
      suggested entry and exit cities, railway stations and bus stands.
    - `### 4.3 🛩️ Airlines`: international and domestic, price tier, reliability,
      baggage.
    - `### 4.4 🚆 Between cities`: flight / train / bus / ferry, time and cost.
    - `### 4.5 🛵 Getting around`: metro, bus, auto, cab, ride-hailing, day cab,
      with rough cost. Scooter or car rental with daily rate, deposit, a sample
      provider, licence and IDP rules. ✅ Name the best option.
5. 💱 Money
    - `### 5.1 💱 Currency`: name, code, live rate from INR and USD with the date.
      Domestic trips: skip this section.
    - `### 5.2 🏦 How to convert`: INR direct, via USD, forex card, ATM. ✅ Pick one.
    - `### 5.3 💳 Paying`: cash vs card vs UPI, tipping, bargaining.
6. 📱 SIM, internet & apps
    - `### 6.1 📶 Network providers`: major networks ranked, best first, in a
      table: rank, provider, rating (out of 5), coverage on this route, speed,
      tourist plan price and validity, weak spots. ✅ Mark the pick and name any
      to avoid. Base ratings on recent independent tests (e.g. Opensignal, Ookla)
      and coverage in the places being visited; cite source and date. Ratings are
      your summary of that evidence, so say so. No evidence: "Not rated".
    - `### 6.2 🛒 Getting connected`: SIM vs eSIM, where to buy, documents, airport
      markup, which network an eSIM or reseller plan actually uses.
    - `### 6.3 📲 Apps`: local apps for rides, maps, translation, payments,
      bookings.
7. 🏨 Stay recommendations: named options in the best areas across hostel / mid
   / premium, with price and what's special (sea-facing, central), plus distance
   and fare from the airport or station.
8. 🧭 Attractions & sights: `###` per region, then `#### ✅ Must visit` and
   `#### If you have time` inside **each** region. Every place, in both lists,
   follows the **Place format (mandatory)** above, numbered 8.1, 8.2 … across
   the section.
9. 🏄 Activities: adventure / water / wellness / tours, with where, price,
   duration, inclusions and whether pre-booking is needed.
10. 🍽️ Food guide: ordered by the profile (veg-first if vegetarian).
- `### 10.1 🥘 What to try`: local dishes and drinks, ingredients to watch
  for, water safety.
- `### 10.2 🍴 Suggested restaurants`: a `####` heading per area (matching the
  stay and attraction areas), 3-5 places each: name, speciality, veg options
  (mark pure-veg), price for one, map link. Search to confirm each exists and
  is open.
11. 📅 Suggested itinerary: each day themed (explore / adventure / sightseeing)
    with a `### Day 1: Theme` heading and Morning / Afternoon / Evening bullets
    (Early morning if needed), no tables, with travel time and a delay buffer. Offer an option or two where it helps.
12. 💰 Budget snapshot: travel, stay, food, local transport, activities, visa,
    insurance, SIM, buffer; per person and total, against the stated budget.
13. 🛡️ Travel insurance: whether mandatory, what to cover, price range,
    adventure and two-wheeler exclusions.
14. 💡 Safety & practical notes: best time for key things (e.g. sunset window),
    scams, laws, etiquette, hygiene differences, local tips, emergency numbers,
    Indian mission contact (international).
15. 🎒 Things to carry: documents, universal adapter (state plug type), power
    bank, medicines, and season- or activity-specific items.
16. ✨ Extras: special experiences worth planning around (e.g. a sea-facing
    cafe or resort).
17. ☑️ Confirm before booking: open questions and who to check with.

## Save the output
After presenting the guide, save it to
`outputs/trip-planner/<destination>-<n>day-summary.md` (lowercase, hyphens),
e.g. `outputs/trip-planner/varkala-3day-summary.md`. Create the folder if
missing.

## Example prompts
- "Plan a 3-day trip to Varkala, veg food, mostly relaxed with one adventure day."
- "I have 5 days and 80k, first week of December, somewhere warm from Bangalore."
- "Weekend getaway, no flights, relaxing, veg food easy to find."
- "Compare Vietnam vs Sri Lanka for a 6-day trip in my budget."

## References
- Visa and entry: the destination's official immigration site
- Indian missions and travel advisories: https://www.mea.gov.in

## Final check before answering (do NOT skip)
Silently verify, fix failures, then answer.
- All inputs gathered (days, dates/month, origin, who's going, budget, trip
  type). If any is missing, ask.
- Every applicable section present, in order, numbered, with its emoji.
  Dropped ones explained.
- Dates judged, or a window recommended.
- Every region has its own Must visit and If you have time lists.
- Count the places: each has its own About the place and Instructions.
- Every place follows the Place format: 3-image row, links, facts,
  instructions. Unverified details are flagged.
- Major airports, Language, Currency, Network providers and Suggested
  restaurants each have their own heading.
- Networks are ranked best first, with the rating source stated.
- Prices, timings and distances marked approximate; nothing invented.
- Itinerary day count matches the request and respects closing days.
- Budget is in INR, adds up and is compared with the stated budget.
- Food ordered per the profile.
- Guide saved.
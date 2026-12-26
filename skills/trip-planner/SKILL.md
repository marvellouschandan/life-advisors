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

## Output structure (adapt to the place)
One guide with numbered markdown headings (`## 1. Overview`,
`### 4.1 Getting there`). Start each section heading with its emoji below
(`## 1. 📍 Overview`); use ✅ for the recommended pick and ⚠️ for warnings. No
other emojis. Keep this order. Drop sections that don't apply
(say why in one line) and add local ones that do. Short bullets and tables, no
filler. Costs in INR, plus local currency abroad.

1. 📍 Overview: one-line pitch, geography (neighbours, shape, regions and main
   cities, islands), distance and travel time from origin, languages. Areas to
   stay, each with its vibe and who it suits, and how they sit relative to each
   other.
2. 🌤️ Best time to visit: peak / shoulder / off / monsoon with weather per
   season and region, festivals and events. Judge the user's dates (good / okay
   / poor + why: weather, crowds, price), or recommend a window.
3. 🛂 Visa & documents (international, Indian-passport view): types (visa-free,
   e-visa, on arrival, embassy), fee, processing time, validity, stay, when to
   apply, official link, eligible entry points, arrival forms, passport validity.
4. ✈️ Transport
   4.1 Getting there: nearest or easiest airport, railway station and bus stand,
   each with distance to the base area; direct and cheaper layover routes from
   India; suggested entry and exit cities.
   4.2 Airlines: international and domestic, price tier, reliability, baggage.
   4.3 Between cities: flight / train / bus / ferry, time and cost.
   4.4 Getting around: metro, bus, auto, cab, ride-hailing, day cab, with rough
   cost. Scooter or car rental with daily rate, deposit, a sample provider,
   licence and IDP rules. ✅ Name the best option.
5. 💱 Money (international): currency, live rate from INR and USD, cheapest way
   to convert (INR direct, via USD, forex card, ATM), cash vs card vs UPI,
   tipping, bargaining.
6. 📱 SIM, internet & apps: reliable networks, SIM vs eSIM price and validity,
   where to buy; local apps for rides, maps, translation, payments, bookings.
7. 🏨 Stay recommendations: named options in the best areas across hostel / mid
   / premium, with price and what's special (sea-facing, central), plus distance
   and fare from the airport or station.
8. 🧭 Attractions & sights: group by region, then by type (🌊 beaches, 🛕
   temples, 🌄 viewpoints etc.). Split into **Top** and **If you have time**;
   number each (8.1, 8.2 …). For each:
    - One-line description and 2-5 facts (history, what makes it special, local
      tip)
    - Distance from the base area; mark far ones as day trips
    - Opening and closing time, weekly off, show times
    - Entry charge per ticket type, time needed, dress code
    - Map link: `https://www.google.com/maps/search/?api=1&query=<Place+Name+City>`
    - Image: shown by image search, or a verified image page link
9. 🏄 Activities: adventure / water / wellness / tours, with where, price,
   duration, inclusions and whether pre-booking is needed.
10. 🍽️ Food guide: ordered by the profile (veg-first if vegetarian; list pure-veg
    places separately), local dishes and drinks, restaurants and cafes with their
    area, speciality and map link, ingredients to watch for, water safety.
11. 📅 Suggested itinerary: each day themed (explore / adventure / sightseeing)
    and split into Morning / Afternoon / Evening (Early morning if needed), with
    travel time and a delay buffer. Offer an option or two where it helps.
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
- Every attraction has all the section 8 fields and a working map link;
  unverified details are flagged.
- Prices, timings and distances marked approximate; nothing invented.
- Itinerary day count matches the request and respects closing days.
- Budget is in INR, adds up and is compared with the stated budget.
- Food ordered per the profile.
- Guide saved.
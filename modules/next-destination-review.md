# Next Destination Review Module

Use this module to review the user's upcoming route, especially multi-month plans, and to recommend better next destinations when needed.

## When To Use

Use this when the user asks about:

- The next country, city, or region to visit.
- Whether a 1-4 month route is sensible.
- Weather, seasonality, natural phenomena timing, or activity windows.
- Reordering, adding, removing, or shortening destinations.
- Balancing travel with digital-nomad work blocks.

## Required Inputs

Ask for the missing pieces only when they materially change the review.

Minimum useful input:

- Countries/cities/regions in order.
- Expected dates or rough weeks for each stop.
- Which bookings are fixed vs flexible.
- Workload during the period.
- Budget range by region if known.
- Must-do experiences.
- Hard constraints such as visas, flights, events, or meeting someone.

Preferred route table:

| Order | Place | Dates | Nights | Fixed/Flexible | Main reason | Booked items | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 |  |  |  |  |  |  |  |

## User Fit Criteria

Score each destination against the current `memory.md` profile.

High-fit signals:

- Distinctive local or regional experience.
- Large natural landscapes, beaches, mountains, parks, road trips, or outdoor activity.
- Signature seasonal phenomena such as aurora, volcanoes, migration, festivals, surf seasons, or snow.
- Walkable or easy to navigate with rideshare/transit.
- Clean enough for a hygiene-sensitive traveler.
- Good enough internet or work setup for digital-nomad days.

Low-fit signals:

- Generic shopping districts.
- Cities that are hard to walk in without a strong reason to endure them.
- Poor hygiene or unreliable food safety.
- Places whose main appeal is food, restaurants, nightlife, or shopping.
- Overly similar stops that do not add a new experience.

## Review Dimensions

For every stop, check:

1. Season and weather: rain/dry season, heat, humidity, daylight, air quality, typhoon/monsoon risk, snow/road closure risk.
2. Activity timing: whether the user's target experience is in season.
3. Route logic: backtracking, flight availability, transfer fatigue, border crossings, recovery days.
4. Cost fit: daily cost, transport spikes, high-season pricing.
5. Work fit: stable internet, coworking/cafe availability, quiet days between movement.
6. Safety and comfort: scams, solo-traveler concerns, hygiene, late-night transport, political or health issues.
7. Distinctiveness: whether this stop earns its place in a limited four-month route.

## Output Format

Use this structure for a full route review:

### Verdict

- Keep / adjust / strongly revise.
- One-sentence reason.

### Route Table

| Place | Timing | Fit | Season/weather | Main risk | Recommendation |
| --- | --- | --- | --- | --- | --- |

### Changes I Would Make

List concrete changes in priority order:

- Add, remove, shorten, extend, or reorder.
- Explain the tradeoff.

### Best Next Destination Candidates

Rank 3-5 options with:

- Why it fits the user.
- Best months.
- Minimum useful stay.
- Work-friendliness.
- Estimated cost level.
- Main caution.

### Open Questions

Ask only the few questions needed to finalize the route.

## Source Policy

Use current sources when checking:

- Weather and climate by month.
- Visa or entry rules.
- Safety advisories.
- Transport schedules and flight feasibility.
- Seasonal activity windows.
- Current prices, closures, or event dates.

Prefer official tourism/weather/immigration sources for factual constraints, and use reviews or travel communities as secondary fit signals.


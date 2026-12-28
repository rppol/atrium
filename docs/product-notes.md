# Atrium: product notes

Why the system is shaped the way it is, what the catalogue data looks like, and what is
not solved.

## Agent roles and limits

Three agents work with the user. Each has a written scope and written limits. The source
is [`kb/raw/policy-ai-agent-scope.md`](../kb/raw/policy-ai-agent-scope.md).

| | Iris | Nova | Atlas |
|---|---|---|---|
| Title | AI Guide | AI Interior Designer | AI Sales Advisor |
| Does | takes the request, asks blocking questions, routes | layout slots and size budgets | finds real products for the slots |
| May not | name a product or propose a layout | pick products | design or move anything |

All three move the user toward going ahead. None of them has a reason to reject the plan,
so there is a fourth agent whose only job is to re-check: `fit-auditor`.

That role paid for itself early. The layout validator once skipped two of its rules when
it was given product SKUs instead of semantic ids, and returned `pass` on a layout with a
13 cm gap between sofa and table. An agent found the bug by using the system.

## Fit in the room and fit on the route

"Does the sofa fit the room" is easy. "Can the sofa reach the room" is a route problem
across doors, corridors, right-angle turns, and lift cars. An item can pass the first
check and fail the second. It is the check a shopper normally has to do alone.

Three results from the real floor plan in `data/home.json`:

- A 218 x 95 x 84 cm three-seat sofa fits the living room. It gets there only if it is
  carried on its side through the 90 cm entrance.
- The same sofa cannot reach a bedroom in the same flat. No orientation clears the 75 cm
  internal door.
- A 300 cm sectional never leaves the lobby. It does not fit the 218 x 208 cm lift car.

None of that is visible in a product listing.

The two checks use different dimensions. `check_fit` uses the assembled size.
`check_access_path` uses the carton size where the listing gives one. If you swap them,
a flat-pack wardrobe is rejected for a hallway it would pass, and a rigid sofa is accepted
for a door it cannot clear.

## Catalogue dimension quality

A fit answer is only as good as the dimensions behind it. This is the first capture of 75
amazon.sa furniture listings, after parsing. The capture has since grown to 465.

| | count |
|---|---|
| Dimensions stated with explicit axis labels | 57 |
| Parsed from an unlabelled field (axis order ambiguous) | 9 |
| Self-contradictory across fields | 3 |
| No dimensions at all | 6 |
| Physically impossible for their category | 2 |
| Wrong product category entirely | 10 |
| Usable for a confirmed fit claim | 57 of 75 (76%) |

The two 57s are a coincidence, not the same set. Eight `stated` items are unusable (wrong
category or impossible size), and eight `parsed` items are usable.

The failure modes:

- **Unit drift.** `1.05D x 2.2W x 0.83H Meters`, `104.5D x 170W x 82.5H centimeters`,
  `50 Inches`, and `495 mm`, sometimes within one listing.
- **Self-contradiction.** One sofa states `104.5 x 170 x 82.5` in the labelled field and
  `101.6 x 168.9 x 81.2` in the bare one. Three wardrobes disagree by over 40 cm.
- **Axis-order ambiguity.** The unlabelled `Item Dimensions` field is D x W x H on some
  listings and W x D x H on others.
- **Wrong axis labels.** A "standing floor lamp" is listed as `154D x 8.2W x 40.2H`. The
  154 is the height. The label says depth.
- **Category pollution.** A search for "coffee table" returns Philips coffee machines.

A system that assumes clean input is confidently wrong on about a quarter of that capture.

## Design decisions

- **The model proposes, geometry decides.** No agent decides whether something fits.
  `app/geometry.py` is deterministic Python behind a tool call. Agents can only ask it.
- **`dims_confidence` travels with every number**: `stated`, `parsed`, `conflicted`, or
  `missing`. An item with no dimensions returns `unverified`, never `pass`.
- **A rule that did not run has not passed.** If the role of an item cannot be determined,
  the whole layout is `unverified`.
- **Evaluation is split by decidability.** Ground-truth scenarios run in CI with no model:
  geometry, catalogue provenance, and plan limits. A model grades only the parts that need
  judgement.

## Not solved

- **Arabic and right-to-left text.** Retrieval and parsing are English only.
- **Vendor feeds.** The catalogue is a capture of public amazon.sa listings.
- **Photoreal images.** Nova outputs validated slots, and `viz/render.py` draws them as a
  plan, an isometric view, and an OBJ model.
- **Checkout.** Left out on purpose. Agents may not buy anything.
- **Stairs and routes over several floors.** The engine models lifts, corridors, turns,
  and doors.
- **Tilting at corners.** The turn model assumes that the item stays horizontal, and movers
  tilt. A turn failure means that a person should look at it, not that it is impossible.

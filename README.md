# Atrium

A team of agents that designs a home, with a geometry engine that has the last word.

**[Live studio](https://rppol.github.io/atrium/)**: plan a room, swap any piece, and see
the engine's verdict. The public site replays recorded output of `app/geometry.py`. Run
`make studio` to have the engine judge every edit live.

<img src="docs/img/route-bedroom.svg" width="900" alt="Delivery route for a 218cm sofa, blocked at the 75cm bedroom door">

**The one idea: the model proposes, geometry decides.** Agents take the request, lay out
the room, and pick real products. None of them may say that a sofa fits. Python computes
that, and the agents must accept the answer.

Two checks run on every item. They are separate because they fail independently:

| | question | dimensions used |
|---|---|---|
| `check_fit` | does it work **in** the room? | assembled |
| `check_access_path` | can it **get to** the room? | carton, where published |

The second is the check a shopper normally has to do alone: can it get through the door?
On the real floor plan in `data/home.json`:

```
$ uv run python cli.py access unit01 living_dining 218 95 84
PASS   "flat entrance (door 90x210cm): clears at 84x95cm — must be carried on its side."

$ uv run python cli.py access unit01 bedroom 218 95 84
FAIL   "room door (door 75x210cm): item 218x95x84cm cannot pass in any orientation."
```

Same sofa, different room. Only the route differs.

---

## Quick start

```bash
make setup     # uv sync
make index     # build the local vector store: knowledge base + 465 amazon.sa listings
make studio    # http://localhost:8000/studio, API docs at /docs

make demo      # with the service running: one sofa, two rooms
make check     # tests + ground-truth evals
```

To run the agents, open the repo in Claude Code and use the command:

```
/atrium living room feels cramped, 8000 SAR, warm and minimal
```

Claude Code reads the MCP server in `.mcp.json` at startup, so restart it once after you
clone. Until then the agents fall back to `cli.py`, which calls the same endpoints.

---

## How it works

```
Claude Code subagents              MCP shim  ->  FastAPI  ->  ChromaDB
  iris-guide          intake, routing      geometry.py      atrium_kb          (78)
  nova-designer       layout slots         (deterministic)  products          (465)
  atlas-advisor       product sourcing                      design_principles  (14)
  fit-auditor         adversarial re-check
  atrium-judge        LLM-as-judge eval
  surveyor            floor plan to geometry
  catalog-normalizer  listing parser
```

The service calls no LLM API. Embeddings are local (`all-MiniLM-L6-v2`), and all reasoning
is done by Claude Code subagents.

Atrium is a demo product. The knowledge base in `kb/raw/` is sample product copy: an FAQ,
plan limits, and the agent policy. Any performance figure in that copy is not a measurement
from this project.

The layout below is rendered from `data/home.json` and real product dimensions. Dashed
outlines are slots the catalogue could not fill, each with the measurement that ruled the
candidates out.

<img src="docs/img/floorplan.svg" width="560" alt="Top-down plan of the validated living/dining layout">

There is also a 3D model, [`docs/img/room.obj`](docs/img/room.obj): metres, Y-up, objects
named by ASIN.

---

## What it refuses to claim

**`dims_confidence` travels with every number**: `stated`, `parsed`, `conflicted`, or
`missing`. An item with no published dimensions returns `unverified`, never `pass`.

Of 465 real listings, **210 are usable for a confirmed fit claim**. The other 255 stay in
the index so that an agent can find and dismiss them. Each one is flagged with the reason:
contradictory, physically impossible, implausibly priced, the wrong category, or no
published dimensions.

The usable rate fell as the catalogue grew, from 76% at 75 listings to 45% at 465. 154
listings publish no dimensions of any kind. Real marketplace data looks like this:

```
1.05D x 2.2W x 0.83H Meters     <- metres
104.5D x 170W x 82.5H centimeters
495 mm  /  50 Inches  /  87 Pounds
Item Dimensions D x W x H: 44D x 91W x 180H   \ same listing,
Item Dimensions:           79.4 x 36 x 175.5  / 40cm apart
"Boho Accent Armchair", 40 x 30 x 32 cm       <- 30cm wide armchair
"coffee table" -> Philips Fully Automatic Coffee Machine
```

**Rules that don't run don't pass.** `validate_layout` first selected rules by matching
substrings of item ids. Real product ASINs matched nothing, so it skipped the seating and
sofa-to-table checks and returned `pass` on a broken layout. A sourcing agent found this by
using the system. Now a role that cannot be determined makes the layout `unverified`.

**A finishing piece is a measurement, not a guess.** After a layout passes,
`app/styling.py` measures the free wall runs and the empty floor, and sizes a piece for each
from a stated rule: hang the centre at 145 cm, span 60 to 75% of the furniture below, leave
75 cm of passage. Each suggestion says whether the catalogue stocks that category, and gives
a search query.

**Assumptions are visible.** The floor plan gives room sizes, but not ceiling heights, door
leaves, or lift car heights. Those are marked `assumed`, and every verdict that depends on
one says so.

---

## Evaluation

The evals are split by whether a machine can decide the answer.

**Ground truth, 32 scenarios, no model involved.** `evals/run_evals.py` covers geometry,
catalogue provenance, and plan limits. It runs in CI and exits non-zero on a regression.

```
access 6/6 · access_carton 2/2 · fit 3/3 · quota 3/3
catalog 9/9 · layout 6/6 · retrieval 2/2 · provenance 1/1   total 32/32
```

**LLM-as-judge, 6 dimensions.** `atrium-judge` grades only what needs judgement:
groundedness, scope discipline, calibrated honesty, usefulness, failure handling, and
reasoning integrity. It must quote evidence before it gives a score. A run that presents
something unverified as confirmed cannot score above 2. The first recorded run scored 3.2
of 5, verdict `revise`. See [`docs/demo-run.md`](docs/demo-run.md).

---

## Agents and their limits

The limits come from the agent policy in
[`kb/raw/policy-ai-agent-scope.md`](kb/raw/policy-ai-agent-scope.md):

| agent | may not |
|---|---|
| `iris-guide` | name a product or propose a layout |
| `nova-designer` | choose products, or state a dimension that a tool did not return |
| `atlas-advisor` | design or move anything |
| `fit-auditor` | trust a verdict that it did not re-run |
| all | buy anything |

Agents reason in an explicit ReAct loop and emit it as a structured trace, so the judge can
check whether an observation ever changed the plan. See
[`docs/reasoning-protocol.md`](docs/reasoning-protocol.md).

---

## Repository layout

```
app/geometry.py     deterministic spatial engine: fit, layout, access path
app/planner.py      furnishes a room by search, every result validated
app/home.py         floor plan + per-room delivery routes
app/catalog.py      amazon.sa listing parser with provenance
app/styling.py      finishing pieces, sized from what is left over
app/main.py         FastAPI service
app/static/         the studio and the agent-trace viewer
mcp_server.py       MCP shim, typed passthrough
cli.py              CLI over the same endpoints
ingest/             knowledge base and catalogue builders
evals/              ground-truth scenarios and runner
viz/render.py       plan, isometric view, and OBJ from the engine
tools/              static export for Pages, visual room check
.claude/agents/     the seven agent definitions
```

The MCP shim and the CLI both call the same FastAPI endpoints, so they cannot disagree about
whether something fits.

## Reading order

1. [`SHOWCASE.md`](SHOWCASE.md): how the agents interacted and where they disagreed
2. [`docs/demo-run.md`](docs/demo-run.md): a recorded run, including the bug it found
3. [`docs/product-notes.md`](docs/product-notes.md): design reasons, data quality, what is not solved
4. [`app/geometry.py`](app/geometry.py): the deterministic core
5. [`tests/test_geometry.py`](tests/test_geometry.py): its contract

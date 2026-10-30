# Agent guide — Trispark

Scope: entire repository. **Trispark (Match3-Board)** is a portable **Godot 4.7** match-3 addon, not a complete game. CI uses **Godot 4.7.2**. The distributable code is `addons/trispark/`; no autoloads or external runtime dependencies are required.

## Start small: task router

Inspect the current authorized branch and `main`; check for user changes. Read the README and only the owning scripts, adjacent caller and relevant test before modifying code.

| Problem | Start here | Focused evidence |
| --- | --- | --- |
| Match detection, swaps, board lifecycle | `addons/trispark/src/match3_board.gd`, `src/modules/`, `src/configurations/` | `tests/test_movement_api.gd`, `test_diagonals.gd` |
| Piece identity, weighted generation, refill | `src/pieces/`, `src/cells/`, board configuration | `test_fill_animation.gd`, `test_runtime_session.gd` |
| Rules, input modes, highlighting, presentation | `src/tools/`, `src/ui/`, `src/modules/` | `test_movement_api.gd`, `test_isolated_integration.gd` |
| Signals and optional reactions | `src/events/`, `docs/EVENTS_AND_REACTIONS.md` | `test_event_api.gd` |
| Multiple boards, runtime state, pause | `docs/RUNTIME_INTEGRATION.md`, board ownership | `test_board_isolation.gd`, `test_runtime_session.gd` |
| Inspector or plugin registration | `addons/trispark/inspector/`, `plugin.gd`, `plugin.cfg` | Godot import and manual editor check |
| Visual behavior | `addons/trispark/demo/demo.tscn` | Run and interact with the demo in Godot |

Paths beginning `src/` in the table are under `addons/trispark/`. Use `rg` with a targeted pattern, not a full-repository dump.

## Preserve these invariants

- Keep public `Match3Board`, `Match3BoardConfiguration`, piece/cell classes, signals and scene Resource compatibility stable. Do not rename serialized fields or IDs casually.
- Board instances own their runtime configuration, state, queries and interaction lock. The board copies its configuration at startup; callbacks must not mutate shared presets or other boards. For sibling visual helpers, set the board reference explicitly.
- Fixed `random_seed` only reproduces a sequence with unchanged configuration, piece order and generator-call order; do not promise deterministic shuffles beyond that contract.
- Preserve the nine movement modes, three selection modes, three refill modes and optional reaction API. Test diagonals, gravity and rejection behavior when those paths change.
- Follow existing `Match3MovementAdapter`, animator, highlighter, line connector and `Match3Reaction` extension points rather than embedding game-specific effects or UI in core logic.
- Keep the addon independently installable by copying only `addons/trispark/`; demo assets are illustrative and must not become hidden dependencies for minimal use.
- Respect lifecycle cleanup and event order; avoid new global state, implicit cross-board references, unnecessary allocations per frame and broad formatting churn.

## Progressive validation

For a pure logic change: inspect and run its nearest `tests/test_*.gd` first (after project import). For code or serialized Resource changes, execute the repository's strict CI runner:

```sh
godot --version
python3 scripts/ci/run_tests.py --godot godot --timeout 60
```

The runner imports the project and selects the checked-in headless regressions; it is the source of truth for the current CI test set. For changes to drag, slide, highlight, animation or inspector UI, also test `addons/trispark/demo/demo.tscn` interactively: headless green does **not** prove the visuals or interaction. Check `.github/workflows/godot-regression.yml` before changing commands or engine pins.

## Completion contract

Deliver a minimal, reviewable diff, update relevant public docs/examples and add a regression for changed behavior. Honor explicit authorization to commit to `main`, recheck the current head first, never force-push and do not overwrite unrelated edits. Report what was verified, what was not run (including graphical/touch tests), and link the published commit.

## Feature contract and evidence

Before changing behavior, record a short contract in the task or review:

- Observable problem and acceptance example.
- Existing state owner, direct consumers and reusable native/addon mechanism.
- Smallest missing behavior; defaults, serialized fields, signals and compatibility affected.
- Focused reproduction, failure/cancel case and integration evidence.

Keep one writable owner for each state. Prefer an existing extension point to a
second manager; keep host-game policy outside the addon. A new shared abstraction
needs two concrete independent consumer scenarios, not two copies of one demo.
Trace actual instantiation, signal connections and teardown: a class name found
by search does not prove that the scene uses it.

Read branch/HEAD, source signatures and the nearest caller/test before trusting
old chat, roadmap or generated summaries. Use narrow searches and expand context
only when dependencies require it. Preserve tracked UIDs; generate new ones with
Godot. Review exported names, enums, defaults and save formats against the base
revision; document migration/version decisions for incompatible changes.

Validate progressively: documentation paths/links for docs-only work; import and
focused regression for logic; full existing suite for shared contracts; graphical
input/editor and clean addon-only installation for affected surfaces. Tests must
assert observable behavior, not repeat implementation details. Include invalid
input, repeated invocation, cancellation, freed references or tree reentry when
the changed lifetime permits them. Do not turn this list into speculative scope.

Report the owner, real wiring, changed contract, exact checks/results and skipped
checks. Separate static review, engine execution, graphical/device observation
and benchmarks. No invented quality, performance or agent-productivity gains;
compare baseline/final on the same scenario and hardware before quantifying.

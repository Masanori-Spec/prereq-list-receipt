# PrereqListReceipt

[配布ZIPをダウンロード](./PrereqListReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`）

An offline review and bounded repair tool for refactoring GNU Make 4.4.1 explicit
prerequisite fragments. Preserve the recipe's argument order and incremental
rebuild behavior, rather than merely preserving prerequisite names.

## Why

A build rule may be split among handwritten and generated fragments. Turning a
directory-like leaf into an order-only prerequisite can remove needless
rebuilds; moving the recipe between fragments or combining repeated library
arguments can also silently change its inputs. Consider:

    receipt_out: | a
        @printf '%s\n' '$<' '$^' '$+' '$|'
    receipt_out: b a

With GNU Make 4.4.1, the first normal argument is b, the unique normal list
is a b, the repeated normal list is b a, and the order-only list is empty.
The first occurrence of a was order-only, but its later normal occurrence
promotes its unique dependency. Moving the recipe to the second fragment
changes the unique list to b a despite the same dependency names.

GNU Make itself can show expanded recipes and whether a target needs work.
PrereqListReceipt compares the old and new layouts across explicit timestamp
scenarios, attributes names to slot IDs and searches only the changes you
authorize. It emits the exact minimum-cost candidate (or a hold receipt).
Nothing is changed in an existing Makefile.

## Quick start

Requires Python 3.10+ (standard library only). For native verification, install
and trust GNU Make 4.4.1 independently. No package downloads, network, credentials
or services are required by the tool.

From the extracted ZIP directory:

    python prereq_list.py plan examples/recipe-fragment-order/contract.json --output proposal.json
    python prereq_list.py check examples/recipe-fragment-order/contract.json proposal.json --makefile witness.mk
    python native_check.py examples/recipe-fragment-order/contract.json proposal.json

The first command prints the receipt and creates a new JSON proposal. The second
recomputes the complete grid, checks exact equality to the deterministic proposal
and optionally writes a standalone witness. The third creates synthetic files
with the declared mtimes in a temporary directory and runs the installed
GNU Make executable using a generated, fixed printf recipe. It also checks
GNU Make's query-mode exit status. It never reads or executes your own Makefile.
Omit the proposal in the third command to verify old and candidate observations
even when no repair is feasible.

Use new output paths. Existing files and symlinks are not overwritten.

Exit codes: 0 = ready/checked/native match; 1 = invalid input, I/O or native
failure; 2 = no authorized solution (plan only). A hold never writes a proposal.

## Input contract

Open any of the 36 packs in examples/ for complete JSON files. The profile is
gnu-make-4.4.1-explicit-leaves-v1. Each contract has these exact top-level keys:

- profile: the exact profile string
- old and candidate: objects with fragments (source-order array) and recipe
  (ID of the single fragment carrying the recipe). Each fragment is
  {"id":"f0","slots":[{"id":"s0","name":"a","role":"normal"}]}.
  Each slot has a unique ID within that layout, a literal leaf name and
  normal or order. IDs are review handles, not file names.
  Within a fragment, slot order is retained separately for each role. A flip
  places the slot in the other role's list at its relative slot order.
  The two layouts must contain the same set of distinct leaf names, but their
  multiplicities and fragments can differ.
- editable_slots: candidate slot IDs authorized to flip roles; empty is valid.
- recipe_choices: permitted candidate fragment IDs for the recipe, including
  the current one. A move means the recipe is associated with another
  fragment; the actual recipe body remains outside this model.
- observe: nonempty subset of first, unique, repeated, order_only, changed;
  recipe execution is always compared.
- scenarios: objects with id, target_mtime (null = missing target; otherwise
  integer 1..1000), and leaf_mtimes mapping every distinct leaf to an integer
  1..1000. At least one missing-target case is required to expose all selected
  list fields. Native check maps these to fixed positive epoch seconds in
  a temporary directory. Equal mtimes are not newer.

All IDs and names are 1–32 ASCII characters matching
[A-Za-z][A-Za-z0-9_-]*; receipt_out is reserved. At most 8 fragments per layout,
40 occurrence slots, 24 distinct leaves, 16 scenarios and 12 editable slots.
The product of role choices and recipe choices must not exceed 4096.
Duplicate JSON object keys, missing/unknown fields and nonfinite values are
rejected; input is capped at 256,000 bytes. No external files are opened
as prerequisites.

## Observation and repair semantics

The recipe-bearing fragment is placed first in GNU Make's effective order;
other fragments remain in source order. Within each fragment, normal slots
precede order-only slots.

| Receipt field | Native automatic variable | Meaning |
| --- | --- | --- |
| first | $< | First originally normal occurrence, or empty list |
| repeated | $+ | All originally normal occurrences, including duplicates |
| unique | $^ | Distinct effective normal names in first combined occurrence order |
| order_only | $&#124; | Distinct names that have no normal occurrence |
| changed | $? | Unique effective normal names newer than the target, or all unique normal when target missing |
| runs | none | Missing target or at least one newer effective normal leaf |

For a target whose recipe is not run, the receipt records runs=false only.
All five lists are recorded when it runs, even if only certain fields are
selected. A mismatch in execution always blocks feasibility; the other lists
are compared only when selected (unselected differences remain visible).

The old/candidate/repaired signatures show exact fragment merge order and slot
provenance. This deliberately distinguishes the original normal occurrence
list from the effective unique list after mixed-role promotion. It also
distinguishes a missing target, equal mtime, a new order-only leaf, and a
new normal leaf.

Every authorized candidate role assignment and recipe fragment is evaluated.
The cost is one per flipped candidate slot and one if the recipe fragment
changes. Of feasible configurations, minimize cost; ties use the lexicographic
tuple of sorted flipped slot IDs, then recipe fragment ID. The receipt records
the full number of authorized, feasible and minimum-cost configurations.
No feasible assignment => hold. Scope is exactly the declared finite grid and
scenario suite; this is not global Makefile optimization or a build-correctness
proof. SHA-256 binds canonical JSON content; it is not a signature or authority
mechanism. Export is a witness and a reviewable layout, not a patch.

For a migration review: transcribe the expanded explicit rules, identify
which slot roles and recipe associations your team may change, select only
the automatic variables actually consumed (select all for a strict review),
and include missing, older, equal and newer leaf cases. Review the repair's
slot provenance and nonselected changes, then validate the real build
separately before applying it by hand.

## Supported scope and limitations

Single target, one explicit recipe, literal existing regular-file leaf
prerequisites, ordinary serial GNU Make 4.4.1 invocation with built-in rules and
variables disabled in the witness. No leaf recipes, .PHONY, missing leaves,
recursive dependency graph, implicit/static pattern rules, double-colon or
grouped targets, archive members, secondary expansion, includes,
variable expansion, VPATH, .WAIT, special targets, aliases, path normalization,
file contents, actual directory behavior, jobs/parallelism, forced rebuilds,
timestamp resolution races, rebuild of dependencies or parsing arbitrary Make
syntax. A real directory is approximated as an existing leaf with mtimes only.
GNU Make versions/platforms outside the tested Linux 4.4.1 profile are not
claimed equivalent. No production repository or user data was tested.
No claims about linker output, recipe correctness, demand or patentability.

## Primary sources and distinction

- GNU Make Reference Manual, §4.3, [Types of Prerequisites](https://www.gnu.org/software/make/manual/html_node/Prerequisite-Types.html)
  and §4.10, [Multiple Rules for One Target](https://www.gnu.org/software/make/manual/html_node/Multiple-Rules.html):
  precedence of normal prerequisites and merged rules. The official
  [PDF](https://www.gnu.org/software/make/manual/make.pdf) was accessible
  to review these sections and §10.5.3; direct HTML fetch was unavailable.
- §10.5.3 [Automatic Variables](https://www.gnu.org/software/make/manual/html_node/Automatic-Variables.html).
- GNU Make [4.4.1 commands.c](https://gnu.googlesource.com/make/+/refs/tags/4.4.1/src/commands.c),
  set_file_variables: computes the first/repeated values before the pass
  merging duplicate effective roles; this explains why mixed-role names
  can have different ordering in unique and repeated views. Fragment
  merge order was verified against the actual executable.
- Existing GNU Make facilities (-p, -n, -q, --trace) are useful native
  inspection tools. This project adds a bounded, paired migration receipt,
  explicit slot provenance, minimum authorized role/recipe changes and
  reproducible witness validation. It is not a replacement for GNU Make.
- Portfolio screening identified MakeAssignReceipt (assignment
  expansion/precedence), MakePathScopeReceipt (target-specific variable
  scope), and ArchiveScanReceipt (native linker archive selection).
  This work instead targets the explicit prerequisite merger and
  automatic-variable semantics before actual linking.

No GNU Make source is included or copied into this MIT-licensed project;
GNU Make itself has separate licensing.

## Verification

The included tests independently enumerate the permitted repair grid and
compute expected observation order/mtime decisions without the app's model.
A generated print recipe exercises actual GNU Make for every distinct
configuration of the 145 seeded contracts. Exhaustive small-state oracle
checks cover all two-name, four-slot, two-fragment role/merge arrangements
and 10 mtime scenarios. The public CLI is exercised via subprocess; all
36 example packs include the native observations, and ready packs also
include checked proposals and witness Makefiles.

    python -B tests/oracle.py
    python -B tests/oracle.py --pure
    python -B tests/guards.py

To regenerate examples in a fresh extracted copy, first move the shipped
examples directory out of the way:

    mv examples examples-original
    python -B tests/fixtures.py
    diff -r examples-original examples

Reports are deterministic and recorded in verification/. Verification uses
Linux, GNU Make 4.4.1, Python 3.12 and 3.13 without third-party Python packages.
See verification JSON for verified counts. No user build files are included.

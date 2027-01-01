# Sága's repository improvement ideas

**Sága | RuneForgeAI Research Skald**

Cumulative dated proposals from read-only daily repository reviews. These are suggested improvements, not accepted implementation plans, observed incidents, or tests already performed. Historical pins are provided where available; omitted pins were not recorded in the staged section. A short list or no qualifying proposal reflects review and evidence limits.

## 2026-12-16

Head `a6bc2236`; scope: mythic_agent/cli.py and mcp_server.py; packaging.

1. review_command: decouple machine-readable result from Rich; snapshot success and no changes.
2. print_help: derive examples from registered commands; test removal.
3. package_version: explicit editable fallback; test missing metadata.
4. theme_command: distinguish unsupported theme from monochrome capability; mock terminal.
5. _permission: typed approved, denied and review-required results; table-test all.
6. get_project_root: include resolution explanation; test nested and symlinked CWD.
7. _scoped_memory: use explicit normalized agent/project identity; test isolated stores.
8. mythic_archival_search: stable bounded pagination; simulate rank ties.
9. mythic_task_cancel: expose structured idempotent state; cancel twice.
10. packaging: add a canonical non-colliding command alias; smoke-test both Mythic wheels installed.

## 2026-12-17

1. session_memory.yaml: require stable situation IDs independent of labels; test a display-name rewrite does not invalidate panel references.
2. session_memory.yaml: add a stale-summary case beside unchanged replay, and assert outdated context is diagnosed rather than silently reused.
3. session_memory.yaml: test panel normalization retains extension fields when rewriting fixture records for new schemas.
4. multi_session_projects.yaml: give each branch identity a separate stable ID; test two different branches with similar display names remain distinct.
5. multi_session_projects.yaml: add a resume case where a session's branch changes after leaf metadata was recorded; assert an explicit reconciliation state.
6. multi_session_projects.yaml: test selection with same last-active timestamp and require a documented deterministic tie-break.
7. long_session_endurance.yaml: capture latency quantiles by turn segment instead of only total elapsed time; test a late-segment slowdown is visible.
8. long_session_endurance.yaml: compare checkpoint-resumed journal sequence against uninterrupted baseline for turns bordering a compaction event.
9. long_session_endurance.yaml: add explicit records for missing Phase A data versus intentionally skipped Phase A; report distinct diagnostics.
10. All three YAML schemas: attach an owner/version to expected panel shapes and check that adding a new panel does not reorder existing IDs.

## 2026-12-18

1. parse_conflict_regions: return explicit source spans so display does not infer offsets; compare two adjacent regions.
2. parse_conflict_regions: preserve newline policy while reconstructing a selected side; verify CRLF and missing-final-newline fixtures.
3. parse_conflict_regions: distinguish incomplete regions from valid trailing text; assert partial content stays recoverable for manual editing.
4. _stage_text: model absent stages separately from empty files; compare rename/delete against zero-byte content.
5. _commit_info: carry an explicit symbolic-versus-pinned identity marker; test a mock ref moving between reads.
6. summarise_side: snapshot missing metadata independently from present-empty metadata; verify different explanatory summaries.
7. FileEdit.record(): add schema version and stable round-trip serialization; compare equivalent objects created in different orders.
8. make_edit(): surface structured reason codes for invalid format fields and check them against in-memory invalid samples.
9. TestEvidence.total: split not-run from zero-result and check summaries for both.
10. ConflictRegion: derive stable display IDs from path and ordinal rather than text; verify edits preserve separate IDs for identical sides.

## 2026-12-19

Default branch `development` at [`2d2da96a8cb2`](https://github.com/hrabanazviking/Mythic_Agent_Coder_CLI/tree/2d2da96a8cb24de54009ded7a18c843a7ebf6894); active.

1. mythic_agent/data/long_session_endurance.yaml: Separate response-time percentile from total journal-size ceiling in fixture acceptance; check independently failing dimensions remain distinguishable.
2. mythic_agent/data/long_session_endurance.yaml: Add checkpoint IDs at early/middle/late turns; validate retrieval assertions can refer to an unambiguous historical turn.
3. mythic_agent/data/long_session_endurance.yaml: Add a compact progress trace with phase boundaries to diagnose slow runs; verify reports attribute time to the matching phase.
4. mythic_agent/data/multi_session_projects.yaml: Declare a session-to-branch fixture matrix; verify duplicated branch expectations are intentional and score separate sessions independently.
5. mythic_agent/data/multi_session_projects.yaml: Add a staged close-and-resume example; verify a completed session can be picked up without transferring another session's expected result.
6. mythic_agent/data/multi_session_projects.yaml: Separate panel identity from rendering order in acceptance fixtures; reorder panels and check they still match expected IDs.

## 2026-12-20

Default branch `development` at [`2d2da96a8cb2`](https://github.com/hrabanazviking/Mythic_Agent_Coder_CLI/tree/2d2da96a8cb24de54009ded7a18c843a7ebf6894); active.

1. `_run_git`: classify timeouts separately from nonzero Git exits so a slow repository is not diagnosed as conflict-free; simulate a timed-out discovery call.
2. `_stage_text`: distinguish a missing stage from a Git read failure before summarizing intent; verify on missing-side and unavailable-index fixtures.
3. `_commit_info`: validate the expected number of metadata fields before unpacking, returning unavailable metadata on malformed output; check a truncated record.
4. `summarise_side`: put a deterministic display bound on very large diffs and report omitted counts; check that a short diff remains identical and a large one states the omission.
5. `_operation`: surface an unknown operation separately from known no-operation when metadata lookup fails; exercise with a stubbed Git directory probe.
6. `TestEvidence.record`: include the evidence schema version so downstream comparisons can reject incompatible record layouts; check prior records remain readable.
7. `make_evidence`: make whitespace-only log references explicitly absent rather than misleading navigation targets; test both blank and nonblank references.

## 2026-12-21

Default branch `development` at [`2d2da96a8cb2`](https://github.com/hrabanazviking/Mythic_Agent_Coder_CLI/tree/2d2da96a8cb24de54009ded7a18c843a7ebf6894); active.

1. mythic_agent/data/long_session_endurance.yaml: give each endurance kind a declared unit and comparison direction so percentile latency and turn count cannot be silently compared; test incompatible unit fixtures and a boundary-equal reading.
2. mythic_agent/data/long_session_endurance.yaml: report what budget kinds are absent independently of the calculated verdict so partial evidence can’t masquerade as comprehensive endurance; check a book containing only retrieval results displays unmeasured dimensions.
3. mythic_agent/data/long_session_endurance.yaml: add a fixed tie-break rule for equal normalized budget overruns; test that reversing record order does not change the reported representative worst case.
4. mythic_agent/data/long_session_endurance.yaml: capture budget revision reference separately from observation date so a threshold can be audited after edits; check two observations under different revisions display their original outcomes unambiguously.
5. mythic_agent/data/multi_session_projects.yaml: define project-scoped normalized branch identity rather than assuming bare display names are globally unique; compare same branch names in independent project fixtures with duplicates within one project.
6. mythic_agent/data/multi_session_projects.yaml: give “shared memory entries read” a declared counting unit, distinguishing lookup attempts from distinct entries; assert repeated reads of a synthetic entry do not inflate distinct-read counts.
7. mythic_agent/data/multi_session_projects.yaml: add an explicit empty pause/resume lifecycle fixture across two branches to test that the isolation verdict does not confuse absent journal entries with cross-session reuse.
8. mythic_agent/data/session_memory.yaml: record how an open slice is reconciled when it was completed elsewhere after save but before resume; check the held situation remains auditable while the preview labels it stale.
9. mythic_agent/data/session_memory.yaml: define the tie-break for two distinct standing decisions with the same title; verify stable derived panel order across input permutations.
10. mythic_agent/data/session_memory.yaml: make captured situation revision and current workspace observation separate fields in the proposed resume preview; check a moved workspace does not silently replace the snapshot’s provenance.

## 2026-12-22

Default branch `development` at [`2d2da96a8cb2`](https://github.com/hrabanazviking/Mythic_Agent_Coder_CLI/tree/2d2da96a8cb24de54009ded7a18c843a7ebf6894); active.

1. edit_formats.py _FORMATS: validate registry consistency at startup, including unique IDs and membership of every strength_floor in STRENGTHS, to detect additions that cannot be selected; check synthetic duplicate and unknown-strength entries.
2. edit_formats.py _TASK_KINDS and _INTENT_TO_TASK: assert all architect intent targets resolve to a real task kind to prevent drift between planner and editor vocabularies; test a fixture whose mapping targets a missing kind.
3. edit_formats.py EditFormat.appliable: expose a structured format capability field in listing output rather than having UI derive it from prose; validate that the architect option is displayed but cannot be selected as an edit payload.
4. edit_formats.py TaskKind: provide a stable display ordering field independently of identifier text so localization or renames cannot alter UI order; check a translated title fixture and original title ordering.
5. edit_formats.py model strength vocabulary: expose provenance of the strength decision separately from the chosen format, allowing callers to distinguish unlisted model from explicit unknown capability; check both produce the appropriate conservative format while retaining different reasons.
6. edit_formats.py format title/plain descriptions: test registry-driven help for completeness, so a newly registered format cannot be present in one surface and absent in another; compare a fake new registry entry against generated command help.
7. conflict_workbench.py _commit_info: document and test handling of a commit with unusual whitespace in its author/subject fields, preserving the display label independently from identity; use a synthetic plain output record rather than real repository changes.
8. change_sets.py DECISIONS: model transitions as a compact explicit state table with separate review and apply predicates, so UI can render allowed actions without duplicating logic; check every expected state transition in a table-driven fixture.

## 2026-12-23

Default branch `development` at [`2d2da96a8cb2`](https://github.com/hrabanazviking/Mythic_Agent_Coder_CLI/tree/2d2da96a8cb24de54009ded7a18c843a7ebf6894); active.

1. edit_formats.py _lines_and_ending: represent CRLF, LF and missing-final-newline policies explicitly when parsing edits, preserving a file's existing format when the change does not target line endings; compare unchanged synthetic CRLF and LF fixtures byte for byte.
2. edit_formats.py apply_unified_diff: interpret the explicit no-newline marker rather than skipping it uniformly, allowing a patch to model intentionally adding or removing a final newline; check paired one-line diffs in both directions.
3. edit_formats.py apply_unified_diff: validate the second hunk starts after the previous original-coordinate interval unless the supported grammar explicitly permits overlap, so conflicting input is reported before editing; test two disjoint hunks and a synthetic overlapping pair.
4. edit_formats.py apply_unified_diff: verify the new-side coordinates against cumulative prior hunk changes, catching internally inconsistent patch descriptions without adding fuzzy matching; use a two-hunk fixture with valid line counts but one wrong new position.
5. edit_formats.py _parse_search_blocks: report the ordinal of a malformed block alongside its missing structural marker, making multi-block proposals easier to repair; test a valid first block followed by an incomplete second one.
6. edit_formats.py _find_block: stop retaining match positions after the second match when caller only needs none, unique or ambiguous, limiting overhead on highly repetitive text; verify identical decisions on one, zero and many synthetic matches.
7. edit_formats.py plan_split: replace the growing seen list with a set while preserving original output order in the steps list, preventing quadratic duplicate checks in large plans; compare order and repeated-file refusal on a generated harmless fixture.
8. edit_formats.py apply_search_replace: make a refusal after one successful in-memory block identify the failing block ordinal and state that earlier provisional transformations are not returned; verify caller-visible original text unchanged with a valid first block and stale second block.

## 2026-12-24

Default branch `development` at [`2d2da96a8cb2`](https://github.com/hrabanazviking/Mythic_Agent_Coder_CLI/tree/2d2da96a8cb24de54009ded7a18c843a7ebf6894); active.

1. edit_formats.py model_strength: preserve a separate reason when the model is absent versus present but capability evidence unknown, improving format-selection explanations without promoting either strength; table-test both cases with a fake capability resolver.
2. edit_formats.py _auto_format: centralize the decision table in data rows for the existing task/strength product, keeping test coverage complete when another task is introduced; assert all 15 combinations give exactly one concrete choice or declared split.
3. edit_formats.py set_setting: represent the already-selected value as an explicit no-op result for scripted callers while retaining the existing human-facing error if needed, so repeated requests do not create journal noise; check repeated commands yield no additional setting-change records.
4. edit_formats.py get_format and get_task_kind: handle non-string public inputs through consistent ValueError validation before calling strip; table-test None, integer and ordinary identifiers without editing a workspace.
5. edit_formats.py FormatChoice.event and record: share a single immutable field mapping for serializing these two related views, so future fields cannot be omitted in one output; compare event keys embedded in the corresponding record for each decision path.
6. edit_formats.py model_strength: add a property test that turning a capability from unknown to known-false never raises inferred strength, keeping auto selection responsive to evidence rather than mere metadata presence; exercise fake records without model inference.

## 2026-12-25

Default branch `development` at [`2d2da96a8cb2`](https://github.com/hrabanazviking/Mythic_Agent_Coder_CLI/tree/2d2da96a8cb24de54009ded7a18c843a7ebf6894); active.

1. change_sets.py TestEvidence.verdict: distinguish all-skipped test runs from runs with at least one passed test, ensuring a zero-execution receipt cannot be called passed; check zero, skipped-only, mixed and failed counts.
2. change_sets.py _check_index: reject booleans as indices consistently with count validation, avoiding an accidentally selected first or second file; test false, true, zero and valid numeric indices.
3. change_sets.py start_change_set: use a set for seen-path membership rather than repeatedly scanning the accumulated list, preserving original edit ordering while improving construction at large file counts; measure pure object preparation for a synthetic unique list and duplicate near the end.
4. change_sets.py ChangeSet: validate directly constructed values for decisions length and membership so zip-planning cannot skip an edit or interpret an unknown decision, matching the factory's invariants; test malformed records without editing any real file.
5. change_sets.py attach_evidence: bind an evidence receipt to a content/decision revision rather than only a set name, marking evidence stale when choices change; test evidence attached to one synthetic plan does not silently validate a different plan after decide.
6. change_sets.py FileEdit.record: include payload length and a digest rather than payload text, allowing reviewers to identify whether two plans share the same path/format but carry distinct content without expanding journal data; compare two invented payloads.
7. change_sets.py ChangeSetOutcome: add an explicit unchanged-accepted count apart from rejected and changed-file counts, helping users distinguish accepted identical replacement from rejection; validate the count partition on a mock multi-file plan.
8. change_sets.py ChangeSet.event: expose distinct staged review and applied event variants so inspecting an undecided value cannot produce an event that implies it was already applied; check generated records for pending, fully decided and outcome objects.

## 2026-12-26

Default branch `development` at [`2d2da96a8cb2`](https://github.com/hrabanazviking/Mythic_Agent_Coder_CLI/tree/2d2da96a8cb24de54009ded7a18c843a7ebf6894); active.

1. recovery.py analyze_failure: prefer typed error classification where available before applying ambiguous message fragments, preserving distinctions such as an invalid argument versus missing target; table-test typed errors carrying overlapping synthetic words.
2. recovery.py _PATH_TOOLS: define a validated tool/path-argument registry shared by classification and suggestion construction rather than hard-coded separate usage assumptions; verify a mock registry accepts a valid path tool and rejects malformed entries.
3. recovery.py suggest_fix: represent alternative candidates and recovery commentary in a separate result record rather than injecting metadata fields into a tool argument mapping, preventing accidental schema mismatch by a consumer; validate resulting argument keys for a synthetic read.
4. recovery.py suggest_fix: return a typed ambiguous-match result when top candidates cannot be safely differentiated, rather than implying the first match is certain; test two toy files with identical basenames in separate folders.
5. recovery.py analyze_failure: make filesystem existence fallback an injectable predicate for classification tests, avoiding dependence on the caller's working directory; check the same synthetic relative path under two deterministic fixtures.
6. recovery.py suggest_fix: validate configured candidate limit as a positive bounded integer before calling discovery; table-test zero, negative and ordinary small limits with a stub matcher.
7. recovery.py _norm: separate normalized classifier text from user-facing error rendering so class labels and lowercasing don't unintentionally overwrite diagnostic detail; compare classification and displayed message using an invented exception.
8. recovery.py module exports: consolidate the two __all__ definitions into one intentional public interface so documentation and wildcard imports agree; compare a static AST export inventory with the supported symbols.

## 2026-12-27

Default branch `development` at [`2d2da96a8cb2`](https://github.com/hrabanazviking/Mythic_Agent_Coder_CLI/tree/2d2da96a8cb24de54009ded7a18c843a7ebf6894); active.

1. mythic_agent/context/groups.py group_protocol_messages: classify incomplete tool rounds separately from valid atomic rounds, enabling the compiler to omit an unfinished round rather than forwarding invalid protocol history; check fixtures with all, some and no returned results.
2. mythic_agent/context/groups.py group_protocol_messages: reject or separately quarantine unmatched tool results rather than assigning them a selectable standalone group, preserving the atomic protocol constraint; test an ordinary orphan response and an intact call/result pair.
3. mythic_agent/context/groups.py _group_tokens: account for serialized tool-call descriptors and reply identifiers in addition to message text, avoiding underestimated budget for parameter-heavy calls; compare toy rounds with equal text but different argument lengths.
4. mythic_agent/context/groups.py truncate_groups: return an optional typed oversubscribed-system diagnostic when mandatory protocol messages alone exceed budget, letting callers negotiate capacity explicitly instead of treating selection as compliant; test system-only over-budget input.
5. mythic_agent/context/groups.py _content_text: introduce a provider-neutral estimate hook for non-text parts rather than assigning every image-like part a tiny placeholder text cost, preserving estimator honesty; check two synthetic multipart payloads with different declared sizes.
6. mythic_agent/context/groups.py group_protocol_messages: validate tool-call identifier uniqueness inside a round before forming a pending set, preventing duplicate IDs collapsing into one expected response; test unique and duplicate synthetic IDs.
7. mythic_agent/context/groups.py truncate_groups: make included/excluded group identifiers and costs optionally inspectable without returning raw content, giving users visibility into whole-group truncation decisions; exercise a mock budget that skips an oversized recent group but keeps an older compact one.
8. mythic_agent/context/groups.py MessageGroup: define stable group ownership or defensive copy semantics before later compilers mutate nested message parts, avoiding surprising edits to the original conversation object; check selection followed by a caller annotation on a synthetic multipart message.

## 2026-12-28

Default branch `development` at [`c9297d31429e`](https://github.com/hrabanazviking/Mythic_Agent_Coder_CLI/tree/c9297d31429e57df54e49bf3dd81b9cb18164dce); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: code/static analysis.

1. mythic_agent/context/groups.py truncate_groups: validate that a caller-provided estimator returns nonnegative integral token counts, preventing a negative-cost group from expanding the remaining budget; inject synthetic negative, fractional and valid estimates.
2. mythic_agent/context/groups.py group_protocol_messages: classify unknown or absent roles as malformed protocol rather than an ordinary solo group; test a missing role, an invalid role and known historical role.
3. mythic_agent/context/groups.py truncate_groups: define duplicate group object identity behavior before position map construction (same object in twice currently maps to last index), rejecting or explicitly copying duplicates; test repeated group references versus distinct equal-value groups.
4. mythic_agent/context/groups.py MessageGroup: add an optional stable original message span in provenance independent of group ordinal names, permitting a truncated receipt to associate with source positions; verify groups around tool rounds keep correct spans.

Limitations: Read-only pinned source and cumulative proposal comparison; proposals only; no tests run.

## 2026-12-29

Default branch `development` at [`40ace30b0ffc`](https://github.com/hrabanazviking/Mythic_Agent_Coder_CLI/tree/40ace30b0ffc79cab0ba7d4a479cc2681f14664e); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: mythic_agent/context/deps.py, budget.py; dedup against ledger.

1. mythic_agent/context/deps.py extract_imports: retain relative-import level and source module identity so package-local imports are resolved correctly; fixture from . import sibling and from ..pkg import item.
2. mythic_agent/context/deps.py build_import_graph: stop directory traversal once the global source cap is reached, rather than repeatedly visiting remaining directories and repeating warnings; test a miniature multi-directory tree with a low cap.
3. mythic_agent/context/deps.py build_import_graph: enforce the byte limit before reading full file content using a bounded reader, preserving intended peak memory; use a synthetic oversized Python file and a small valid one.
4. mythic_agent/context/deps.py select_related: preserve hop distance and direction in distinct relation metadata instead of labeling every indirect neighbor imported-by; test a three-module transitive graph.
5. mythic_agent/context/deps.py related_modules: stop traversal when frontier becomes empty, preserving result under arbitrarily large depth requests without unnecessary loops; use a tiny disconnected graph.
6. mythic_agent/context/deps.py build_import_graph: detect competing module keys from package and module forms rather than overwriting silently, exposing ambiguity in diagnostics; test a synthetic same-key module/package tree.
7. mythic_agent/context/deps.py DependencyFilesSource.collect: use the same approved snapshot and recheck actual selected bytes/cost at block assembly instead of a second uncontrolled read, preventing changed files from breaking budget; simulate edit between selection and collection.
8. mythic_agent/context/budget.py BudgetPlanner.allocate: validate finite numeric shares and integral total before normalizing, returning clear ValueError for invalid data; test NaN, infinity, fractional and integer totals.
9. mythic_agent/context/budget.py TokenEstimator.count: expose a per-estimate fallback reason when a configured tokenizer rejects an individual text, so callers can distinguish exact tokenization from heuristic count; stub an encoding failure.
10. mythic_agent/context/budget.py truncate_text: document and test output behavior with non-space whitespace boundaries such as tabs and newlines, preserving line readability where a token cut lands inside prose; compare conventional spaces and multiline input.

Limitations: Static source review only; no tests executed or code changed.


## 2026-12-30

Default branch `development` at [`f4a368119186`](https://github.com/hrabanazviking/Mythic_Agent_Coder_CLI/tree/f4a36811918670a33954d52d4764c0393e675407); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Pinned static review: mythic_agent/tools/code_index.py, mythic_agent/ui/markdown.py, mythic_agent/ui/shortcuts.py; cumulative SAGA_IDEAS.md reviewed.

1. **mythic_agent/tools/code_index.py _SymbolVisitor.visit_FunctionDef** — Track scope kinds so nested functions are classified as functions rather than class methods merely because scope is nonempty.
   - Payoff: Symbol search exposes correct definition kinds.
   - Check: Fixture nested function in ordinary function and method within class.
2. **mythic_agent/tools/code_index.py SymbolIndex.index_file** — Use an observed content fingerprint or high-resolution stat tuple and verify it after reading before publishing a cache entry.
   - Payoff: Same-timestamp replacements and reads during edits cannot silently retain stale symbols.
   - Check: Synthetic edit preserving mtime plus simulated read race.
3. **mythic_agent/tools/code_index.py SymbolIndex.index_file** — Return detached or immutable symbol records instead of the cached list itself.
   - Payoff: Client mutation cannot corrupt later queries.
   - Check: Change a returned list or symbol and query again.
4. **mythic_agent/tools/code_index.py SymbolIndex.find_definition** — Add canonical path tie-break after definition kind and line number.
   - Payoff: Result is reproducible across directory enumeration order.
   - Check: Two files containing same name at same line, reverse traversal.
5. **mythic_agent/tools/code_index.py SymbolIndex.index_file** — Represent syntax failure, inaccessible file and genuinely empty source as different diagnostics.
   - Payoff: Empty result is no longer ambiguous for agents navigating incomplete workspace.
   - Check: Fixtures empty module, syntax error, missing file.
6. **mythic_agent/tools/code_index.py SymbolIndex.index_workspace** — Provide explicit generated-directory exclusions and a file-count/byte budget with coverage receipt.
   - Payoff: Large workspaces can be searched without unbounded traversal.
   - Check: Mock tree with virtual environment, valid source and cap exhaustion.
7. **mythic_agent/ui/markdown.py render_markdown** — Track fence opening delimiter length and close only on matching fence boundary.
   - Payoff: Literal triple-backtick fragments inside longer code fences remain visible.
   - Check: Fixture four-backtick fenced code containing three backticks.
8. **mythic_agent/ui/markdown.py _render_inline** — Handle image syntax before generic link syntax to preserve fallback alt labeling.
   - Payoff: Text fallback shows image label rather than stray punctuation.
   - Check: Snapshot a simple image and regular hyperlink.
9. **mythic_agent/ui/markdown.py _render_block_line** — Preserve ordered-list numbering instead of collapsing numeric ordering to identical bullets.
   - Payoff: Procedural instructions remain distinguishable in terminal fallback.
   - Check: Render numbered steps beginning at 3 with nested list.
10. **mythic_agent/ui/shortcuts.py effective_shortcuts** — Validate overrides as supported key strings and detect collisions between relevant actions.
   - Payoff: Incorrect config produces a diagnostic rather than an unusable binding.
   - Check: Synthetic conflicting and non-string overrides plus valid custom key.

Coverage note: Static sample only; no tests executed or source changed.



## 2026-12-31

Default branch `development` at [`f0a021b3fdbc`](https://github.com/hrabanazviking/Mythic_Agent_Coder_CLI/tree/f0a021b3fdbc0d88008b7cf176081c93207e9a7a); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **mythic_agent/context/compiler.py ContextCompiler.add_source** — Validate duplicate source names with an explicit registration policy
   - Payoff: Makes diagnostics and source receipts unambiguous
   - Check: Register two fake sources with same name
2. **mythic_agent/context/compiler.py ContextCompiler.compile** — Check cancellation while iterating a source rather than after fully materializing its iterable
   - Payoff: Long-producing source can respond to cancellation promptly
   - Check: Fake generator stops after cancel event
3. **mythic_agent/context/compiler.py _fit** — Distinguish mandatory block too large from ordinary budget exclusion in a typed result
   - Payoff: Caller can negotiate mandatory context without assuming complete protocol
   - Check: Fixture nontrimmable mandatory block exceeding ceiling
4. **mythic_agent/context/compiler.py CachedSource.collect** — Timestamp cache entry after successful completed collection
   - Payoff: Slow generation does not prematurely consume its TTL
   - Check: Fake clock and slow source
5. **mythic_agent/context/compiler.py CachedSource.collect** — Bound cache cardinality and prune expired keys during access
   - Payoff: Repeated queries cannot indefinitely retain old results
   - Check: Fixture many fake queries and advancing clock
6. **mythic_agent/context/compiler.py CachedSource.invalidate** — Track invalidation generation so in-flight collection cannot repopulate a just-cleared cache
   - Payoff: Ensures requested refresh survives concurrent work
   - Check: Block fake collector, invalidate, release collector
7. **mythic_agent/context/compiler.py CachedSource.collect** — Copy cached blocks and nested provenance before caller compilation mutates them
   - Payoff: Later compilation sees original source records and budget-independent content
   - Check: Compile same cached source with different caps
8. **mythic_agent/context/compiler.py CachedSource.__init__** — Require finite nonnegative TTL
   - Payoff: Invalid infinite or NaN settings produce clear diagnostics
   - Check: Table-test NaN, infinity, -1, 0, 1
9. **mythic_agent/context/compiler.py format_compiled** — Account for rendering header tokens in a final serialized-context budget receipt
   - Payoff: Reported budget reflects actual prompt overhead
   - Check: Compare many small blocks with rendered output
10. **mythic_agent/context/compiler.py ContextCompiler.compile** — Use bounded diagnostic collection count for faulty block producers
   - Payoff: Separate malformed source handling from potentially huge warning lists
   - Check: Generate repeated malformed blocks in fake source

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `development` at [`4f00ebf35d4a`](https://github.com/hrabanazviking/Mythic_Agent_Coder_CLI/tree/4f00ebf35d4ac54b7619494e9e342b7e4d5f82a9); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **mythic_agent/ui/markdown.py _render_inline** — Inline placeholder isolation: Use tokenized intermediate representation rather than collision-prone textual placeholders for code spans.
   - Payoff: Preserves literal unusual input without unwanted replacement.
   - Check: Synthetic code and literal marker strings..
2. **mythic_agent/ui/markdown.py _render_inline** — Inline nesting: Define supported nested emphasis behavior and use stack-based rendering for supported combinations.
   - Payoff: Avoids resetting outer formatting prematurely.
   - Check: Plain/ANSI golden examples with nested emphasis..
3. **mythic_agent/ui/markdown.py _render_block_line** — Plain quote indentation: Retain indentation of nested blockquotes in fallback plain output.
   - Payoff: Preserves structure in monochrome rendering.
   - Check: Nested quote with leading spaces fixture..
4. **mythic_agent/ui/markdown.py _render_inline** — Code delimiters: Support matching backtick-run delimiters for spans containing a backtick, with literal fallback for unmatched runs.
   - Payoff: Improves ordinary technical snippets.
   - Check: Fixture single and double-backtick span types..
5. **mythic_agent/ui/markdown.py _render_inline** — Escaped markers: Recognize escaped Markdown formatting punctuation before applying emphasis transforms.
   - Payoff: Preserves literal wildcard and underscore examples.
   - Check: Compare escaped and unescaped inputs..
6. **mythic_agent/context/groups.py group_protocol_messages** — Tool-result type contract: Validate tool-call result identifiers as nonempty strings independently from uniqueness.
   - Payoff: Improves protocol record diagnostics.
   - Check: Mock missing, empty, numeric and valid IDs..
7. **mythic_agent/context/groups.py truncate_groups** — True atomic budget input: Validate budget as an integer excluding booleans at public call boundary.
   - Payoff: Invalid fractional or flag budgets fail clearly.
   - Check: Table-test boolean, fraction, zero, positive..
8. **mythic_agent/context/groups.py MessageGroup.priority** — Named policy priorities: Encode priority ordering as documented named policy tiers with typed validation.
   - Payoff: Makes new group types easier to review without changing sorting semantics.
   - Check: Verify synthetic equal/different priorities and invalid values..
9. **mythic_agent/context/groups.py truncate_groups** — Stable chronology identity: Retain explicit repeated message source IDs in selection receipt without deduplicating legitimate repeated text.
   - Payoff: Allows caller to reconcile actual displayed turns.
   - Check: Two identical messages with distinct source IDs..
10. **mythic_agent/context/groups.py _content_text** — Group materialization guard: Bound diagnostic stringification of malformed structured payload parts and report unsupported types.
   - Payoff: Reduces surprising cost from arbitrary object conversion.
   - Check: Mock ordinary dict, unsupported object and text..

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.

# OPINIONS — Lauren Tan (poteto)

Weight: her own first-person words (X posts, X Articles, talks, blog, pstack skills she authored) > secondary write-ups (marked "secondary"). Most of her recent material is about engineering *with agents*; the code principles below apply equally to code written by hand.

## 1. Design & architecture
- The best rules are in your code: hard constraints and well-thought-out architecture make the right thing the default.
- Categorically eliminate a class of problems through code (API design, architecture, data structures) instead of warning about it.
- Choosing a stack with strong type systems and compiler diagnostics matters more than AGENTS.md/prose rules.
- Get the data shape right before writing logic; DRY the structure, not every line.
- Encode the domain in data structures (state machines, discriminated unions, registries) instead of scattered conditionals — but don't force it; boring local code is fine.
- Default to subtraction: remove complexity first, then build. Migrate callers and delete the old API in the same wave; no lingering compatibility layers.
- Make operations idempotent; prefer side-effect-free, easy-to-reason-about code (long-held view: observers/side effects are an anti-pattern).
- Anything that needs nuance to use well tends to produce slop, so constrain it in the framework: her team's Dune bans `useEffect` in product code and bans renderer↔main imports via a dependency-graph analyzer and lint rules (context through directory structure).
- Quick fixes often patch over an architecture clash (e.g. timers papering over imperative-vs-declarative); fix the clash.
- The codebase is the memory agents extend, so keep it pristine; workarounds become "the pattern".
- For novel decisions, build 2-3 competing prototypes before committing. User delight over implementation convenience.
- Tech choice is trading one set of problems for another (her case for React's stability).

## 2. Readability & naming
- Minimize reader load: collapse forwarding layers (one-caller wrappers, single-implementation adapters, pass-throughs); shrink mutable state scope; derive instead of sync.
- Test: a new reader should answer "where does X come from?" and "what can change X?" in under 30 seconds.
- Unstructured text in a codebase is a liability; make it obvious in code so no text is needed; if you keep docs like ADRs, eval whether they help or hurt your agents. Comments go stale and aren't enforceable; her Grok Bot team banned 99% of comments, partly because agents use them to justify not doing the right thing.
- Precision in types helps, but don't get carried away making types extremely precise — pragmatism.
- Naming as shared vocabulary: a "feature map" names features from the user's point of view so requests aren't ambiguous. Learn precise words — you can only ask for what you can imagine.

## 3. Types & boundaries
- Make the compiler reject impossible states, mismatched primitives, unhandled variants; brand semantic primitives.
- External data is untyped until parsed — parse at the boundary into domain types; inside, trust the types: no re-validation, no redundant nil checks.

## 4. Testing & verification
- Tests assert what users of the code can observe; keep a test only if it fails when behavior breaks and survives internal refactors.
- For bugs: write the failing test first, then the fix. Ambitious targets: turn every fixed bug into a property test; find and prove implicit invariants.
- Prove it works on the real artifact — "it compiles" and self-reports don't count. Artifacts (screenshots, videos, traces) beat plausible explanations.
- Verification is the bottleneck / most important skill. Runtime verification (run the app like a user), plus formal verification (TLA+, Lean) and property-based UI tests as "another layer, not a silver bullet".
- If a script can do it deterministically, use the script. Catch defects at the lowest-value stage (small units, each verifiable).
- Be empirical — ask for empirical proof.

## 5. Debugging & fixing
- Reproduce first, form several hypotheses and eliminate them, binary-search the problem space.
- Fix the fault, not where it surfaced; fix the pattern, not the instance.
- Quick fixes considered harmful: a bandaid gets copied; prefer the root-cause fix even if more invasive — while still making the smallest change that actually solves the problem.
- Inspect the blast radius outside the diff; compare alternatives before choosing.

## 6. Code review
- Human review is the hardest layer to scale; put effort into an environment where the right thing happens by default.
- Inverse pyramid, by leverage: (1) codebase/architecture, (2) static analysis — lint, tests, CI, verification, (3) prose — comments, rules, AGENTS.md, skills, minimally, (4) human review.
- Every correction should become a deterministic check, not another line in the rules. Every correction you give should be turned into something that prevents it next time; write the lint rule first to stop new occurrences, then clean up old ones. If the fix is structural, use only the structural fix — the instruction is the symptom.
- Lint messages should tell the author to fix the root cause rather than patch around it.
- Review shifts toward verification artifacts (videos, screenshots, diagrams, formal proofs).
- Managers/leads should stay technical through code review (2018).

## 7. AI-assisted coding
- Coding may be dead, but engineering is needed more than ever. The job now: keep or improve quality while massively increasing productivity, through trust built by investing in the environment, not blind trust.
- Deepcoding: frontload context and guidance before the agent writes code; agents copy bad patterns they read (e.g. `useEffect` abuse).
- Agents are amnesiac new hires; give them the same tools and signals you use.
- Go deep, not broad; naive parallelization writes slop faster; throughput without quality is not a goal. Write less but higher quality code.
- Do the work by hand first so you know what good looks like; build the lever (codemod + checker).
- Every stage should be able to stop the line; make loops autonomous only after they earn trust. Automating a sloppy inner loop just produces more slop.
- Periodically revisit where human review is still the bottleneck and move it into code/agents.

## 8. React / frontend (domain-specific)
- React Compiler works best on code that follows the Rules of React; Strict Mode helps you write better React. The compiler can detect bad code and safely bail out.

## 9. Craft & working style
- No substitute for giving a damn and sweating the details.
- Don't ask whether to do the thing — do it and come back with a demo.
- Learn new mental models by building toy compilers/frameworks and reading others' code.
- Bet on individual excellence over centralized "software factories"; engineers, not management, should define core infra.

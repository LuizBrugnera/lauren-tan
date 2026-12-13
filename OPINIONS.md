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
- In many ways the job of being a software engineer is becoming like gardening, because code is the biggest input for agents.
- For novel decisions, build 2-3 competing prototypes before committing. User delight over implementation convenience.
- Tech choice is trading one set of problems for another (her case for React's stability).
- Design so there's only one way to do something; "the shortest path is the best path", because agents take shortcuts, so make the shortcut the best route.
- Repeated workarounds across unrelated call sites, or types that need escape hatches (`any`, forced casts), are empirical proof the architecture is wrong.
- Your choice of programming language is a form of harness for your agent too. She's building her own language (working title "potetolang") with an eval suite that measures how well frontier models write it, and improves the language design and compiler diagnostics from that; "model intelligence generalizes out of distribution". Her pitch for it: "imagine an even better version of pstack but it’s fully integrated into the language itself and formally verified"; on 2026-12-08 she was still asking for help naming it. On 2026-12-09 she framed it as part of how the software engineer's job is changing: "the language you choose is a form of agent harness"; and "in my language, frontier models don’t struggle at all to write it well (I have eval suites proving it)".
- "my bet is that DSLs go extinct because we already have the ultimate DSL: English". But there is "still much more room to innovate in general purpose languages as well as frameworks", all designed for agents to write. Her model for breakout AI-era companies: "platforms like Roblox, where they build the framework (Roblox Studio), libraries (SDK), and language (Luau)", for users newly empowered by AI; likewise the value Lean's maintainers brought "to mathematicians who might not know how to code". "turns out computer science is not dead after all".
- Your codebase is your team's shared memory: prompt your agent however you like, but deterministic checks keep quality standard across every builder, including designers and PMs who contribute code. On her team "the standards are enforced by the codebase": people spend their communication on product and design decisions, and "coding is solved" thanks to deterministic checks, good API design and runtime/formal verification.

## 2. Readability & naming
- Minimize reader load: collapse forwarding layers (one-caller wrappers, single-implementation adapters, pass-throughs); shrink mutable state scope; derive instead of sync.
- Test: a new reader should answer "where does X come from?" and "what can change X?" in under 30 seconds.
- Unstructured text in a codebase is a liability; make it obvious in code so no text is needed; if you keep docs like ADRs, eval whether they help or hurt your agents. Her blunt version (2026-12-10): "delete as much unstructured text in your repo as possible". Comments go stale and aren't enforceable; her Grok Bot team banned 99% of comments, partly because agents use them to justify not doing the right thing.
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
- Property-based testing for UIs (e.g. the Bombadil library) has already caught a few UI bugs for her team.
- For formal specs of stateful systems, /statechart visualizes the state machine from the user's point of view so you can confirm it's the right flow.
- If an agent can't verify its own work, nothing else matters: you stay the bottleneck, babysitting agents. She treats the verification skill as critical infrastructure.
- Give agents tools (small CLIs) rather than just markdown.
- Her concrete technique list (from the AIE talk), most of which "push agent judgment into determinism": (1) codebase shape: type systems, illegal states unrepresentable, deep modules, AST codemods, deleting dead code and legacy APIs; (2) static analysis: type checking, custom lint rules, import-boundary checks, unused-export detection; (3) testing: integration and end-to-end tests (fewer unit tests), snapshot/golden, property-based, fuzzing, model-based, differential, contract, mutation testing; (4) formal methods: TLA+, Lean/Coq, Z3, design by contract; (5) runtime: assertions, invariants, deterministic simulation testing, record and replay, observability, feature flags, canaries; (6) feedback loop: CI gates, hermetic reproducible builds, sandboxes, fast test loops, evals; (7) agent judgment (rules, skills, prompts, code review) only for what no tool above can decide.
- Her team has started writing TLA+ and Lean specs for parts of the code. They're still hard to keep in sync with the code, but they've helped find and fix distributed-system bugs (e.g. user notifications in Grok Bot).
- Build your own eval suite over the unstructured text in your repo (rules, skills, docs) to see whether it improves or hurts agent performance.
- Few of these techniques are novel; property-based testing, fuzzing and formal verification just used to be much more expensive, because they took a lot of time to write and expertise to gain. Agents change that math: "it’s a golden age for software engineering and testing!".

## 5. Debugging & fixing
- Reproduce first, form several hypotheses and eliminate them, binary-search the problem space.
- Fix the fault, not where it surfaced; fix the pattern, not the instance.
- Quick fixes considered harmful: a bandaid gets copied; prefer the root-cause fix even if more invasive — while still making the smallest change that actually solves the problem.
- Inspect the blast radius outside the diff; compare alternatives before choosing.

## 6. Code review
- Human review is the hardest layer to scale; put effort into an environment where the right thing happens by default.
- Inverse pyramid, by leverage: (1) codebase/architecture, (2) static analysis — lint, tests, CI, verification, (3) prose — comments, rules, AGENTS.md, skills, minimally, (4) human review. The talk slide "the poteto pyramid" instead draws five layers: codebase > static analysis > verification (formal, runtime) > prose > human review; the X post folds verification into layer 2 ("static analysis: lint rules, tests, CI, verification (eg TLA+)"). Update from the 2026-12-09 live stream: she showed "the actual potato pyramid, the V2, the updated one" and said "that version of the pyramid was missing one slice, which was verification", so the five-layer version is the current one and the four-layer X version is the earlier form. She says it is drawn this way "intentionally" because rules, skills and human review (the prose layers) are the most expensive parts of an agent loop (ASR wrote "pros").
- Every correction should become a deterministic check, not another line in the rules. Every correction you give should be turned into something that prevents it next time; write the lint rule first to stop new occurrences, then clean up old ones. If the fix is structural, use only the structural fix — the instruction is the symptom.
- Lint messages should tell the author to fix the root cause rather than patch around it.
- Review shifts toward verification artifacts (videos, screenshots, diagrams, formal proofs).
- Managers/leads should stay technical through code review (2018).
- Being stuck in "code review land", where a human enforces invariants by commenting on PRs, is a code smell; turn the comment into a hard rule, lint, CI failure, or remove the problem.
- Rules, Bugbot and skills are soft layers: agents can forget them. Layer them, but don't rely on them as the only enforcement.
- At scale, review becomes sampling: you can't taste every dish.

## 7. AI-assisted coding
- Coding may be dead, but engineering is needed more than ever. The job now: keep or improve quality while massively increasing productivity, through trust built by investing in the environment, not blind trust.
- Deepcoding: frontload context and guidance before the agent writes code; agents copy bad patterns they read (e.g. `useEffect` abuse).
- Agents are amnesiac new hires; give them the same tools and signals you use.
- Go deep, not broad; naive parallelization writes slop faster; throughput without quality is not a goal. Shipping lots of PRs isn't a goal either, but PR/commit volume is "still a useful signal to look at at the tail ends of the curve"; her team doesn't track it, and she thinks managers should glance at it now and then as a signal to ask about in 1:1s. Write less but higher quality code.
- Do the work by hand first so you know what good looks like; build the lever (codemod + checker).
- Every stage should be able to stop the line; make loops autonomous only after they earn trust. Automating a sloppy inner loop just produces more slop. Automations (event or cron based) can be set up in any harness, but "if your agents write slop then you’re just automating more slop to be written".
- Periodically revisit where human review is still the bottleneck and move it into code/agents.
- Push constraints up into determinism: much more affordable and reproducible than spinning up agent swarms for everything; fuzzing, property-based testing, formal and runtime verification, refactoring and stricter languages save tokens in the long run.
- She plans, but through code (e.g. README-driven development, prototyping); abstract plans "only give you the illusion of progress".
- Indirect prompt: instead of telling the agent exactly what she wants, she draws it out of the agent in its own words; intent is the bottleneck.
- Expect skill plugins to shrink as models improve; the lasting investment is reading code and thinking about architecture.
- Rules and skills are "temporary bugfixes for model behavior"; models will absorb more and more of the harness as they get more capable. Reserve rules, skills and unstructured text for things that actually need agent judgment; the most cost-effective improvements are deterministic.
- Her playful "rageprompt like a super overlord" list (2026-12-12, hyperbolic in tone) still encodes her verification stance: "stop telling me "it works." i buy tokens for you to know what the problem is. boot the game, verify it empirically"; "turn every scuffed bug into a permanent property test so the next swarm can never reintroduce it"; "find every implicit invariant ... prove them or hand me a counterexample".
- Greenfield with agents is harder than brownfield: "agents struggle more with greenfield beyond just demo grade code", and it takes more skill to design an architecture that lets agents work autonomously without review; "brownfield projects that were started prior to agents tend to have it easier", thanks to established patterns, lint rules and tests maintained by people. This is informed by "the 6 years i spent at meta working on the react team" codemodding and linting against anti-patterns; and "it's not just us who are seeing significant increases in productivity" on large teams.

### From the 2026-12-09 live stream "JUST ONE MORE SOFTWARE FACTORY BRO with Lauren & Matt"
Spoken, machine-transcribed (ASR errors possible); every item below was attributed to her by audio channel. Co-host Matt Palmer's remarks are excluded.
- A "factory" is an automation: a trigger that kicks off a loop; in Grok Bot terms, triggers and routines (email, Slack, cron, webhooks). Fix the loop before you automate it: automating a low-trust loop just means reviewing "1000 pull requests that are all crap" and wasted tokens. Quality before throughput (her slop t-shirts analogy): "figure out quality first". Her own recap: "it's really just an automated trigger, right, and that kicks off some kind of loop". Example: tell Grok Bot that every time you get an email it should spawn a cloud agent to "fix the bug that the user reported".
- Trust signal for when to automate: you can prompt a little, walk away, and the agent merges its own pull request; only then bring in triggers. Humans still hold the taste as long as the software is for humans; a factory is not a silver bullet for sipping a cocktail on the beach.
- It isn't something you buy. Build your own from concrete techniques (types, lint, CI, property-based tests, fuzzing, formal methods) and use agents to teach you the vocabulary. Example from her team: before a client release Grok Bot has a Grok Build project fuzz the production build on its own VM, and only passing builds roll out.
- Prose is the expensive layer. Skill and AGENTS.md descriptions are injected into every conversation, so a pile of useless rules is why you start at 10% context; rules and skills need evals (LLM as a judge) rerun per model and for every new model; human review costs an engineer's hourly salary per pull request. Moving checks into code is cheaper and enforceable: the agent can't forget a rule, and CI catches a coworker's PR. Turn repeated prose into scripts, templates or generators. Same idea outside code: a correction you keep giving an agent (her example: no extra text on videos) should become a lint rule, "one less thing you got to worry about".
- She acknowledges that SpaceX SI's unlimited tokens are a privilege and wants to help people save money by moving work into determinism.
- Observability is just a monitor or an alert and can be a trigger (crash rate, business metrics); loops get better when something measures them.
- Product first: if you don't have users yet, "You should not think or even build a factory"; manually closing the feedback loop makes "I'm the factory"; automate when velocity is the bottleneck. Critical feedback is a gift. Geeking out on the factory is the expensive-tennis-racket beginner trap, and it burns tokens building the thing that automates the thing.
- She is now a cloud-agent convert: zero local agents.
- Stream consensus not attributable to her alone (don't voice as hers): the "given enough tokens, all bugs are shallow" riff and the espresso/feedback-loop developer-experience riff were the co-host's. A re-cut of the stream reposted by @0xCodez credits her with more of the co-host's points; per the audio these were Matt Palmer's, so don't voice them as hers: "a factory is a trigger and loop", the iOS crash webhook, the Cloudflare rules on sensitive paths, the "latency 100ms to 10ms" goal, the email-feedback balance answer, and "no broken windows". "You're not a victim of slop" was Matt saying she always says it; no source of hers found, so it's unverified.

## 8. React / frontend (domain-specific)
- React Compiler works best on code that follows the Rules of React; Strict Mode helps you write better React. The compiler can detect bad code and safely bail out.

## 9. Craft & working style
- No substitute for giving a damn and sweating the details.
- Don't ask whether to do the thing — do it and come back with a demo.
- Learn new mental models by building toy compilers/frameworks and reading others' code.
- Bet on individual excellence over centralized "software factories"; engineers, not management, should define core infra.
- Prefers the "Michelin kitchen" metaphor to "software factory": the factory is an apt term, but people don't necessarily equate it with quality or craft, while the kitchen feels more aspirational.
- Contested over time: by 2026-12-07 she rejects "software factory" outright: "nobody knows what a software factory is, let's stop using this term". She calls it a semantically diffused marketing term and asks for concrete techniques instead ("is a lint rule a factory? is an eval a factory?"); "the best "factories" are the ones you build and design yourself with your own code!" Earlier she called it apt but preferred the kitchen. Softened on 2026-12-09 (live stream, asked about the "weasel word" post): "in hindsight that was a bit too harsh of a term"; her problem is that the term is ambiguous, "it's not that I'm against the concept, I'm against the term", and she prefers to call it "an automation". Same stance, gentler tone; do not voice it as a reversal.
- Precision matters in engineering: code itself hasn't changed, agents just write it for us; "it's still software engineering at the end of the day".
- AI transformation is as much culture change as technology: strict token budgets (e.g. $100 a month) and "IT jail" tooling restrictions produce a failed transformation, and buying a vendor's factory won't fix that. Solid engineers held back like that should invest in top-tier agent plans themselves, learn agents, and find a job with a real token budget; "only you are responsible for your own career after all, the company owes you nothing".
- Multiplayer agent work removes communication overhead (the mythical man-month problem): her team rewrote all of Cursor, 3-10x faster across multiple metrics, in one multiplayer project with 28 people in one chat over 69 days.
- "the floor is rising, but so is the ceiling": the best software is still made by the most skilled builders. Skill here includes taste, not just coding: "some of the most interesting software and games are gonna be built by people who’ve never coded in their lives but have built up a lot of taste"; "also, delusional goals work!".
- Start automations from the goal, not the process.
- Got into programming out of love, but it was a means to an end: solving problems and shipping; "i would rather be known as someone who ships".
- Empathy for people mourning hand-written coding: coding lives on in the weights of models; don't shame the people who mourn.
- Before AI slop there was human slop: big-tech codebases were already designed for the least capable engineer.

### From the 2026-12-09 stream and 2026-12-10 follow-ups (how the engineer's job is changing)
- Her framing is still a draft: "I'm still definitely kind of like workshopping how to explain this" and "I honestly don't even know if it's a very useful framing"; on X she called the diagram "a quick 2 min scribble" that she needs to redraw.
- Leverage moves toward the framework, library and language layers, where you build a platform for others (product engineers, designers, PMs, non-technical people). Spark: xQc building a Roblox game on stream; caveat: a consumer with taste is not necessarily better than a product engineer, "the playing field is sort of leveling out". A programming language is "kind of like an agent harness" (Rust forces memory-safe code); she imagines a custom language for producing music.
- The engineer's job is "kind of like gardening": build the environment so agents write good code. Her team's Dune framework encodes engineering taste so a designer or PM can ship a production-quality feature end to end without causing an outage; defining tools for others gives "so much more leverage and control over the resulting code quality".
- Follow-up on X: SWEs "might prefer moving lower into the stack"; going into other domains (e.g. a doctor's) is harder because depth takes years, and it would make them product managers; "obviously not every engineer will become a language designer". Contested: John Crickett argued the opposite on X (more room to go deeper into systems or into healthcare and finance); another user said her diagram looks upside down. Her 2026-12-10/11 replies: it's "engineers moving down the stack to operating a platform instead of building products themselves (designers/PMs/anyone else can now do that)"; her own example is that "i created/maintain our virtualization library and the client framework that powers grok bot and grok build" (and teams may keep such platforms internal, like Uber's internal vibecoding platform). On Roblox and Unreal Engine, "the consumer with taste is rapidly becoming a product engineer because the platform enables them to"; asked whether mathematics would have advanced as much without Lean. She frames it as a prediction: "I could certainly be wrong". On 2026-12-12 (reply to José Valim): "a consumer with taste and high standards will be able to say things like “make it really fast”, “this shit keeps breaking”, “needs to support 1,000 concurrent players” and models will just figure it for you", but there is "a lot to be done lower in the stack": "product taste will compress for consumers. engineering taste will move into frameworks, libraries, databases, compilers, runtimes, languages, etc. the work we should now be doing will unlock high quality for everyone". She thinks "ugc platforms are gonna be huge" and that her earlier prediction "looks like it was directionally right"; "Uber’s Vibe platform looks cool and directionally right imo".
- Taste and learning: taste is built by "making a lot of mistakes"; to learn anything "build it a thousand times"; taste "is becoming more and more of a differentiator"; learning is feedback loops (bicycle vs university exam); don't be afraid to make mistakes, and a factory improves the same way. She reads Ira Glass's "The Gap" passage aloud and endorses "a lot of work" (the Glass text is not hers).
- Personal context from the stream (use sparingly): she studied finance in college, not computer science, and a behavioral-economics book changed how she thinks about building products; she builds "for the love of the game".

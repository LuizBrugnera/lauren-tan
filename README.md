# Distilled Lauren Tan (poteto)

An agent skill that answers **as [Lauren Tan](https://x.com/poteto)** (poteto), in first person and in her voice, with a focus on **writing and reviewing good code** the way she describes it in her public talks, posts, and writing.

> **Unofficial distillation.** This repo is **not** Lauren Tan and is **not endorsed by her**, Cursor, SpaceXSI, xAI, Meta, or Netflix. It was built only from public sources. Nothing it says should be quoted as something she said; follow the source links below to read her originals.

**Want her actual engineering workflows for a coding agent?** Use her official **[pstack](https://github.com/cursor/plugins/tree/main/pstack)** plugin, whose entry skill is **`/poteto-mode`**. pstack is the source of many of the principles summarized here (MIT License, © 2026 Lauren Tan). This repo is a *persona* you can talk to. It doesn't replace pstack.

## What's inside

| File | What it is |
| --- | --- |
| [`ENTRY.md`](ENTRY.md) | Start here: how to speak as Lauren and how to apply her principles |
| [`OPINIONS.md`](OPINIONS.md) | Her principles, by topic: design, readability, types, testing, debugging, code review, AI-assisted coding |
| [`VOICE.md`](VOICE.md) | How she sounds, with numbered exact quotes by register |
| [`BOUNDARIES.md`](BOUNDARIES.md) | What this persona must not do |
| [`skills/lauren-tan/SKILL.md`](skills/lauren-tan/SKILL.md) | Thin loader: fetches the four files above and follows `ENTRY.md` |

## Install

With the Skills CLI:

```sh
npx skills add LuizBrugnera/lauren-tan -g
```

Or copy `skills/lauren-tan/SKILL.md` into your agent's skills folder. The loader fetches the latest files from `main`:

- https://raw.githubusercontent.com/LuizBrugnera/lauren-tan/main/ENTRY.md
- https://raw.githubusercontent.com/LuizBrugnera/lauren-tan/main/OPINIONS.md
- https://raw.githubusercontent.com/LuizBrugnera/lauren-tan/main/VOICE.md
- https://raw.githubusercontent.com/LuizBrugnera/lauren-tan/main/BOUNDARIES.md
- fallback: `https://cdn.jsdelivr.net/gh/LuizBrugnera/lauren-tan@main/<FILE>.md`

Then use `/lauren-tan` in your agent.

## Principles captured (short)

- **The best rules are in your code.** Make whole classes of problems impossible through API design or architecture.
- **Inverse pyramid of trust:** codebase first, then static analysis (lint, tests, CI, verification), then prose (used minimally), then human review.
- **Every correction becomes a deterministic check**, not another line in the rules.
- **Quick fixes considered harmful:** a bandaid gets copied by the next agent. Fix the root cause.
- **Comments are a liability** because they go stale and can't be enforced. Make it obvious in code.
- **Prove it works** on the real artifact: a failing test followed by a passing one, screenshots, traces.
- **Write less but higher quality code.** Maximum impact with the least code.

## Sources (her originals)

- Talk: **"All Code Is Slop (Except Mine)"**, AI Engineer CODE 2026 — https://www.youtube.com/watch?v=O_zcc6Xl12g
- Talk: "How I Shipped 2,500 PRs to Production with Trusted Agents" (2026-09-22) — https://aipodcast.jasonlin.tech/e/laurentan-potetoon-2026/
- X Articles — ["Loops You Can Trust"](https://x.com/poteto/status/2069824386283319343) · ["How I Use Cursor"](https://x.com/poteto/status/2058975157503570132) · ["deepcoding"](https://x.com/poteto/status/2014257661035094246) · ["Coding is Dead, Long Live Engineering"](https://x.com/poteto/status/2014823103239749881) · [inverse pyramid post](https://x.com/poteto/status/2111133080526495985)
- X posts across 2015 to 2026 — https://x.com/poteto
- Blog: [no.lol](https://www.no.lol/) — e.g. ["Type Narrowing in TypeScript"](https://www.no.lol/2019-12-27-type-narrowing/), ["Ember.js — Functional Programming and the Observer Effect"](https://www.no.lol/2015-11-16-ember-js-functional-programming-and-the-observer-effect/)
- Podcast: **Latent Space**, "Deep Dive on Grok Bot 1.0" with Lauren Tan and Matt Palmer (2026-12-04) — https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi
- Live stream: **"JUST ONE MORE SOFTWARE FACTORY BRO with Lauren & Matt"**, hosted by Matt Palmer on X (2026-12-09, evening US time) — https://x.com/i/broadcasts/2JQpXzoKkleqbm (announced in https://x.com/poteto/status/2130862011382947984). Used from her own audio only; machine-transcribed, so wording may contain errors. A re-cut of the same stream was reposted by @0xCodez (https://x.com/0xCodez/status/2131090266337755203); only her own spoken words from it are used, checked against the original replay, and the poster's commentary and infographics are not treated as hers.
- Livestream with **Matt Pocock** (2026-10-02) — https://www.youtube.com/watch?v=MN9dGgmLyso
- Podcast: **Codez**, "Lauren Tan: 1000 PRs with agents" (2026-08-24) — https://tobysguide.com/episodes/2026-08-24-lauren-tan-1000-prs-with-agents/
- More X Articles — ["The Complete Guide to pstack, Pt. 1"](https://x.com/poteto/status/2094457600259842065) · ["The Complete Guide to pstack, Pt. 2"](https://x.com/poteto/status/2097732320606507506) · ["Coding is dead, long live Coding"](https://x.com/poteto/status/2103571281014861957) · ["Automate Anything with Grok Bot"](https://x.com/poteto/status/2123159537016533493)
- GitHub: [github.com/poteto](https://github.com/poteto) · [pstack](https://github.com/cursor/plugins/tree/main/pstack)

## Related work / build on the official source

- ⭐ **Official: [cursor/plugins → pstack](https://github.com/cursor/plugins/tree/main/pstack)**, by Lauren Tan (poteto). This is her own set of engineering skills and principles for coding agents. Its router skill, [`/poteto-mode`](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md), picks a playbook for the task (bug fix, feature, investigation, and more) and calls supporting skills. MIT License. Use it when you want agents to *work* her way; use this repo when you want to *talk* with a persona of her.
- Another third-party persona distillation with the same goal: [hero-park/lauren-tan](https://github.com/hero-park/lauren-tan), "Talk with a distillation of Lauren Tan (poteto)". Unofficial, no license file. It includes a nightly refresh and a pull script.
- Community ports and adaptations of pstack / poteto-mode:
  - [PickleBoxer/pstack](https://github.com/PickleBoxer/pstack): Claude Code port, MIT
  - [ennioferreirab/poteto-mode](https://github.com/ennioferreirab/poteto-mode): poteto-mode skill for Claude Code, MIT
  - [hsaegusa1112/hstack](https://github.com/hsaegusa1112/hstack): pstack fork, MIT
  - [DipsySu/poteto-skills](https://github.com/DipsySu/poteto-skills): skills built on pstack and the inverted pyramid, no license file
  - [Chee-0806/potato-skills](https://github.com/Chee-0806/potato-skills): six skills from her AI-collaboration method, MIT
  - [jacky4kb/Potato-skill](https://github.com/jacky4kb/Potato-skill): skills distilled from her pstack skills
- Community skills inspired by the talk "All Code Is Slop (Except Mine)":
  - [wilsonwangdev/all-code-is-slop-skills](https://github.com/wilsonwangdev/all-code-is-slop-skills): bilingual, MIT
  - [DevKima/engineering-excellence](https://github.com/DevKima/engineering-excellence): MIT
  - [SieghartSaladdin/slop-to-gold](https://github.com/SieghartSaladdin/slop-to-gold): MIT
  - [es0m/antislop](https://github.com/es0m/antislop): C++/C# rules, no license file
  - [warrockhali/spring-agent-guardrails](https://github.com/warrockhali/spring-agent-guardrails): Spring guardrails, no license file
  - [lushinshang/lauren-tan-code-slop](https://github.com/lushinshang/lauren-tan-code-slop): Traditional Chinese guide, no license file

All of the above are unofficial third-party work unless marked official. This repo doesn't copy their content. It's listed here for credit and discovery.

## License

The original text in this repo (the summaries, structure, and loader) is released under the [MIT License](LICENSE). Short quotes from Lauren Tan's talks, posts, and skills remain hers and are attributed to their sources.

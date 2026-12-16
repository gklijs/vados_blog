Yesterday afternoon I was a bit stuck at work, so I went out for a walk to blow off some steam,
along a route just parallel to the highway. Halfway along I met the cat at the top, sitting on the
back of a red bench and looking thoroughly unconvinced. Just past it there was a little farm with
goats and chickens. It did the trick.

A month ago, in [Pulling the chain yourself](/society/2026/pulling-the-chain-yourself), I mentioned
setting up a software factory for [skilj](https://github.com/gklijs/SkilJ) with
[swamp](https://github.com/swamp-club/swamp), right after one issue had been through it. Since then
the factory has taken real issues through to reviewed diffs, switched tools halfway through, and
made me think harder about how much I actually want to hand over.

A month of other work piled up while I wasn't writing too, including [skilj.dev](https://skilj.dev),
[vados](https://github.com/gklijs/vados) 0.7.0 (which this blog now runs on) and
[schema_registry_converter](https://github.com/gklijs/schema_registry_converter) 6.1.0, so those
are at the bottom.

## Why the factory never commits

The factory runs fixed stages: `triage`, `planning`, `plan-review`, `implementing`, `verifying`,
`code-review`, and `handoff`. At `handoff`, it writes a proposed commit message to `commit.txt` in
my local checkout, notes what to look at first, and stops. It never runs `git commit`, it never
pushes, and it never approves its own gates.

Keeping commits manual has been a hard rule from day one. Honestly, I don't always check every line
of the diff before committing, though I sometimes do. Even when I only skim, the manual step still
prevents automatic attacks and stray pushes, because committing and pushing needs a password that no
agent has access to.

The deeper reason is simply that I don't trust the AI. David Hume pointed out almost three centuries
ago that seeing the sun rise every morning gives you habit, not logical certainty that it will rise
tomorrow. A language model demonstrates Hume's problem of induction much faster than astronomy does.
Ten clean runs in a row don't prove the eleventh won't quietly weaken an authorisation check or
reshape a test so it passes for the wrong reason.

In *Final Fantasy IX*, underneath the quiet farming village of Dali sits a hidden factory churning
out Black Mages from Mist. Eggs roll down a conveyor belt (one machine is literally powered by a
chocobo chasing a Gysahl Green on a stick), lifeless figures ride hooks to the packaging room, and
they are sealed into barrels and shipped to Alexandria with nobody asking what goes inside the
crates. That is what an unchecked software factory looks like: tidy packaging, steady throughput,
and nobody checking what is in the barrel.

I prefer the posture at the end of *Carl's Doomsday Scenario*, the second *Dungeon Crawler Carl*
book. Carl has to survive inside a dungeon run by a System AI that enforces the rules, hands out the
loot, and would happily watch the whole third floor blow up if it made for better television. When
he traps an unstable Soul Crystal inside a Sheol Glass Reaper Case, he doesn't hand the result back
to the system. He puts **Carl's Doomsday Scenario** into his inventory, contained, and keeps the
final trigger in human hands (even handing Katia the manual detonator on the way to the stairs).
Running `git commit` is considerably less dramatic, and nobody is filming it for a galactic
audience, but the idea is the same: let the system do the heavy lifting, and keep your own finger on
the trigger.

That said, I don't think it has to stay like this forever. I'd like to work toward running on `main`
directly, once I've built enough confidence in the checks. At that point I'll probably let the agent
push to `main` as well. Live a bit dangerously, like Batman.

## First Claude Code, now Antigravity

The factory started in mid-November on **Claude Code**. It was a `@swamp/software-factory` model
with subagents under `.claude/agents/` (`skilj-implementer` on Opus, plus dedicated plan and code
reviewers), Codex as an independent cross-family plan reviewer, and a local Qwen model for smaller
re-reviews so every revision didn't burn a frontier call.

One early snag was a good reminder not to take silence for agreement. Two Codex models (`gpt-6.2-sol`
and `gpt-6.2-astra`) were refused under a ChatGPT login, so the Codex reviewer exited immediately
with no findings. At first glance, zero findings looked like a clean review. Now a non-zero exit or
an empty reply fails the review outright, and the Ollama fallback asks for a 16k context window so
review packets aren't quietly cut off at 2,048 tokens.

This week I moved the factory to **Antigravity** (`agy`). The trigger was practical: I blasted
through the Claude Pro weekly limit in two days and didn't feel like waiting five days. I'd also
heard good things about **Neon**, so I wanted to try it.

What surprised me was how easy the move was. Because the state machine, constraints, prompts and
checks live in the Swamp repository rather than inside one tool's private setup, switching drivers
took a single commit:

- `.claude/skills/` moved to `.agents/skills/`, `CLAUDE.md` became `AGENTS.md`, and
  `.agents/hooks.json` wired up Swamp's audit hook for Antigravity.
- The main orchestrator can now run on a lighter model (Carbon) and spawn Antigravity `pro`
  subagents (`skilj-planner` and `skilj-implementer`, on Neon) for planning and editing.
- **Cross-family adversarial reviews** moved out of ad-hoc Python glue into Swamp workflows
  (`workflow-skilj-plan-review.yaml` and `workflow-skilj-code-review.yaml`): Codex (`gpt-6-luna`)
  and Claude Opus try to refute the plan in parallel, and Claude Opus reviews the finished diff
  (with Antigravity `flash` read-only fallbacks).
- The `verifying` stage runs `rustfmt`, architecture section references and the generated index,
  agent guides, the Allium spec check, `clippy`, `rustdoc`, a CGA panic-analysis baseline check, and
  the test suite (where a skipped test fails the run, as in CI).

In practice, I like the interaction in Antigravity a lot better. Claude sometimes ignored my
"one question at a time" rule, and the orchestrator parts feel noticeably less noisy now.

It isn't watertight yet. A change just failed the architecture check on GitHub, though that was my
own fault: the factory's verify workflow wasn't aligned with every step in GitHub CI yet. Closing
that gap is the work that has to happen before I ever let it push straight to `main`.

In [Skyhooks, cranes and a library I didn't write](/tech/2026/skilj-and-security) I borrowed
Dennett's distinction between skyhooks and cranes. Moving from Claude Code to Antigravity confirmed
it: the coding agent is replaceable. The cranes (the spec, the verification workflow, the
cross-family reviewers, and the manual commit at the end) are what actually hold the work up.

## skilj.dev, vados 0.7.0, and what else landed

A lot else shipped since mid-November.

### skilj.dev

Of everything from the past month, I might like [skilj.dev](https://skilj.dev) the most. It's
finally a product page that feels spot on for less technical people, built around the idea
"Let the agents in. Keep the keys." It is built with vados too, and explains what skilj is for
without burying the reader in Rust and Postgres details on the first screen.

### vados 0.7.0

[vados](https://github.com/gklijs/vados) 0.7.0 came out on 10 December:

- **Contact forms.** `vados contact enable` publishes a real HTML form at `/contact` with fields
  labelled in the site's language, a honeypot, and a thank-you page. It supports three backends:
  Netlify Forms, a Cloudflare Worker next to the static site (checking Turnstile, rate-limiting by
  IP, and emailing each message, already running on my neurodiversity site), or a custom endpoint.
- **Social links to your own pages.** A navbar icon can now point to `/contact`, opening in the same
  tab without `rel="me"` and staying out of the structured data's `sameAs` list.
- Pages with fenced `mermaid` blocks now load **Mermaid 12.4.1** by default.

Moving this blog to 0.7.0 was a good excuse to clean up a few things here as well:

- `netlify.toml` now pins `VADOS_VERSION = "0.7.0"`, uses `npm ci`, and sets standard security
  headers.
- **Site search** is on at [/search](/search), using vados's client-side index with no outside
  requests.
- **Atom feeds moved off `/2026/`** before January breaks every subscription: there is now a
  site-wide feed at [/feed.xml](/feed.xml) plus [/tech/feed.xml](/tech/feed.xml) and
  [/society/feed.xml](/society/feed.xml), with 301 redirects from the old `/2026/feed.xml` paths.
  The home page's `latest` grid now includes Society posts alongside Tech.
- The three diagrams in [skilj 0.2.0](/tech/2026/skilj-0-2-0) now use native fenced `mermaid`
  blocks (with `accTitle` and `accDescr`), replacing the old inline jsDelivr `<script>` that had
  also been leaking raw JavaScript into that post's `.md` version.

### schema_registry_converter 6.1.0

[schema_registry_converter](https://github.com/gklijs/schema_registry_converter) 6.1.0 came out in
late November. It upgrades `apache-avro` to 0.23 (bumping MSRV to Rust 1.89) and re-exports
`apache_avro` under the `avro` feature, so callers can use `schema_registry_converter::apache_avro`
instead of juggling a matching version themselves. `jsonschema` also moved up to 0.63.

### Around skilj

There isn't a 0.5.0 release of [skilj](https://github.com/gklijs/SkilJ) yet, but the factory has
kept it moving:

- **PostgreSQL 19 support**, including `WAIT FOR LSN` for read replicas and `ON CONFLICT DO SELECT`
  for resolving tag ids, plus published documentation at [docs.skilj.dev](https://docs.skilj.dev).
- **MCP endpoints for agents**: both a read-only MCP server for debugging a running app and an MCP
  endpoint exposing commands as agent tools, paired with provenance and propose-then-approve docs.
- **Security hardening and CGA:** live WebSocket role re-verification, serialising `revokeRole`
  with grants, parked-delivery redaction and `forgetSubject` hardening, stricter blob and archive
  authorisation, and a CGA panic-analysis baseline wired into both CI and the factory's verify
  stage.
- **Supporting repos:** [skilj-shop](https://github.com/gklijs/skilj-shop) (a GraphQL storefront
  and event storming board demo on 0.4.0 showing role-enforced fulfilment vs finance views),
  [skilj-swamp](https://github.com/gklijs/skilj-swamp) (the `@gklijs/skilj` Swamp extension for
  calling a running SkilJ 0.4.0 server over REST and GraphQL), and continued work on `skilj-agent`,
  now packaged in Docker for local models with deterministic Rust shapes and `--thinking on-failure`.

*This blog is now built with vados 0.7.0.*

*Photo: [Not entirely convinced](/photos/2026/not-entirely-convinced), by me, taken yesterday on that
walk parallel to the highway. A cat staring at you like that is a fair approximation of how I look at
an unreviewed diff, and Princess Donut would definitely insist on reading the commit message first.*

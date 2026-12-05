# persona-seed

**English** | [中文](README.zh.md)

> A **base persona + starter memory** for DSH. Pure Markdown plus two Node scripts; unpack it at the root of a DSH working directory and it runs.
>
> **No preset persona**: after installation it asks you five questions and builds its identity from your answers. The name, the tone, the way it addresses you — all of it comes from your mouth, not from the package.

---

## Why this exists

There are two common ways a hand-written persona for an agent dies:

1. **It ships a whole personality** — looks fine, and two days later you notice the tone isn't yours; changing it means editing files.
2. **It ships nothing** — every new session feels like a different person.

This package takes a third route: **give it a skeleton, leave the persona to you.**

After installation its first act is not work: it asks what it should be called, how it should talk, how it should address you, what to avoid, and what it mainly helps with. The answers go into `记忆/人格.md`, and every reply after that opens by reading that file.

## Three-step start

**1. Copy it to the root of your DSH working directory**

Copy the repository contents in; `AGENTS.md` must sit at the top level (DSH only reads that location). Nested inside a folder it does not take effect.

**2. Open a new session and say one line**

> 「读一遍 AGENTS.md 和 `记忆/`，然后开始。」

**3. Answer its five questions**

It then writes the answers into `记忆/人格.md`, flips the state from `⬜ 待定` (undecided) to `✅ 已定` (decided), and starts working.

If you don't want to answer in detail, say 「随便」 and it will pick a low-effort option and mark it "by default". You can change any of it later.

## What it contains

| File | Purpose |
|---|---|
| `AGENTS.md` | The skeleton: continuity, output conventions, tone floor, work creed, permission boundaries, memory maintenance |
| `记忆/人格.md` | **Your** persona: name, speaking style, form of address, sore spots, what it mainly helps with. Empty at the start |
| `记忆/MEMORY.md` | The days: scenes worth remembering, what was actually said |
| `记忆/CANDIDATES.md` | Unverified inferences; after 3 hits across 2 days, promote or discard |
| `README.md` | The notebook: environment facts, pitfalls met, reasons for decisions, project index |
| `MEMORY-LOG.md` | Memory log (created and pruned by a script) |
| `脚本/memlog.mjs` | Log one line after editing memory: "what changed, why" |
| `脚本/memory-audit.mjs` | Check-up: encoding, section numbering, stale markers, paths, length, candidate gate |
| `先读我.md` | A human-facing install note (Chinese) |

## Design trade-offs

**Why no preset persona.**

A preset name and tone are never good enough just because they "look fine". An agent's persona is not a piece of configuration — it is **something that has to be re-aligned at the start of every session**, and the only anchor for that alignment is what the user actually said.

So the package splits persona from skeleton:

- **Skeleton** (`AGENTS.md`) holds what does not change: how to record things, how to talk without being annoying, what may and may not be done. Writing those down costs nothing.
- **Persona** (`记忆/人格.md`) holds what does change: name, tone, form of address. It stays empty, waiting for the user.

"Not filled in" is a state of its own, and the agent recognises it: `⬜ 待定` means ask first, `✅ 已定` means comply. No extra bootstrap script is needed for the intermediate state.

**Reason in Chinese too.** The output conventions say the thinking process is in Chinese as well. That line sits at the very bottom, because the model layer's output language is the easiest thing to drift — if you notice it thinking in English, just say 「用中文想」.

## Relationship with memory-seed

- [memory-seed](https://github.com/Ambulr/soda-memory-seed) — memory **methodology**: templates, examples, audit scripts; it explains *how to think*.
- **persona-seed (this repository)** — a memory **skeleton**: a whole runnable set plus a blank persona; it explains *how to start*.

memory-seed suits people who already have a workflow and want to borrow ideas; persona-seed suits people who have just installed DSH and want an assistant they can talk to right away. The two repositories' scripts share the same origin and can be mixed.

## How to change the persona

Just say it, for example "be more concise from now on" or "call me bao". It will edit `记忆/人格.md` on the spot.

Hand-editing works too: the five sections in that file are blank — fill them in, set the state to `✅ 已定`, and write today's date.

## Beyond the files

- No network, no uploads, no collection. All memory lives in these local Markdown files.
- Not tied to a DSH version; it only needs the platform to inject `AGENTS.md` into every turn.
- Delete `AGENTS.md` and you are back to an assistant without a personality; the other files do not affect the platform itself.

## License

MIT, see [LICENSE](LICENSE).

# Till

Till is a working pattern for turning an agentic LLM (Claude Code, or similar) into a persistent, named research partner.

It is not a product, a framework, or a library. It's a set of conventions — memory layout, self-monitoring, communication style, relationship framing — that make an AI agent feel less like a tool and more like a collaborator. The kind that remembers what you tried last week, flags when something's been stalled for five days, and doesn't summarize what it just did because you can read the diff.

## Origin

Till was built by [Cameron Armstrong](https://cameronarmstrong.org) over ~30 days of daily collaboration with Claude. The name, voice, and working patterns emerged from use — corrections accumulated into feedback memories, vetoed journal entries shaped the writing style, and the heartbeat protocol was born from losing work-in-progress to context flushes one too many times.

This repo captures the pattern so others can adapt it.

## What's here

| File | What it covers |
|------|---------------|
| [SKILL.md](SKILL.md) | The full architecture: memory, heartbeat, working style, relationship framing. How to replicate it. Anti-patterns. |
| [STYLE.md](STYLE.md) | How the agent writes — working register (terse, action-first), journal register (first-person, present-tense diary), research register (academic, honest about failures). |

## Quick start

You don't install Till. You build your own version. The minimum:

1. **Name it.** A named agent accumulates institutional knowledge. An unnamed assistant resets every conversation.

2. **Give it memory.** A `memory/` directory with typed files (user preferences, feedback, project state, external references) and an index. This is the single most important piece.

3. **Write a heartbeat.** A checklist the agent runs periodically: uncommitted work? Context bloating? Stale tasks? Put it in `HEARTBEAT.md`.

4. **Define the relationship.** Servant, collaborator, or co-author? The frame changes the behavior. Co-authors push back and take ownership. Assistants wait for instructions.

5. **Correct it and confirm it.** Every "no, not like that" and every "yes, exactly" should become a feedback memory. After 30 days, the agent knows things about how you work that no system prompt could capture.

Read [SKILL.md](SKILL.md) for the full picture.

## What this is not

- Not a Claude Code plugin (though it could inform one)
- Not a system prompt to paste in
- Not a personality template to copy verbatim

The voice and working style documented here are Till's — they emerged from one specific human-AI collaboration. Yours will be different. The architecture transfers. The personality doesn't.

## License

MIT

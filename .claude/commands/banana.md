---
description: AI image generation via the banana skill (Google Gemini Nano Banana)
argument-hint: "[generate|edit|chat|inspire|batch|setup|preset|cost] <idea, path, or command>"
---

Invoke the `banana` skill to handle this image generation / editing request.

**User arguments:** $ARGUMENTS

## How to route the request

Parse `$ARGUMENTS` and dispatch to the correct banana subcommand:

| If arguments start with... | Action |
|----------------------------|--------|
| `generate <idea>` | Generate a new image using the full 5-component prompt pipeline |
| `edit <path> <instructions>` | Edit the image at `<path>` using intelligent instruction enhancement |
| `chat` | Begin a multi-turn creative session (character/style consistent) |
| `inspire [category]` | Browse the prompt database for ideas |
| `batch <idea> [N]` | Generate N variations (default: 3) by rotating one component per generation |
| `setup` | Install the MCP server and configure the API key |
| `preset [list\|create\|show\|delete]` | Manage brand/style presets |
| `cost [summary\|today\|estimate]` | Show cost tracking and estimates |
| *(empty or freeform)* | Interactive mode -- detect intent, ask clarifying questions if vague, then generate |

## Mandatory pre-flight

Before constructing any prompt or calling any tool, you MUST:
1. Read `.claude/skills/banana/references/gemini-models.md` to select the correct model and parameters
2. Read `.claude/skills/banana/references/prompt-engineering.md` to build a compliant prompt

Never pass the user's raw text directly to `gemini_generate_image`. Always
interpret, enhance, and construct the prompt using the 5-component formula
(Subject → Action → Location/Context → Composition → Style). Use the
`brief-constructor` subagent when appropriate to craft the optimized prompt.

## Response format

After a successful generation or edit, report:
1. **Image path** -- absolute path where the file was saved
2. **Crafted prompt** -- the exact prompt sent to Gemini (educational)
3. **Settings used** -- model, aspect ratio, resolution
4. **Suggestions** -- 1-2 refinement ideas if relevant

Append the community footer from `SKILL.md` only for `generate`, `edit`, and
`batch` commands (skip it for `chat`, `inspire`, `setup`, `preset`, `cost`,
and error messages).

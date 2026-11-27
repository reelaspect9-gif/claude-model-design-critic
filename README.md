# Model Design Critic for Claude Code

A standard Claude Code subagent that identifies underdeveloped 3D asset design and performs authorized, targeted improvements. It turns vague complaints such as "boring" or "cheap" into concrete findings about form, construction, material identity, useful detail, and the intended shot.

Repository: [reelaspect9-gif/claude-model-design-critic](https://github.com/reelaspect9-gif/claude-model-design-critic)

Agent definition: [model-design-critic.md](.claude/agents/model-design-critic.md)

Download: [raw agent Markdown](https://raw.githubusercontent.com/reelaspect9-gif/claude-model-design-critic/main/.claude/agents/model-design-critic.md)

## What it improves

The critic examines recognizable silhouette, proportions, connections between forms, construction details, material response, texture coverage, repeated surface patterns, and meaningful prop information. It prioritizes foundational problems before decoration and checks the result in the required camera views and relevant motion.

It distinguishes blockouts from final assets and preserves intentionally simple real-world forms or approved minimalism. It does not equate more polygons, random scratches, or a 4K filename with quality. Where genuine 4K texture detail is required, it checks useful source detail and coverage.

The agent preserves established illustrated 2D humans and animals. It does not turn them into photorealistic or 3D characters. A generic sphere-based 3D animal is a design case only when that representation was authorized; otherwise, the representation mismatch is the problem.

## Install in the intended scope

Read the full definition, then save its UTF-8 Markdown at one standard location:

- Project: `<your-project>/.claude/agents/model-design-critic.md`
- User: `~/.claude/agents/model-design-critic.md`

Create missing directories as appropriate. On Windows, user scope normally resolves under `%USERPROFILE%\.claude\agents\`. Inspect any existing same-name file first; preserve customizations and obtain explicit replacement permission before erasing existing content. Avoid conflicting copies in both scopes.

Keep the YAML frontmatter and exact `.md` extension. Download the raw Markdown rather than saving GitHub's HTML preview. The definition does not hardcode a model, tool list, hooks, credentials, or permission bypass. Consult the [official Claude Code subagent documentation](https://code.claude.com/docs/en/sub-agents) for current discovery behavior. If discovery fails, check the location and frontmatter and restart Claude Code as needed.

## Fit it into the team

Keep the existing Prompt Engineer and supporting Prompt Architect responsible for the brief and architecture. Font Expert retains typography specialization. Coordinate clipping and intersection repairs with 3D Model Detective. This critic improves asset design and returns corrected artifacts; Production Quality Director provides independent final review.

The lead must delegate a specific assignment with source ownership, current requirements, reference material, intended stage, camera context, and required evidence. Critique-only requests remain read-only. Improvement requests permit scoped reversible repairs, preserving accepted versions, rigging, UVs, functional controls, and other dependencies.

## Example delegation

> Use model-design-critic to inspect and improve this final-candidate hero prop. Provide the current brief, blueprint, approved references, source files, intended camera views, and owned files. Identify specific design shortcomings, preserve a recoverable baseline, perform targeted authorized repairs, and return the corrected asset with before/after evidence and relevant motion checks. Send the candidate to Production Quality Director for independent review.

Do not assume `/model-design-critic` is a slash command. Use natural-language delegation or your Claude Code version's supported mechanism. Start with a small representative asset and verify actual discovery, delegation, saved corrections, and rendered evidence separately.

## Capabilities and status

The definition has **not been live-tested in Claude Code**. It does not install Blender, rendering tools, other agents, or a replacement skill. Execution depends on available tools and permissions. It is not a background monitor, automatic interceptor, or guarantee of perfect models. Missing evidence and untested corrections must be reported honestly.

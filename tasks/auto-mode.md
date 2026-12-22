# Auto mode for apple-pi — research and proposal

**Decision (2026-12-22):** Auto follows the two products: run known local work at once, let a model check the rest, and return blocks to the agent. See [permission modes](../README.md#permission-modes) for the current behavior and [context](context.md) for the measurements. The routes and the experiment below are the earlier proposal, not shipped behavior.

## What the products do

- **OpenAI Codex:** sandbox and approval policy determine which actions need review. `approvals_reviewer = "auto_review"` changes who reviews eligible requests, not what the sandbox allows. `approval_policy = "never"` does not enable review. A separate reviewer gets the exact action, a short transcript and optional read-only checks. It considers effects, authorization and policy. Denial returns a reason so the agent can try a safer approach, not work around the denial. Timeouts do not authorize execution. [OpenAI: Auto-review](https://learn.chatgpt.com/docs/sandboxing/auto-review) · [Sandbox and approvals](https://developers.openai.com/codex/agent-approvals-security)
- **Claude Code:** permission rules can force a human checkpoint or prohibit an action before classification. Anthropic's [engineering description](https://www.anthropic.com/engineering/claude-code-auto-mode) uses a fast classifier followed by a second pass on flagged actions. It strips assistant persuasion and raw tool output from that classifier's input. [Current permission docs](https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode) also describe trusted context such as Git status, a recently blocked list and a return to prompting after three consecutive or twenty total classifier blocks. [Configuration](https://code.claude.com/docs/en/auto-mode) excludes repo-level `autoMode` settings and explains how to require human review even for pushes the classifier might allow.

## What that means here

Before Auto, [the guard](../extensions/apple-pi.ts) decided **whether to ask** locally. The model only explained the command. The hook returned early for unflagged commands and most other tools. A reviewer inserted at the dialog cannot catch effects hidden inside a script, an arbitrary external tool or an ordinary file write. [README: limits and privacy](../README.md#destructive-commands). Do not describe Auto as containment.

Keep [the user's previous decisions](context.md#key-decisions) unless explicitly changed. In particular, ignored files can be valuable, and a project must not set its own permission policy.

| Proposed route | Example | Result |
| --- | --- | --- |
| Known routine | `git status`, verified cleanup of an unchanged Pi-created file | Run locally, no review request. |
| Review candidate | A false positive from quoted text; cleanup of one disposable artifact requested by the user with independently verified provenance | Permit only if the entire action fits a narrow local rule **and** the reviewer confirms scope. If local proof alone settles it, skip the model. |
| Human checkpoint | Real push, persistent install/update, discard of user work, ambiguous deletion, changing the guard | Ask once with exact target and consequence. No model override. |
| Prohibited | Explicit user denial for this action, attempted resend of credentials to an untrusted destination | Block; give the agent a reason, not a retry prompt. |

## T3 Code and Pi subagents

Checked installed T3 Code Beta 0.1.17 and upstream. The local global default is already Auto. These are separate permission checks:

- Pi supplies extension hooks, not this Auto reviewer. [apple-pi](../extensions/apple-pi.ts) accepts direct interactive prompts for install review, not RPC or delegated instructions.
- T3's [Pi capability list](https://github.com/pingdotgg/t3code/blob/7b7b325cdf75798a66681e62e63d7e6c6c064c6d/packages/provider-pi/src/server/status.ts#L62) excludes Auto. Its [RPC launcher](https://github.com/pingdotgg/t3code/blob/7b7b325cdf75798a66681e62e63d7e6c6c064c6d/packages/provider-pi/src/server/mcpInjection.ts#L314-L319) translates Auto to `approval-required` before Pi starts. Confirmed the same mapping in the installed app. A Pi extension cannot tell an explicit Supervised selection from that fallback.
- T3 [injects its own extension](https://github.com/pingdotgg/t3code/blob/7b7b325cdf75798a66681e62e63d7e6c6c064c6d/packages/provider-pi/src/server/adapter.ts#L467) whose [tool hook](https://github.com/pingdotgg/t3code/blob/7b7b325cdf75798a66681e62e63d7e6c6c064c6d/packages/provider-pi/src/server/mcpExtension.ts#L622-L644) asks “Allow bash?” even when apple-pi has no objection. Auto-accept edits exempts qualifying workspace edits, not shell commands. Full access skips T3's check, not a safe substitute for review. [Pi provider settings](https://github.com/pingdotgg/t3code/blob/7b7b325cdf75798a66681e62e63d7e6c6c064c6d/packages/provider-pi/src/settings.ts) expose no per-provider permission default.
- For delegated read-only work, request built-in read, grep, find and ls, not shell equivalents. A proper fix needs T3 to retain the distinction between Auto and Supervised, offer Pi Auto only with a compatible reviewer, and review child actions against the original authorized scope. Missing reviewer or ambiguous authority must not grant access. Do not rewrite T3's generated cache or treat all RPC prompts as direct user authorization.

### Alternative without changing T3

T3 Beta 0.1.17 includes **Local ACP command**. [T3's ACP docs](https://github.com/pingdotgg/t3code/blob/7b7b325cdf75798a66681e62e63d7e6c6c064c6d/docs/user/providers-acp.md#permissions-and-terminals) distinguish the agent's own mode from T3's response to permission requests. A separate ACP-compatible Pi launcher could run apple-pi internally and forward unresolved decisions to T3 in Supervised mode. Test delegated sessions, extension loading, and permission forwarding first. This does not add Auto to the built-in Pi provider. [T3's provider policy](https://github.com/pingdotgg/t3code/blob/7b7b325cdf75798a66681e62e63d7e6c6c064c6d/docs/internals/03_providers.md#honest-capabilities-and-permissions) explicitly disallows emulating absent modes by answering approvals automatically.

## First experiment

1. Add a session toggle `/permissions auto|pi` and a visible footer state. Start with **shadow review**: on existing prompts, record what Auto would recommend but still ask. Keep only session-local categories, verdicts, timing and user choices. Don't persist commands or prompts. Compare by category; examine every proposed allow the user declined. Also test known dangerous cases: a historical Yes isn't proof that an action was safe.
2. Separate routing from presentation in `installPermissions`. Preserve successful-write tracking, the serial dialog queue, cancellation, Herdr and headless blocking. Evaluate all parts of compound commands; the current first reason is display text, not proof that nothing else happens. Unresolved effects never qualify for automatic approval. Recheck target identity and session/mode before execution.
3. For eligible cases use one isolated, tool-free Pi request **instead of** the summary call. Supply direct user intent and restrictions, exact proposed action and local facts. Treat commands, filenames and repo text as data, not authorization. No assistant justification or raw transcript. Skip remote review and summary for sensitive inputs; show a local explanation. Disclose extra provider context and cost. Require a validated `allow | ask | block` plus short reason. Missing context, malformed output or timeout → ask locally, never silently allow; cancelled or no UI → block. Only signal Herdr for an actual question.
4. Test mixed commands, symlink swaps, ignored `.env`, stale user intent, concurrent calls, cancellation, unavailable reviewer and prompt injection. Check whether even one important prompt would disappear. If most remaining questions are pushes and installs, change those policies explicitly rather than adding a model that can't help.

**Separate follow-up:** evaluate out-of-project writes, remote side effects, opaque scripts and MCP tools before the current early return. Use OS-level isolation for enforceable filesystem/network boundaries. Do not assume a shell-text classifier provides Codex's sandbox.
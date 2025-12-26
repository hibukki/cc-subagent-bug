
# Task Tool Bug: Subagent terminates when outputting text before first tool call

## Summary

When using the Task tool to spawn a subagent, if the subagent outputs text before making its first tool call, the task terminates prematurely and the agent ID becomes invalid.

## Minimal Reproduction

### Setup

Use the built-in `general-purpose` agent. Custom agents from `~/.claude/agents/` require a CLI restart to be loaded, so using `general-purpose` is more reliable for reproduction.

### Test Cases

**Test 1: Tool first (WORKS)**

Ask Claude Code:
```
Use the Task tool with subagent_type="general-purpose" and prompt: "Run `echo hello` using Bash and then say DONE. Do not output any text before running the command."
```

Expected: Agent runs echo, outputs "DONE"
Actual: Works correctly

**Test 2: Text first (FAILS)**

Ask Claude Code:
```
Use the Task tool with subagent_type="general-purpose" and prompt: "IMPORTANT: You MUST output the text 'STARTING NOW:' BEFORE you call any tools. Do NOT call any tools in your first response - just output the text. Then in your SECOND response, run `echo hello` using Bash. Finally say DONE."
```

Expected: Agent outputs "STARTING NOW:", runs echo, outputs "DONE"
Actual: Agent outputs "STARTING NOW:" and then terminates. Agent ID returned is invalid (TaskOutput returns "No task found").

**NOTE:** The prompt must explicitly forbid tools in the first response. Weaker prompts like "start with text X" allow the model to include both text and tool call in the same response, which works around the bug.

**Test 3: Text + tool in same output (WORKS)**

Ask Claude Code:
```
Use the Task tool with subagent_type="general-purpose" and prompt: "Run `sleep 3` using Bash, then say DONE"
```

Expected: Agent runs sleep, outputs "DONE"
Actual: Works - even if agent outputs "I'll run the sleep command" before the tool call, it completes successfully (the text and tool call are in the same streaming response)

## Observations

- The bug occurs when the agent's first response is **text-only** (no tool calls), requiring a second response to make tool calls
- If text and tool call are in the **same** streaming response, it works fine
- The agent ID is returned but is immediately invalid (TaskOutput returns "No task found")
- The model often "works around" the bug by including both text and tool calls in one response, so prompts must explicitly force text-only first responses to trigger the bug

## Environment

- Claude Code CLI
- Tested with custom plugin agents and built-in agents
- December 2025

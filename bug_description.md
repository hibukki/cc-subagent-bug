# Task Tool Bug: Subagent terminates on text-only first response

## Reproduction

**Works** (tool in first response):
```
Use Task with subagent_type="general-purpose" and prompt:
"Run `echo hello` using Bash. Do not output any text before running the command."
Then use TaskOutput with the returned agent ID.
```
Result: Task completes, agent ID is valid.

**Fails** (text-only first response):
```
Use Task with subagent_type="general-purpose" and prompt:
"Output 'STARTING:' with NO tool calls. Then in your second response, run `echo hello`."
Then use TaskOutput with the returned agent ID.
```
Result: Agent outputs "STARTING:" then terminates. TaskOutput returns "No task found".

---

## Notes

- The bug triggers when the first response contains text but no tool calls
- Text + tool in the same response works fine
- The prompt must explicitly forbid tools in the first response, otherwise the model naturally includes both

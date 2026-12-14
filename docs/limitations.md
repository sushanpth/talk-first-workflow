# Limitations

- The talk-only rule is advisory. It comes from instructions loaded when you turn the workflow on, not from a hard block, so the main session can still edit files if it ignores them.
- Windows is not supported.

## Good to know

- Memory is per machine. To share notes across machines, use `.memory/` in the repo and commit it.
- Plugins that inject "always invoke a skill first" rules at session start (such as superpowers) pull the main session out of talk mode. Disable them while using the talk-first workflow; the implementer already follows test-first and root-cause-first rules.
- Once enabled, the plugin manages memory in every session. The workflow is [turned on per session](workflow.md#turning-it-on). To keep the plugin out of some repos, disable it globally and enable it in the repos you want.
- Agent models: the implementer and the security reviewer use Opus; the conformance, architecture and test reviewers use Sonnet; the lint and memory reviewers use Haiku. Edit the `model:` line in `agents/*.md` to change them.

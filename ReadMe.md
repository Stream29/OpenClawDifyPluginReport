# Report on Making Dify Plugins with OpenClaw

## Abstract

OpenClaw, as a generic purpose AI agent, is not suitable for this kind of task, even with proper skills.

## Major Work Progression

- OpenClaw was connected with Chrome+Telegram+DifyPluginSkill.
- The main target to implement the plugin was told to OpenClaw, and the availability of the implementation and PR operations was confirmed.
- OpenClaw failed to operate the VolcEngine page to create a API key in Chrome, and this was done by me.
- OpenClaw failed to operate the GitHub page to add the API key to the repo's environment secrets, and this was done by me.
- OpenClaw told me the existing `models/volcengine_maas` plugin requires a `endpoint` field, and I decide to create a new plugin instead of modifying the existing one.
- OpenClaw created the plugin.
- OpenClaw try to use GitHub CLI to create a PR, and it required me to do the auth.
- OpenClaw created the PR.
- OpenClaw tried to fix the CI failure for many times, but it never succeeded.
- I found the solution by patching the Python bytecode and told OpenClaw to retry.
- Wtf OpenClaw lost its memory on the current task all of a sudden and began to ask me where the project is.
- I got annoyed and uninstalled OpenClaw.
- I found OpenClaw filled the plugin with `hasattr` and `getattr` calls, so I remaked the plugin with opencode.

The raw chat history is in [messages.html](ChatExport_2026-02-16/messages.html).

## Analysis

- OpenClaw keeps human programmers away from code reviewing. It's not suitable for any kind of production work.
- Limited by model capabilities and toolchain capabilities, OpenClaw is not good at browser-use work. It can only handle simple web pages.
- OpenClaw cannot automate auth and account/payment management.
- OpenClaw's memory is worse than OpenCode for a short-term task.
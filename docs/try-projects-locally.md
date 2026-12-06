# Try OpenHands Projects + Insider locally

For a coding agent. Needs git, Node 24 and uv.

Checked 6 December 2026: Projects and Conversation reactions are on the SDK and
Canvas `main` branches ([SDK Projects](https://github.com/OpenHands/software-agent-sdk/pull/6602),
[SDK reactions](https://github.com/OpenHands/software-agent-sdk/pull/6609),
[Canvas Projects](https://github.com/OpenHands/OpenHands/pull/19495),
[Canvas reactions](https://github.com/OpenHands/OpenHands/pull/19503)). Canvas's
lockfile supplies the compatible published TypeScript client, currently 1.66.0.

```bash
git clone --branch main https://github.com/OpenHands/software-agent-sdk.git sdk
git clone --branch main https://github.com/OpenHands/OpenHands.git canvas
cd canvas
npm ci
npm run build:app
OH_AGENT_SERVER_LOCAL_PATH="$(cd ../sdk && pwd)" node bin/agent-canvas.mjs
```

Then, in the browser it opens:

1. Set your LLM.
2. **Settings → Experimental**: turn on **Projects** and **Conversation reactions**.
3. **Customize → Apps → Add app**: source `github:enyst/insider`, ref `main`, then enable it.
4. Add your repo as a workspace.
5. Open **Insider → Projects**, press **New project**, and send the Cat a plan.

Canvas also has native Projects pages; installing Insider adds the Cat interface.
The setup above supports **typed Cat conversations**. **Talk is unavailable on
current Canvas main**: the App requires `host.registerCompanion` to keep call
controls accessible when navigating away, and main does not provide it. Main
also lacks the context-change signal used for regular-view compaction.

Voice requires both a compatible Canvas host and the Agent Server broker in
draft [SDK #5180](https://github.com/OpenHands/software-agent-sdk/pull/5180), plus
[provider setup](../README.md#provider-setup-and-verification). That SDK branch
was refreshed from main on 6 December 2026 and includes merged Projects, but the
SDK refresh does not restore the missing Canvas capability.

Canvas deliberately removed the Insider hooks before Projects merged
([removal commit](https://github.com/OpenHands/OpenHands/commit/cecdbf49b338a2222ebf0d6dfb4fec7798a097f2)).
The historical
[`claude/project-thread-7vii29-insider-hooks-archive`](https://github.com/OpenHands/OpenHands/tree/claude/project-thread-7vii29-insider-hooks-archive)
branch preserves them; it is not a verified current Voice setup. Do not combine
that archive with current SDK main and assume compatibility. See
[Voice prerequisites](../README.md#voice-prerequisites) for the missing host APIs
and [SDK #5515](https://github.com/OpenHands/software-agent-sdk/issues/5515) for
integration tracking.

For now, agents only 👍 a mid-task "wait, actually" if the repo's AGENTS.md asks them to
(commit it, since workers run in git worktrees):

```
- If the person changes their mind while you are working ("wait, actually…"), react with a thumbs up (+1) to that message, then carry on.
```

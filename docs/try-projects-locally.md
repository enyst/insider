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
Realtime Voice is separate: as of the check above, its Agent Server broker is
still draft [SDK #5180](https://github.com/OpenHands/software-agent-sdk/pull/5180).
The `main` setup above supports typed Cat conversations but does not include that
broker. Testing Voice requires an isolated SDK checkout containing both current
Projects and the Voice changes, plus the [provider setup](../README.md#provider-setup-and-verification).
The draft Voice branch alone predates the merged Projects work.

For now, agents only 👍 a mid-task "wait, actually" if the repo's AGENTS.md asks them to
(commit it, since workers run in git worktrees):

```
- If the person changes their mind while you are working ("wait, actually…"), react with a thumbs up (+1) to that message, then carry on.
```

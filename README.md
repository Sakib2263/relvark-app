<p align="center">
  <img alt="Relvark, animated logo: a job is handed from one lane to the next" src="assets/logo-animated.svg" width="128">
</p>

<h1 align="center">Relvark</h1>

<p align="center"><b>A whole AI team on your computer, run from one window.</b><br>
One lead AI plans. Free and low-cost AIs do the typing. Tests check every result. You stay in charge.<br>
<sub>Formerly Hivemind.</sub></p>

<div align="center">

[![Download for Windows](https://img.shields.io/badge/Download%20for%20Windows-Installer%20%28.exe%29-4263FF?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
[![Download for Mac](https://img.shields.io/badge/Download%20for%20Mac-Apple%20Silicon%20%28.dmg%29-1D1D1F?style=for-the-badge&logo=apple&logoColor=white)](../../releases/tag/mac-v2026.12.31.4)
[![Download for Linux](https://img.shields.io/badge/Download%20for%20Linux-AppImage%20or%20.deb-0B9C8C?style=for-the-badge&logo=linux&logoColor=white)](../../releases/tag/linux-v2026.12.31.1)

</div>

<p align="center"><b>Windows 10/11 (64-bit), macOS 13+ (Apple Silicon) and Linux (64-bit).</b> Beta, free for personal use. No admin rights needed.<br>
<a href="#start-here"><b>Start here</b></a> · <a href="#get-it">Install</a> · <a href="docs/GETTING-STARTED.md">First 10 minutes</a> · <a href="docs/MACOS.md">Mac guide</a> · <a href="docs/MCP.md">Use it inside Claude, Codex and others</a> · <a href="docs/FOR-AGENTS.md">For your AI agent</a> · <a href="docs/WHY.md">Why Relvark?</a> · <a href="docs/FAQ.md">Questions</a> · <a href="docs/CHANGELOG.md">What's new</a></p>

## What it is
You probably use one AI for everything. It plans, it types, it checks itself, and in the middle of the work it says you reached your limit.

Relvark turns the AI accounts you have, free ones included, into a team. A strong model makes the plan. Other models do the small jobs in the background. Each job has a test, and only work that passes its test counts as done. When a model fails or runs out, the next one takes over.

<p align="center"><img alt="What happens to one task: one AI alone stops at its limit; with Relvark a failed test moves the job to the next model until the test passes" src="assets/one-job.svg" width="900"></p>

## Start here
1. **[Install Relvark](#get-it)** and open it.
2. **Connect one AI.** Open **AI models** (1). Press **Sign in** (2) for an account you have, or **Add key** (3) for a free key. One is enough to start. With two or three, work goes on when one reaches its limit.

   <img alt="AI models screen: 1 marks AI models in the side bar, 2 the Sign in button, 3 the Add key button" src="assets/guide/guide-1-connect-ai.png" width="820">

3. **Choose where you want to work:**
   - **In Relvark:** press **New chat**, pick a project folder and say what you want.
   - **In the AI app you already use:** open **Setup** (1), find **Use Relvark from your AI apps** and press **Connect** (2). Then quit that app fully and open it again. Your app is not in the list? **Copy settings** (3) works for any other app with MCP.

   <img alt="Setup screen: 1 marks Setup in the side bar, 2 the Connect button next to an AI app, 3 the Copy settings button" src="assets/guide/guide-2-connect-app.png" width="820">

4. **Give your agent this message** (only if you work in your own AI app):

```text
Relvark is connected to you as a set of tools that start with relvark_. Use it as your worker team.
First call relvark_status and relvark_models, and tell me which workers are ready.
You plan, decide and check. Hand small, separate jobs to Relvark with relvark_submit_job. Give each job
its goal, the project folder, the files it may change, a check command, and isolate=true for edits.
Then call relvark_job with the open ids and wait_s=50. Read the check output and look at the changes yourself.
Do very small changes yourself. Never put passwords or keys in a job.
```

The plugin tells your agent much of this by itself, but some apps pass little of it on, so the message helps. To keep it for every chat, put it in your project's `AGENTS.md` or `CLAUDE.md`. The long version, with an example job, is the [page for agents](docs/FOR-AGENTS.md): you can give your agent that link too.

**What changes compared with one agent alone**

| One agent alone | The same agent with Relvark |
|---|---|
| Small and hard work use up the same plan | Small jobs can go to free models; your plan is kept for thinking |
| One thing after the other, in one long chat | Separate jobs run side by side, and only a short result comes back |
| It stops at the limit | The next connected AI takes the job |
| "Done" is what the model says | The job's test has to pass |

It is not better at everything. For one hard problem that you want to talk through, or work that you cannot test, [use the tool directly](docs/WHY.md#use-the-tool-directly-when).

## What's new
**2026.12.31.4 for Mac, 2026.12.31.1 for Windows and Linux** ([all changes](docs/CHANGELOG.md)). The Mac is level with the other two again.

- **Live map.** See which AI leads, which models work for it, what is being tested and what came back.
- **Relvark Pilot.** Say in plain words what to do on a website, and it does it in its own browser window. On Windows it can also use the whole screen. It asks before it sends, buys or deletes, unless you switch on **Auto-approve**. **Esc twice** stops it.
- **More models.** More Gemini models through Antigravity, Claude Code as a worker, and more free ones.
- **Connected services.** Sign in once to Notion, Google Drive, Canva, GitHub and others, and every model can use them.
- **Folder access and ComfyUI.** Allow a folder for one project or the whole computer, and run your saved image and video workflows.
- **Free models stay in play (Mac).** A false "limit reached" after a start no longer leaves them out for 20 minutes.

## Who it's for
| Good fit | Why |
|---|---|
| **You keep hitting the limits** of Claude, Codex or Gemini | Your paid plan does the thinking; free models do much of the typing |
| **You want to spend little or nothing** | It works with free accounts only. Paid ones are optional |
| **You build alone** or in a tiny team | Planning, building, reviews and tests run in the background while you do something else |
| **You use several AIs already** | One window for chats, jobs, limits and cost instead of five |
| **You run models on your own computer** | Relvark suggests models that fit your memory and uses them next to the cloud ones |

**Probably not for you** if you only ask a quick question now and then, need a tool for a whole company with user accounts and rules, or need software you may use commercially.

## How it works
<p align="center"><img alt="How Relvark works: you ask, a lead AI plans, jobs go to workers, tests decide" src="assets/how-it-works.svg" width="900"></p>

1. You ask in a chat. The lead AI turns it into small jobs, each with a test.
2. Each job goes to the free or low-cost model that does that kind of work best.
3. The test runs. If it fails, the next model tries.
4. You see every step in **Dashboard > Jobs** and get a note when something needs you.

**The logo tells you what is going on:**

| <img alt="Waiting" src="assets/state-waiting.svg" width="56"> | <img alt="Working" src="assets/logo-animated.svg" width="56"> | <img alt="Next model takes over" src="assets/state-next-model.svg" width="56"> | <img alt="Passed" src="assets/state-passed.svg" width="56"> |
|:---:|:---:|:---:|:---:|
| Waiting | Working: the job is handed on | A model failed, the next takes over | The test passed |

<sub>Inside the app, the logo in the sidebar moves while work is running.</sub>

## Two ways to use it
<p align="center"><img alt="Two ways to use Relvark" src="assets/two-ways.svg" width="900"></p>

- **Inside the AI app you already use.** Claude Desktop, Claude Code, Codex, Antigravity, OpenCode or Cursor stays your lead. Press **Connect** in **Setup > Use Relvark from your AI apps**, and it can hand jobs to Relvark. See the [guide](docs/MCP.md) and the [page for your agent](docs/FOR-AGENTS.md).
- **On its own.** Chat, projects, jobs and sign-ins in the Relvark window.

## What it can do for you
| Kind of work | Examples |
|---|---|
| **Plan** | Break an idea into small steps, choose an approach, find the risks before work starts |
| **Build** | New features, bug fixes, small edits, tests, refactoring, in any project folder |
| **Review** | A second AI, often from another company, looks at the work of the first |
| **Research and quick answers** | Compare options, search the web, read pages, summarise, translate |
| **Words** | Documentation, release notes, product texts |
| **Pictures** | Make images, or check a screenshot for layout mistakes, with a model that can see |
| **Private work** | Do it with a model on your own computer, so nothing leaves it |

### What is inside
| | |
|---|---|
| **Chats and projects** | Chat with Claude, Codex, Antigravity (Gemini) or a local model. **Chat** talks and plans, **Build** does the work and asks while it works. `/` commands, `@file`, attachments, voice typing. Only models that are ready are listed; the rest take you to where you connect them. |
| **Browser beside the chat** | A real page that you and the model both use, for pages that need clicking or your sign-in, and to try a page the model just built. |
| **The Chief & Live map** | One chat for all projects with persistent model/effort choices, multi-project messages, and a live map showing every active chat across Relvark, Antigravity, Claude Code, Codex, and MCP-connected Claude Desktop sessions. |
| **Background jobs** | Jobs run side by side in isolated worktrees with pre-merge undo snapshots, repeat-loop early stop, and native Claude, Codex, Antigravity, OpenCode, Local AI, and Google Colab workers. |
| **Tests that decide** | A model saying "done" is not enough. The test has to pass. Read-only jobs on Linux/WSL cannot modify your files. |
| **20 tools for your AI app** | Claude, Codex, Antigravity, and others can send jobs (with effort routing), follow them, check a plan, use connected services (Notion, Drive, Canva, GitHub), search the web, use the browser and Pilot, make images, and run local models through Relvark. |
| **Skills** | A skill teaches the AI your way of doing something. Add your own as a plain `.md` file (or a zip) and switch them on or off. The app comes without skills today. |
| **Local AI** | Suggests models that fit your computer, downloads and runs them, and unloads them when idle. |
| **Usage and cost** | Limits, tokens, cost and success rate per model and per day, collected all day and kept on your computer. |
| **Phone access** | See [below](#use-it-from-your-phone). |
| **Looks after itself** | Starts at login, restarts after a crash, updates when idle. On a Mac, an update that does not start is undone. |

## How it saves your paid plans
Strong models are the scarce part. Relvark spends them on thinking and gives the rest to models that cost nothing.

1. **Free first, when free is good enough.** Relvark remembers which model passed which kind of work, how long it took and how often it failed. A free model that does the job well goes first. One that keeps failing goes to the back.
2. **Small jobs instead of one long chat.** Each worker gets the task and the files it needs, not the whole conversation. Your lead AI gets a short result back.
3. **Tests cost no tokens.** They are normal programs on your computer.
4. **Lost time counts too.** A slow free model that often fails is not cheap, so it does not go first for bigger work.
5. **Low plans are spared.** A plan that would run dry is kept for work that needs it. When it is empty, the next model takes over.
6. **Models on your own computer** can take jobs with no limit at all.

You can always name a model yourself. Your choice goes first.

## A quick tour
All screenshots use the app's sample-data mode. No real projects or files are shown.

**Home.** What is running, waiting and done, at a glance. Each job is one cell in the comb.

<img alt="Home screen" src="assets/shots/home-dark.png" width="900">

**Chat.** Talk and plan, or let it build, in any project folder. Pick the model and effort.

<img alt="Chat screen" src="assets/shots/chats-dark.png" width="900">

**Live map.** Who leads, who works, what is tested and what came back, live.

<img alt="Live map with sample activity" src="assets/shots/live-map-dark.png" width="900">

**Jobs.** Background jobs with their worker, state and time, on the Dashboard. Retry or cancel from the row.

<img alt="Jobs screen" src="assets/shots/jobs-dark.png" width="900">

**Usage.** Limits left for each provider, plus tokens, cost and success rate day by day.

<img alt="Usage screen" src="assets/shots/usage-dark.png" width="900">

**AI models.** One row per provider, connected and best first. Sign in or add a key in one click.

<img alt="AI models screen" src="assets/shots/ai-models-dark.png" width="900">

**Light theme.** Every screen has a light and a dark theme.

<img alt="Home screen, light theme" src="assets/shots/home-light.png" width="900">

## How it compares
These tools are good, and they solve different problems. This is where Relvark fits.

| | One AI app<br>(Claude Code, Codex, [ZCode](https://zcode.z.ai), [OpenCode](https://opencode.ai)) | Parallel agent apps<br>([Conductor](https://www.conductor.build), [Claude Squad](https://github.com/smtg-ai/claude-squad), [Vibe Kanban](https://github.com/BloopAI/vibe-kanban)) | Model routers<br>([OpenRouter](https://openrouter.ai), [LiteLLM](https://www.litellm.ai)) | **Relvark** |
|---|---|---|---|---|
| **Main idea** | One strong AI, sometimes with helpers | Several agents side by side, you review | One address for many models | A lead plans, workers build, tests decide |
| **Who picks the model** | You | You, per task | You or an automatic choice, per request | Relvark, by what passed before. You can always name one |
| **When a limit is reached** | You wait, pay more, or switch yourself | You switch the agent | Can move to another model | The next model takes over the job |
| **What counts as done** | The AI says so or checks itself, or you check | You review the changes | An answer came back | The job's test passed |
| **Free models** | OpenCode has some, the others few or none | Through the agents you bring | Many | Used first where they do the job well |

**Where Relvark does better:** it finishes the job instead of only sending a request, it checks the result, it keeps going when one plan runs out, and it shows what every model really delivers on your own work.

**Where the others do better:** OpenCode has more providers built in and a phone app. Conductor and Vibe Kanban have richer screens for reviewing code changes. Conductor also runs agents in the cloud. Claude Squad is light and lives in the terminal. Claude Squad, Vibe Kanban, OpenCode and LiteLLM are open source; Relvark is free for personal use but not open source. Routers suit your own programs, which Relvark does not.

**More on this:** [Why Relvark, and not the tool itself?](docs/WHY.md) The same job both ways, what was measured, and when you should use the tool directly.

<sub>From the tools' public pages, December 2026. They change quickly. Is something wrong? Open an issue and we fix it.</sub>

## Use it from your phone
<p align="center"><img alt="Your phone reaches Relvark on your computer through your private Tailscale network: chat, follow jobs, get alerts, and with full remote control switch models and read job logs" src="assets/remote.svg" width="900"></p>

Start a job, leave the house, and look in from your phone. Turn it on in **Settings > Phone access** and scan the code. It uses Tailscale (free), so nothing is opened to the internet. **Full remote control** is off until you turn it on at the computer, and keys can never be seen from the phone. Alerts come through ntfy, Telegram or a webhook.

## Case study: what free models add
One person, one Windows PC, real projects, 10-25 November 2026. Every number comes from Relvark's own log.

<p align="center"><img alt="Finished jobs: Codex alone 100%, with free models 149% over 16 days, 207% in the best 7 days" src="assets/free-models.svg" width="900"></p>

| | |
|---|---|
| **+49% finished jobs** | from models that cost nothing, on top of what Codex finished, over all 16 days |
| **+107% in the best week** | Free models finished more than Codex did. A month of such weeks would be about **double the work at no extra cost**. That is the best case, not the usual one |
| **More than 1 in 4 stopped** | 28% of the results that looked finished failed their test. Without the test they would have been your problem |
| **About 1 in 8 rescued** | 12% of the finished jobs had failed at first. Relvark tried again, mostly with another model |

A longer look, 27 October to 19 November, compared with Claude and Codex together: **about 40% more passed jobs and about 110% more tokens of work per month**, at no extra cost. More than half of all worker tokens came from models outside those two plans.

**And the honest part:** many of the jobs free models finished were small ones, and they fail more often. In the same log about 1 in 5 free coding tries passed, against 2 in 3 for Codex. They are worth it because they cost nothing and because the test catches the rest. Since then Relvark got better at choosing who goes first; we will publish the new numbers when there are enough of them. More results, also the bad ones, are in [Findings](docs/FINDINGS.md).

## What it needs from your computer
Measured on a Mac mini (M4) with version 2026.12.23.6, a few minutes after a fresh start with no job running:

| | |
|---|---|
| **Download** | 31 MB |
| **On disk** | about 80 MB, plus the AI tools you add |
| **Memory** | about 175 MB for the app, its workers and the menu bar icon together |
| **Processor, idle** | about 0.1% of one core for each background part |

The heavy work happens at the AI provider. Only Local AI needs a strong computer, and it unloads the model when it is idle.
Recent versions also start jobs sooner and stay quiet while the window is closed.

## Get it
**Windows 10 or 11 (64-bit):** download **`Relvark-Setup-<version>.exe`** from the
[latest release](../../releases/latest) (under **Assets**) and run it.

1. Run the setup file. It installs for your Windows account only, no admin rights needed, in about a minute.
2. Windows may say *"Windows protected your PC"* because this beta is not signed yet. Click **More info -> Run anyway**.
3. Relvark opens. In **Setup**, install the tools you want with one click, then add a free key (OpenCode Zen or Groq)
   or sign in to the AI accounts you already have. Everything else is optional.

Check the download (optional): its SHA-256 is in `SHA256SUMS.txt` on the same release page. In PowerShell:
`Get-FileHash .\Relvark-Setup-<version>.exe`.
The previous version stays on the Releases page if you ever need to go back. Uninstall from Windows Settings -> Apps.

**Mac with Apple Silicon (M1 or newer), macOS 13 or newer:** download **`Relvark-<version>-arm64.dmg`** from the [Mac release](../../releases/tag/mac-v2026.12.31.4).

1. Open it, drag Relvark onto Applications, and open it from there.
2. macOS says it can't check the app, because this beta is not signed with Apple yet. Click **Done**, then **System Settings > Privacy & Security > Open Anyway**. You do this once.
3. It lives in the menu bar and opens its window. More in the [Mac guide](docs/MACOS.md).

**You have Hivemind on your Mac?** Use the update inside the app. Everything stays.

**Updates come by themselves.** Relvark looks for a new version every few hours, checks the download, and installs it when no job or chat is running. You can turn that off in Settings and press **Update** yourself. Keys, chats and projects stay.

**Linux (64-bit PC, from 2018 or newer, such as Ubuntu 20.04, Debian 10 or Fedora 29):** download the **AppImage** from the [Linux release](../../releases/tag/linux-v2026.12.31.1).

1. Allow it to run: right-click > **Properties**, or `chmod +x Relvark-*.AppImage`.
2. Double-click it. Relvark puts itself in your home folder and in the app menu. No password is needed.
3. On Ubuntu, Debian and Mint the **.deb** from the same page works too. More in the [Linux guide](docs/LINUX.md).

**Next:** [your first 10 minutes](docs/GETTING-STARTED.md).

## Your data
- Relvark runs on your computer. There is no Relvark server and no Relvark account.
- Keys, chats and usage history are stored on your computer only.
- **The AI you use sees what you give it.** A job that runs on a cloud model sends its instructions and the files it needs to that provider, under that provider's terms. Some free models may use your text for training, so check their terms. For private work, use a local model or a provider you trust.
- Phone access goes through your own private Tailscale network.

## Good to know
- This is a beta. It is not signed with Microsoft or Apple yet, so both ask once if you trust it. Checksums are on each release page.
- AI models make mistakes, and a test only finds what it tests. Keep your project in Git and look at important changes yourself.
- Claude's 5-hour and weekly limits show "?" on a Mac. Tokens are still counted.
- On a Mac, Pilot works in its own browser window, not on the whole screen.

[Requirements](docs/REQUIREMENTS.md) · [First 10 minutes](docs/GETTING-STARTED.md) · [Mac guide](docs/MACOS.md) · [Linux guide](docs/LINUX.md) · [Connect AI apps](docs/MCP.md) · [For your AI agent](docs/FOR-AGENTS.md) · [Questions and fixes](docs/FAQ.md) · [Findings](docs/FINDINGS.md) · [What's new](docs/CHANGELOG.md)

## Licence
Free for personal and other noncommercial use under the PolyForm Noncommercial License 1.0.0 ([LICENSE](LICENSE)).
Copyright (c) 2026 Sakib Hasan.

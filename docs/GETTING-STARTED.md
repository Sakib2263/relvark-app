# Your first 10 minutes

You need Relvark installed ([steps for Windows, Mac and Linux](../README.md#get-it)) and one AI account. A free one is enough.

The numbers in the pictures match the numbers in the text. The pictures show sample data.

## 1. Connect one AI (3 minutes)

![AI models screen with three marks](../assets/guide/guide-1-connect-ai.png)

1. Open **AI models**.
2. **You have an account:** press **Sign in** in its row. A window leads you through it: open the page, sign in, paste the code.
3. **You have none:** press **Add key** at a free provider, such as Groq. Make the key on its page and paste it.

| You have | Use this row |
|---|---|
| A ChatGPT account, also a free one | **Codex** |
| A Google account | **Antigravity** (Gemini) |
| A Claude plan | **Claude Code** |
| Nothing yet | **OpenCode Zen** or **Groq**, with a free key |
| A strong computer | The tab **Local AI Lab & Voice** suggests models that fit your memory |

**You are done when** the row says **Connected**. Does it say "Not installed"? Open **Setup** and press the button beside that tool, then come back.

Two or three connected AIs are a good start: when one reaches its limit, the next one goes on.

## 2. Choose where you want to work

**In Relvark:** go on with step 3.

**In the AI app you already use** (Claude, Codex, Antigravity, OpenCode or Cursor):

![Setup screen with three marks](../assets/guide/guide-2-connect-app.png)

1. Open **Setup** and scroll to **Use Relvark from your AI apps**.
2. Press **Connect** next to your app. On Windows, quit Claude Desktop from its tray icon first.
3. Another app? Press **Copy settings** and paste them into its MCP settings.

Then:

4. **Quit that app fully and open it again.** Closing the window is not enough: use its tray icon on Windows, or Cmd+Q on a Mac.
5. Give it the message from [Start here](../README.md#start-here). It tells your agent what to do itself and what to hand over.

**You are done when** your agent answers with a list of workers that are ready. It has no tools that start with `relvark_`? Then the app was not fully closed.

## 3. Try a small task (4 minutes)

![New chat with five marks](../assets/guide/guide-3-first-chat.png)

1. Press **New chat**.
2. Pick the folder it works in. Start with one you can afford to break, or one saved in Git.
3. Choose **Chat** or **Build**. Chat talks and plans, and asks before it changes anything. Build does the work and tests it.
4. Pick a model, or leave it as it is.
5. Ask for something small with a clear end. For example: *"Add a dark mode switch to the settings page and test that it is remembered."*

Good tasks say **what**, **where** and **how you will know it works**. That last part becomes the test.

## 4. Watch it work (2 minutes)

![Live map with three marks](../assets/guide/guide-4-live-map.png)

1. Open **Dashboard** and scroll to the **Live map**.
2. The map shows who leads, which models work and what is being tested.
3. **Model comms** shows what they tell each other.

- **Dashboard > Jobs** lists every job with its model and its test. Open one to see every try.
- A red try is normal. The next model gets the job by itself.
- **Usage** shows what each AI has left.

## Then
- **Use it from your phone:** Settings > **Phone access**.
- **Save your best model:** keep it for planning and hard problems. Let Relvark pick the rest.

## If something is off
| You see | Do this |
|---|---|
| A model is missing in Chat | It is not connected yet. Pick it under "Not connected yet" |
| Your AI app does not know Relvark | Quit it fully, open it again, and give it the message from [Start here](../README.md#start-here) |
| A job waits | It says why. Usually a limit, or another job in the same folder |
| A job failed on every model | The task may be too big or its test unclear. Split it, or say how to check it |
| Nothing opens | Use **Restart** in the tray (Windows) or menu bar (Mac) |

More in [Questions and fixes](FAQ.md).

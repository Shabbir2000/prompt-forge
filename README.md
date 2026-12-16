# Prompt Forge: setup for team members

Prompt Forge rewrites the prompt you are typing to any AI (Claude, ChatGPT, Claude Code, image tools) into a clearer, stronger one. Type your prompt, press **⌥⌘R**, check the rewrite, press **⇧⌘↩** to replace and send.

You need a Mac on macOS 14 or later, and an Anthropic API key (use your own key from console.anthropic.com → API Keys).

## Install (5 minutes, once)

1. Download **Prompt-Forge.zip** from the latest release, unzip it and drag **Prompt Forge** into your **Applications** folder.
2. Double-click it. macOS will say it can't check the app, because it isn't from the App Store or a registered developer. Click **Done**.
3. Open **System Settings → Privacy & Security**, scroll down to the line about Prompt Forge, and click **Open Anyway**. Confirm with your password. You only do this once.
4. A wand icon appears in your menu bar, and Settings opens:
   - Copy your API key (starts with `sk-ant-`), then click **Paste key from clipboard**. It is stored in your Mac's Keychain only and wiped from the clipboard.
5. macOS asks to let Prompt Forge **control your computer** (Accessibility). Click **Open System Settings** and switch **Prompt Forge** on. It needs this to read the text you're typing and put the rewrite back.
6. If a **Keychain** window asks about "Prompt Forge" later, enter your Mac password and click **Always Allow**. It only reads its own saved key.

## Windows (or any Chrome / Edge browser)

The Mac app is Mac-only. On Windows, use the browser extension. It works on the websites (claude.ai, chatgpt.com, gemini.google.com, higgsfield.ai, Midjourney and others), not inside desktop apps.
1. Download **Prompt-Forge-Extension.zip** from the latest release and unzip it to a folder you'll keep (for example Documents\Prompt Forge Extension).
2. Open **chrome://extensions** (Edge: **edge://extensions**), switch on **Developer mode** (top right), click **Load unpacked** and pick that folder.
3. Its settings page opens: paste your API key, click **Save key**.
4. In any text box on an AI website press **Alt+Shift+R**. Change the shortcut at chrome://extensions/shortcuts.
5. Updates: the panel and settings page show when a new version is out. Download it, unzip it over the same folder, then click the ↻ reload button on Prompt Forge in the extensions page.

## Use

- Type a prompt anywhere, **don't send it**, press **⌥⌘R**.
- The panel shows the rewrite. Words it added are tinted.
- **⇧⌘↩** replace and send · **⌘↩** replace only · **esc** cancel · chips like **Shorter** to adjust.
- **Quick mode, ⌥⇧⌘R** (Mac): rewrites in place with no panel. A small strip offers **Undo** and **Review**.
- After any Replace, **Undo** is offered for a few seconds.
- For image and video tools, an **Engine** chip shows which model's guide is used (Seedance, Kling, Veo, Nano Banana, Soul…). It's detected from the page; change it if it's wrong.
- When you cancel, a small "Why not?" strip appears for a few seconds. One tap teaches it your style.
- **Report** (bottom left of the panel) sends one bad rewrite to the team so it can be fixed. You choose when; it always asks first.
- In a terminal, select the text first, then press ⌥⌘R.

## Good to know

- **Cost:** most rewrites cost about $0.001; with conversation context about $0.01; "Deepen with Fable" about $0.05. Usage is billed to the API key you entered.
- **Usage numbers:** once a week each copy sends counts only (rewrites, sent or cancelled, cancel reasons, speed, cost, which tool), never your text. Switch it off in Settings.
- **Privacy:** calls go straight from your Mac to Anthropic's API. API keys, passwords, card numbers and emails in your text are swapped for placeholders before sending and put back afterwards. Your history and profile stay in `~/Library/Application Support/Prompt Forge/` on your Mac.
- **Context:** for follow-up messages it reads the chat you're typing in (the visible text, or your Claude Code session) so "do the same for the other one" makes sense. You can turn this off in Settings.
- **It learns per person:** your edits, change requests and "Why not?" taps build your own profile (Settings → What it has learned). **Draft from my recent prompts** writes a first version for you to review.
- **Updates (Mac):** a notice says when a new version is ready; click **Install**. Your settings, key and permissions stay. If a Keychain window asks again after an update, click **Always Allow**.

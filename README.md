# Prompt Forge: setup for team members

Prompt Forge rewrites the prompt you are typing to any AI (Claude, ChatGPT, Claude Code, image tools) into a clearer, stronger one. Type your prompt, press **⌥⌘R**, check the rewrite, press **⇧⌘↩** to replace and send.

You need a Mac on macOS 14 or later, and an Anthropic API key (use your own key from console.anthropic.com → API Keys).

## Install (5 minutes, once)

1. Download **Prompt-Forge.zip** from the latest release (Releases on the right of this page), unzip it and drag **Prompt Forge** into your **Applications** folder.
2. Double-click it. macOS will say it can't check the app, because it isn't from the App Store or a registered developer. Click **Done**.
3. Open **System Settings → Privacy & Security**, scroll down to the line about Prompt Forge, and click **Open Anyway**. Confirm with your password. You only do this once.
4. A wand icon appears in your menu bar, and Settings opens:
   - Copy your API key (starts with `sk-ant-`), then click **Paste key from clipboard**. It is stored in your Mac's Keychain only and wiped from the clipboard.
5. macOS asks to let Prompt Forge **control your computer** (Accessibility). Click **Open System Settings** and switch **Prompt Forge** on. It needs this to read the text you're typing and put the rewrite back.
6. If a **Keychain** window asks about "Prompt Forge" later, enter your Mac password and click **Always Allow**. It only reads its own saved key.

## Use

- Type a prompt anywhere, **don't send it**, press **⌥⌘R**.
- The panel shows the rewrite. Words it added are tinted.
- **⇧⌘↩** replace and send · **⌘↩** replace only · **esc** cancel · chips like **Shorter** to adjust.
- When you cancel, a small "Why not?" strip appears for a few seconds. One tap teaches it your style.
- In a terminal, select the text first, then press ⌥⌘R.

## Good to know

- **Cost:** most rewrites cost about $0.001; with conversation context about $0.01; "Deepen with Fable" about $0.05. Usage is billed to the API key you entered.
- **Privacy:** calls go straight from your Mac to Anthropic's API. API keys, passwords, card numbers and emails in your text are swapped for placeholders before sending and put back afterwards. Your history and profile stay in `~/Library/Application Support/Prompt Forge/` on your Mac.
- **Context:** for follow-up messages it reads the chat you're typing in (the visible text, or your Claude Code session) so "do the same for the other one" makes sense. You can turn this off in Settings.
- **It learns per person:** your edits, change requests and "Why not?" taps build your own profile (Settings → What it has learned). **Draft from my recent prompts** writes a first version for you to review.
- **Updates:** you'll get a new zip. Replace the app in Applications; your settings, key and permissions stay.

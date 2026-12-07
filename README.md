# Free Claude Code — Hassan's Free Setup Pack

**What is this?**
A free way to use the Claude Code *tool* (the program that reads and edits code in your terminal) without paying $20/month.

**The honest catch — read this first:**
- This is **NOT real Claude**. The answers come from **free models** — Gemini, Qwen, GLM and others — not from Anthropic's Claude.
- Free models are **weaker and slower** than real Claude, and they hit **daily limits**. Late in the day they get weaker, then reset at midnight.
- FreeLLMAPI is the tool that does this. It is real, open-source, MIT licence, from GitHub: `tashfeenahmed/freellmapi`.
- It **does NOT run on your Chromebook** (4 GB RAM, Celeron — too weak, and Docker is heavy). You need a **Windows PC or Mac** to run it.
- **Muse cannot make API keys for you.** You must get your own free keys yourself — see Step 2 below. No real key is in any file here. Never share your keys with anyone, and never put them in GitHub.

## What is ready in this folder?
- `README.md` — this file, the steps.
- `.env.example` — a blank example file. Copy it to `.env` on YOUR computer and fill in your own values. Placeholders only, no real keys.
- `test-prompt.txt` — the first small test to try after setup.
- `demo-website/index.html` — a small demo website, so you can see what kind of website this setup can build. It is a sample made here, NOT built by FreeLLMAPI (the server was not run here — see VERIFICATION.md).
- `VERIFICATION.md` — exactly what was checked, and what was NOT checked.
- `freellmapi-source/` — a read-only copy of the FreeLLMAPI code, for reading only. **DO NOT run, install, or build from this folder.** Use the official install below instead.

## Step 1 — Install FreeLLMAPI (on a Windows PC or Mac, NOT your Chromebook)
Easiest way — desktop app:
1. Go to the latest release: https://github.com/tashfeenahmed/freellmapi/releases/latest
2. Windows: get it from the Microsoft Store if you can (it is signed and updates itself). Or download `FreeLLMAPI-Setup-<version>.exe`.
3. Mac: download the `.dmg` for your Mac — `arm64` for Apple Silicon (M1/M2/M3/M4), `x64` for older Intel Mac.
4. Open the app. No account or password to set up.

Other way — Docker (only if you already have Docker on that computer):
1. Read the install script FIRST before you run it: https://freellmapi.co/install.sh
2. Then run:
   ```
   curl -fsSL https://freellmapi.co/install.sh | bash
   ```
   This sets up `~/freellmapi`, makes an encryption key, and starts it.

## Step 2 — Get YOUR OWN free keys (you must do this yourself)
FreeLLMAPI has no models by itself. You add keys from providers that give free tiers.
Get a free key from 2 or 3 of these, on each provider's own website:
1. **Google AI Studio** — https://aistudio.google.com/apikey
2. **Groq** — https://console.groq.com
3. **Cerebras** — https://cloud.cerebras.ai

Each one: sign in with your own Google/email account, make a free API key, copy it. Do not pay for anything. Do not send your keys to anyone.

## Step 3 — Add the keys in FreeLLMAPI
1. Open in your browser: http://localhost:3001
2. First time: it will ask you to make a dashboard account on that computer.
3. Go to the **Keys** page.
4. Add each key you made in Step 2 (choose the provider, paste the key, save).
5. Look at the **Fallback Chain** — this is the order it tries models in. Leave it as it is for now.
6. Copy your **unified key** from the top of the Keys page. It starts with `freellmapi-`. This is the ONE key your apps use. Keep it private.

## Step 4 — Install Claude Code, then connect it
1. On the same Windows/Mac computer, install Node.js first if you do not have it (version 20 or newer).
2. In the terminal, install Claude Code:
   ```
   npm install -g @anthropic-ai/claude-code
   ```
3. Check it:
   ```
   claude --version
   ```
4. Connect Claude Code to FreeLLMAPI. Replace `<your-unified-key>` with the unified key from Step 3:
   ```
   npx freellmapi setup-claude --url http://localhost:3001 --api-key <your-unified-key>
   ```
   Tip: add `--dry-run` first to see what it would change, without changing anything:
   ```
   npx freellmapi setup-claude --url http://localhost:3001 --api-key <your-unified-key> --dry-run
   ```
   Or, to use it for just one time without saving it in a file, use:
   ```
   npx freellmapi launch
   ```

## Step 5 — Test it (small test first)
1. Open `claude` in a terminal, in an empty test folder.
2. Try the prompt in `test-prompt.txt` — ask it to make a small website.
3. Open the website it makes in your browser and check it works.
4. If it says a model hit a limit, wait — FreeLLMAPI moves to the next model in your chain. If all models are at their limit, wait until the next day.

## What Hassan still MUST do himself
- [ ] Use a Windows PC or Mac (not the Chromebook) for this.
- [ ] Install FreeLLMAPI (Step 1) on that computer.
- [ ] Make his own free keys at Google AI Studio, Groq, and/or Cerebras (Step 2).
- [ ] Add those keys in the dashboard at http://localhost:3001 (Step 3).
- [ ] Copy his unified key and run the setup-claude command (Step 4).
- [ ] Test with a small prompt first (Step 5).

## What this pack does NOT do
- It does not give you real Claude models for free. Nobody can do that — real Claude needs a paid plan.
- It does not run FreeLLMAPI for you. The server must run on YOUR computer, on localhost:3001.
- It does not contain any API key. If a file ever asks for a key, use YOUR key, and never upload a file with a real key to GitHub.

## Useful links
- FreeLLMAPI on GitHub: https://github.com/tashfeenahmed/freellmapi
- FreeLLMAPI website / model list: https://freellmapi.co and https://freellmapi.co/models.html
- Claude Code install: `npm install -g @anthropic-ai/claude-code`
- Google AI Studio keys: https://aistudio.google.com/apikey
- Groq console: https://console.groq.com
- Cerebras cloud: https://cloud.cerebras.ai

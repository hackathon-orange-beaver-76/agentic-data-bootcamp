# ❄️ Challenge 4 – Let Copilot install everything in your codespace

**Goal:** Use GitHub Copilot (agent mode) inside your codespace to install, configure and verify all the tools, skills and MCP servers for the Winter Bootcamp.

**Time:** ~15–20 minutes (Copilot does the work – you approve and sign in)

---

## Steps

### 1. Open Copilot in your codespace
Choose **one** of the options:

**Option A – Copilot Chat in VS Code (easiest)**
1. Open the **Copilot Chat** panel (`Ctrl+Alt+I`, or the Copilot icon at the top).
2. Switch the mode to **Agent**.

**Option B – GitHub Copilot CLI in the terminal**
```bash
npm install -g @github/copilot --registry=https://packagefeedproxy.microsoft.io/npm/
env -u COPILOT_GITHUB_TOKEN -u GH_TOKEN -u GITHUB_TOKEN copilot login --device-code
```
Open the verification URL displayed in the terminal (for GitHub.com,
**https://github.com/login/device**) in your own browser. Check that you are signed
in with your bootcamp GitHub account, enter the one-time code, and authorize
GitHub Copilot CLI. Wait for the terminal to confirm sign-in.

Start Copilot with your saved device-code sign-in:

```bash
env -u COPILOT_GITHUB_TOKEN -u GH_TOKEN -u GITHUB_TOKEN copilot
```

The `env -u` options remove token overrides only for these commands; they do not
delete the codespace's GitHub tokens. Inside Copilot, use `/user` to check the
account. If using `/login` instead, explicitly select **Sign in with a device code**,
not the browser/localhost callback flow.

### 2. Have your lab account ready
You need the **Entra ID Username** and **Entra ID TAP** from Challenge 1 when Copilot asks you to sign in to Azure and Fabric.

### 3. Paste the prompt below
Copy the full prompt and paste it into Copilot. Keep command approval enabled:
review and approve each command before it runs, especially installation,
authentication and configuration changes.

### 4. Sign in when asked
When Copilot shows a **Microsoft device code** for Azure or Fabric:
1. Open the verification URL displayed by the tool (usually **https://microsoft.com/devicelogin**) in your **InPrivate/Incognito window** (the one from Challenge 1).
2. Enter the code.
3. Sign in with your **Entra ID Username** + **Entra ID TAP** – *not* your work account.

---

## 📋 The prompt (adjusted for GitHub Codespaces)

````text
Prepare this GitHub Codespace for the Agentic Data Bootcamp.
Execute setup, not just instructions. Keep responses brief.

Rules
- Inspect existing tools, authentication, skills and MCP connections first.
- Install only missing or incompatible components; avoid duplicate installs.
- Use current official documentation and Linux-compatible installation methods.
- Keep command approval enabled. Use non-interactive installation flags,
  but pause for authentication or required choices.
- Preserve existing files and settings. Do not commit, push, deploy resources,
  or store passwords, TAPs or tokens in repository files.

1. Tools
Verify Git, Node.js, npm, npx, Python, Azure CLI and GitHub CLI.
Use Node.js 24 for this bootcamp, preferably through an existing nvm install.
Use Python 3.13 in a workspace .venv without replacing system Python or
overwriting an existing environment.
Install ms-fabric-cli into that environment.
Install Rayfin CLI using its official documentation; do not initialize an app.
Verify each tool using the intended executable and runtime.

2. Authentication
Use my personal GitHub account for GitHub/Copilot and my bootcamp lab account
for Azure/Fabric. Never ask me to paste credentials into chat.
- Check gh auth status; reuse Codespaces authentication if sufficient.
  Ask before changing GitHub authentication.
- Check the Azure identity and subscription. If needed, run
  az login --use-device-code.
  Have me complete Microsoft sign-in in a private browser window.
  Ask which subscription to use if ambiguous.
- Reuse Azure authentication with fab auth login --azure-cli.
  Verify fab auth status and workspace access with fab ls.
Do not treat an existing login as proof that the correct account is active.

3. Skills and MCP
Configure only the Copilot host used by this session.
Reuse available integrations before installing anything.

Required guidance:
- Azure Skills, including its bundled Microsoft Foundry skill.
- Skills for Fabric.
- Rayfin getting-started skill.

Required MCP connections:
- Microsoft Learn.
- GitHub.
- Azure/Foundry connections supplied by the Azure plugin.

Use supported host-specific installation methods. Merge configuration;
do not overwrite it or duplicate bundled MCP servers.
Verify skill discovery and a harmless read-only MCP call for each connection.
If a reload is required, report exactly what to reload and mark validation
pending rather than claiming success.

4. Report
Return one table:
Component | Version | Change | Verification | Remaining action

Include changed file paths, authentication/access failures, and anything
that must be restored after a Codespaces rebuild.
Stop on blockers; do not hide failures or claim untested components work.
````

---

## 🔧 What changed vs. the original prompt (for facilitators)

| Original (local Windows machine) | Codespace version |
|---|---|
| Generic "this machine" | Tells Copilot it runs in a Linux dev container with sudo and no browser |
| Install methods not specified | Linux-only installs (apt/npm/pip/official scripts), never PowerShell/winget, non-interactive flags |
| Browser-based logins | **Device code** sign-in for Azure, Fabric and GitHub |
| Any account | Explicitly uses the **lab account** (Entra ID Username + TAP) |
| `gh auth login` | Reuses the codespace's built-in `GITHUB_TOKEN` first |
| Python 3.13 install | Side-by-side install (deadsnakes/pyenv/uv), venv in the workspace as `.venv` |
| MCP config location unspecified | Configures `.vscode/mcp.json` and `~/.copilot/mcp-config.json`, prefers remote MCP servers (no Docker) |
| — | Asks Copilot to report changed files and what to reload |

---

## ✅ Done when
- [ ] Copilot shows the final status table
- [ ] Azure CLI and Fabric CLI show your **lab account** as signed in
- [ ] Microsoft Learn MCP and GitHub MCP are listed as available
- [ ] No open errors under "remaining actions, warnings or problems"

## 🆘 Stuck?
- Device code sign-in fails → make sure you use the **InPrivate window** and your **Entra ID Username + TAP**, not your work account.
- MCP servers don't show up → run **Developer: Reload Window** (`Ctrl+Shift+P`) and ask Copilot to check again.
- Something still doesn't work → follow along on screen; the session continues.

---

**Foundations complete:** [Return to the lab overview](../README.md)

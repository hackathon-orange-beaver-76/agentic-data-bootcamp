# Challenge 3 - Prepare your codespace with Copilot

**Goal:** Get one browser-based VS Code environment ready for all six labs.
If VS Code is already open, skip the first step.

## Open Copilot

1. [Open your codespace](https://codespaces.new/hackathon-orange-beaver-76/agentic-data-bootcamp?quickstart=1)
   with your [personal GitHub account](challenge-1-github-org-and-copilot-billing.md).
   Select **Resume this codespace** if offered; otherwise create it. Wait for VS Code to open.
2. Select **File** > **Open Folder…**, enter `/workspaces/agentic-data-bootcamp/labs/01-foundations/`
   and select **OK**. If prompted, verify the event folder before selecting **Trust Folder & Continue**.
3. Open **Copilot Chat** (`Ctrl+Alt+I`) and select **Agent**. Below the chat box, open the
   mode and permissions menu. Set **Agent mode → Autopilot** and **Permissions → Allow all**.
   Leave both on for the labs in this event codespace. **Allow all** runs tools without asking;
   use only the trusted event files and sample data.

## Prompt

**Before you send:** Click the model name below the chat box and choose **MAI Code 2 Flash**
or another **Low cost** model. Keep it selected throughout setup.

Keep the [MicroHack Credentials tab](challenge-2-microhack-login.md) open and paste this into Copilot Chat:

```text
Use the low-cost model I selected. Group related checks, keep output short and don't start subagents.
Set up /workspaces/agentic-data-bootcamp/labs/01-foundations in this Linux Codespace.
Install only missing or incompatible components from official sources. Preserve settings.
Don't edit tracked files, commit, push, deploy or change access. Never ask for or print secrets.

1. Verify Git, Node 24, npm, npx, Python 3.13, gh, az, fab, Copilot CLI and Rayfin.
Create a Python 3.13 .venv here if missing. Reuse working fab; otherwise install
ms-fabric-cli in .venv. Use @microsoft/rayfin-cli without creating an app.

2. In this client, install missing Azure Skills (includes Foundry), Skills for Fabric
and rayfin-getting-started. Verify skill discovery. Reuse existing MCP connections;
add missing ones without duplicates. Test Microsoft Learn with a docs search, GitHub
by reading this event repo, and bundled Azure/Foundry servers with read-only calls.

3. Check gh auth status. For Azure and Fabric, confirm my lab account and subscription;
ask if ambiguous. If needed, run az login --use-device-code and wait for browser sign-in.
Reuse Azure with fab auth login --azure-cli. Verify fab auth status and fab ls /.

4. Before reporting, retry any pending login once with a fresh device code, only after
the first attempt ends or expires. For Azure, rerun az login --use-device-code, confirm
the account and subscription, then repeat Fabric sign-in and verification. Don't retry cancellation
or access denial. Continue independent checks if blocked.

5. Report one table: Component | Version or change | Ready, Pending or Failed |
Evidence or next action. Include changed paths and reloads. Untested means Pending.
```

When Azure asks you to sign in, open [Microsoft device sign-in](https://microsoft.com/devicelogin)
in the private window from Challenge 2. Enter the code from your own sign-in, then use your
**Entra ID Username** and **Entra ID TAP** on Microsoft's page only, never in chat.

## Expected result

Copilot shows **Ready** for the tools, GitHub access, Azure and Fabric lab sign-ins, skills
and required MCP connections. If a code expires, use the new code from the retry.
After resolving a **Pending** or **Failed** row, ask: `Recheck only the pending or failed items and update the table.`

<details>
<summary>Optional: use Copilot CLI instead of Chat</summary>

Open **Terminal** > **New Terminal**. If Copilot CLI needs a GitHub sign-in, run:

```bash
env -u COPILOT_GITHUB_TOKEN -u GH_TOKEN -u GITHUB_TOKEN copilot login --device-code
```

Use the verification URL and code shown by the CLI with your personal GitHub account.
Start the CLI with that saved sign-in:

```bash
env -u COPILOT_GITHUB_TOKEN -u GH_TOKEN -u GITHUB_TOKEN copilot
```

Check the account with `/user`, choose a low-cost model with `/model`, then paste
the same setup prompt. The mode and permissions menu above is for VS Code Chat.

</details>

**Next:** Keep this codespace. [Return to the Lab 01 overview](../README.md).

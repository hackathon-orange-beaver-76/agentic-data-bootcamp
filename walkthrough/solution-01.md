# Solution 01: Foundations

**[Home](../Readme.md)** - [Previous Solution](solution-00.md) - [Next Solution](solution-02.md)

Already completed the email steps? Go straight to
[Challenge 3](../labs/01-foundations/ChallengesCodespaces/challenge-3-install-everything-in-codespace.md).
Otherwise start with the [Lab 01 overview](../labs/01-foundations/README.md).

## Expected results

| Challenge | Check |
| --- | --- |
| [1: GitHub and Copilot](../labs/01-foundations/ChallengesCodespaces/challenge-1-github-org-and-copilot-billing.md) | The personal GitHub account belongs to `hackathon-orange-beaver-76`. Copilot is active, billed to **MSFT/GH Hackathons** where applicable. |
| [2: MicroHack and Fabric](../labs/01-foundations/ChallengesCodespaces/challenge-2-microhack-login.md) | The Credentials tab opens and Fabric shows the lab account. A paused workspace is expected outside sessions. |
| [3: Codespace and Copilot setup](../labs/01-foundations/ChallengesCodespaces/challenge-3-install-everything-in-codespace.md) | The event codespace opens in the browser. Copilot verifies the tools, lab sign-ins, skills and MCP connections. Each Pending or Failed row has a next action. |

Use [the email's codespace link](https://codespaces.new/hackathon-orange-beaver-76/agentic-data-bootcamp?quickstart=1)
and select **Resume this codespace** if offered. In the event codespace, leave **Autopilot**
and **Allow all** on. Before sending the first prompt, click the model name below Copilot Chat
and choose **MAI Code 2 Flash** or another **Low cost** model. Enter the TAP only on Microsoft's sign-in page.

## Common failures

* **Console sign-in is unavailable before the event:** follow Challenge 2's
  opening-time guidance; do not substitute a work account for the lab identity.
* **Copilot CLI uses the wrong account or a localhost callback:** follow
  Challenge 3's optional CLI instructions and verify the account with `/user`.
* **A tool, skill or MCP server is missing:** inspect the actual error and client
  discovery/configuration. Installed files alone do not prove availability.
* **Sign-in is still pending:** wait for the current device code to finish or expire.
  Copilot retries an incomplete login once with a fresh code, then verifies Azure
  and Fabric again. Don't retry a cancellation or access denial.
* **Azure sign-in succeeds but Fabric access fails:** verify the lab account,
  tenant and workspace access before proceeding. Ask the organizer about missing
  access; do not grant roles or report setup as complete.

The [local setup prompt](../labs/01-foundations/ChallangesCopilotCLI/copilot-prompt.md)
is an optional route after Codespaces setup, not the required workshop entry point.

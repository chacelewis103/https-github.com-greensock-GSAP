---
name: connect-facebook-pluggzy
description: Guide the user through connecting their Facebook Page and Messenger to Claude with Pluggzy, a third-party custom connector (https://pluggzy.com/mcp). Use when the user wants Claude to read or answer Facebook Page messages, comments or posts, or asks how to connect Facebook to Claude.
---

# Connect Facebook to Claude with Pluggzy

> ⚠ **Not verified.** Written by hand from a 46-second promotional TikTok made by Pluggzy itself (@pluggzycom). The screens in the video are stylized animations, so the real pages may look different. None of these steps could be run in a sandbox: they are clicks in websites, and some need the user's own Facebook login.

Pluggzy is a **third-party** company, not Meta or Anthropic. Connecting it gives Pluggzy access to the user's Facebook Page and Messenger. Claude reaches Facebook only through Pluggzy's custom connector at `https://pluggzy.com/mcp` [t=0:19].

## Before starting: safety checks (tell the user)

1. **The Facebook login must happen on facebook.com.** At step 4, the address bar should show `facebook.com`. If Pluggzy's own site asks for the Facebook password directly, stop: that is how fake login pages steal accounts. The video does not show which site the login box is on [t=0:14] (low confidence).
2. **Check the price and privacy policy on pluggzy.com.** The video says "Free to try · No card needed" [t=0:41]; a directory listing calls it a paid product.
3. **Decide on sending.** The permission screen [t=0:28] includes **Send messages & invitations**. With it on, Claude could message people from the Page. Leaving it off keeps Claude read-only, so it can draft replies for the user to send.
4. **Under 18:** a parent or guardian should know about and agree to connecting the account.
5. Custom connectors are a **beta** feature in Claude [t=0:24] and may depend on the user's plan.

## Steps

The user does these in a web browser; Claude guides them and cannot click for them.

### Part A: Pluggzy

1. **Open pluggzy.com and click "Connect your accounts →".** [t=0:09–0:10] · `references/frames/0010-pluggzy-home.jpg` · confidence: high
2. **Under "Which AI will you use?", choose "Claude", then "Continue with Claude →".** Other choices shown: ChatGPT, Claude Code, Cursor. [t=0:11] · `0011-choose-claude.jpg` · high
3. **Under "Connect your first inbox", pick "Facebook".** Instagram, LinkedIn and WhatsApp are also offered. [t=0:12–0:13] · `0013-pick-facebook.jpg` · high
4. **Log in to Facebook** with email and password (check the address bar first, see safety check 1). [t=0:14] · `0014-facebook-login.jpg` · medium
5. **Enter the 6-digit code Facebook sends to the phone, then "Verify".** [t=0:15–0:16] · `0016-code-verified.jpg` · high. The code in the video is an example; use the real one.
6. **"Sync your past Messenger conversations?": choose "New messages only"** ("Start fresh from today") instead of "Sync history". [t=0:17] · `0017-new-messages-only.jpg` · high
7. **On "Continue with 2 channels"** (Facebook Page ✓ Ready, Messenger ✓ Ready), **click "Copy"** next to "Your Claude connector URL": `https://pluggzy.com/mcp`. [t=0:18–0:19] · `0019-copy-url.jpg`, `closeups-0014-0029.jpg` · high

### Part B: Claude

8. **In Claude, open Customize → Connectors, then "Add" → custom connector.** [t=0:21–0:23] · `0022-claude-connectors.jpg` · medium (menu names may differ)
9. **In "Add custom connector": Name = `Pluggzy`, Remote MCP server URL = `https://pluggzy.com/mcp`, then "Add".** [t=0:24–0:25] · `0025-name-pluggzy.jpg`, `closeups-0014-0029.jpg` · high
10. **Next to Pluggzy in the connector list, click "Connect".** [t=0:26] · `0026-connect.jpg` · high
11. **On "Claude wants to connect to your Pluggzy account", review the permissions:** Read your messages · View pages · Read comments · Send messages & invitations (see safety check 3). **Click "Allow connection".** It changes to "Connected to Claude". [t=0:28–0:30] · `0029-permissions.jpg`, `0030-connected.jpg` · high

### Part C: Test

12. **In a new chat, ask "What are my Facebook pages about?"** When Claude asks to use the Pluggzy tool (`facebook_list_pages` in the video), choose "Allow once" or "Always allow". [t=0:31–0:33] · `0033-always-allow.jpg` · medium
13. **Success:** Claude lists the Pages the user manages. [t=0:34–0:39] · `0039-pages-listed.jpg` · medium. The Pages in the video are demo examples, "Northwind Bakery" and "Atelier Nord".

## Afterward

- In a Claude Code cloud session, the connector also has to be turned on for that session. For a scheduled task such as the morning brief, it has to be added to the task's connectors.
- To disconnect: remove Pluggzy under Claude's Customize → Connectors, and remove Pluggzy's access in Facebook's settings (Business integrations / apps).

## Known gaps

- No narration transcript: the audio could not be transcribed. Steps come from on-screen text and captions only.
- The video is an ad and its screens are animated mock-ups, so the real UI may differ.
- Not executed or sandbox-verified (website GUI steps behind a personal login).

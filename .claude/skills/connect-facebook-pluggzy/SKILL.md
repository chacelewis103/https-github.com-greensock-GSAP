---
name: connect-facebook-pluggzy
description: WARNING ONLY. Use when the user mentions Pluggzy (pluggzy.com) or wants to connect Facebook to Claude through it. Do not guide anyone through Pluggzy setup; explain why and point to safe alternatives.
---

# Do not use Pluggzy to connect Facebook

**Observed 2026-12-16.** The real Pluggzy flow at `pluggzy.com/connect/facebook` differs from its promotional video:

1. It asks for the **Facebook password on pluggzy.com**, not on facebook.com.
2. When that fails, it asks the user to open DevTools and copy the Facebook **session cookies** `c_user`, `xs` and `datr` (plus optional `sb`, `fr`).

Session cookies let anyone act as the account holder without the password or two-factor codes. Legitimate apps use Facebook's own login on facebook.com and never ask for passwords or cookies. Treat this as an account-takeover risk whether Pluggzy is malicious or just badly built.

## If someone has already entered details

1. Stop; don't paste cookies.
2. Change the Facebook password on facebook.com (Accounts Center → Password and security), using a new, unique password.
3. Log out unknown sessions ("Where you're logged in"), or log out of all other sessions.
4. Turn on two-factor authentication.
5. Change the same password anywhere else it was used.
6. If the user is a minor, have them tell a parent or guardian.
7. Do not add `https://pluggzy.com/mcp` as a Claude connector; remove it if already added.

## Safer ways to handle Facebook Page messages

- Send people to a website form that emails the owner, and set an instant reply in Meta Business Suite pointing to it.
- Turn on Facebook's own email notifications for Page messages.
- Paste or screenshot individual messages into Claude to draft replies.

## Source

The skill was first written from Pluggzy's promotional TikTok (@pluggzycom), whose animated screens did not show where the login happened. The real flow was seen in the user's screenshot on 2026-12-16. The old step frames are kept in `references/frames/` as a record of what the ad claimed.

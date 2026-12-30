---
name: inbound-own-server-plan
description: "WORK ORDER (not built, 2026-12-28): receive voiceaccountant.com mail on our own mail server instead of Resend AND connect every Teams channel; written for execution in another Claude session; three decisions stay with Shahab (MX switch, channel to book mapping, who has WHM)"
metadata:
  node_type: memory
  type: project
  originSessionId: a9ef0ea6-2d19-4b88-8431-00270fa7a841
  modified: 2026-12-29T21:43:54.649Z
---

**The whole job is written as a work order: va-dashboard2 `docs/EMAIL-INBOUND-OWN-SERVER-PLAN-2026-12-28.md`. READ IT FIRST, it is self-contained (facts, commands, tests, switch, way back).** Shahab asked for it "for execution in another Claude account" (2026-12-28). Nothing in it is built; the Teams pipe of [[teams-ai-channel-flow]] is the only live part.

**His requirements (his words are quoted in the doc):** receiving must cost nothing (off Resend, sending stays); an email with a `.eml` attachment must NOT be refused; the spam filter must have no effect on team mail; info@/support@ keep working in Outlook; the setup must move to a VPS or Docker with a guide; EVERY channel of the Teams team is processed, not only AI.

**Decisions that stay his (ask once each, yes/no, in the executing session):**
- D1 the MX switch itself (Kamyar's Cloudflare account, moves all incoming mail). His instruction to prepare for execution is the go-ahead for the work, not for the switch.
- D2 which book each Teams channel feeds: SETTLED 2026-12-29, no new books: client 87 already holds the family's companies; company channels and General feed it (details in [[teams-ai-channel-flow]]).
- D3 who has WHM (root) on the mail server. Needed once so `.eml` passes.

**Progress 2026-12-28 (same day, this machine):** the Teams part (package D) is BUILT except the books: server routing deployed, 16 flow copies On, 8 of them blocked by channel membership. See [[teams-ai-channel-flow]]. Shahab said he has the accesses himself (WHM etc.) and will give them "in the browser or in a file" after the copies: ask him to sign in to WHM in the ego profile "Shahab Arvin" rather than put a password in a file. Packages A, B, C, E (own mail server) are untouched.

**Findings that shape the work:**
- `.eml` is refused by a server-wide WHM option ("Filter messages with dangerous attachments", two layers). No account-level way around it. The exact replacement rule is in the doc; ⚠️ it MUST end with `accept` or every email with an attachment to every mailbox on the server bounces (about 30 mailboxes of other company domains share the server).
- SpamAssassin and the spam folder are account-wide: never switch them off. Use `all_spam_to` in `~/.spamassassin/user_prefs` for our two domains, plus code: the reader also reads the `.spam` folder and strips `***SPAM*** `, and team mailboxes get their `.spam` mail moved back.
- Design: a catch-all MAILBOX read by the dashboard (Maildir on the same host, IMAP elsewhere), raw copy to R2, mailbox emptied. It can be built and tested on `my.voiceaccountant.com` BEFORE the MX switch.
- One Teams flow = one channel (one trigger). All channels = identical copies of the flow; the SERVER picks the book from the `channel_id` in the packed JSON; an unrouted channel is held, never filed into a wrong book.
- Server: Linode VPS shared with other company sites, 315 GB disk 77% used, 8 cores, exim 50 MB a message, 100 connections at once, no daily cap. Practical ceiling a few thousand emails a day.

Related: [[team-mailbox-info]], [[power-automate-access]], [[email-integration-forwarding]], [[media-storage-r2]], [[relayed-approval-needs-user-words]].

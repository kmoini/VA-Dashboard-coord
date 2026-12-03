---
name: client-dashboard-access
description: "va-dashboard2 cp-617 (2026-11-30): an admin gives a client the firm ALREADY has a sign-in from the client card (Dashboard access); and the client's Inbox updates are marked read. Read docs/client-dashboard-access.md."
metadata:
  type: project
---

Built 2026-11-30 at Amin's "build both", after the cheque test showed that a client added by hand (Kamyar, client 73) could not be let in: Register with invite makes a NEW client, self-registration makes a separate personal workspace. LIVE as checkpoint-617 (48a69811) and verified by Amin on production 2026-12-02: take away signs the client out and the old password is refused, an address with its own workspace is refused, give back + emailed link + new password works, updates are marked read.

- `ClientDashboardAccessController` (`clients.dashboard-access.grant` / `.revoke`), three-dot menu of the client card, `Components/Clients/DashboardAccessModal.jsx`. Reuses the signed `invitation.accept` page (status `invited`, the person sets their own password); own mail `ClientDashboardAccessMail`.
- Rules I chose and told Amin (he did not object): admins only (role level 3+) of the firm the client belongs to; an address with its own personal workspace is REFUSED and pointed to Register with invite (never taken over); taking away = password replaced + soft delete, giving back restores the same user.
- Client updates: a firm's client has no bell; their updates are the "Invitation" item of `Pages/ClientPortal/Messages.jsx` (NOT `Inbox.jsx`, which the menu no longer reaches). `POST /client/updates/read` marks the ids on screen.
- ⚠️ A new sentence in a screen needs `node scripts/i18n.mjs extract`, then `missing` / `merge` for the seven other languages (docs/languages.md), or the eight-language work of the other session is left behind. Server-answered sentences here are English only.

Related: [[cheques-feature]], [[client-workspace-architecture]].

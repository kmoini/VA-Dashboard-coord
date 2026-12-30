---
name: persian-message-voice
description: "When writing a Persian message for Shahab to send to his team (in his voice): colloquial, \"رو\" not \"را\", no ZWNJ (half-space), simple wording, \"آقا <name>\"."
metadata:
  node_type: memory
  type: feedback
  originSessionId: 4bd3befd-6861-402c-aa85-6f0b51df010b
  modified: 2026-12-10T20:10:49.154Z
---

Shahab, 2026-12-10, on the message to the testers Sohrab and Mahdi: «با لحن من بنویس. را بشه رو. نیم فاصله هم نذار. نگارش هم ساده باشه.»

**Why:** messages he forwards to colleagues must sound like him, not like formal written Persian.

**How to apply:** for any Persian text he will send as himself:
- spoken style (میده، بخونید، بذارید، تو instead of در);
- «رو» instead of «را»;
- no ZWNJ (U+200C): separate with a normal space (چک لیست، تست ها، اسکرین شات) or join «می» verbs (میکنید);
- no «ـهٔ» hamza marks; short, simple sentences;
- address people as «آقا <name>».

In chat, separate the lines of a ready-to-paste blockquote with blank «>» lines, or the copy merges them into one paragraph.

This does not change how Claude replies to Shahab himself (see [[reply-in-persian]]).

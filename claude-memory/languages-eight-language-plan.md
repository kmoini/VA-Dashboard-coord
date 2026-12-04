---
name: languages-eight-language-plan
description: "Eight-language dashboard (en es fr de it ar fa hi); dashboard is the reference, mobile repo is NOT ours to touch; phases 1 to 4 built 2026-11-26 (checkpoints 589 to 598), 589..594 live, 595..598 pushed and awaiting Amin's deploy and test."
metadata:
  node_type: memory
  type: project
  originSessionId: 668006a0-c5ee-4a41-89d5-5d9fb2a1f41e
  modified: 2026-12-03T01:08:19.810Z
---

Amin decided on 2026-11-26 (after Kamyar's Qatar deck claimed "8 languages live today"
while only the mobile UI had them) that the dashboard gets the same eight languages as
the mobile app, and that the AI assistants must understand and answer in them, typed and
spoken. Authoritative doc: `va-dashboard2/docs/languages.md` (start at "Where it stands").
Test guide handed to Amin: `va-dashboard2/docs/languages-test-guide.pdf` (Persian, 9 pages).

**State at the end of 2026-11-26:**
- cp-589..594: assistants in eight languages + fixes from Amin's live tests. LIVE.
- cp-595 foundation (users.language MIGRATION, SetLanguage middleware, POST /language,
  resources/js/i18n, LanguageSwitcher, RTL codemod of 115 files), cp-596 (draft category,
  language-check `draft` kind), cp-597 (all 266 screen files wrapped in t(), ~6,300
  sentences x 7 languages in lang/*/ui.json), cp-598 (bidi fences, report card, test guide).
  PUSHED, NOT deployed, NOT tested by Amin. Deploy needs npm build + migrate.
- Not done: cheque pages (another agent was editing them), phase 5 emails/PDFs, server
  validation errors, native-speaker review of any translation, hearing measured with
  real recordings, re-run of `ai:language-check` after the schema made fields required.

**Audit 2026-12-02 (local HEAD cp-636; Amin deployed 598 on 2026-11-27, his test result and
the re-run of `ai:language-check` were never sent to me):** `i18n.mjs check` ok on 269 files;
6404 of 6408 screen sentences translated (4 new ones on the provisional invoice note).
The cheque agent translated its own assistant work: 14 new `cheque.*` keys in all eight
`assistant.json`, and the three chat cards (AssistantChequeCard, ChequeActionCard,
ChequeRequestCard) plus DashboardAccessModal use t(). Still English: Pages/Cheques/Index.jsx,
Pages/Cheques/Layout.jsx, Components/Cheques/ChequeComposer.jsx, ChequeSheetPreview.jsx
(about 1,450 lines, zero t()); server sentences in ChequeService (~20), ChequesController
(~22), ChequeNotifier, ChequeBooks, ClientDashboardAccessController (~13); no cheque case in
`resources/language-cases/cases.json`; 15 email templates (phase 5). Cheque work is CLOSED
([[cheques-deferred-backlog]]), so those files are now ours to translate.

**Round 2026-12-03 = cp-639 (50ea2734), pushed, NOT deployed, awaiting Amin's test** with
`docs/languages-test-guide-2.pdf` (he asked: finish everything, then hand him numbered
steps). It closes the audit above: cheque pages; server sentences through
`Messages::ui('English sentence {arg}', [...], ?$language)` on the same `ui.json`;
`TranslateServerSentences` middleware for fixed JSON sentences; Laravel-Lang 15.19.0 files
for validation/auth/passwords; emails + bell notifications in the READER's language
(`User::preferredLocale`); cheque numbers in eight languages (`ChequeWords`) + 24 cheque
cases in `ai:language-check`; `uiLanguage` on the mobile `user/update` webhook
(`MobileLanguage`). 7,589 sentences x 7 languages. Rules are in `docs/i18n-conventions.md`,
section "Written on the server".
- My own decisions he has NOT confirmed yet: PDFs stay English (dompdf cannot shape
  Arabic/Persian/Hindi); mail to an address with no account is in the SENDER's language;
  staff mail stays English.
- Waiting for his decision: English translation of a client's non-English description for
  the accountant (one model call per transaction).
- ⚠️ `tr_chunks.py merge` re-merges EVERY chunk and overwrites hand fixes in `ui.json`:
  apply wording fixes after the last merge.
- ⚠️ Pre-existing, not ours: `AiPriceWatchTest::test_the_command_runs_both_checks` hangs
  forever locally (also on a clean checkout of cp-638), so the whole suite never ends; run
  the groups with a timeout. `php artisan tinker --execute` also hangs here: read SQLite
  with Python instead.

**Decisions Amin confirmed (2026-11-26):**
- The dashboard is the heart of the project and the REFERENCE for language. The mobile
  team adapts to our data. ⚠️ Do NOT touch the mobile repo for this work. Their hand-off
  doc is `docs/languages-mobile-contract.md`.
- Cover exactly the languages a person can pick in the mobile app UI (the eight).
- Whatever the server says, the server translates; mobile only translates its own screens.
- Amounts always in Western (Latin) digits, dates always Gregorian, in every language.
- Client side first, then accountant; a client's non-English note should later show an
  English translation beside the original for the accountant (agreed, NOT built).

**How it is built (do not re-derive):**
- THE ENGLISH SENTENCE IS THE KEY: `t('Save changes')` from `@/i18n`, ICU MessageFormat,
  `lang/{language}/ui.json`. English needs no file. Server sentences beside the assistant
  use key-based `lang/{language}/assistant.json` via `App\Support\Lang\Messages`.
  (I told Amin "i18next + ICU" at first; built on `intl-messageformat` directly instead,
  same file format.) Rules for adding a screen: `docs/i18n-conventions.md`; terms:
  `docs/i18n-glossary.md`.
- Tools: `node scripts/i18n.mjs extract|check|missing|merge`, `scripts/i18n-patterns.mjs`,
  `scripts/i18n-selftest.mjs`, `scripts/rtl.mjs fix|check`. Three things break screens and
  `check` refuses them: t() at module level (use N_()), a local variable named `t`, and
  translating a value the code compares or sends.
- Language code = two letters. `locale` in this codebase already means COUNTRY in three
  letters, so the column is `language`.
- Production has `intl`: PHP 8.2.33, ICU 77.1 (CLI, checked 2026-11-26).
- Measurement: `php artisan ai:language-check --runs=3` on the server (needs the DB).
  First run 2026-11-26: spoken transactions 102/102 in all eight languages.

**Working method that worked for the mass conversion:** 37 batches of files to sonnet
subagents with one brief + conventions doc, then 26 translation chunks of 250 sentences to
sonnet subagents each writing seven JSON files checked by `scripts/i18n-chunk-check.mjs`.
⚠️ Subagents sharing the scratchpad overwrote each other's helper scripts: tell them to use
Edit only. ⚠️ Max 20 concurrent subagents.

**Local browser check without Postgres:** migrate + seed a SQLite file with env overrides
(`DB_CONNECTION=sqlite DB_DATABASE=<file> CACHE_STORE=file SESSION_DRIVER=file`),
`php artisan serve --host=127.0.0.1` (⚠️ not `localhost`: the sandbox refuses IPv6
loopback), then Python Playwright with `channel='chrome'`. Seeded logins:
sarah@greenfieldtax.ca and client@xyzltd.ca, password `password`. ⚠️ A local
`public/build/manifest.json` makes `CommunityPublicForumRedirectTest` fail (Inertia version
409); it passes without it. ⚠️ `php artisan test` for the whole suite runs out of memory
here; run phpunit with `-d memory_limit=3G` in folder groups under 10 minutes each.

Related: [[international-direction]], [[ai-prompt-registry]], [[extraction-measurement-harness]],
[[checkpoint-rule]], [[tests-step-by-step]].

## After the hand-over (2026-12-03, production findings)

- cp-641, 642, 644, 645, 647 pushed after cp-639 (email inbox labels, month names on charts, measurement progress marks, measurement tells "model could not be reached" from a miss, escalation 500).
- ⚠️ `php artisan ai:language-check --runs=3` on production failed on every question because the SERVER's Gemini key answered HTTP 402 "prepayment credits are depleted" (top up at https://ai.studio/projects, Amin's to do). The measurement is owed again after the top up.
- ⚠️ cp-647: EscalationService wrote activity_logs entity_type `escalation`, never allowed by the Postgres CHECK, so the assistant showed "A database error occurred (500)" whenever it escalated (it escalates a lot while the model is down). Now `support_ticket`; a migration allows `feedback`; ActivityLogVocabularyTest guards entity_type literals. This deploy needs `php artisan migrate --force`. See [[activity-log-entity-type-trap]].
- Still owed by Amin: guide sections 3 (login and form errors) and 5 (emails).
- 2026-12-03 evening: credits restored, cp-647 deployed (migration ran). Production measurement `--runs=3`: 303 / 321 (en 100, fa 100, es 97, hi 95, fr 93, ar 92, de 92, it 85). Of the 18: 8 were the measurement's own fault (fr/it cheque replies reported as es), 7 a missing navigate button, 3 Arabic called Persian by the model, plus fa-6 timing out 3/3.
- cp-649 (b019efc5, PHP only, no migration, no build): navigate `route_key` is an enum of the allow-list in the response schema + loose reading of "new_client,label: X"; `Languages::persianOrArabicForSure()` overrides the model between fa and ar; measurement tell words fixed. Local re-run of the failing cases: all right. Awaiting Amin's deploy + a fresh production measurement.
- cp-649 deployed 2026-12-03: production measurement 324 / 324 (100% in all eight). cp-650 pushed after it: Arabic after a Persian turn was answered in Persian (the measurement asks each question alone, so it cannot see this); new prompt block `assistant.block.language-latest` names the language when the letters are sure. Awaiting deploy + Amin's check.
- cp-650 verified on production by Amin (Arabic after Persian answered in Arabic). DECISION 2026-12-03 (Amin): the assistant's card follows the language of the MESSAGE, not the dashboard. Built as cp-653 (0ac2e01e): `loadWords` / `wordsOf` in resources/js/i18n/index.js, `<WordsIn language>` + `useWords()` in resources/js/i18n/scope.jsx; a card does `const { t } = useWords();`. scripts/i18n.mjs check accepts that. New fix script scratchpad/fix5.py (New Client + six open-bill sentences of the other agent); re-run fix1..fix5 after any `tr_chunks.py merge`. This deploy needs `npm run build`. Awaiting Amin's deploy + check.
- cp-653 verified on production by Amin. cp-654: the assistant's onward arrows flip by the CARD's direction (`useWords().rtl`), never Tailwind `rtl:` (that follows any rtl ancestor, wrong for an English card in a Persian page). Needs npm run build.
- cp-654 (arrows) verified on production. 2026-12-03 Amin: 'build everything left, no time to test' → cp-656: English beside a description (`transactions.description_en`, required field of the assistant's draft schema so NO extra model call; dropped by TransactionObserver::updating when the description changes; shown on Transactions/Show + Record Keeping table; never sent to QBO). Needs migrate + npm build. NOT covered (would cost a call each, not built): hand-typed descriptions, mobile app, notes. Language work has nothing else open; Amin has not run guide sections 3 and 5 (both have automated tests in DashboardLanguageTest).
- cp-656 deployed 2026-12-03 (not tested by Amin). cp-657: the last glued English messages (client upload counts and reject reasons, Document Hub move/restore, transaction assistant file replies, 'I have attached') made whole ICU sentences and translated; 7,667 sentences; fix scripts now fix1..fix8 in the scratchpad. PHP + lang only: needs npm run build (lang json is bundled), no migration.

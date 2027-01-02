# blackstudy-articles

Published articles from [BlackStudy](https://blackstudy.pages.dev), archived
as markdown with full frontmatter. Nothing on the site reads this repo back —
it exists so that one approval in the admin is durably saved to git, and so
anyone can browse the whole archive in one place.

<!-- BEGIN:INDEX -->

| Article | Author | Subject | Published |
|---|---|---|---|
| [Why an All-Nighter Destroys Your Exam Memory](all-nighter-destroys-exam-memory.md) | Tanya Gupta | — | 2027-01-02 |
| [Decoding the N+1 Query Problem in ORM Applications](decoding-n1-query-problem-orm.md) | Tarun Dilwal | AgenticEngr | — | 2027-01-01 |
| [Why a Five-Sentence Summary Beats Highlighters Before Exams](five-sentence-summary-beats-highlighters.md) | Tanya Gupta | — | 2027-01-01 |
| [Why Adding An Index Makes One Query Fast And Another Slower](database-indexes-fast-queries-slow-writes.md) | Tarun Dilwal | AgenticEngr | — | 2027-01-01 |
| [Why Guessing Exam Questions Beats Re-Reading Your Textbook](guessing-exam-questions-beats-studying.md) | Tanya Gupta | — | 2026-12-31 |
| [Why CORS Blocks Your Fetch Request and What Headers You Need](cors-fetch-request-headers-guide.md) | Tarun Dilwal | AgenticEngr | — | 2026-12-30 |
| [Turn Rote Answers into Full‑Mark Answers with Elaborative Interrogation](rote-to-full-mark.md) | Tanya Gupta | — | 2026-12-30 |
| [REST vs GraphQL for Student Portfolio Projects: A Decision Guide](rest-vs-graphql-student-portfolios.md) | Tarun Dilwal | AgenticEngr | — | 2026-12-29 |
| [How to Guess Exam Questions Using Past Papers and Testing](guess-exam-questions-past-papers.md) | Tanya Gupta | — | 2026-12-29 |
| [Demystifying Cache-Control Directives for Web Performance](cache-control-directives-web-performance.md) | Tarun Dilwal | AgenticEngr | — | 2026-12-28 |
| [Why Learning Styles Fail Your Exam Prep](learning-styles-fail-exam-prep.md) | Tanya Gupta | — | 2026-12-28 |
| [The HTTP Status Codes You Actually Need for a REST API](http-status-codes-rest.md) | Tarun Dilwal | AgenticEngr | — | 2026-12-27 |
| [Surviving the Night Before an Exam: Eight Hours of Science‑Backed Study](surviving-night-before-exam.md) | Tanya Gupta | — | 2026-12-27 |
| [Console Logs vs Breakpoints: Choosing Your Debugging Strategy](console-logs-breakpoints-debugging-strategy.md) | Tarun Dilwal | AgenticEngr | — | 2026-12-27 |
| [Revise Diagrams Quickly: 5 Smart Tweaks That Save Time](revise-diagrams-quickly.md) | Tanya Gupta | — | 2026-12-26 |
| [Why Talking Through Bugs Uncovers Hidden Mistakes](rubber-duck-debugging.md) | Tarun Dilwal | AgenticEngr | — | 2026-12-25 |
| [Turn Class Notes into Revision Questions with a One‑Page Cornell Sheet](one-page-cornell-revision.md) | Tanya Gupta | — | 2026-12-25 |
| [Read a Stack Trace in 60 Seconds: A Practical Guide for Students](read-stack-trace-60-seconds.md) | Tarun Dilwal | AgenticEngr | — | 2026-12-24 |
| [Why 25‑Minute Pomodoro Timers Misfire and How to Tweak Them](pomodoro-timer-tweak.md) | Tanya Gupta | — | 2026-12-24 |
| [Simplifying Git Branching for Solo Projects](simplifying-git-branching-solo.md) | Tarun Dilwal | AgenticEngr | — | 2026-12-23 |
| [How TypeScript’s Static Checks Catch Bugs JavaScript Tests Miss](typescript-static-checks.md) | Tarun Dilwal | AgenticEngr | — | 2026-12-22 |
| [Turn a 40‑Page Chapter into a 4‑Minute Explainer with the Feynman Technique](four-minute-feynman-explainer.md) | Tanya Gupta | — | 2026-12-22 |
| [Mix Two Subjects in One Session Without Mixing Them Up](mix-two-subjects-interleaved.md) | Tanya Gupta | — | 2026-12-21 |
| [Async/Await vs Promises: Picking the Right Async Style](async-await-vs-promises.md) | Tarun Dilwal | AgenticEngr | — | 2026-12-21 |
| [10‑Day Revision Plan Using Spacing to Beat Forgetting](10-day-revision-spacing.md) | Tanya Gupta | — | 2026-12-20 |
| [Kabir Singh Ke Gaane Aur 16 Saal Wali Yaadein](kabir-singh-ke-gaane-aur-16-saal-wali-yaadein-837f98a1.md) | Tarun Dilwal | AgenticEngr | — | 2026-12-09 |
| [Kya Girls Masturbate Karti Hain? Myths, Facts Aur Privacy](kya-girls-masturbate-karti-hain-myths-facts-aur-privacy-37d577d7.md) | tarun kumar | — | 2026-12-09 |
| [Python Call Stack, Mutable Defaults & Exam-Ready Patterns](python-memory-call-stack-exam-playbook.md) | Tanya Gupta | python-programming | 2026-12-07 |
| [How to Revise a 40-Page Chapter in 25 Minutes](revise-chapter-twenty-five-minutes.md) | Tanya Gupta | — | 2026-12-07 |
| [Your Website Looks Like AI Slop? Stop Adding Effects and Start Making Design Decisions.](your-website-looks-like-ai-slop-stop-adding-effects-and-start-making-d-5382b07b.md) | Tarun Dilwal | AgenticEngr | — | 2026-12-06 |

<!-- END:INDEX -->

## Layout

- `<slug>.md` — one published article: YAML frontmatter (identity, author,
  co-authors, subject, tags, SEO fields, cover gallery, series, timestamps)
  plus the markdown body exactly as published.
- The table above is regenerated on every sync. Edit articles on the site,
  never here.

## Hard rules

1. **Only `status = 'published'` articles appear here.** Drafts, pending,
   scheduled and rejected rows never leave D1 — the same bar the site's own
   reader uses (`getArticleBySlug` hides everything else from everyone but its
   author).
2. **Never edit an article file by hand.** The next sync overwrites it. D1 is
   the only place a human writes; this repo is a mirror.
3. **Unpublishing deletes the file.** The sync removes any `.md` whose slug is
   no longer published, so removed content cannot stay archived here.
4. **Idempotent by construction.** Frontmatter timestamps come from the row
   (`updatedAt`, `publishedAt`, `createdAt`) — never the clock — so an
   unchanged article is byte-identical and an idle sync costs nothing.
5. **No engagement counters.** `viewCount` and similar fields are deliberately
   absent: they change without the content changing and would turn every sync
   into a commit.

Generated by `scripts/archive-articles.mjs` (`bun run sync:articles`) in the
scheduled Sync CDN workflow of the BlackStudy code repository. Design notes
live in that repo's `docs/cdn-sync.md`.

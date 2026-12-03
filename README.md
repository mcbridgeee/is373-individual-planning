# IS373 Individual Record: Bridget McTiernan

IS373-001, Fall 2026. This is my evolving individual record for the two individual deliverables. I update this same repository at every review stage instead of writing new reports. My group work (Deliverable 3) lives in the team's shared record, not here.

| Deliverable | Record |
| --- | --- |
| 1. Portfolio + career research | [1-portfolio-career.md](1-portfolio-career.md) |
| 2. RAG app + technical research | [2-rag-technical.md](2-rag-technical.md) |

## Research review index

**Status labels:** `planned` = not run yet · `observed locally` · `observed in CI` · `observed hosted`. A diagram, sketch or expected answer is `planned` until I actually run it.

### 1. Portfolio + career research

| Item | Link | Status |
| --- | --- | --- |
| Three employer posting records | [Postings](1-portfolio-career.md#employer-posting-records) | done, checked Nov 15 |
| Comparison of two directions | [Comparison](1-portfolio-career.md#comparing-two-directions) | done (provisional) |
| Target role and reader | [Reader](1-portfolio-career.md#target-role-and-reader) | done (provisional) |
| Responsibility-to-evidence map | [Evidence map](1-portfolio-career.md#responsibility-to-evidence-map) | done |
| Portfolio page outline | [Outline](1-portfolio-career.md#portfolio-page-outline) | done |
| Two layouts and decision | [Layouts](1-portfolio-career.md#two-lightweight-layouts) | done: Layout B (provisional) |
| Case studies (Throughline, team) | [Throughline](https://mcbridgeee.github.io/is373-portfolio/throughline.html) · [team](https://mcbridgeee.github.io/is373-portfolio/team-project.html) | observed hosted, Dec 1; team case study in progress until the Dec 11 team build |
| Hosted portfolio foundation | [Live site](https://mcbridgeee.github.io/is373-portfolio/) · [repository](https://github.com/mcbridgeee/is373-portfolio) | observed hosted, Nov 23 |
| Hosting and style decisions | [Decisions](1-portfolio-career.md#hosting-and-style-decisions) | done |
| Employer finding behind a design choice | [Build](1-portfolio-career.md#build-nov-23) · [live line](https://mcbridgeee.github.io/is373-portfolio/) | observed hosted, Nov 29 |
| Site checks | [Checks](1-portfolio-career.md#checks) | keyboard, phone width and links observed hosted Dec 1 on all three pages; Lighthouse 100 observed locally; peer checks planned |
| Check and measurement plan | [Plan](1-portfolio-career.md#check-and-measurement-plan) | planned (Lighthouse accessibility score) |

### 2. RAG app + technical research

| Item | Link | Status |
| --- | --- | --- |
| Reader, task and research question | [Reader](2-rag-technical.md#reader-and-question) | done |
| Technical sources | [Sources](2-rag-technical.md#technical-research-sources) | done |
| Vector vs graph vs keyword comparison | [Comparison](2-rag-technical.md#comparing-retrieval-approaches) | done |
| Chosen architecture | [Decision](2-rag-technical.md#architecture-decision) | done |
| Permitted source manifest | [Manifest](2-rag-technical.md#source-manifest) · [transcripts](corpus/) | done; transcripts written |
| Sample representation and trace | [Trace](2-rag-technical.md#one-source-traced-end-to-end) | done (planned checks not run) |
| Five evaluation questions | [Questions](2-rag-technical.md#evaluation-questions) | done; retrieval [observed hosted](2-rag-technical.md#first-retrieval-run-observed-hosted-nov-16); Q5 answer observed hosted Nov 29; full answer run planned |
| Stories and checks | [Stories](2-rag-technical.md#stories-and-checks) | stories 1 to 3 and 5 observed hosted; 4 observed in CI, hosted restart in progress |
| Hosting, cost and resource limits | [Hosting](2-rag-technical.md#hosting-cost-and-limits) | done; memory checked and server resized |
| Hosted app | [rag.bmctiernan.com](https://rag.bmctiernan.com) · [repository](https://github.com/mcbridgeee/is373-rag-app) · [SPEC.md](https://github.com/mcbridgeee/is373-rag-app/blob/main/SPEC.md) | observed hosted, with generated answers |
| One question traced from source to answer | [Trace](2-rag-technical.md#one-question-traced-from-source-to-answer) | observed hosted, Nov 29 (chunk rebuilt locally) |
| Unanswerable question | [Evidence](2-rag-technical.md#a-question-the-transcripts-cant-answer) | observed hosted, Nov 29 |
| LangChain decision | [Decision](2-rag-technical.md#architecture-decision) | decided by reasoning; comparison run planned |
| Checked Release checks | [Checked Release](2-rag-technical.md#checked-release-dec-1-to-3) | permissions observed hosted; restart and citation check observed in CI; hosted restart and Q1 to Q6 run in progress |
| Check and measurement plan | [Plan](2-rag-technical.md#check-and-measurement-plan) | planned (claim-support share) |

## Decision trail

Each section follows: source → observation → assumption → alternatives → decision → next check. I note where AI helped and what I verified myself.

## Peer feedback log

Full feedback lives in this repository's [issues](https://github.com/mcbridgeee/is373-individual-planning/issues); this table summarizes it.

| Date | Peer | What they tried | What they said / did | My decision | Change link |
| --- | --- | --- | --- | --- | --- |
| Nov 17 | Dhruvi ([#1](https://github.com/mcbridgeee/is373-individual-planning/issues/1)) | Reviewed the portfolio plan and the featured RAG case study | The evidence map connects the UX research postings to work I can show, and the RAG evaluation is concrete evidence of assessing an AI product. Suggested one sentence under the featured RAG project's title saying what I evaluated, so a hiring manager sees its relevance before opening the case study | Accepted. Added the line to the outline as a placeholder, to be written only after the checks run so it doesn't claim a test I haven't done. Extended it to every featured case study | [Outline](1-portfolio-career.md#portfolio-page-outline) |
| Nov 17 | Ann ([#2](https://github.com/mcbridgeee/is373-individual-planning/issues/2)) | Traced the "trouble sleeping" example from source to answer, then compared the top-5 retrieval setting with the evaluation questions | Planted facts and expected sessions written in advance make the checks easy to follow. Asked whether top 5 chunks can even cover Q1 (4 sessions), Q4 (5) and Q3 (up to 6), and how I'll tell a retrieval failure from a limit failure; suggested testing a larger top-k | Accepted. My first hosted run already showed Q4 failing in every mode, so at Build I'll compare top 5 with top 10, score partial recall, and count sessions ranked 6th to 10th as limit misses and anything lower as retrieval misses | [Next step](2-rag-technical.md#changed--checked--next) · [first run](2-rag-technical.md#first-retrieval-run-observed-hosted-nov-16) |
| Nov 17 | Dhruvi ([rag-app #1](https://github.com/mcbridgeee/is373-rag-app/issues/1)) | Read the RAG app's README and retrieval plan | Suggested a test case for questions the transcripts don't answer, so the app says when there isn't enough information instead of guessing | Accepted. Q5 ("What is the client's diagnosis?") is that test; on Nov 29 the hosted app answered "The transcripts don't mention this" without suggesting a diagnosis | [Q5 evidence](2-rag-technical.md#a-question-the-transcripts-cant-answer) |
| Nov 29 | Ann ([rag-app #21](https://github.com/mcbridgeee/is373-rag-app/issues/21)) | Asked two questions on the hosted app and traced each cited passage to its source | The medication answer matched S03-C005 exactly. The sleep answer attached the "3 a.m." detail to session 1 (S01-C022) when it comes from session 2, and the app showed no warning because the citation was a real retrieved passage | Accepted. I'll count how often this happens in the Q1 to Q6 run (Checked Release), then change the answer step and retest Ann's sleep question at Improve | [Trace](2-rag-technical.md#build-evidence-observed-hosted-nov-29) · change and retest: in progress |

## Review history

| Stage | Due (Eastern) | Submitted |
| --- | --- | --- |
| Plan | Nov 17, 1 p.m. | |
| Build | Dec 1, 1 p.m. (extended from Nov 24) | Dec 1 |
| Checked Release | Dec 3, 1 p.m. | |
| Improve | Dec 10, 11:59 p.m. | |

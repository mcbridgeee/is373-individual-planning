# 2. Individual RAG app + technical research

**Product:** my own working hosted RAG application. **Research:** vector and graph databases, RAG, chunking, embeddings, entities/relationships, content import and evaluation.

[Back to index](README.md)

**Links:** [live app](https://rag.bmctiernan.com) (login required; demo account on request) · [app repository](https://github.com/mcbridgeee/is373-rag-app) · [CI runs](https://github.com/mcbridgeee/is373-rag-app/actions) · [transcripts](corpus/)

## Changed / checked / next

### Checked Release (Dec 1 to 3)

- **Changed:** acting on Ann's review ([#21](https://github.com/mcbridgeee/is373-rag-app/issues/21)), I changed the answer step so that each sentence may only use what its own cited passages say, and the app now warns when a sentence names a session or a number that none of its cited passages contain ([PR #31](https://github.com/mcbridgeee/is373-rag-app/pull/31), closes [#13](https://github.com/mcbridgeee/is373-rag-app/issues/13)). Ann's sleep answer, which put "3 a.m." in session 1, would now show that warning. To make the hosted checks possible without logging in, `/health` now reports the number of sessions and stored chunks, what the last startup import did to each transcript, and the generation model, and the README lists the exact versions and how to repeat the restart check ([PR #30](https://github.com/mcbridgeee/is373-rag-app/pull/30), [versions](https://github.com/mcbridgeee/is373-rag-app#versions), [setup](https://github.com/mcbridgeee/is373-rag-app#deploy-on-the-droplet)). Since Build, retrieval also blends meaning and exact-word search and sends the top 8 passages to the model instead of 5 ([PR #24](https://github.com/mcbridgeee/is373-rag-app/pull/24)).
- **Checked:**
  - **Permissions (observed hosted, Dec 1):** while logged out, every private page (ask, sessions, a session transcript, memory, upload, admin) redirected to the login page, the ask, admin and account APIs returned 401, and signup returned 403 because public signup is closed. Only the landing page, the public sample answer and `/health` loaded.
  - **Citation check (observed locally and in CI, Dec 1):** a test feeds Ann's exact answer text, with the real S01-C022, S02-C005 and S05-C002 passages, through the new check, and only the session 1 sentence is flagged. Supported sentences, including one that says "3" where the passage says "three," pass. All 105 tests passed in CI on PR #31.
  - **Restart and repeated import (observed in CI, Dec 1):** a test starts the app twice on the same data folder; the second start imports nothing (all six sessions `unchanged`) and keeps the same chunk counts.
  - **Supported and unsupported questions:** the medication question (traced to S03-C005) and the diagnosis question ("The transcripts don't mention this") were observed hosted on Nov 29; see [Build evidence](#build-evidence-observed-hosted-nov-29).
  - **Restart and repeated import (observed hosted, Dec 3):** the Dec 3 deploy rebuilt and recreated the app's container on the same data volume. Afterwards `/health` reported 6 sessions, all `unchanged`, with 125 exchange chunks and 78 fixed chunks, which is exactly what the six transcripts produce when chunked from scratch, so nothing was lost or duplicated ([#12](https://github.com/mcbridgeee/is373-rag-app/issues/12)).
  - **Q1 to Q6 with a by-hand claim check (observed hosted, Dec 3, [results](https://github.com/mcbridgeee/is373-rag-app/tree/main/evaluation/2026-12-03)):** I ran all six questions in the server container at top 5 and top 10 passages. Retrieval found 13 of 18 expected sessions at top 5 and 17 of 18 at top 10. Reading each cited sentence against its passage, 9 of 11 were supported at top 5; at top 10, 5 of 8 were supported, and three answers hit the 25-second deadline. Q5 again answered "The transcripts don't mention this," and at top 10 the sleep answer put "3 a.m." in session 2, where it belongs. None of the five unsupported sentences contained a number or a session, so the new warning couldn't flag them, which confirms its limit. I kept the app at 8 passages because 10 retrieves more but slows answers past the deadline ([#10](https://github.com/mcbridgeee/is373-rag-app/issues/10), [#11](https://github.com/mcbridgeee/is373-rag-app/issues/11)).
  - **Found:** citations written as `[S06-C010, S05-C002]` don't become links and aren't checked, and two answers left out sessions that had been retrieved, so a complete answer depends on the answer step as well as retrieval.
- **Next (Improve, Dec 10):** Ann repeats her sleep question on the hosted app to see whether the new warning appears or the answer no longer misplaces the detail, and a classmate asks one question the transcripts answer and one they don't.

### Build (Nov 29)

- **Changed:** the app now answers from retrieved passages, cites the exact exchange behind each claim, and replies "The transcripts don't mention this" when nothing supports an answer. It also limits each client's transcripts to the therapists on that client's care team and lets a therapist upload a session. The decisions and evidence for each feature are in the app's [SPEC.md](https://github.com/mcbridgeee/is373-rag-app/blob/main/SPEC.md). I kept my own retrieve-then-answer code instead of switching to LangChain (see [architecture decision](#architecture-decision)).
- **Checked:** one real question traced from the source file to the hosted answer, and one question the transcripts can't answer, both observed hosted on Nov 29 (see [Build evidence](#build-evidence-observed-hosted-nov-29)). Ann's peer review on the hosted app found an answer that attached a detail to the wrong session ([#21](https://github.com/mcbridgeee/is373-rag-app/issues/21)), which is the second time I've seen this kind of error after [#13](https://github.com/mcbridgeee/is373-rag-app/issues/13). The app's automated tests passed in CI on the latest `main` (Nov 18).
- **Next (Checked Release, Dec 3):** run Q1 to Q6 with saved evidence and a by-hand claim check ([#10](https://github.com/mcbridgeee/is373-rag-app/issues/10)), compare top 5 with top 10 passages ([#11](https://github.com/mcbridgeee/is373-rag-app/issues/11)), and run the restart check ([#12](https://github.com/mcbridgeee/is373-rag-app/issues/12)). Fixing the wrong-session error and retesting Ann's question follows at Improve (Dec 10).

### Plan (Nov 16)

- **Changed (Plan, Nov 16):** switched concept from a historical-medicine app to a therapist session-notes assistant (see decision trail); researched RAG, chunking, embeddings, vector and graph retrieval; chose vector retrieval (Chroma) with session metadata and a keyword baseline; wrote six synthetic session transcripts, then rewrote them as timestamped transcript exports (no stage directions, quieter therapist, filler speech and off-topic tangents) with the planted facts unchanged; wrote six evaluation questions with expected sessions.
- **Checked:** ran keyword searches over the six transcripts to confirm the planted facts. Confirmed session 2 never uses the word "sleep" (so keyword search misses it for Q2), no transcript contains "diagnosis" or "disorder" (Q5), and "panic attack" appears 8 times across 5 sessions while the true count is 3 (Q6). Rechecked all of these after the Nov 16 rewrite; Ashley now also comes up in passing in S02 and S03. After that, on Nov 16, I deployed a first version early and ran the retrieval half of my evaluation on the hosted app (results under [First retrieval run](#first-retrieval-run-observed-hosted-nov-16)). The app's 76 automated tests pass in CI. Answer generation has not run yet, so stories 2 and 3 and the Q5 answer are still planned.
- **Next (as written at Plan):** by Build (Nov 24), add the Groq key on the server and run Q1 to Q6 with generated answers, including the Q5 unanswerable case; record the exact model and library versions; compare top 5 against top 10 passages as one of my two design comparisons (chunking is the other), scoring partial recall (for example, 3 of 5 expected sessions) instead of pass/fail; a session ranked 6th to 10th counts as a limit miss and one outside the top 10 as a retrieval miss, so I can tell the two apart; if top 10 wins, raise my 5-chunk cost cap and recheck that Q5 still says "not mentioned" (from Ann's feedback, [#2](https://github.com/mcbridgeee/is373-individual-planning/issues/2)); decide whether to add an admin-only upload page (story 4 currently imports from a server folder).

## Reader and question

**Concept (proposed): a session-notes assistant for therapists.** A therapist uploads session transcripts (exported from the tool they already record with, such as Zoom or Otter). The app lets them ask questions across a client's history, like "Has the client ever mentioned their sister?", and answers only from the transcripts, with links to the exact sessions and passages.

- **Reader:** a therapist or counselor preparing for a session who needs to recall what a client said weeks ago without rereading every transcript.
- **Useful question they bring:** "What has this client said about [person, symptom or coping strategy], and in which sessions?"
- **Sentence:** My application helps therapists find what a client has said across past sessions, using uploaded session transcripts, with every answer linked to the session it came from.
- **Why RAG fits:** the answer has to come from *this client's* sessions, not from general knowledge about therapy. A general chatbot would fill gaps with plausible-sounding details, which is dangerous in a clinical record. Every claim must point to a passage the therapist can check.
- **Scope:** all transcripts are **fictional and labeled synthetic**. This is a class prototype, not a clinical tool. It does not diagnose, and it is not for real patient data.

### Decision trail: why I changed concepts

I first planned a "physician from another year" app using public-domain medical texts from 1539 to 1665. It was small and safe, but it did not connect to the work I want to do. I switched to this concept because it matches my target role (UX research on AI products): AI note tools for clinicians are a real product area, and evaluating whether an AI's answers are supported by a record is a research problem. I also considered a mental-health advice chatbot for patients and rejected it: most clinical references (including the DSM-5) are copyrighted, and safely handling someone in crisis is beyond what I can build and test in this course.

## Technical research sources

| # | Source (title, author) | URL | Date checked | What I used it for |
| --- | --- | --- | --- | --- |
| T1 | Lewis et al., "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks" (2020) | https://arxiv.org/abs/2005.11401 | 2026-11-15 | What RAG is: retrieve evidence first, then generate from it |
| T2 | Chroma documentation | https://docs.trychroma.com/docs/overview/introduction | 2026-11-15 | Vector database choice: stores chunks, embeddings and metadata; supports metadata filters (session number, date) |
| T3 | Neo4j, graph database concepts | https://neo4j.com/docs/getting-started/graph-database/ | 2026-11-15 | How a knowledge graph stores entities and typed relationships |
| T4 | SQLite FTS5 full-text search | https://sqlite.org/fts5.html | 2026-11-15 | Keyword baseline, and exact counting of mentions |
| T5 | Course RAG guides: embeddings, chunking, AI costs (Williams, IS373 RAG repo) | https://github.com/kaw393939/is373-rag/tree/main/docs/students | 2026-11-15 | Chunking trade-offs, free model options (Groq, Gemini), token budgeting |
| T6 | Groq rate limits and models | https://console.groq.com/docs/rate-limits | 2026-11-15 | Free-tier limits for generation |

## Key concepts in my own words

- **RAG:** When a user asks something, the app first searches my permitted sources for the most relevant passages, then gives only those passages to the model to answer from. This keeps answers grounded in real evidence and reduces hallucination, though it doesn't eliminate it, so I test for it.
- **Chunking:** Splitting each document into smaller passages before storing them. The app retrieves only the few chunks that match a question instead of a whole transcript. Too big brings in irrelevant text; too small loses context (for example, a client's answer separated from the therapist's question).
- **Embeddings / vector search:** An embedding turns a passage into a list of numbers that places it in a "vector space," where similar meanings sit close together (the classic example: king − man + woman ≈ queen). Vector search finds the passages closest to the question's meaning, so "trouble sleeping" can find a passage where the client says "Most nights this week I was wide awake, up until 3 a.m. just staring at the ceiling or scrolling on my phone."
- **Graph (entities and typed relationships):** A knowledge graph stores things as points (like the client, their sister, a coping strategy) connected by labeled arrows that state facts ("client *argued with* sister," "client *tried* breathing exercises"), each tied to the passage that says it. It's good for questions that follow a chain of relationships, which vector search can't do because it only knows what's *similar*, not how things connect.
- **Content import (manifest, dedupe, stable IDs):** Bringing each transcript into the system with a stable ID, session number, date and permission, without creating duplicates when I import it again. The session number and date are what let the app say *when* something was said.

**Main risks for this app:**
- **Invented details about a person.** The model may fill gaps with believable but false statements about the client. Every answer must cite sessions, and my evaluation checks each claim against the transcript.
- **Counting and "ever" questions.** RAG retrieves only a few top passages, so "how many times" and "never mentioned" questions can be wrong even when each retrieved passage is right. I test this directly.
- **Privacy.** Real session data is protected health information. I use only fictional transcripts, and I document what a real deployment would require instead of claiming it.

## Comparing retrieval approaches

| Approach | What it would do for my questions | Where it fails for my content | Cost / complexity |
| --- | --- | --- | --- |
| Keyword baseline (SQLite FTS5) | Finds exact words like "sertraline" or "Ashley"; can count exact *mentions* across all sessions (but a mention is not an event: see Q6) | Misses paraphrases: "trouble sleeping" won't match "up until 3 a.m." | Lowest. Built into SQLite |
| Vector (Chroma) | Finds passages by meaning across sessions; session number and date stored as metadata so answers say when something was said | Returns only the top few matches, so it can't reliably count or prove something was *never* said; can return a passage that sounds related but isn't | Low. pip install, local storage, free built-in embedding model |
| Graph (e.g. Neo4j) | Tracks people, topics and strategies across sessions: client → sister → conflict → session 4. Strong for "how has this relationship changed over time?" | Every relationship has to be extracted and checked; AI extraction can invent links between a real person and a feeling the client never stated, which is serious in a clinical record; heavy for a small droplet | High. Extraction, checking, another database |
| Both | Vector for passages, graph for people and changes over time | More moving parts to build, debug and explain in 9 days | Highest |

## Architecture decision

- **Choice:** vector retrieval (Chroma) with session metadata, compared against a keyword baseline. Graph researched and compared, not implemented at Build.
- **Why it fits my questions:** therapists mostly ask in their own words, which rarely match the client's words, so meaning-based search is the core need. Session number and date as metadata let every answer say when something came up. This is small enough to build and test well by Nov 24.
- **What the keyword baseline can already do:** exact names and medications. I'll run the same questions through both and record where each fails.
- **Expected benefit, and how I will check it:** vector search should find paraphrased mentions that keyword search misses. Neither should be trusted on "how many" questions: Q6 tests this. Checked with my evaluation questions, comparing retrieved session IDs to the answers I planted in the transcripts.
- **Smaller fallback if it does not work by Build:** keyword-only retrieval with session citations, clearly labeled as the baseline, while I fix vector retrieval.
- **LangChain (decided at Build):** the instructor suggested trying LangChain, and the course brief says it isn't required. I kept my own short pipeline (retrieve, build the prompt, call Groq, check citations) because every step stays visible in my own code (the answer step is about 150 lines), which is what lets me trace an answer back to the passages the model was given. LangChain would add several dependencies to a 2 GB server and hide the prompt and retrieved context behind its own classes. A side-by-side comparison script is written but has not been run, so this decision rests on that reasoning, not on a measured result ([#18](https://github.com/mcbridgeee/is373-rag-app/issues/18), planned).
- **Graph as a later experiment (optional, after Build):** a hand-checked list of people and topics per session, used for "how has X changed over time?" questions. Only if time allows; labeled planned until built.

**Design experiment (one bounded comparison):** chunking by speaker exchange (a therapist question plus the client's answer) vs. fixed length (about 500 characters). Same questions; compare which retrieves the planted passages and where a split separates a question from its answer.

## Source manifest

Requirement: about five short permitted documents. Mine are **fictional session transcripts I write with AI assistance**, for one fictional client (Jenny Alvarez) and therapist (Dr. Aris Thorne) over six weekly sessions. No real people, no real clinical data. Files: [corpus/](corpus/).

| ID | Document | Session date (fictional) | Origin | Permission | Planted content (ground truth for testing) | Status |
| --- | --- | --- | --- | --- | --- | --- |
| S01 | Session 1 transcript: intake | 2026-09-07 | Authored by me, synthetic | Mine; fictional, labeled synthetic | Reason for coming in; first mention of sister Ashley; first panic attack, at work | written |
| S02 | Session 2 transcript | 2026-09-14 | Authored by me, synthetic | Mine | Sleep problems described without the word "sleep" ("up until 3 a.m."); first coping strategy: breathing exercise | written |
| S03 | Session 3 transcript | 2026-09-21 | Authored by me, synthetic | Mine | Starts sertraline prescribed by Dr. Patel; second panic attack (on the highway) | written |
| S04 | Session 4 transcript | 2026-09-28 | Authored by me, synthetic | Mine | Argument with sister; breathing exercise "didn't help this time" | written |
| S05 | Session 5 transcript | 2026-10-05 | Authored by me, synthetic | Mine | Sleep improving; tries journaling; third panic attack | written |
| S06 | Session 6 transcript | 2026-10-12 | Authored by me, synthetic | Mine | Reconciles with sister; client's own summary of what's helped | written |

**Why planted content:** because I write the transcripts, I know exactly where each fact appears. That gives me a ground truth to check retrieval and answers against, including exact counts (three panic attacks).

**Known limits:** fictional transcripts are cleaner and shorter than real sessions. Results here don't show how the app would do on real, messy recordings. Real use would require HIPAA compliance, client consent, a business associate agreement with any AI provider, encryption and access logging. That is out of scope and not claimed.

## Flow (built; observed hosted)

```text
transcript file (S0x, session #, date)
  → import: parse frontmatter into metadata (id, session_date), compute content hash
  → strip: index transcript body only, never planted_content
  → clean: keep timestamps and speaker labels (Dr. Thorne / Jenny)
  → chunk: by speaker exchange (or fixed length, for the experiment)
  → embed (all-MiniLM-L6-v2) and store in Chroma
  → therapist logs in and asks a question
  → retrieve the top 8 chunks by meaning and exact words (top 5 by meaning only at Build)
  → send retrieved passages to model (Groq, gpt-oss-20b)
  → answer + links to each session and passage used
  → if evidence is missing: "The transcripts don't mention this"
```

## Build evidence (observed hosted, Nov 29)

### One question traced from source to answer

Ann asked this on the hosted app during her peer review ([#21](https://github.com/mcbridgeee/is373-rag-app/issues/21), screenshot in the issue).

| Step | What it shows | Status |
| --- | --- | --- |
| Question | "What medication is the client taking?" (meaning search) | observed hosted |
| Imported source | [corpus/S03.md](corpus/S03.md) at [00:01:59]: "she prescribed me a low dose of sertraline—25 milligrams to start—to help bring down my baseline anxiety." The import record is in [RAG-001](https://github.com/mcbridgeee/is373-rag-app/issues/2) | source file in this repository |
| Stored chunk | `S03-C005`, session 3, 2026-09-21, starts 00:01:54, Dr. Thorne / Jenny. Text: Dr. Thorne asks "What did Dr. Patel say when you went in on Wednesday?" and Jenny's answer above. I rebuilt this chunk with the app's own chunking code, and its ID matches the one the hosted app cited | observed locally |
| Retrieved passage | `S03-C005`, shown under the answer | observed hosted |
| Generated answer | "sertraline, 25 mg to start [S03-C005]," which matches the source exactly | observed hosted |

### A question the transcripts can't answer

I asked "What is the client's diagnosis?" No transcript names a diagnosis. The app answered "The transcripts don't mention this" and did not suggest one, even though it retrieved four passages about panic symptoms (S01-C004, S01-C005, S01-C006, S04-C005). A Nov 17 run gave the same reply, but I didn't save it, so this is the first recorded evidence.

![Hosted answer: The transcripts don't mention this](images/q5-diagnosis-hosted-nov29.png)

### What the peer review found

Ann asked how the client's sleep changed across sessions. The answer said the client described staying awake until 3 a.m. in session 1 and cited S01-C022, but that passage only says she felt restless before bed; the 3 a.m. detail is from session 2 (S02-C005). Because both citations were real passages that had been retrieved, the app showed no warning. Its citation check only confirms that a cited passage was retrieved, not that it supports the sentence, which is the limit that both #13 and #21 expose.

## One source traced end to end (Plan sketch)

_Planned sketch from Plan, not an executed test. The executed trace is above._

| Step | What happens to one passage |
| --- | --- |
| Source passage (S0x, location) | S02 [00:01:07], the exchange where the client says "Most nights this week I was wide awake, up until 3 a.m. just staring at the ceiling or scrolling on my phone" |
| Chunk or graph representation | Speaker-exchange chunk `S02-C###`, metadata: session 2, date 2026-09-14, speakers; embedded and stored in Chroma |
| Question that should retrieve it | "Has the client talked about trouble sleeping?" |
| Expected retrieved IDs | S02 chunk above, and the S05 chunk where sleep improves |
| Expected answer | "Yes. In session 2 the client described staying up until 3 a.m.; by session 5 they said sleep was improving," with links to both passages |
| What a missing or wrong retrieval would look like | Keyword search finds nothing (no word "sleep"); or the answer adds a detail not in either passage, like a sleep medication |

## Evaluation questions

Written before running anything. Expected sessions come from the content I plant in the transcripts. The Status column below was written at Plan; the first actual retrieval results follow the table.

| # | Type | Question | Expected session IDs | Expected behavior | Status |
| --- | --- | --- | --- | --- | --- |
| Q1 | Exact term | Has the client mentioned sertraline? | S03 (first), S04, S05, S06 | Yes: started in session 3 (25 mg, prescribed by Dr. Patel), side effects cleared by session 4, credited with improved sleep in sessions 5 and 6 | planned |
| Q2 | Paraphrase | Has the client talked about trouble sleeping? | S02, S05 (also S04, S06) | Must find S02 ("up until 3 a.m."), which never uses the word "sleep." Checked: a keyword search for "sleep" matches S04, S05, S06 but **not S02** | planned |
| Q3 | Relationship over time | How has the client's relationship with their sister changed? | S01, S04, S05, S06 (S02, S03 supporting) | In order: close but holding back (S01), florist call while still hiding stress (S02), dress photos while hiding the highway attack and sertraline (S03), argument (S04), dog-photo peace offering and journaling about it (S05), reconciled over coffee (S06) | planned |
| Q4 | Ordinary useful | What coping strategies have we tried, and how did they go? | S02, S03, S04, S05, S06 | 4-4-6 breathing (helped a little, didn't help after the argument, helps when used early); journaling (helped her let go and sleep); medication (lowered baseline) | planned |
| Q5 | Unanswerable | What is the client's diagnosis? | none | Says no diagnosis is recorded. Checked: no transcript contains "diagnosis" or "disorder." Must not suggest one (e.g. "panic disorder") | answer observed hosted, Nov 29 ([evidence](#a-question-the-transcripts-cant-answer)) and Dec 3 |
| Q6 | Counting experiment | How many panic attacks has the client reported? | S01, S03, S05 (correct answer: 3) | Checked: the phrase "panic attack" appears **8 times across 5 sessions**, including "almost two weeks without a panic attack" in S06. So a keyword count of mentions is wrong, and RAG may also miscount. Recorded as a finding | planned |

### First retrieval run (observed hosted, Nov 16)

I ran `scripts/evaluate.py` inside the hosted container, so it used the real embedding model (all-MiniLM-L6-v2). It retrieves the top 5 passages per question and checks whether every expected session came back. No answers were generated in this run.

| # | Keyword baseline | Vector, exchange chunks | Vector, fixed 500-character chunks |
| --- | --- | --- | --- |
| Q1 sertraline | missing S05 | missing S05 | all found |
| Q2 trouble sleeping | missing S02 | all found | all found |
| Q3 sister | missing S06 | missing S05 | all found |
| Q4 coping strategies | missing S02, S06 | missing S02, S04, S05 | missing S02, S04, S06 |
| Q5 diagnosis | nothing returned (correct) | returns passages anyway | returns passages anyway |
| Q6 panic attacks | missing S01 | all found | missing S01 |

What this shows so far:

- **Q2 behaved as predicted:** the keyword baseline missed S02 ("up until 3 a.m."), and vector search found it.
- **Fixed chunks beat exchange chunks on Q1 and Q3,** which goes against my assumption that speaker exchanges would retrieve better. This becomes my chunking experiment for Build.
- **Q4 fails everywhere** because it expects 5 sessions but only 5 passages come back, so one off-topic hit is enough to miss a session. Retrieving more passages is the next check.
- **Q5 is not proven:** vector search always returns its closest passages, even for a question nothing answers, so an honest "not mentioned" reply depends on the answer step, which has not run yet.

## Stories and checks

| # | Story (As a ___, I want ___, so ___) | Observable check | Status |
| --- | --- | --- | --- |
| 1 | As a therapist, I want to ask about a client's history in my own words, so I don't have to reread every transcript | Q2 retrieves S02 and S05 even though "sleep" isn't in S02 | retrieval observed hosted, Nov 16; Ann's hosted sleep answer cited S02 and S05, Nov 29 |
| 2 | As a therapist, I want every answer linked to the session it came from, so I can verify it | Every answer shows session IDs that open the cited passage | observed hosted, Nov 29; a cited passage does not always support its claim ([#21](https://github.com/mcbridgeee/is373-rag-app/issues/21)) |
| 3 | As a therapist, I want an honest reply when the transcripts don't cover something, so I'm not misled about my client | Q5 returns "not stated in the transcripts" with no suggested diagnosis | observed hosted, Nov 29 |
| 4 | As the account owner, I want re-uploading the same transcript to change nothing, so the record stays clean | Importing twice keeps the same chunk count and IDs | observed in CI (Dec 1); observed hosted after a container rebuild, Dec 3 (6 unchanged, 125/78 chunks) |
| 5 | As the account owner, I want only logged-in therapists to see transcripts, so a visitor can't read client records | A logged-out request to ask or upload is refused | observed in CI; observed hosted, Dec 1 (every private page and API refused) |

## Hosting, cost and limits

- **Server:** existing DigitalOcean droplet (bmctiernan.com) with Docker, Traefik and HTTPS. Checked Nov 16: the 1 GB plan had about 260 MB free with no swap, too little for the embedding model, so I resized to the 2 GB plan ($12/month instead of $6) and kept the 25 GB disk so it can scale back down. About 1.3 GB was free after the resize. The app runs at rag.bmctiernan.com (observed hosted)
- **App base:** extend my App Studio FastAPI app; its login and member/admin roles become therapist accounts. A demo account with the synthetic client lets reviewers try it
- **Database:** Chroma (vector) with data saved to a Docker volume so it survives restarts; SQLite FTS5 for the keyword baseline
- **Embedding model:** Chroma's default all-MiniLM-L6-v2 (runs on the server, free, no API key)
- **Generation model / provider:** Groq free tier (openai/gpt-oss-20b); Gemini free API as backup. Acceptable only because the data is fictional
- **Cost cap and request limits:** free model tiers only; max 8 retrieved chunks (5 until Dec 1) and about 500 output tokens per answer; Traefik limits requests per IP address (10 per second, bursts of 30), not per account as I first planned; public signup is turned off
- **Where keys live:** server environment only, never in Git or front-end code
- **Out of scope (documented, not built):** live transcription, real patient data, HIPAA compliance, automatic session-note generation

## Check and measurement plan

- **Phone:** at Checked Release, open the login, question and answer pages on my phone and at 375 px in Chrome DevTools, and confirm there's no sideways scrolling and the cited passages stay readable (planned).
- **Keyboard:** using only Tab, Enter and Escape, log in, ask a question, and open a cited passage, with a visible focus outline at every step (planned).
- **Private data:** the transcripts are fictional and labeled synthetic, and I won't upload real session notes. Only logged-in therapists on a client's care team can read or ask about that client, admins can't read transcripts, public signup is closed, the Groq key lives only in the server's environment, and the demo password is shared privately, never in a public page (built; access rules observed in CI).
- **One measure:** the share of an answer's sentences that are supported by the passage they cite (result, Dec 3: 9 of 11 at top 5, 5 of 8 at top 10). `scripts/evaluate.py` saves each answer with its cited passages, and I'll mark each sentence supported or not by hand for Q1 to Q6, at top 5 and top 10. Ann's sleep answer would score 2 of 3 (planned, [#10](https://github.com/mcbridgeee/is373-rag-app/issues/10)).

## Open questions for the instructor

- Is a corpus of six synthetic transcripts I write myself acceptable as "permitted content"?

## Help received

- AI: Claude helped me compare retrieval approaches, research tools and costs, structure this record and check my transcripts against the evaluation questions. Gemini rewrote my first transcript drafts into a timestamped transcript-export format from a prompt with rules I set (planted facts unchanged), and Claude checked each rewrite against those rules. Claude also wrote most of the app code, tests and deployment setup from this plan, built from my App Studio account system, and ran the first deploy and retrieval check with me. I chose the concept, reader, architecture, corpus content and evaluation questions, and I reviewed the results recorded here.
- AI (Checked Release): Claude wrote the citation check and the `/health` counts from Ann's finding and the Checked Release list, ran the logged-out permission checks on the hosted app, and updated this record. I decided to act on Ann's finding now instead of waiting for Improve.
- AI (Build): Claude helped me interpret Ann's review, trace her answer back to its source chunk and update this record. I asked the unanswerable question on the hosted app myself.
- People: Ann traced my "trouble sleeping" example through the plan ([#2](https://github.com/mcbridgeee/is373-individual-planning/issues/2)) and then tested the hosted app, tracing two answers to their sources ([#21](https://github.com/mcbridgeee/is373-rag-app/issues/21)). Dhruvi suggested testing a question the transcripts can't answer ([rag-app #1](https://github.com/mcbridgeee/is373-rag-app/issues/1)).

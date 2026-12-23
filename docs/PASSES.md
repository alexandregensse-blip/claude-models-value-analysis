# Research log

Notes from each source pass and method change: what was searched, what was admitted or corrected,
and what moved. The measured rows themselves are in `raw-data.csv`; the method is summarised in the README
(*How the numbers are built*) and detailed in `METHODOLOGY.md`. Section headings are kept as written at the time, so figures inside an older
section describe the state after that pass, not today's.

## Intégration 19 : salve s13 (22 déc. 2026)

**Method.** No fit, no smoke, no agent at the integration. The salvo s13 (search agents and conversions of 21-22 Dec,
instructions S13/CONV.md, proofs in /work/.salvo14/mig/s13/ev/) looked for the December models (Opus 5.6, Sonnet 5.6,
GPT-6.2 Astra and Sol, GPT-6.3 Astra, Gemini 4 Neon, Gemini Helium, DeepSeek V4.1 Flash 1214, GLM-5.4, Qwen4-35B-A3B,
Kimi K3.1 Pro), read the boards again (Vals, Artificial Analysis, LMArena, Epoch, the agentic boards) and read the arXiv
papers of 17 Nov to 22 Dec in full. Three parts, each point in its own commit: A, the registry; B1, the 25 conversion
lots; B2, the 18 lots of full arXiv readings, the doubts, the pixel readings, the price citations, one build. Every
quote checked once, at the writing (`validate.py --check-files` on the new and changed files: 0 error).

**Registry (part A).** 17 model keys, 11 of them in the fit's catalogue (opus-5.6, sonnet-5.6, gpt-6.2-astra, gpt-6.2-sol,
gpt-6.3-astra, gemini-4-neon, gemini-helium, deepseek-v4.1-flash-1214, glm-5.4, qwen4-35b-a3b, kimi-k3.1-pro; the
restricted gpt-6.2-cyber, gpt-ada, gemini-titanium, the not-yet-served kimi-k3.2-flash and the -pro keys stay in the
registry only); 39 spellings read in the lots' measures; 51 price records of the new models and the December changes
(gemini-3.6-flash's introductory price ends on 31 Dec, its list price from 1 Jan 2027; 74 records whose page no longer
lists the model get a reading `listed: false`, price kept); OpenRouter routes of the 14 new keys; 1,166 setups, 1,163
families, 174 publishers, one id per benchmark (RENOMMAGE.json: 72 renames).

**The 25 lots (part B1).** 591 sources, 32,304 measures (32,643 converted − 340 duplicates merged by URL + 1 row the kept
copy lacked: CursorBench 4.1, FrontierSWE, the AA board, LMArena Text and WebDev, SWE-rebench, Vals Index 2.3,
AutomationBench 1.5.3). Corrections the sources report: LHTB 2.0 (the README's December re-scoring: the paper's values
before the correction out:contradictory), IdentityBench v6 Deep (a draft: out). The seven doubt flags of the salvo
written in the field the build reads.

**The full arXiv readings (part B2).** 18 lots, 630 sources, 27,604 measures, 4,915 setups (one per metric of a paper),
575 publishers. The 55 papers whose summary S-arxiv-1 held get their full reading as a later snapshot; the 53
summary-only rows the full reading holds leave the findings (one measure per value), the 36 others stay as doubts.
The three papers read twice (k13-L3a and its complement k13-L3b) are one source. ShellBench's levels (Table 4's
header) and 2611.26216's efforts (footnote 23) are written; Sage-Med's 6,912 rows formatted by script carry « copie par
script, couple non relu ».

**The maintainer's decisions of 22 Dec.** Q1: every doubt the conversions left as a note is written on the field it
concerns (model, effort, value, cost; route, run date and setup are left to the build's rules), by a written rule over
the words of each note: in process, the rows of the 43 lots waiting on a fit model fell from 14,535 to 12,121 (quality)
and from 7,279 to 5,947 (cost). Q2: LHTB's corrected rows lose the lot's `partial` (they still stop on their unwritten
effort). Q3: the pixel readings of the Opus 5.6 / Sonnet 5.6 card (310 points of 10 figures: 248 new measures, 62
costs on written measures) and of the Neon and Helium blogs (25 points, read by eye before) enter as `read`
chart-pixel. Prices: the 401 OpenRouter and Alibaba prices of the fit's models cited line by line on 22 Dec (19 new
records where the price changed, Gemini 4 Carbon and Argon 4 / 20 on OpenRouter as at the maker since 1 Dec).

**Result** (S13/integ19/AVANT-APRES.txt, against f247572; one build, then the sealed build, identical): data.csv 87,560 → 148,571 rows,
fit-quality 25,342 → 35,841, fit-cost 10,784 → 15,587; rows kept by lqm 23,538 → 32,972 (quality) and 10,376 → 14,660 (cost); couples
with a kept row 364 → 414 and 298 → 346, none lost; Claude 61 → 71 and 59 → 69 (Opus 5.6 and Sonnet 5.6 at low, medium, high, xhigh
and max). The new models, rows kept quality / cost: Opus 5.6 307 / 243, Sonnet 5.6 285 / 221, GPT-6.2 Astra 437 / 185, GPT-6.2 Sol
442 / 196, GPT-6.3 Astra 448 / 233, Gemini 4 Neon 364 / 199, Gemini Helium 284 / 141, DeepSeek V4.1 Flash 1214 175 / 126, GLM-5.4
126 / 7, Qwen4-35B-A3B 61 / 3, Kimi K3.1 Pro 232 / 137 (the Opus 5.6 / Sonnet 5.6 card, Vals' HLab, Artificial Analysis's model
pages, ARC Prize, OpenAI's and Google's posts). The full arXiv readings add no quality row yet (their 4,915 setups wait for a headline
decision) and 162 cost rows. The precheck blocks on 57 pairs of cost groups with identical costs (mostly the Vals category setups that
repeat their run's cost), to be arbitrated before a fit.

**Part C (23 Dec 2026, the maintainer's « 2 ok », « 3 ok »).** C1 arbitrated the 57 pairs of check 6 (decisions D69–D81: the
cost counted once, on the run's main metric; 1,022 cost rows out, the scores kept), gave Opus 5.6 and Sonnet 5.6 their place and
colours on the page, and lifted Neon's effort doubt where the shared note excepts its rows. C2 wrote the headlines of the 4,915
setups of the full arXiv readings (six headline agents, evidence checked: every quote found in its file, 261 rewritten to their
literal form, every sha256 that of its file): only-metric 1,073, run-share 1,326, judgment 357, designated 77, ranked-by 20,
pending 2,062. One composite rule for the six groups, integration 11 decision b: a table's average enters with its components,
one run set, each 1/k (62 averages entered, 15 kept pending: conditions, judges, several systems, doubts). A sample of 30 (5 per
group) read against the papers: one error (INTELLECT-4 reports « the higher of the score published ... and the score obtained in
our own evaluation »: its Table 6 pending). B2's doubts were read again note by note on the rows that now enter: a doubt stays only
on the rows and in the field its note names (2,217 rows changed). The two cost coincidences left (CursorBench 4.0 / 4.1,
AutomationBench 1.5.3 / 1.0.6, other task sets) are declared in precheck. Freshness: the 323 lines read on 23 Dec (878 records
prolonged with their citation, 31 read as no longer listed; codex-cli's « ultra » not attached to max).

**Result** (S13/integ19/AVANT-APRES-C.txt; one build, then the sealed build, identical): rows kept by lqm, quality 32,972 → 34,939
(1,962 of them from the full arXiv readings), cost 14,660 → 13,677 (C1's decisions); couples 414 → 415 (Qwen4 Max low, from the
arXiv readings) and 346, none lost; Claude 71 and 69. Against f247572: quality 23,538 → 34,939, cost 10,376 → 13,677, couples
364 → 415 and 298 → 346. The precheck without smoke no longer blocks (exit 0).

## The fit of 12 Nov 2026, and the page's header counts

**Fit.** Data of 8e5e27c (the findings chain), `lqm_ext4.stan`, nutpie on both axes, converged: cost R̂ 1.0083, ESS
526 / 1,806 at 13,500 draws per chain (13 extensions; the slowest parameter was Anthropic's couple × task-type spread on
cost, close to zero); quality R̂ 1.0066, ESS 1,048 / 2,128 at 2,700 draws per chain; no divergence. Cost 9,746 rows in
1,170 groups, quality 22,153 rows in 2,316 groups. Published as v2026.11.12; Fable 5.2 shown afterwards (12 Nov, main
49db04e), Fable 5 moved to the older models.

**Header counts.** The page's header counts the sources, benchmarks and measurements of the groups that have a shown
Claude couple in the fit. From v2026.10.21 to v2026.11.12 it went from 574 sources · 1,927 benchmarks · 8,509
measurements to 332 · 1,545 · 7,100 (334 · 1,556 · 7,353 once Fable 5.2 is shown). Of the 575 source ids of
v2026.10.21, 288 remain; of the 287 others, 47 no longer exist as sources (the makers' charts, system cards, docs,
cookbooks and launch posts are now one source per maker: `anthropic`, `openai`, `google`, `xai`, `deepseek`,
`moonshot`), 226 have all their Claude rows out of the fit (mostly effort not established: 1,024 Claude rows), 12 have
no Claude row, 2 keep Claude rows under another group. 46 sources entered. The drop comes from the count by publisher and
from the rule that a row whose effort is not established stays out of the fit.

## Salvo s5, integration 2: the maintainer's decisions of 5 Nov 2026, names, remaining conversions

**Method.** No fit, no web, no agent. Scripts S/s5/integ2/py/ of the session's scratchpad (decisions.py, names.py,
fixes.py, convert2.py; compare2.py for the before / after). Every new quote checked once, at the writing
(`validate.py --check-files` on the changed files: 0 error); `validate.py`: 0 error.

**Decisions (the maintainer, 5 Nov 2026; headline decisions D2–D31 in data/decisions.json).**
1. LiveBench per task: one run does not count 23 times. Only the global average may enter, and only once the site's
   categories (which define it) are in the findings with their quote. The saved copies of table_2026_01_08.csv hold the
   tasks only: the 23 task setups stay pending (out:not-headline), with the reason in their note. No row moved.
2. OckBench: headline accuracy ('Accuracy is still reported separately', README), not the OckScore (D2, D3): 22 rows
   enter (Opus 4.7/4.8/5, GPT-5.4/5.5, Gemini 3.1 Pro, GLM-5.2, DeepSeek V4 Pro preview).
3. Context Arena: headline AUC @128k, the same range for every model (D4–D7; overall_score, AUC @1M and the average are
   not the headline): 3 rows enter (qwen3.8-max low / medium / xhigh).
4. Names: 130 spellings of the salvo's sources added to models.json as display names (ARC Prize's « … - Provider
   Adapter » labels, Dubesor's « … Thinking » and local-build labels, HolmesGPT, ChessBench, arXiv 2610.31274,
   theaggregate…), each with the source's quote as evidence and the interval of the registered name it extends;
   `selects` null (a level comes from the measure's own effort facts, never from the spelling). 169 measures cite them:
   59 quality and 41 cost rows enter (ARC 38, Dubesor 13 quality / 3 cost, arXiv 2610.31274 8). Left unattached, with
   the reason (S/s5/integ2/names-left.json): Epoch's 'Model version' spellings (155; Hugging Face names without their
   organization, typed as API ids: no namespace for them), LiveBench's and ReactBench's own ids, Context Arena's
   OpenRouter-like slugs (no saved OpenRouter listing proves them), the aliases that moved (gemini-pro,
   gemini-1.5-flash, grok-2…), and the names of models the registry does not hold. Android Bench's first row had read
   the column tooltip into the model name: corrected to 'Claude Sonnet 5.5'.
5. Aggregators that copy: lmcouncil's 18 cards get headline decisions (D8–D25). The 12 whose linked board is held join
   that board's family (Epoch's GPQA Diamond, OTIS, MATH L5, FrontierMath 1–3 and 4, SWE-bench Verified, GeoBench;
   WeirdML; SimpleBench; GSO 12 Jul; METR v1.1, the card's Minutes read as p50-horizon-min; LMArena WebDev); 6 keep
   their own family (origin not held: Scale's HLE, OpenAI's GDPval, Fiction.liveBench, BALROG, VPCT, Terminal-Bench).
   Effect: the 4 rows that had passed every earlier step are now out:single-couple; the others stop on the effort.
   aiagentstore's « Overall » (not LiveBench's figure) and DataLearner (no origin named) stay pending.
6. RVG-Bench: headline mIoU (D26–D29). Epoch's two SpireClimb tables without a metadata row: 'Best score' (D30, D31). No
   row moved (models or efforts not established).

**Remaining conversions (saved copies only).** Artificial Analysis kimi-k2-thinking, Wayback 8 Nov 2025 (index v3.0,
66.98, run cost; the cost method sentence of later captures is absent). PlanBench-V's 8 sub-scores and FinishStrong's
12 per-set columns (all rows; headline pending: sub-scores of runs whose overall is held). benchmarklist: the three
vals.ai Cost vs score tables (High, with cost) on their held setups, and the 51 'Benchmark map' values on setups of
their own (pending: origin not mapped). arXiv 2611.02278 (Tables 1–3) and 2608.30327 (Table 2 reference columns,
Table 6 rot0), copies moved to /work/.salvo14/mig/s5/ev/integ2/. Not converted: arXiv 2608.15693 (no copy); the 10
Artificial Analysis pages without their record (each saved copy is the site's empty shell: no model data); METR's
GPT-5.1-Codex-Max horizon (written '2h42m': a duration conversion the digit check does not admit, and no suite version
written); DataLLM Lab F131 / F222 unchanged (decided earlier).

**Result** (S/s5/integ2/AVANT-APRES.txt, against 8f07c01; two paths agree): fit-quality rows 17,867 → 17,957,
fit-cost 9,425 → 9,467; rows kept by lqm 16,806 → 16,896 (quality), 9,044 → 9,086 (cost); couples with a kept row
339 → 340 (gpt-5.6-luna-pro max) and 276 → 277 (deepseek-v3.2 think). Claude: Opus 4.7 xhigh, Opus 4.8 and Opus 5 low to max
+1 quality each (OckBench); Sonnet 5.5 high / low / medium / xhigh +1 / +1 (ARC « Provider Adapter »);
Haiku 5.5 max +1 / +1 (ARC).

## Salvo s5 « manques » (4–5 Nov 2026): 15 lots found, converted, checked, integrated

**Method.** No fit, no web, no agent at the integration. The search (4 Nov, Sonnet agents, one per lot: m1–m6 the
couples short of sources, n1–n9 the couples with fewer than 5 rows on an axis; instructions S/s5/CONSIGNE.md of the
session's scratchpad) saved every page it read in /work/.salvo14/mig/s5/ev/<lot>/ with its sha256; Haiku agents
converted the finds (S/s5/CONV.md); each finder then checked its lot's conversion (S/s5/conv/<lot>/VERIF.md). The
integration (scripts S/s5/integ/py/, rerun from the merged conversions by run_all.sh) applied the checks, completed
every source with all its rows and models, converted the new versions of known boards, and wrote the registry. Every
quote was checked once, at the writing (`validate.py --check-files` on the new files: 0 error).

**Written.** 93 sources (88 converted by the lots, rebuilt or corrected; 5 new: the 4 Nov snapshots of Epoch's hub,
ARC Prize, Artificial Analysis's model pages, Context Arena, the 28 Oct run of HolmesGPT), 87 measures files (about
10,300 measures; the cells of the Epoch and ARC tables written as facts by data/convert/cells.py). Registry: 36
publishers, 233 setups (metric from the value facts; headline `only-metric` with the value's quote, `designated` from
Epoch's benchmark_metadata.csv, or a pending decision — see below). No price written: every entry of
S/s5/conv/n1/prices-proposes.json is already in prices.json with the same classes and dates (its « preuve » items),
and its « prolongations » end on 4 Nov, after `as_of` (29 Oct), which is not raised.

**Completions** (recenser, pas filtrer). ReactBench: 684 rows (v1.0–v1.2, overall and the write / fix suites, the
`hasEstimatedUsage` costs as source estimates). Android Bench: both tables (2.0 with level and agent, 1.0). Dubesor's
benchtable: its 347 models (TOTAL, $/bench of the 20/80 block, `Thinking` as thinking on, local quantized builds as
`quantized-build`). arXiv 2604.26954: Tables 4–7 (5 models, κ, tokens, cost, March 2026 prices). OckBench: the 56 rows
of the top-200 CSV (one source; the lots' four copies are the same file). LiveBench table_2026_01_08: both Wayback
captures (79 and 111 models × 23 tasks; the model ids read as the maker's id they start with plus their written
suffix). Moritz (gpt-5.2, gpt-5.2-pre-feb, kimi-k2.5), PRISMA (27 rows, route from the Provider column, levels from the
Notes), HolmesGPT (11 models; and the 28 Oct run), LoopArena (3 settings), FELAB (7 models, cost-only), hsiaoa (9
rows × 4 conditions), Qwen3.7-Plus blog rows, lmcouncil (18 cards × the 5 rows shown), Nipun Batra (flash/high,
spiral_order, puzzle tokens), the forum posts, Qubrid (Z.ai's table), arXiv 2609.29933 Table 10, RVG IoU@0.3, RCA
(cost into its row's spend, one setup per tools configuration, tokens where the row has 8 columns), pinyin (run cost,
calls, empty answers, local run start and end), DeepSeek's arXiv report (TB 2.1 at b 25 / 100).

**New versions.** `src-epoch.ai-benchmark-data-2026-11-04` (snapshot_of 10-21): every row of the 22 internal tables,
the ECI and the 6 external tables the earlier snapshots convert (2,454 measures; 57 external tables not converted, as
before). `src-arcprize-leaderboard-2026-11-04` (v1, v2 generatedAt 28 Oct, v3 2 Nov; every row; the board's prose facts
carried from 18 Oct). `src-artificialanalysis-model-pages-2026-11-04` (41 of the 51 pages saved by m1, n1, n2, n4, n8;
the page's own record: Intelligence Index v5.0.1 with cost and output tokens per task where present, each evaluation
field with its cost per task; 10 pages hold no record of their slug — redirects — listed in the report). A same board's
rows count once by the rule already in place: one publisher and setup, the later snapshot supersedes within its
campaign.

**Copies.** aiagentstore (Hex DataBench, OckBench), benchmarklist (ObviousBench, ARC Prize, AutomationBench),
Qubrid (Artificial Analysis, Z.ai's card), lmcouncil (each board it shows), and DeepSeek's arXiv posting of its V4.1
report: a `restated-from` fact naming the board and its id here, the measures on the original's setup where one
exists (lqm counts identical values once), DeepSeek's paper under publisher deepseek and the report's setups. Where the
copy's figure is not the original's — aiagentstore's « Overall » (Sonnet 4.6 70.4 / 75.5 / 75.3 against LiveBench's
task mean 70.19 / 75.68 / 75.59) — it has its own setup, headline pending. DataLearner names no origin: own setups,
pending.

**Context Arena.** Withdrawn on 27 Oct (2a459ae: « contextarena withdrawn (its legacy metric is our own mean; the
board's AUC needs setups) — its rows stay legacy »). The new copies hold the board's own numbers (the 8-needle
leaderboard's `overall_score`, 184 rows; the five Qwen summaries' AUC @128k, AUC @1M, average): taken back with those
only, no bin re-averaged, as `src-contextarena-ai-needles8-2026-11-04`; headlines pending (the copies do not show the
column the board ranks by).

**Checks not applied.** DataLLM Lab F131 / F222 (tokens-in 588 for Gemini 3.5 Flash and 2.5 Pro): not changed. They are
cells of the evidence JSON (benchmark-evidence-2026-10-03.json), read mechanically on 4 Nov, not of the article the
check read; the JSON gives each model its own tokIn, consistent per tokenizer (every Google model 588, every OpenAI
604). The other checks of the 15 VERIF.md were applied (lists in the integration report).

**Headlines pending (out:not-headline until the maintainer decides).** LiveBench's 23 task setups (one run weighed 23
times, or a global average not in the file), ReactBench's write / fix suites, OckBench (ranks by OckScore = accuracy −
10·log(tokens/10000 + 1); accuracy reported apart), Context Arena, aiagentstore « Overall », DataLearner, lmcouncil
(copies), hsiaoa (a stance, not a score), RVG (mIoU and IoU@0.3), Epoch's two SpireClimb tables without a metadata row,
the forum figures.

**Result** (S/s5/integ/AVANT-APRES.txt, sealed build, against c5f4f42): fit-quality rows 17,748 → 17,867, fit-cost
9,411 → 9,425; rows kept by lqm 16,699 → 16,806 (quality), 9,030 → 9,044 (cost); couples in the fit tables 339 → 339
(quality), 276 → 277 (cost); couples with a row kept 338 → 339 (deepseek-v4.1-flash-1017 nothink) and 274 → 276
(kimi-k2.5 nothink and think). Claude: sonnet-5.5 +3 quality / +3 cost on each level (ARC 4 Nov), opus-4.7 low +1,
haiku-5.5 max −1 (an ARC-AGI-3 value replaced by the new snapshot's). Most new rows stay out: model names the registry
does not know (ReactBench, Dubesor, LiveBench ids, Epoch's new models), levels not written, pending headlines. Tests
190 passed; the build attempts no access outside the repository (sealed.py).

## The reseller's cache and one call per question (4 Nov 2026)

**Method.** No fit, no agent; web only for the board's repository (gh) and nonelinear.com. The maintainer's three
decisions of 4 Nov 2026 on rule `cost-class-cannot-apply`: (1) the doubt « the reseller's own cache » is lifted when
the platform bills the maker's cache — nonelinear.com's cache class the same multiple of the maker's list as its input
and output (× 7), checked for each model at the run's date; (2) the rule applies only to a source that states, in its
own words (protocol, evaluation code, README), that each question is one call with no conversation read back — not a
multi-turn agent, whose input grows and is cached; the input per call the split gives (about 300 tokens, one exam
question) is an indication, not a proof; (3) the long-context tier left out below its threshold: accepted. A method
change: before main, the maintainer's yes.

**Search for (2).** jeinlee1991/chinese-llm-benchmark at main and at d44b57e: README, CHANGELOG, 每周最新模型.md,
LMArena+AA.md, the 高考 data README, the nine tables' leaderboard pages (a chart and the table only), the tree (no
evaluation code, eval/评测数据.xlsx), GitHub code search; nonelinear.com's badcase page (one prompt and the models'
responses per item: an indication). No text says one call per question. The README says the reverse for the total and
通用能力: they average « agent与工具调用 » (« 计算TAU和BFCL-V3的平均分 », BFCL-V3 « 首创多轮、多步函数调用场景 ») and coding
(Terminal-Bench, « 用于评估智能体… »). No fact written; the rule does not apply to this source.

**Result** (S/clb3/AVANT-APRES.txt): fit-cost 9,420 → 9,411: the 9 gpt-5.4 `high` costs entered at ec6dae3 by
the tier left out leave (0 entered); cost couples 276, Claude cost couples 55, unchanged; fit-quality unchanged. The 27
costs of the reseller doubt stay out, now for (2). (1) is coded and tested; read with (2) switched off, it would let
in gpt-6-luna 6, gpt-6-sol 6 and gpt-6.1-sol 7 (their cache-read 7 × OpenAI's like input and output) and refuse
sonnet-5.5 8 (the platform's cache price before the maker's change of 7 Oct is not captured).

## The « × 7 » checked in time, and the classes that cannot apply (4 Nov 2026, later)

**Method.** No fit, no agent; web only for the board's repository (gh) and the makers' prompt-caching pages
(Anthropic, OpenAI, xAI) and nonelinear.com. The maintainer's two points on the total-tokens split (4 Nov 2026): « il
faut vérifier » the « × 7 » that A carries back to each release; « fais au mieux » for a split when a cache class
makes it ambiguous. The second is a method change: before main, the maintainer's yes.

**The « × 7 » in time.** The commerce tables (`leaderboard/commerce1-4.md`, « 输出价格 ») at every commit of each file,
20 Jan – 27 Oct 2026 (114 versions): 259 output prices written as `platform-price` facts dated by their commit, for the
17 models. The five models the split priced: 89 commit prices, every one 7 × the maker's USD output price in force at
its date (opus-5 175.0 from 28 Jul, gpt-5.4-mini 31.5 and -nano 8.75 from 18 Mar, grok-4.6 and 4.7 42.0 from 17 Aug /
26 Sep): their 45 costs stay. The build reads such a capture as partial: a check on the span A or I it falls in,
never a price alone (data/BUILD.md).

**The classes that cannot apply** (rule `cost-class-cannot-apply`). A long-context tier cannot apply below its
threshold; the cache cannot apply below the maker's documented minimum cacheable length — Anthropic 512 tokens for
Opus 5 / Sonnet 5.5 (« Shorter prompts cannot be cached, even if marked with `cache_control` »), OpenAI 1,024 for
GPT-5.6 and later (« varies by request settings » before: not established), xAI automatic with no minimum (not
excluded); prices.json `cache_minimums`. The input per call comes from the split itself, at the top of the rounding.
nonelinear resells the maker's API and nothing it writes excludes a cache of its own, so a split that needs the cache
left out stays out, counted apart.

**Result** (S/clb2/AVANT-APRES.txt): +9 costs (gpt-5.4 `high`, its tier left out at ≤ 240 input tokens per call), 0
lost; cost couples 276, Claude cost couples 55, unchanged. 27 costs kept apart as the reseller doubt (gpt-6-luna,
gpt-6-sol, gpt-6.1-sol, sonnet-5.5: each would be the source's figure × 1/7). Fit-quality unchanged.

## The total-tokens split: chinese-llm-benchmark's costs at the maker's current price (4 Nov 2026, last)

**Method.** No fit, no agent; web only for the board's GitHub repository (gh) and nonelinear.com / Wayback. The
maintainer's idea (4 Nov 2026): chinese-llm-benchmark gives each model's cost per 1,000 questions (« 花费/千次（元） »)
and its total tokens per question (« 平均消耗token »), at the prices of its own platform nonelinear.com (decision F:
out as such). With the platform's input and output prices at the run's date, cost = t_in × p_in + t_out × p_out and
t_in + t_out = T give the split, and the cost at the maker's current price follows, on the maker's list (rule
`cost-total-tokens-split`, data/BUILD.md). A method change: before main, the maintainer's yes.

**Search.** The repository (commits API, README, CHANGELOG, 每周最新模型.md, the commerce tables, docs/, eval/) has no input
price: the commerce tables give « 输出价格 » only and the README links the catalogue
(« 查看所有模型及价格 »). Wayback holds two captures of the catalogue's JSON (`/models`): 3 Jun 2025 and 15 Jul 2026
(CDX over the domain: 980 URLs, no other price data); our fetch of 4 Nov 2026 is the second dated list. 95 prices
written for the 17 fit models whose costs reach the cost step (inputs, outputs, cache reads, long-context tiers,
cache-write multiples, two discounts), each with its exact quote, its capture and its date.

**Result** (S/clb/AVANT-APRES.txt): +45 costs in the fit (opus-5, gpt-5.4-mini, gpt-5.4-nano, grok-4.6, grok-4.7, `high`,
9 tables each; all kept by lqm.load), 0 lost; cost couples 276 unchanged, Claude cost couples 55, opus-5 high 148 → 157
rows. The platform charges 7 × the maker's USD list on every class (and the maker's CNY list for Moonshot), so each
accepted cost is the source's figure × 1/7, exact whatever the run's mix of cache and tiers; the split's role is the
check that the tokens and the cost agree (inside [0, T]). The derived input per question repeats across models of one
tokenizer (law: gpt-5.4 164, -mini 163, -nano 165 tokens), a check the prices and tokens pass. 90 refused, each for a
named reason (a discount shown, a price date past the last capture, captures that differ, a maker's change before
the first capture, cache-write classes not shared, splits outside [0, T], Alibaba's list not established).

## Prices written by the sources, API openings, prices in another currency (4 Nov 2026, later still)

**Method.** No web, no agent, no fit. The maintainer's decisions 1–10 of 4 Nov 2026 applied from the saved files
(prix3 q1–q4 of the session's scratchpad; every proof checked at the writing: file, sha256, exact quote), and the
price-ratio method (a method change: the before / after below, for the maintainer's yes before main).

**Written.** Findings: 236 bullshitbench `run-end` facts (latest `finished_at_utc` per row), a proofbench capture of
20 Aug 2026 with its zip's sha256 on 34 measures, livebench G2's URL, 5 arXiv URLs. Registry: step-3.7-flash USD and
CNY, kimi-k2-instruct USD (q2), 4 Alibaba entries back to their unlabelled 2025 captures, A from the release for
o3-pro, gpt-5.1-codex, gpt-5.1-codex-mini, step-3.7-flash ×2, kimi-k2-instruct and three Qwen 2507 models; GLM-5.3's
`api_opens` (15 Aug USD, 17 Aug CNY) with its first prices from those days; `maker_currencies` for Anthropic, Google,
OpenAI, xAI (USD only). Not written: deepseek-v4.1-flash's hour on 10 Sep (the announcement dates the price, not the
model), qwen3.8-27b's API opening (China site only), three A cases left open (qwen3-max-0123, kimi-k2.7-code CNY,
reka-edge).

**Effect** (against 0796bfd). Quality rows 17,742 → 17,748 (+6 bullshitbench rows newly dated), couples 339. Cost rows
9,114 → 9,366 (+252, none lost): costs with no currency re-priced on the maker's single USD list 145 (Haiku 5.5 system
card, Epoch's archive, GPT-6 Astra launch …), the source's written price equal to a registered one 102 (vals.ai: GPT-5.6
Luna / Terra, DeepSeek V4 Pro 0813, Gemini 3.6 Flash — the 47 costs lost on 4 Nov back), GLM-5.3 through Z.ai's API after
its opening 5, gpt-5.1-codex / -mini from their release 2. Cost couples 274 → 276; Claude cost couples 55. The 138 costs
in a currency their maker does not publish (121 with quality in: chinese-llm-benchmark, llm2014, SuperCLUE, Tencent's in
USD) stay out: no source states it pays the maker's prices times one factor.

## The findings self-sufficient, the build a filter (4 Nov 2026, later)

**Principle (the maintainer, 4 Nov 2026).** « Les fichiers findings recensent tout. Ils doivent garder une liste des
URL qui ont permis leur construction, et c'est tout. Le build est censé n'être qu'un filtre simple. »

**Method.** No web, no agent, no fit. data/convert/cells.py read the saved data files one last time (sha256 checked
against each source's map: 0 mismatch, 0 unreachable) and wrote every table cell the measures cite as a fact: 169,207
facts in 253 sources (+ 55 in the ObviousBench example), each with the cell's value, a quote (« row key: … | column:
… ») and its cell reference; the measures now cite them. The build no longer reads any saved copy: no cell, no
sha256, no quote in its file, no legacy row in its CSV, no date proof (a proof that fails no longer removes a date),
no `value_seen_in` agreement, no registry evidence; `--no-check-files` and `--registry-files-checked` are gone from
build.py. Those checks stay in `validate.py --check-files`, the writing agent's tool.

**Effect.** None: fit-quality.csv, fit-cost.csv, data.csv, group-map.json and group-setups.json byte-identical to
0956b5a's build; the status report identical once each new fact id is read as the cell it stands for (validation:
7,096 warnings, 0 errors, unchanged). The build run under an audit hook refusing every file access outside the
repository (data/tests/sealed.py) gives the same outputs and attempted none.

## Prices found on the web, the maintainer's price and date decisions (4 Nov 2026)

**Method.** The 186 (model, currency) pairs whose costs were out for want of a price went to agents (28 lots): the
maker's API price, in the currency, over the period, with an exact quote of a saved file and its sha256. 97 found, 18
in doubt, 114 nothing found. Written offline (prix2/py of the session's scratchpad), each proof checked again (file,
sha256, exact quote; 22 quotes checked in the text derived from the raw file, saved beside it; 19 quotes cited
fragment by fragment): 65 new entries, 18 registered entries extended, 5 confirmed, 11 not written (B 2, E 4, G 2,
H 2, one first captured after `as_of`), the doubts and « nothing found » not written but two Kimi K2 ids (decision H).

**Decisions (the maintainer, 4 Nov 2026):** A. the first capture's price from the release (37 applied, 42 not: a
launch promotion, a later capture without the price, an unlabelled region, an archive not searched); B. no price after
a retirement whose alias serves another model; C. Pro mode at the base model's rate (three entries from 9 Jul, with the base model's long-context tier);
D. a permanent discount is the standard price (MiniMax M3); E. no Beijing / Mainland China price for a source without
a region, Alibaba's Singapore table international (4 entries refused, 4 trimmed to their labelled captures); F. no
yuan conversion (chinese-llm-benchmark: its platform's own prices; llm2014: OpenRouter / Zenmux relays; SuperCLUE: no
US model): 134 costs of 17 pairs stay out; G. a free price is never a price; H. no neighbouring identity unless
models.json names it; I. two captures of the same price cover the gap (9 merges, 1 not: qwen2.5-7b); J. an inclusive
end covers its second or minute (a bug: one second between 15:59:59Z and 16:00:00Z was covered by no price).
Dates: 1–5 confirm what was written; 6. proofbench cites the CSV extracted from its zip (35 measures), superclue 2511
a capture identical to our workbook (165); 7. yc-bench's 52-model data.json of 2 Oct (43 measures), codereviewbench's
commit per file (16); bullshitbench per row not written.

**Effect** (against a8266a2): quality unchanged (17,742 rows, 339 couples, Claude 56; lqm kept −3 republished).
Fit-cost 9,039 → 9,114 (+122 −47), couples 268 → 274, Claude 55 (fable-5 high +1). Gained: A 69, the new prices 35
(gpt-5.3-codex 15, the first CNY prices 20), J 6, dates 2, C 1 (gpt-5.6-terra-pro), indirect 8; lost 47 (a newly covered price date with two
registered vectors replaces the source's stated prices: deepseek-v4-pro-0813 21, gemini-3.6-flash 21,
deepseek-v4-flash-0731 5). Missing prices: 156 pairs, 1,061 cost measures (526 with quality in).

## Dating step 2: the undated sources dated on the web (3 Nov 2026, later)

**Method.** 205 undated sources were given to agents (41 batches, 3 reruns) who searched the web for a date bounding
their runs — the source's own run date, its publication, a « last updated » label or the modification date of
content identical to ours, the commit that added the values, the first Wayback capture showing them — each with an
exact quote of a saved file and its sha256. Result: 173 dated, 15 in doubt, 17 nothing found. Every date was then
written offline from the saved files only, its proof checked again (file, sha256, exact quote), and only where it
tightens the measure's current bound. A Wayback capture bounds only the measures whose row it shows.

**Decisions (the maintainer, 3 Nov 2026):**
1. A time written without its time zone is a local time: the upper bound is the day after, the lower bound the day
   before (lhtb « 2026-08-03T23:01:31 » → 4 Aug); applied to every date, those already written too (289 values).
2. codereviewbench is bounded by its commit of 12 Oct; the document of 2 Oct reporting a run of 3 Oct is ignored.
3. LiteLLM is in the chain of every OpenHands source (its SDK calls the providers through the LiteLLM library):
   routes.json `passes_through`, strict.

**Counts.** 131 sources dated: 253 commit captures, 42 Wayback captures, 25 publications or labels, 215 facts
(164 run-end, 45 run-start, 6 run-date); 46 dated results not written (28 no tighter, 11 already written per
measure, 4 commit dates never saved, 2 binary proofs, toolathlon held: rows dated before their model's release).

**Effect** (against 9a0f2d9): fit-quality 17,696 → 17,742 rows (+53 −7; kimi-k2.5 +25, DeepSeek V4 Flash Vision
+11), couples 337 → 339; fit-cost 9,050 → 9,039 (−11, arcprize's gemini-3.5 / 3.7-flash price date now ends on
13 Oct, uncovered by a registered price), couples 268. Claude: one sonnet-5 nothink quality row more, nothing else.
Missing prices: 186 (model, currency) pairs, 1,397 cost measures.

## Bands toward the current price, doubtful dates as upper bounds, OpenHands through LiteLLM (3 Nov 2026, late night)

**Decisions (the maintainer, 3 Nov 2026):**
1. A date the source writes that does not say it is the run date (scoring file, report completion, results document,
   generated scoreboard) is an upper bound only (`run-end`), when it can only be on or after the run; in doubt,
   nothing. 30 facts on 112 measures (luminair, llm-quant, fable-mode, lhtb, ale, discoverphysics, effortmining,
   kaybenleroll, miaai); codereviewbench left (its matrix date precedes a run it reports).
2. Price bands are computed toward the current price, for every model (`cost-current-price-only`): the band's
   reference is the base price, never the last price seen. GPT-5.6 Sol under its 4 / 20 promotion, base 5 / 30:
   raw × [1.25, 1.5].
3. OpenHands goes through LiteLLM (ids `litellm_proxy/…`): a LiteLLM route fact copied from each id on its 130
   measures; LiteLLM documents nothing, strict.
4. A changelog bounds « updated on » only when it says it records added models or results: cognition kept,
   posttrainbench's « Changelog Updated Oct 6 » removed.

**Effect** (`--fit-models catalog`, against f3ab153): fit-quality 17,696 rows unchanged, kept 16,718 → 16,665 (−53
republished, matched now that the costs are back: sonnet-5.5 20, gpt-5.6-sol 16, luna 10, terra 5, fable-5 1, opus-5.5
1). Fit-cost 8,307 → 9,050 (+743, decision 2: gpt-5.6-sol 358, luna 166, terra 112, sonnet-5.5 101, gemini-3.6-flash
6), kept 7,875 → 8,512; couples 337 / 268 unchanged. Decisions 1, 3, 4 move no fit row. Claude: sonnet-5.5 cost rows
197 → 298. Step-2 list 215 → 208 sources; missing prices that take costs out: 186 (model, currency) pairs, 1,386 cost
measures (700 with quality in).

## Contradictions before the route, costs at the current price, board labels as bounds (3 Nov 2026, night)

**Decisions (the maintainer, 3 Nov 2026)** on the points left open by the route pass and by the undated-sources pass:
1. A contradiction the source writes is detected on what the facts read, before the route (`contradiction-before-route`):
   Artificial Analysis opus-4.7 / sonnet-5, facts nothink and high, out (18 fit rows).
2. Thinking off asked for a model with none at its maker (kimi-k3) through OpenRouter: out, no nearest level (7 rows).
3. qwen3.8-max minimal (listed by OpenRouter, not the maker's): stays out; a test freezes it.
4. Opus 4.5 under Claude Code: fixed budget (MAX_THINKING_TOKENS), default not saved, a budget is out of the fit; the
   quotes are noted in routes.json, nothing else.
5. Thinking on without a level under a listing: accepted if the listing names at least one level (no measure today).
6. komodor M7 keeps Claude Code (README line 4); LiteLLM added to every config's route from the METHOD (Claude Code →
   LiteLLM → Bedrock / host); `litellm` registered with nothing on what it passes on: strict (the 7 rows were out already).
7. Every cost of the fit is at the current price (`cost-current-price-only`): an unrepriced cost goes out; a price band
   stays only when its reference is the base price. 743 cost rows out (gpt-5.6-sol 296, luna 166, terra 112,
   sonnet-5.5 101, gemini-3.6-flash 6); 109 band rows kept (sonnet-5.5, grok-4.5).
8. Dates, offline: board « last updated » labels written as `published` (an upper bound, as vals.ai's « Updated »): 11
   of 17 — not designarena ×2 (the Security page's date), bird-bench (a news item), and three labels older than a model
   the board shows (stagehand, wildclawbench, pinchbench: stale). Modification dates as `published`: 8 sources. Printed
   run dates as run-date facts: scorch-bench (9 measures) and roboco (30); the rest already had them, or are in doubt
   (scoring dates, report completion, generation stamps: left, with a proposal). Dates of another page: left empty.

**Effect** (`--fit-models catalog`, against b0fcfd1): fit-quality 17,716 → 17,696 (kept 16,723 → 16,718): −25 (decisions
1, 2), +5 (scorch-bench 2 dated by its run date; 3 AA sonnet-5 rows no longer superseded); couples 337 unchanged.
Fit-cost 9,072 → 8,307 (kept 8,568 → 7,875): −765 (decision 7: 743; dates: 15, price dates now uncovered; decision 2:
7); cost couples 269 → 268 (gpt-5.2-codex xhigh). Claude: opus-4.7 high 52 → 43, sonnet-5 high 140 → 134 (quality);
sonnet-5.5 cost rows 298 → 197. Step-2 list (sources still without a date or a bound on every measure): 261 → 215.

## OpenRouter's listing for thinking off, its captures copied, Claude Code's own defaults (3 Nov 2026, evening)

**Decisions (the maintainer, 3 Nov 2026):**
1. OpenRouter's listing decides thinking off / on as well (rule `router-listed-thinking`): nothink only where
   /api/v1/models lists « none »; otherwise thinking off follows the route's rule (nearest supported, thinking off the
   lowest step, a tie ambiguous); a route not named leaves the line out when the candidates disagree. Most models list
   « none » only from 15 Oct 2026; gpt-5.5 from 27 Jun (its first listing), so its nothink lines do not move.
2. Registry pass: `supported_efforts` copied mechanically from the 196 saved, dated /api/v1/models captures into the
   openrouter entry (one record per listed value and run of identical lists, first to last capture; « none » →
   nothink; clipped to the model's configuration dates). The early ends seen (DeepSeek V4 previews, codex models,
   gemini-3.5 / 3.7-flash) are the models' shutdowns in models.json. 446 → 515 listing records, 37 model keys.
3. Claude Code without an entry for a model: its own saved docs only. Opus 4.5: thinking on by default from 2.0.67
   (11 Dec 2025), no budget documented → no configuration, nothing recorded; Sonnet 4.5, Haiku 4.5: nothing. Out.
4. Claude Code with another route stated: 112 measures checked on their quotes; the route is established for the run
   (komodor, Bedrock, OpenRouter, LM Studio, llama-server, AI Gateway). Fixed: arxiv-2607.02436 M13/M14, whose harness
   cited the sentence on the Claude runs (now their own table row). In doubt, unchanged: komodor M7 (Sonnet 5 baseline).
5. Harnesses cited only in setup / other / spend: 22 of 69 measures get a harness fact copying a quote about their
   run (arxiv-2610.12569 11, arxiv-2610.04432 7, vals multi-agent 4); 47 give nothing (mentions in passing, a model
   name, a harness already in the slot).

**Effect** (`--fit-models catalog`, against 1fd65f4; attribution by a build with decision 1 off): fit-quality rows
17,781 → 17,630 (lqm.load kept 16,775 → 16,632): 25 in, 176 out, 24 with another configuration. Decision 1: +25
(sonnet-5 high 9, opus-4.7 high 9 — Artificial Analysis rows whose facts gave nothink and high, the contradiction no
longer seen once nothink is not established; kimi-k3 low 7), −174 nothink rows (qwen3.8-27b 31, opus-4.8 20,
deepseek-v4.1-flash 20, glm-5.2 18, sonnet-5 17, haiku-5.5 16 …), 24 nothink → low (haiku-5.5 4, deepseek 12,
qwen3.8-27b 7) or high (glm-5.2 1). Decision 2: −2 (qwen3.8-max low: OpenRouter lists minimal). Decisions 3–5: no fit
row moves. Fit-cost rows 9,123 → 9,071 (kept 8,610 → 8,562): +7 −59, 7 changed, all decision 1. Couples gone: quality
deepseek-v4-flash-0731, qwen3.8-27b, sonnet-5 nothink; cost also deepseek-v4-pro-0813, deepseek-v4.1-flash, glm-5.2
nothink. Still out against the build of before 2 Nov: 1,475 quality and 574 cost measures (1fd65f4: 1,317 and 517),
1,032 / 365 of them a route not named with the maker's API and OpenRouter disagreeing.

## OpenRouter's own level list, its defaults, Claude Code, harnesses beside a route (3 Nov 2026, later)

**Decisions (the maintainer, 3 Nov 2026):**
1. Opus 4.6 and Sonnet 4.6 pass their effort through OpenRouter as sent, as Claude 4.7+: OpenRouter's doc converts only
   « for models that only support reasoning.max_tokens », and /models lists their levels. Their six budget mappings
   are removed (minimal → low from 8 Sep 2026, as 4.7+).
2. Opus 4.5 keeps the conversion (/models exposes no effort selection for it). 3. Gemini 2.5 keeps it.
4. Where OpenRouter's /models lists a model's levels at the run date (`supported_efforts`), its list decides; a level
   it does not list follows its level mapping (nearest supported, a tie ambiguous). The maker's levels (`accepts_maker`)
   count only where it lists none (rule `router-listed-levels`). Only level records quoting `supported_efforts` are the
   listing; a run over which the listing changes is read piece by piece and kept only if all pieces agree; thinking
   off / on keep the maker's. The listed levels the old budget mapping had kept out of the Claude entries were added
   from the saved catalogue captures.
5. OpenRouter's defaults are bridged over gaps between captures as the maker's (`default-bridged-gap`, same
   conditions, plus a route id starting or ending inside the span). A default unlike the maker's (Opus 5.5 high at
   OpenRouter, medium at Anthropic) stays.
6. Claude Code goes directly to Anthropic: routes.json `calls_route` (Claude Code → `maker-api`, rule
   `harness-calls-route`); no evidence saved in the registry says so, the maintainer's decision.
7. Point D: a harness cited in the harness slot of a measure whose route was stated joins the chain (964 measures of
   23 sources; 38 measures of 4 citations not applied, in doubt; harnesses cited only in setup / other / spend slots
   — 69 measures of 9 sources — not read).

Not changed: closed harnesses (`closed-harness-label`) and repricing at the maker's tariff.

**Effect** (`--fit-models catalog`, against d46a626): fit-quality rows 18,032 → 17,781 (lqm.load kept 17,020 →
16,775); fit-cost rows 9,336 → 9,123 (kept 8,811 → 8,610). Quality: 77 measures in (Sonnet 4.6 61: high 32, medium
16, low 9, max 4 — the couple sonnet-4.6 max is back; glm-5.2 high 12, deepseek-v4.1-flash low 1; Claude Code 2;
bridged default 1),
328 out (point D 180 — the harness documents nothing for the model and level; listed levels 147: glm-5.2 max 99, kimi-k3
low / high / max 41, DeepSeek V4 previews max 7). Cost: 22 in, 235 out (point D 122, listed levels 73, Claude Code 25 and
group effects 15: Claude Code measures now on the maker-api cost part, single couples there). Still out against the
build of before 2 Nov: 1,317 quality and 517 cost measures (d46a626: 1,093 and 367), mostly route unknown with OpenRouter
giving no established level or default (809 quality), and harnesses documenting nothing (Claude Code 92, OpenHands 84,
Terminus-2 21, Inspect 19, Pi 15 quality). qiita-suwanobu: Opus 4.6 and Sonnet 4.6 now at Claude Code's default
(high); Sonnet 4.5, Haiku 4.5, Opus 4.5 out (Claude Code documents no default for them).

## OpenRouter passes the maker's levels (3 Nov 2026)

**Decision (the maintainer, 3 Nov):** « OpenRouter accepte les mêmes niveaux d'effort que l'API du fabricant et les
transmet tels quels, sauf là où sa doc documente une conversion pour ce modèle. » routes.json gives OpenRouter a
route-wide `accepts_maker` record (26 Feb 2025 – 29 Oct 2026; rule `router-maker-levels`): for a model it serves at the
run date, the maker API's levels at that date are accepted beside the levels `/api/v1/models` lists. A model `mapping`
is read first; a level the mapping converts over part of the run only is not established (doubt).

**The budget conversion, model by model.** OpenRouter's effort → `budget_tokens` formula ("Reasoning Max Tokens for
Anthropic Models") had been written for every Claude model, Opus 5.5 included, whose catalogue entry lists max…low.
Anthropic's extended-thinking page: « Claude 4.7 and later models do not support it and reject requests that use it,
returning a 400 error. » OpenRouter: « For models that only support reasoning.max_tokens , the effort level will be set
based on the percentages above. », « Claude receives both fields unchanged », « Anthropic’s xhigh and max levels stay
reasoning efforts ». Removed for Opus 4.7, 4.8, 5, 5.5, Sonnet 5, 5.5, Fable 5, 5.1, Haiku 5.5 (minimal → low recorded
from 8 Sep 2026: « Claude accepts low , medium , high , xhigh , and max ( minimal is sent as low , none is
rejected). »). Kept for the budget-only Sonnet 3.7, Opus 4, 4.1, Sonnet 4, 4.5, Haiku 4.5, and (undecided: effort and
budget at the maker) Opus 4.5, Opus 4.6, Sonnet 4.6; Gemini 2.5 (same question) unchanged.

**Effect** (`--fit-models catalog`): fit-quality rows 10,322 → 18,032 (before 2 Nov: 18,717), lqm.load kept 9,879 →
17,020 (17,714); fit-cost rows 5,543 → 9,336 (9,496), kept 5,252 → 8,811 (8,966). Still out against the build of
before 2 Nov: 1,093 quality and 367 cost measures, mostly OpenRouter defaults (catalogue gaps, or a default unlike the
maker's: Opus 5.5 high vs medium) and the undecided Sonnet 4.6. Couple gone: sonnet-4.6 max (quality).

## Route not named = unknown (2 Nov 2026)

**Decision (the maintainer, 2 Nov):** « En aucun cas on suppose l'API si on n'a pas l'info. » A route is written "API"
only when the source says so, "unknown" otherwise. It replaces the presumption `route-presumed-maker-api` (26 Oct,
commit f958e43): every unknown route now takes the strict path (all candidate routes that served the model at the run
date, the maker's API included, must agree; rule `route-unknown-candidates`); a harness named applies first.

**Harnesses and routes already cited, put in the `route` slots** (no source reopened; extracted citations only):
2,127 measures of 160 sources — 1,950 from a harness-slot fact naming one route (its `term` set on 130 facts),
196 from a model-api-id whose prefix names the route (testcabinet: "the id the harness was given (openrouter/…)"),
183 from a sentence about the run (124 new facts quoting it: Claude Code in the Haiku 5.5 card, bito.ai, Qwen blog,
tokensave; Terminus 2 / Mini-SWE-agent in vals.ai rows; OpenRouter in arXiv 2601.13206 and LeanZero; Vertex AI…).
Not applied (doubt): mentions of two harnesses ("Claude Code and mini-SWE-agent"), the Coder agent of arXiv
2610.06824, "internal version of the Antigravity harness", vals.ai's board prefixes (the converter's note: not a route
statement), model names containing Codex/Terminus, price sources ("prices from OpenRouter"), judges. routes.json:
spelling `claude -p` for Claude Code (findings: tilth F7, qiita-phyblas F6) and 25 versioned harness cells.

**Effect** (`--fit-models catalog`): fit-quality rows 18,717 → 10,322, lqm.load kept 17,714 → 9,879; fit-cost rows
9,496 → 5,543, kept 8,966 → 5,252. Almost every exit is "candidate routes disagree: maker-api → <level>; openrouter →
not established": OpenRouter's registry entry, for most models, has no accepted levels covering the run
(nearest-supported without accepted levels) or converts Anthropic levels to a budget. 32 quality and 31 cost couples
leave the fit table; no Claude couple except sonnet-4.6 max (quality). qiita-suwanobu now runs through Claude Code
(its default high on the API candidate, a budget on OpenRouter): out, no longer nothink.

## The global fit (19–21 Oct 2026)

**Method change** (v2026.10.21). The fit now takes every couple of eight model makers measured in the data —
Anthropic, OpenAI, Google, xAI, DeepSeek, Qwen, GLM and Kimi — and the page still shows the Claude couples.
- **Other makers' rows.** 18,253 rows of other makers' couples, in the groups already held, read in the same snapshot
  as the Claude rows and checked against their sources; then a salvo on the least-sourced models (one Haiku agent per
  model, every row re-derived by a verifier): 1,390 rows in 237 new groups, 70 corrections.
- **Model keys.** An audit of every key against the makers' own model lists: aliases, routes and efforts written in a
  key go to the model's key (the old one kept in the confound field); a key that names no real model leaves the fit
  order; OpenAI's Pro mode keeps its own key where the source documents it, otherwise its rows leave the computation.
  A name a maker moved from one build to another (DeepSeek and Qwen re-trains, previews made generally available) is
  read against the maker's dated redirects: a run after a redirect is the build it measured, an undated run leaves
  the computation. A build, a preview or a mode names its model (`line` in `data/catalog/models.json`), with which it
  shares the publisher × model effect.
- **Identity in doubt, out.** Rule B of 20 Oct for every maker (an unstated effort takes the API default only when the
  source called the maker's API directly, sent no setting, and the default is documented for the run's date); a row
  whose model, build, effort or mode is not established stays in the data file, flagged, outside the computation.
  The pre-fit check now reports one couple appearing twice in a group with discordant values (cost ratio above 1.5,
  scores more than 10 % of the scale apart): 10 cases were read again at their sources and 13 rows set aside; one is
  kept on purpose (bughunt Grok 4.5 high, three runs the source gives as its variance).
- **Model** (`model/lqm_ext2.stan`). The sizes of the publisher × couple, publisher × model and couple × task-type
  effects per maker, drawn around common ones, and a home effect per maker on the rows a maker published about its
  own models, left out of every read-out (`METHODOLOGY.md` §5). On the data of 19–20 Oct the makers' scales differ
  (η 0.60, 0.32, 0.69, 90 % intervals away from 0) and every home effect's interval includes 0 (Anthropic +0.40,
  −0.36 to +1.42 on θ); held-out prediction is the same as without the makers' terms (PSIS-LOO Δelpd +3.5 ± 17.6). The
  rule fixed before the comparison — publish the encompassing model unless it fails to converge or predicts clearly
  worse — keeps it.
- **Sampler.** On the global cost axis CmdStan hit its step limit on almost every draw and did not converge in 2 h
  (R̂ 1.0207, ESS 348, 5 divergences); an ARC row of a dated GPT-5.6 Luna build, five times cheaper, mixed with the
  undated build under one key had first left it at R̂ 2.0. nutpie now samples both axes and continues its chains in
  the sampling process, checked every 1,000 draws, instead of drawing new batches: a second batch of random starts
  left two cost chains in a remote region (ν at its bound, the effects' scales 10–25 times their value; no data to
  blame: the loss of fit spread over every group). A run continues with at most 0.03 % divergent draws.

**The fit.** Both axes converged with nutpie: cost R̂ 1.0081, ESS 594/1018, no divergence, stopped at the check of
5,000 draws per chain (68 min); quality R̂ 1.0096, ESS 430/826, no divergence, at the first check (58 min). Quality:
16,011 rows in 1,513 groups, 304 couples; cost: 10,378 rows in 830 groups, 265 couples. The Monte Carlo error exceeds
half the last displayed digit on three cost cells (Fable 5.1, Fable 5 and Opus 5.5 at max, about ±0.5 on multiples
of 190–300) and on the quality of Opus 4.8 *solo* (±0.06 point), all far inside their intervals; left as they are.

**What moved on the page** (against v2026.10.20, every change above together). The page draws on 574 sources ·
1,927 benchmarks · 8,509 measurements (396 · 1,136 · 6,765). **The crown stays Haiku 5.5 high**, 2.8× cheaper than
the price trend (3.4×). **Picks**: grunt work Haiku 5.5 low (medium before: the low/medium tie of the twenty-fourth
pass), cutting-edge thinking Opus 5.5 xHigh (max before: max scores 0.8 point more for 2.6 times the cost); everyday
tasks Haiku 5.5 high and advanced reasoning Opus 5.5 xHigh unchanged. The order of the couples holds. Costs rise by
5–20 % against Haiku 5.5 low, most at the top (Fable 5.1 max 244× → 293×, Opus 5.5 max 167× → 194×); expected scores
rise by 0.1 to 5.7 points, most for the weaker couples (Opus 5.5 max +0.1, Sonnet 4.6 +3.5 to +5.7): the benchmark
panel changed with the global groups. Cost intervals widen a little (±7–9 % → ±8–11 %), quality intervals hold or
narrow. Opus 4.8 *solo* is published on quality (62.3 %). The sources table lists the groups with a Claude couple.

## Correction of 20 Oct: Claude rows read again from their sources

Cross-checks made during the multi-provider work found Claude rows that did not match their source. **Costs:** the
FrontierCode Diamond chart of the Fable 5 card (7 points re-digitised; three independent readings agree within
0.01 USD, the held ones had been read by eye, off by up to 17 %); Melvynx med2 (the elysian task's resumed session
was left out: 2 rows, cost and tokens); bug-hunt-bench (15 rows: its board of 19 Oct prices cache writes as Claude
Code bills them, 1 h at 2×, where the held rows were priced at 5 min; rows already at 1 h are unchanged, Sonnet 5.5
keeps its own cache-cut repricing). **Efforts from the source's own configuration:** connections-oneshot (its
OpenRouter adapter sends `reasoning.effort = "minimal"`, an OpenRouter level, not an Anthropic rung: `req-minimal`,
8 rows, outside the fit), RoboQuest (medium, 2), StrokeEval (web interfaces at high effort, 2), the navikt Copilot
review (Sonnet 5.5 medium, from its usage events), Argo-Bench (Sonnet 5 at extra-high, Table 2) and MathArena's
"(Think)" rows (a 32k thinking budget, 19 rows, outside the fit). Argo-Bench's Sonnet 5 effort ladder (Table 10,
scores only) is added. Refit: quality moves by 0.003 at most, cost by 0.019 (log) at most; picks and crown unchanged.

## Correction of 20 Oct: an unstated effort takes the API default only when that is proven

A row whose source states no effort is labelled `default`. It now takes the effort the API applies by default —
`high`, `medium` for Opus 5.5 — only when three things are shown from the source: it called Anthropic's API directly
(no harness or agent in between that may set an effort), it sent no effort setting, and the documented default held
over the whole window in which it ran. 18 Claude rows pass (latitude ×4, cyberq ×3, realitybench ×4, kwts ×2,
cauchye ×2, mcptox, aimecontract, computingforgeeks); routes that are not proven (OpenRouter, Mercor, Epoch, Vals,
Harbor-based runs) stay `default` with a flag. Refit: quality moves by 0.006 at most, cost by 0.045 (log) at most,
intervals unchanged.

## Correction of 19 Oct: one label per thinking budget

Thinking-budget efforts were written as the source wrote them, so one budget had several labels (`think-1024` and
`think-1k`). Labels are now in thousands of tokens, snapped to the usual rung (1, 2, 4, 8, 16, 24, 32, 48, 64, 128k)
within 5 %: `think-1024` → `think-1k`, `think-2048` → `think-2k`, `think-5000` → `think-5k`, `think-10000` → `think-10k`,
`think-65535` → `think-64k`, and `think-none` → `nothink` (8 rows; the old label stays in the confound field).
`think-unstated` (a "-thinking" variant with no budget given) and `think-high` (a harness level for a model without
an effort setting) are kept. None of the 8 rows enters the fit: both axes unchanged.

## Correction of 19 Oct: LMArena's agent board is not a bounded score

The agent board of LMArena (group `lmarenaagent`, 7 Claude couples) was labelled `score-of-1`, read as a share of 1 on a
logit scale. Its arena score is unbounded: competitor models read for the multi-provider test score below 0 on the same
board. It is relabelled `arena-score` and read on its own scale. Quality refitted (R̂ 1.0091, 309 s; cost unchanged):
the latent qualities move by 0.07 at most relative to Opus 5.5 high, the expected scores by 0.1 point, intervals are
unchanged; the crown, the picks and the frontier are unchanged.

## The fit after the twenty-fourth pass

Both axes converged without continuation: quality R̂ 1.0043, bulk ESS 665, tail 979, no divergence, in one batch
(251 s); cost R̂ 1.0016, ESS 2359/3516, no divergence (835 s); 22 minutes in all. The Monte Carlo error exceeds half
the last displayed digit on two cost cells (Fable 5.1 max, Fable 5 max). **The crown stays Haiku 5.5 high**, 3.3×
cheaper than the price trend (3.5× before); λ 0.363 → 0.373, R² 0.61 → 0.62. **Picks**: everyday tasks Haiku 5.5
high, advanced reasoning Opus 5.5 xHigh and cutting-edge thinking Opus 5.5 max are unchanged; grunt work goes to
Haiku 5.5 medium (low before). That pick was a tie and stays one: the tier's score, ln(window × e^(βλθ) ⁄ cost), was
3.211 for low and 3.209 for medium before this pass, and is 3.145 and 3.151 now — medium costs 1.33× low and brings
4.8 points of expected score, which the grunt tier, paying a quarter of the market price for quality, values at
almost exactly that. The frontier loses Opus 5.5 medium (eleven couples → ten): Sonnet 5.5 xHigh now costs less
(28.5× against 30.3× Haiku 5.5 low) for more quality. Every model comes a little closer to Haiku 5.5 low (Sonnet 5.5
high 17× → 16×, Opus 5.5 xHigh 68× → 62×, max 179× → 164×), its own ladder hardly moves (medium 1.35× → 1.33×, high
2.23× → 2.11×, max 10.6× → 10.9×). Expected scores move by under a point (Opus 5.5 max 74.7 → 74.5 %, Sonnet 5.5 xHigh
70.9 → 70.3 %, Haiku 5.5 low 48.6 → 48.4 %, max 63.3 → 62.7 %). No method change.

## Twenty-fourth pass: new sources and board updates since 15 Oct

Four Sonnet agents, 18 Oct 2026, two rounds each, on four axes: coding and agentic boards held here, non-coding
boards, papers since 13 Oct with code and dataset hosts, and posts in every language (blogs, Hacker News, Reddit,
Bluesky, Qiita, Zenn, note, Habr, YouTube descriptions). Each report was re-derived from its saved evidence by verifier
agents that had not searched (eight). No Claude model released after 15 Oct and no price change were met.
- **New sources** (26, 206 rows in 73 new groups): AI Coding Daily's leaderboard (four projects in Claude Code, Opus
  5.5 at three efforts, Sonnet and Haiku 5.5 at two), SlopCodeBench's October campaign (Opus 5.5 medium and xHigh, Fable
  5.1 xHigh), the official tau2-bench board (banking, Opus 4.6 – Opus 5 and Fable 5 at max), ForecastBench's
  preliminary board, seven arXiv papers (BioXArena v2, T2J-Bench, Φ-Bench, OSBench, MA-Bench, SWEPatchTest, a
  side-channel study with Haiku and Sonnet 5.5), GitHub result repositories (roboco's five-language RealWorld backend,
  livedoc, gbrain's judge replay, a Terraform review benchmark, SimpleEnglish), the worklore tool-count benchmark (5, 50
  and 100 tools), six YouTube effort ladders read from their descriptions (Opus 5.5, Sonnet 5.5 and Haiku 5.5 at four
  or five efforts), two Reddit posts, a Zenn post and a self-conditioning test at two Haiku 5.5 efforts.
- **New benchmarks of held sources**: retort's Haiku 5.5 ladder (six efforts, Go and Python) and its Haiku 5.5 low runs
  in thirteen languages against Opus 5.5 low (24 groups, cost only: every run covers the requirements), GM-Bench 2.1
  (a new simulator, beside 2.0), IdentityBench v3, three Rails planner and risk-report sets, the 2 Oct cohort of
  code-review-bench (two setups), Vals AI's Science Index, weather-card's API runs at five efforts of the three 5.5
  models, Melvynx's Claude Code runs (two tasks: the others were finished in Cursor), Fable 5 and Opus 4.8 on Convex v2.
- **Effort ladders completed**: the Conceptual Reasoning Index now carries Opus, Sonnet and Haiku 5.5 at low–max and
  Haiku 5.5 without thinking (32 rows); its Opus 5.5 row, held as `default`, is labelled max by the board with the same
  values and relabelled.
- **Snapshots replaced** (11 groups): four LMArena arenas (text, webdev, its HTML and React categories) and its agent
  board, minebench (now with the measured spend per build, and the efforts its repository states: max for most models),
  lechmazur debate, OpenRouter GPQA and tau2-bench, Design Arena (two boards). Held rows corrected where the source
  re-ran them: Convex (more runs), Parallel's search benchmark (Fable 5.1 re-run on 13 Oct), Artificial Analysis
  Briefcase (Elo ±2), weather-card's Claude Code rows given their fidelity score; Artificial Analysis' Harvey legal
  benchmark v1.1 gets its cost per task.
- **Sonnet 5.5 costs** new in this pass are put on the 7 Oct price as before (43 rows: 9 measured after the cut and
  kept, the others scaled by the ratio of their kind of run, whose spread enters the precision).
- Kept as they are: MathArena's overall boards now rank only models run in every month, which leaves Opus 5.5 high as
  the only Claude couple; the held pair (Opus 5.5 high, Fable 5.1 low) stays as the board stood on 15 Oct rather than
  mixing the new Opus value with the old Fable one.
- Not data: LMArena's style-controlled and factuality boards and the gated all-pass rate of Harvey v1.1 (the same votes
  or runs as held groups under another statistic), LMArena's bash reliability and Vals AI's SAFE-Teen (behaviour, not a
  task), a note.com series whose "Think=High/Medium/Maximum" settings are never tied to an effort, single-couple tables
  (3DCodeVerse, MathArena's September tables, the Decision Index), saturated boards without cost (Bluesky Agent Arena).
**396 sources, 1136 benchmarks, 6762 measurements** (370, 1063, 6512 before). Haiku 5.5 rests on 611 measurements
in 324 benchmarks from 113 sources (531, 277, 100).

## The fit after the twenty-third pass, and a tie the prescale missed

Both axes converged: quality R̂ 1.0071, bulk ESS 638, tail 924, no divergence, in one batch (266 s); cost R̂ 1.0028,
ESS 1709/2470, no divergence, without continuation. The Monte Carlo error exceeds half the last displayed digit on four
cost cells (Fable 5.1 max and xHigh, Fable 5 max, Opus 5.5 max). **Picks**: grunt work Haiku 5.5 low, everyday tasks
Haiku 5.5 high and advanced reasoning Opus 5.5 xHigh are unchanged; cutting-edge thinking goes to Opus 5.5 max (xHigh
before). **The crown moves to Haiku 5.5 high**, 3.5× cheaper than the price trend (Haiku 5.5 medium, 4.7×, before);
λ 0.284 → 0.363, R² 0.53 → 0.61. The frontier keeps its eleven couples. Expected scores move by under a point (Opus 5.5
max 74.6 → 74.7 %, Sonnet 5.5 max 72.9 → 73.3 %, Fable 5.1 max 69.8 → 70.1 %, Haiku 5.5 max 62.8 → 63.3 %).

**Haiku 5.5's effort ladder is flatter.** Against Opus 5.5 high, Haiku 5.5 low costs 1.55× what it did, medium 1.05×,
high and xHigh 0.84×, max 0.90×: the model's level hardly moves, its low end rises and its upper rungs come down (low
⁄ medium 0.50 → 0.74, medium ⁄ high 0.48 → 0.60; high ⁄ xHigh and xHigh ⁄ max unchanged at 0.48 and 0.44). High
becomes 16 % cheaper and takes the crown from medium; the multiples of the cheapest couple, Haiku 5.5 low, fall with it
(Opus 5.5 xHigh 107× → 68×, max 264× → 179×). The data say so directly. Before this pass 15 benchmarks measured Haiku
5.5 at both low and medium, 7 of them Anthropic's launch charts and system card, whose steepest ladders are WANDR
(low ⁄ medium 0.06) and HLE with tools (0.31); there are now 52, from 24 publishers. Averaged per publisher, the
large boards (Anthropic, Artificial Analysis, ARC Prize, Cognition, Cursor, TaxCalcBench, Hex) give 0.49, as the fit
did; the 16 others (posts, small repositories, papers) give 0.73, and the fit, in which each publisher counts about
once, gives 0.74. Where Anthropic and Artificial Analysis measured the same benchmark they agree (Terminal-Bench 4.0
0.62 and 0.61, OSWorld 0.55 and 0.55, HLE 0.48 and 0.54): the difference is in the tasks, not in the measurements.
Effort is a ceiling on thinking, and on short tasks Haiku 5.5 thinks little at any effort (SenseBench 0.87, a handoff
test 0.94, tagging 0.85, Banking77 0.93; writing tasks 0.87 against 0.49 on the composite indices). The doubts on Haiku
5.5 prices (the 5× tier above 100K tokens, a reported Claude Code mispricing in 2.1.289–2.1.294, not verified) scale
every effort of a source alike and cannot flatten a ladder. The sources in which Haiku 5.5 is dearest against the other
models (an arXiv Lean study at Claude Code list prices, bug-hunt-bench, model-routing-eval) move the model as a whole,
which moved by 5 %. Nothing was set aside.

**A tie the prescale missed** (`model/lqm.py`, `load`). Each group is centred and scaled before the fit; a group
whose values are all equal is kept (METHODOLOGY § 3, Admission) with scale 1, but the test was on the computed
standard deviation, and the mean of three equal floats (model-routing-eval, tickets, `passed-of-3` 66.7 %) missed them
by 1e-16: the group was scaled by 1e-16, its values sat at ±1, its precision at ~1e14, and its offset drifted to about
10¹² in the smoke fit (R̂ 2.0–2.9 over three seeds; 1.04 without the group). The test is now on the spread of the values
(a tie when max − min ≤ 10⁻¹² of the value), and a tie is centred on its own value. On the data of v2026.10.08b both
axes give byte-identical Stan data with the old and new code; on this pass's data only that group changes.

## Twenty-third pass: new sources and board updates since 8 Oct

Six Sonnet agents, 15 Oct 2026, two rounds each, on six axes: coding and agentic boards held here, non-coding boards,
arXiv papers since 1 Oct, code and dataset hosts, English posts (blogs, newsletters, Hacker News, Reddit, Bluesky) and
non-English posts and video. Each report was re-derived from its saved evidence by a verifier agent that had not
searched. No Claude model released after 8 Oct and no price change after the 7 Oct Sonnet 5.5 cache cut were met.
- **New sources** (84, 651 rows): Surge AI's boards (twelve benchmarks), the Conceptual Reasoning Index, Design Arena,
  Andon Labs' Vending-Bench 2, krauq.ai's security CTF on Claude Code, Parallel's search benchmark, 35 arXiv papers
  (among them a Lean proving study at five efforts of every 5.5 model), 19 GitHub result repositories
  (model-routing-eval, merc-bench's new tiers, vlm-exam, haiku-thinking-bench, gitdiagram …), posts and videos in
  Japanese, Korean and German (Qiita, Zenn, note, YouTube), five Reddit posts.
- **New benchmarks of held sources**: LiveBench 2 (seven categories), seven Artificial Analysis evaluations (FrontierCode,
  Analyst, IT-Bench, MMMU-Pro, Robotics, 3D, Harvey legal re-scored as a new group beside the held one), Vals AI's Vibe
  Code Bench (single agent and team), Robotics and SWE multimodal, ARC-AGI-3, Mercor's open-source boards, Epoch's
  SpireClimb, Convex's guideline-free v2 runs, SenseBench's per-prompt rows.
- **Snapshots replaced** (25 groups): the seven LMArena arenas, seven llm-stats boards, Artificial Analysis Briefcase
  and GDPval, two Vals boards, Epoch's chess puzzles and ECI, minebench, lechmazur writing and debate, OpenRouter GPQA
  and tau2-bench. Held rows re-read and corrected where the source had re-run or relabelled them (Artificial Analysis'
  own post-cut Sonnet 5.5 costs replace our estimates, aimultiple's run costs, vlm-exam's extra Opus 5.5 runs,
  lechmazur's Opus 5.5 row labelled medium).
- **Sonnet 5.5 costs** new in this pass are put on the 7 Oct price as on 8 Oct (118 rows: 55 measured after the cut and
  kept, the others scaled by the ratio of their kind of run, whose spread enters the precision). Thirty rows relabelled
  so that their bounds and direction are read (a lower-is-better median negated, five scores out of 10, 4 or 1).
- Not data: duplicates of one group found by two agents (kept once), single-couple tables, VulcanBench's Haiku 5.5 costs
  read from a CLI known to misprice it (scores kept), Scale's Haiku 5.5 rows in another harness than the held board.
**370 sources, 1063 benchmarks, 6512 measurements** (286, 886, 5377 before). Haiku 5.5 rests on 531 measurements in
277 benchmarks from 100 sources (168, 94, 21).

## The fit after the twenty-second pass, and faster fits that survive a stop

Both axes converged: quality R̂ 1.0038, bulk ESS 1155, no divergence, in one batch; cost R̂ 1.0080, ESS 658/526, no
divergence, after one continuation of 1,500 draws per chain (its tail ESS was 357 at first). The whole fit took 24
minutes. **The picks do not move**: grunt work Haiku 5.5 low, everyday tasks Haiku 5.5 high, advanced reasoning and
cutting-edge thinking Opus 5.5 xHigh; the crown stays Haiku 5.5 medium, 4.7× cheaper than the price trend (5.5×
before; λ 0.282 → 0.284). The frontier keeps its eleven couples. Haiku 5.5 comes out about 13 % dearer against every
other model — the multiples of Haiku 5.5 low fall accordingly (Opus 5.5 xHigh 122× → 107×, Sonnet 5.5 high 27× → 24×),
its own ladder unchanged (medium 2.07× → 1.98× low) — from the costs measured on it in these two passes (Vals AI at
max effort, the Qiita study), and loses 0.1–0.7 point of expected score (max 63.5 → 62.8 %, high 57.3 → 56.8 %); the
other models move by 0.2 point at most, Haiku 4.5 by +0.5.

The fit itself changed (`model/lqm.py`, `model/fit.py`; METHODOLOGY § Samplers and § Stored draws):
- **Quality is drawn in batches** of 4 chains × (1,000 warm-up + 3,000 draws); while the criteria are not met a new
  batch of independent chains is pooled with the others, up to four (the 48,000 draws every fit drew before). The
  effective draws per draw ranged from 1 % to 15 % across the fits of 30 Sep – 8 Oct with the same model, and a check
  on the data of 30 Sep and of 8 Oct (two seeds each) traced it to the data: the scale s_τ of the publisher × couple
  spreads has a long upper tail when the data say little about it (95th percentile 1.25, 168–169 effective draws out
  of 12,000), which the data added since have shortened (0.38; 975–1,336). On the data published as v2026.10.08 the
  new sampler gives the same picks, crown and frontier, θ within 0.02 (intervals ±0.5–1), in 391 s instead of 1,658 s.
- **Continuations are counted in draws**, not seconds (1,500 per slice, up to 4,500 per chain on the cost axis): a
  loaded machine had skipped the cost continuation on 8 Oct and forced the whole axis to be refitted.
- **Draws are stored on disk as they are drawn** (`.stan/runs`) and the fit resumes from them after a stop: processes
  killed by SIGKILL, as the memory limit does, kept their draws up to the stop (identical to an uninterrupted run with
  the same seed), continued the chains on CmdStan to the planned length, and a stop during the summaries resampled
  nothing. An axis whose sampling inputs are unchanged is summarised again from its stored draws.
- **The summaries read the draws block by block**: the quality fit peaked at 5.6 GB on 8 Oct and was killed twice at
  4 GiB; the two fits run with the new code stayed under 3.1 GB as far as they were watched.

## Twenty-second pass: Haiku 5.5, new sources

Four Sonnet agents, 8 Oct 2026, each on one kind of source not covered by the two morning passes: companies that
publish their own evaluations (coding tools, evaluation platforms, enterprise users), independent leaderboards,
newsletters and video, issue trackers and Anthropic's updated pages. Two sources survive verification:
- *ImperialDragonHarness* (GitHub, PR #1253): Haiku 5.5 medium beside Opus 5.5 low and medium and Sonnet 5.5 medium on
  the same ten project tickets, scored out of 30 by three non-Claude judges. Scores only: the Haiku 5.5 arm counts
  every attempt in its cost, the others only the delivered result, and no per-attempt cost lets them be put on one
  footing.
- *EQ-Bench creative writing, long form* (its results repository): Haiku 4.5, Opus 4.5, 4.6 and 4.7, Sonnet 4.6,
  judged by Claude Sonnet 4.6; no Haiku 5.5 yet.
Most boards and newsletters have not published on Haiku 5.5 yet (BFCL, SimpleBench, Kagi, GSO, ProLLM, Context Arena,
lechmazur's boards, Zvi, Interconnects, METR, Epoch); others restate Anthropic's figures (AINews, The Decoder,
YouTube reviews). **286 sources, 886 benchmarks, 5377 measurements** after both passes (281, 871, 5319 before the
twenty-first). Haiku 5.5 rests on 168 measurements in 94 benchmarks from 21 sources.

## Twenty-first pass: Haiku 5.5 a day after its release

Six Sonnet agents, 8 Oct 2026, a few hours after the twentieth pass: the held boards again, papers and datasets, result
files on code hosts, English and non-English posts; each finding re-derived from the saved evidence by verifier agents.
- *Vals AI* added Haiku 5.5 to its index and eight of its boards held here, plus Finance Agent (new group, eight
  Claude couples). The page's payload gives the effort (`compute_effort: max`), which the first agents had missed.
  Two of the held boards had been re-run (Terminal-Bench 4.0, Code Migration): Opus 5.5 and Sonnet 5.5 take the new
  scores and costs, and the two Sonnet 5.5 costs, estimated this morning at the 7 Oct price, are replaced by Vals's
  republished ones.
- *OpenRouter* added Haiku 5.5 to GPQA Diamond and tau2-bench (airline).
- *LiveBench*: the scores held came from older snapshots and formulas that the current table does not reproduce; the
  whole group now reads one snapshot (commit 85d7d7e) with one formula, the mean of its 23 tasks, and Haiku 5.5's two
  rows get their first score.
- *driftproof* Report 014: Haiku 5.5 against Haiku 4.5 on three agent skills, with and without the skill (six groups).
- *Qiita* (Takuya__, second study): Haiku 5.5, Sonnet 5.5 and Haiku 4.5 on code-reading questions, twelve coding
  tasks, Banking77 classification across efforts (Haiku 5.5 medium 60.4 %, below Haiku 4.5's 76.0 %, kept as
  measured) and a prompt variant; costs from the session tokens at list price, with the 7 Oct cache price.
- *token-marxing* (GitHub): Haiku 4.5, Haiku 5.5 and Opus 5.5 at high effort on one agentic training task, validation
  bits per byte (lower is better, negated).
Not data: single-Claude papers (arXiv 2610.09458, 2610.10409), a removed Reddit post, restatements of the launch.

## The fit after the twentieth pass

Both axes converged: quality R̂ 1.0011, bulk ESS 5284, no divergence; cost R̂ 1.0093, bulk ESS 425, tail 459, no
divergence. The cost axis passes the threshold (400) narrowly where it had 1289 on 5 Oct, so the page's Monte Carlo
check reports about thirty cost cells whose error exceeds half the last digit shown. Haiku 5.5 replaces Haiku 4.5 among
the latest model of each family, whose couples make the price trend: its five efforts, cheap for their quality, make
the trend steeper (λ 0.175 with Haiku 4.5 kept, 0.282 with Haiku 5.5). **Picks**: grunt work Haiku 5.5 low (Sonnet 5.5
low before), everyday tasks Haiku 5.5 high (Sonnet 5.5 medium), advanced reasoning Opus 5.5 xHigh (Opus 5.5 high),
cutting-edge thinking Opus 5.5 xHigh (unchanged). The crown goes to Haiku 5.5 medium, 5.5× cheaper than the price trend
(Sonnet 5.5 high, 2.9×). The advanced pick is a tie in all but name: Opus 5.5 xHigh leads Opus 5.5 high by 1.6 % of
value and Sonnet 5.5 xHigh by 9 %, far inside their uncertainty; with Haiku 4.5 kept in the trend it would have been
Sonnet 5.5 xHigh. Left as the rule gives it, the two upper tiers show the same couple. Haiku 4.5 and Sonnet 5.5 low and
medium leave the frontier, beaten by Haiku 5.5. Costs are now multiples of Haiku 5.5 low (Haiku 4.5 before): Opus 5.5
max costs 305× it. Expected scores at the top move down by under a point as the panel changes (Opus 5.5 max 75.2 →
74.5 %, Sonnet 5.5 max 73.5 → 72.7 %, Fable 5.1 max 70.5 → 69.7 %, Haiku 4.5 39.5 → 39.3 %); Haiku 5.5 runs from 48.1 %
(low) to 63.5 % (max). The lowest tier target rises to 49.4 % with Haiku 5.5 low, so the compressed lower part of the
quality axis now starts among the plotted couples and the price trend bends there on the chart.

The quality fit was killed by the container's 4 GiB memory limit twice while summarising its draws; it peaked at
5.6 GB under 8 GiB. The fit now streams nutpie's draws to disk, keeps each axis as soon as it is done, and checks its
expected peak memory against the container's limit before starting (`model/precheck.py`, `model/memory-peaks.json`).

## Sonnet 5.5 costs on the 7 Oct price

On 7 Oct 2026, with Haiku 5.5, Anthropic halved Sonnet 5.5's cache reads ($0.20 → $0.10 per million tokens); the other
prices did not move. The data now gives every Sonnet 5.5 cost at today's price. Of 405 Sonnet 5.5 cost rows, 46 are
replaced by the source's own republished figure, 53 recomputed exactly from the token counts it prints, 46 used no
cache (unchanged) and 32 were already measured at the new price. The other 228 are estimated: a source that runs agent
loops reads mostly from cache, a one-shot API call barely at all, so each row takes the median ratio new/old of the
sources of its kind whose exact ratio is known — Claude Code-style loops ×0.823 (spread 0.123, 11 sources), one-shot
runs in Claude Code ×0.998, plain API calls ×1.000, mixed or unknown harnesses ×0.907 (0.157). The spread of its kind
enters the row's cost precision (`data/precision/repricing.json`), and every changed row keeps its former cost in the
confound field (`cache-cut-2026-10-07:<kind>…;was=<old>`). The repricing alone changes no pick.

## Twentieth pass: Claude Haiku 5.5

Four search agents, 8 Oct 2026, the day after the release of Haiku 5.5, the first Haiku with effort levels (low to max;
Haiku 4.5 keeps its single operating point, `solo`). Every Haiku 5.5 number had to show the model ID and the effort in
its source; a source that ran the default effort is recorded as `default`, never guessed as medium, and thinking turned
off as `nothink`. Verifier agents then re-derived each number from the saved evidence (four reports, corrections listed
in their notes: a CursorBench sweep read as two efforts of five, the FrontierCode score field, RuneBench recomputed in
the right configuration, the effort of two launch tables taken from the system card's own words). **277 → 281 sources, 810 → 871
benchmarks, 5013 → 5319 measurements.** Haiku 5.5 rests on 139 measurements in 70 benchmarks from 15 sources; Sonnet 5.5
on 589 in 319 from 91 (517, 272, 90 before).

- **Anthropic**: the launch page (FrontierCode, Chartography without tools, OSWorld 2.1, GDPval-AA 2.1, Humanity's
  Last Exam without tools, Terminal-Bench 4.0 with its cache-price series) and 49 system-card tables and sweeps, Haiku 5.5 at its five efforts beside Sonnet 5.5, Opus 5.5 and Haiku 4.5.
- **Boards that add Haiku 5.5 to a group already held**: Artificial Analysis Intelligence Index v4.3 (five efforts),
  Cognition FrontierCode (both subsets), CursorBench 4.0 (five efforts), LiveBench (xhigh, max), FrontierSWE (max),
  matsonj's Connections (thinking off), hex.tech's data bench.
- **New**: Simon Willison's pelican sweep, pelican-bicycle-sigma (five efforts with token counts), two Qiita tests by
  kai_kou (classification; reading checks across efforts), RuneBench, Plotly's data-analytics bench, AIBenchy.
- Haiku 5.5's prices are tiered: above 100K prompt tokens every rate is five times higher. Costs a source computed
  from tokens × the lower tier when its prompts may exceed 100K carry the flag `price-tier-unclear`.

## The fit after the nineteenth pass

Both axes converged at the first attempt: quality R̂ 1.0033, bulk ESS 3004, no divergence (966 s); cost R̂ 1.0034, ESS
1289, no divergence (598 s). **The picks do not move**: grunt work Sonnet 5.5 low, everyday tasks Sonnet 5.5 medium,
advanced reasoning Opus 5.5 high, cutting-edge thinking Opus 5.5 xHigh; the crown stays Sonnet 5.5 high (2.9× cheaper
than the price trend, 3.0× before). Expected scores move by less than half a point (Opus 5.5 max 75.1 → 75.2 %, Sonnet
5.5 max 73.3 → 73.5 %, Fable 5.1 max 70.3 → 70.5 %, Haiku 4.5 39.7 → 39.5 %); Opus 5.5 max costs 18× the cheapest
couple (17× before). The tank_ai rank rows stay inactive (`#`): a rank is ordinal, as decided in the second salvo.

## Nineteenth pass: Opus 5.5 and Sonnet 5.5, and the sites that block the server

Twelve search agents (eight Sonnet, four Opus), 5 Oct 2026, on narrow axes centred on Opus 5.5 and Sonnet 5.5: papers since
1 Oct (the 1,505 arXiv submissions of 1–5 Oct read in full, 160 revisions, OpenAlex/Zenodo), result files (Hugging Face,
GitHub pushes since 1 Oct, Sourcegraph for the hosts `gh` does not search), English and non-English posts since
30 Sep, and the held sources that had one 5.5 model or none (142 re-read). Four routes opened sites that every earlier
pass found blocked: Reddit through the arctic-shift archive, Bluesky through `api.bsky.app` paged by date windows,
Medium through a reader mirror, code hosts through Sourcegraph. Every number was then re-derived from the saved evidence
by eleven verifier agents that had not done the search (scripts parsing the JSON, CSV, SQLite and HTML; images re-read),
and the main session re-checked the headline values. **242 → 277 sources, 723 → 810 benchmarks, 4490 → 5013
measurements.** Opus 5.5 rests on 793 measurements in 435 benchmarks from 154 sources (631, 349, 119 before), Sonnet 5.5
on 517 in 272 from 90 (430, 219, 69). Fit not rerun.

- **Effort ladders.**
  - *Argo-Bench* (arXiv 2610.02122, 210 enterprise data-agent tasks): Opus 5.5 and Sonnet 5.5 at low, medium, high and
    extra-high (Table 10), with Sonnet 5 and Haiku 4.5 and the cost per task at each model's highest effort (Table 2).
  - *UGI-Leaderboard* (Hugging Face): writing, UGI and world-model scores of eight Claude models at every effort the
    board gives ("(adaptive, effort=…)"), Opus 5.5 low → max among them.
  - *merc-bench*: the re-pricing that the eighteenth pass left out is merged; core-10 re-read whole at HEAD 5e09655
    (Sonnet 5.5 low → max enters; every cost moves; the cost of one run re-computed by hand confirms standard prices
    with the cache write at the one-hour rate, 2 × input), and the new hard tier T13–T15 as one group per task.
  - Towards AI's internal writing Elo (three board versions found on Reddit, one group each: two printed, one
    digitised and checked against the two costs its author prints), oubakiou's Godot game (Opus 5.5 low → max), the
    Synthorai article of 30 Sep (Sonnet 5.5, Sonnet 5 and Opus 5.5 at six settings), kenji_harada (Opus 5.5 low,
    medium, high against Opus 5 and Fable 5.1), retort exp-79 (Opus 5.5 isolated) and exp-83 (ATDD skill), a pelican
    drawn at three efforts.
- **Cross-model, new boards.** 4DCodeBench, DAYJOB, Law and Order (one group per method), EditHero, two Zenodo reports;
  llm_chess (Elo and cost per game of 25 Claude couples), lechmazur's short-story, debate and Connections boards,
  RedlineBench, pxpipe, chaoscypher, llm-stats arenas, pokebench (turns stored negated), kaloyan's Blender scenes,
  Blueprint-Bench 2 (read from the SVG), messy-docs, tinyworld, a Godot mine cart, brinvik, morinokenjin (one group per
  task), fable-workflow-skill, OpenAgents' registered factorial (pass at the first attempt; the final attempt passes
  everywhere), retort exp-79 against exp-80 (Opus 5.5 against Fable 5.1 where task, language, prompt and effort match).
  *Graphite AI Tells* in three groups (divergence and tell count negated, mannered-prose score as 100 − score; the
  em-dash ratio has no better direction and is left out). *humanwill* false-refusal rate on legitimate security
  questions, stored as 100 − rate (the search report had it inverted). *Epoch Capabilities Index*, declared a composite
  of the held groups it aggregates (its rows carry no effort and stay out of the fit).
- **Snapshots replaced.** LMArena text, webdev, agent, vision, document and search from the arena's own Hugging Face
  dataset (2 Oct; Sonnet 5.5 enters four boards), OpenRouter GPQA and τ²-airline (Sonnet 5.5 enters), WeirdML v3
  (Sonnet 5.5 xhigh), aipricing.guru (run of 4 Oct), featherbench (Sonnet 5.5 high), aimultiple text-to-SQL.
- **Corrected.** MarginLab's Opus 5.5 high was one day (72.34 %); pooled over 24–29 Sep it is 75.62 % (214 of 283).
- **Not admitted.** Behavioural measures (Drone-Bench cheating, HoneyBench reward hacking, HEXACO self-reports);
  chosai_1968's thinking tokens and times (no cost, no score that differs); quota percentages; a Reddit horse whose
  numbers exist only as commenters' readings of a video; restatements of Anthropic and Artificial Analysis (Bluesky,
  kingy.ai, aireiter, Vellum); dyad's "new" totals (the sum of rows already held).
- **Still unreachable.** OpenCompass, Zhihu, Scale SEAL, Kaggle Benchmarks (JavaScript or anti-bot pages; no browser
  was used), X.

## The fit after the eighteenth pass

Both axes converged at the first attempt: quality R̂ 1.0008, ESS 7417/7225, no divergence (876 s); cost R̂ 1.0023, ESS
1571/1814, no divergence (526 s). The price trend's slope stays at λ 0.149. Expected scores move by less than a point
(Opus 5.5 max 75.0 → 75.1 %, Sonnet 5.5 high 67.0 → 66.5 %) and costs ease slightly (Opus 5.5 max 19× → 17×).
**Haiku 4.5 joins the frontier**: it is now 0.3 % cheaper than Sonnet 5.5 low, a gap well inside both intervals (±13 %),
and as the frontier's weakest couple it pulls the two lower tier targets down (grunt work 56.6 → 41.1 %, everyday
tasks 62.9 → 51.3 %). Picks: grunt work Sonnet 5.5 low, everyday tasks Sonnet 5.5 medium, advanced reasoning Opus 5.5
high, cutting-edge thinking Opus 5.5 xHigh; the crown stays Sonnet 5.5 high (3.0× cheaper than the trend). The rule is
applied as written; a frontier end that is not credibly cheaper than the couples above it was discussed and left for
later.

## Eighteenth pass: Opus 5.5 and Sonnet 5.5

Six Opus agents, no time limit, 1 Oct 2026, on six axes centred on Opus 5.5 and Sonnet 5.5: research papers (a
full-text sweep of about 6,400 arXiv papers submitted since 21 Sep), coding-tool vendors, result files on GitHub,
non-English sources, and two halves of the 138 sources already held that had measured recent models but not both 5.5
models at two efforts. Every number was re-derived from the saved evidence by a second agent or by the main session
(scripts that parse the saved JSON, CSV and HTML; images re-read), with spot re-computations of the effort ladders.
**205 → 242 sources, 636 → 723 benchmarks, 4073 → 4490 measurements.** Opus 5.5 rests on 631 measurements in 349
benchmarks from 118 sources, Sonnet 5.5 on 430 in 219 from 68. Of the 447 new rows, 259 carry a stated effort (121 of
them Opus 5.5 or Sonnet 5.5); the others are at the default effort and stay out of the fit.

- **Effort ladders.**
  - *Hex DataBench* (100 analytics tasks): Opus 5.5 low → max, score, cost and tokens per task. Its scores fall on a
    grid of 1/200 against 1/300 for every other row, so it was run separately, possibly after the 17 Sep judge
    recalibration: it is kept in its own group, apart from the full ladders of Opus 5, Fable 5.1, Fable 5, Opus 4.8 and
    Sonnet 5.
  - *TaxCalcBench TY25* (50 returns, with and without web search): Opus 5.5 and Sonnet 5.5 at five efforts with five
    other models; the harness's own effort names map to the API's one rung up (`config.py`: lobotomized → low …
    ultrathink → max). Strict-correct rate re-counted from the 3,178 per-case files; cost the harness's list-price
    estimate.
  - *retort exp-77* (Python and Go): Sonnet 5.5 low → max on the tasks of exp-74 (Opus 5.5); *exp-78* (agent isolated
    from the host configuration) in its own groups.
  - *renchris* review corpus: Sonnet 5.5 low → max with Opus 5.5, Opus 5 and Fable 5.1 re-judged in the same pass;
    a synthesis probe (Sonnet 5.5 medium → xhigh, Opus 5.5 xhigh; Opus 5.5 among the judges).
  - Shorter ladders: The Endless Exam (Opus 5.5 and Fable 5.1, medium and high), Supabase evals, ParseBench (Opus 5.5
    low, high, default), the NAV Copilot review suite (Opus 5.5 low → high; Copilot units, not dollars), BVB, Bito,
    minilab, Convex (medium, three experiments), zenn-uhyo round 18 (Sonnet 5.5 high and max).
- **Cross-model, new boards.** KlinikeBench, FinancialAuditBench, ClerkBench, RoboDojo, LibraryDesignBench, EnigmaForge
  (refusals make four rows lower bounds), AutoBCI, DexHoldem; Clerk, Tinybird, Browserbase HardBench, Next.js and Nuxt
  evals, AIMultiple text-to-SQL, WeirdML v3, Braintrust MathTutorBench, kernelbench MEGA, ReLE (Chinese, total and
  eight domains, cost in yuan), ChronoBay, bangla-llm-bench, 34bench, PM-LLM-Benchmark v3, Connections, Agents on
  Guren, LegalForecastBench (Brier score stored as 100 × (1 − Brier)), vercel/eve CI, Anthropic's max_tokens chart
  (score only: the two models' costs are priced differently), and personal benchmarks in Japanese (cost-only where
  every model passed every test).
- **Snapshots replaced.** LMArena Agent (Opus 5.5 high enters) and minebench, from boards updated 30 Sep;
  aipricing.guru's newer run.
- **Corrected.** Deloitte's Opus 5.5 row is at the lowest effort ("Even at its lowest effort setting"), not default;
  FrontierSWE re-scored Fable 5.1 and Fable 5, and its own Sonnet 5.5 row replaces the system-card stand-in.
- **Not admitted.** merc-bench's re-pricing (an unmerged branch whose absolute costs differ from the held run);
  behavioural measures (cheating and pressure-fold rates); relative-only partner quotes; self-routed production
  telemetry; Vidi spec-bench (the Sonnet 5.5 run is unfinished); token counts without cost or score (Balyasny, Base44).

## The fit after the sixteenth and seventeenth passes

The first fit converged on the cost axis (R̂ 1.002, no divergence) but not on quality: R̂ 1.005 with 4 divergences and a
bulk ESS of 388 (criterion 400); the extension loop stops on any divergence. The quality sampler's target acceptance
went from 0.85 to 0.9 (a smaller step; the model is unchanged) and the refit converged: quality R̂ 1.005, ESS 462/725,
no divergence, 685 s; cost R̂ 1.002, 449 s. **The picks do not move**: crown and grunt work Sonnet 5.5 medium (5.0×
cheaper than the price trend), everyday tasks and advanced reasoning Sonnet 5.5 high, cutting-edge thinking Opus 5.5
high. Expected scores shift by about one point (Sonnet 5.5 medium 60.9 → 59.6 %, Opus 5.5 max 75.7 → 75.0 %, Haiku 4.5
37.2 → 38.9 %); Sonnet 5.5 max no longer reaches Opus 5.5 max within the uncertainty (73.4 against 75.0 %).

## Seventeenth pass: the boards drawn in the browser, and four new axes

Nine Sonnet agents with 12 minutes each, 30 Sep 2026. Four took the 43 JavaScript leaderboards of the sixteenth pass's
lists that looked current (their data found behind the page: bundles, embedded payloads, JSON files, the repository
behind a github.io page); five searched new axes: InferenceBench and the last 48 hours on Opus 5.5 and Sonnet 5.5, other
directories of leaderboards, coding-agent vendors, September arXiv papers, companies' own evaluations. Every number was
re-read from the saved sources. **192 → 205 sources, 622 → 636 benchmarks, 4015 → 4073 measurements.** Opus 5.5 rests on
530 measurements in 268 benchmarks from 78 sources, Sonnet 5.5 on 353 in 176 from 43.

- **Admitted.**
  - *NonoBench* (30 nonogram puzzles): puzzles solved at every effort for Opus 5.5, Sonnet 5.5 and Fable 5.1 (low to
    max), Opus 4.5 low/high, Sonnet 4.5 without and with reasoning; the total cost of the 30 puzzles for each model's
    best configuration.
  - *InferenceBench* (agents tuning LLM inference serving in Claude Code): geometric-mean speed-up over PyTorch, one group
    per benchmark prompt (v1.0.1, which holds Opus 5.5 at max, and v1.0); an older Claude Code build of Opus 4.7 superseded
    on the board is left out.
  - *arXiv 2609.13463* (root-cause attribution on TRAIL, Claude Agent SDK): Opus 4.8 and Sonnet 5 at low, high and max,
    Fable 5 at default, weighted F1 at turn 4 and cumulative cost per trajectory, read from the vector coordinates of
    figures 4 and 5 (the points the text states agree to the third decimal).
  - Older models, no 5.5: *EQ-Bench 4* (Elo), *EvoClaw* (score and total cost, current board v1.0.2; the 1M-context and
    OpenHands rows left out), *SecLens* (score and cost per task), *SCBench* (strict solve and cost per checkpoint),
    *IMProofBench*, *MM-DeepResearch-Bench*, *Labelbox Implicit Intelligence*, *Claw-Bench V1*, *CL-Bench*, *BIRD*,
    *Claw-Eval-Live*, *SWE-bench-Live Go (AMI Agent)*.
- **Not taken.** benchlm.ai and kingy.ai restate Artificial Analysis; Devin's posts restate FrontierCode (already in with
  every effort); avenox's launch-night builds give one model per task; Cloudflare's benchmark holds one Claude model;
  Scale's PRBench board is behind a bot check; arXiv 2609.27571 compares on a single failed task; the companies' blogs
  (Harvey, GitLab, Datadog, Arize, …) test pre-5.5 models or announce availability only.

## Sixteenth pass: the sources cited by the comparison sites

A list of comparison sites (github.com/metaory/awesome-llm-leaderboards, 27 sites, read 30 Sep 2026) was read for the
measurements it leads to. Its sites measure nothing themselves: 13 are price tables and calculators, 9 aggregators
that restate Artificial Analysis or the publishers' own figures (whatllm, benchlm and llm.ing say so), OpenCode's data
page is usage telemetry (tokens and cost per session on each user's own tasks, no Claude model), and Artificial
Analysis, LiveBench and LMArena WebDev are already in. The ~1 060 links they cite were then checked against the
data file: every Claude-specific repository and article among them was already in (effort comparisons, Box, FutureSearch,
CursorBench, Rails, tuabench, …); the rest are benchmark code repositories and model makers' announcements.
**185 → 185 sources, 548 → 551 benchmarks, 3758 → 3782 measurements** (lmarena.ai was already a source). No Opus 5.5
or Sonnet 5.5 row: the three boards closed their votes before enough 5.5 battles.

- **Admitted.**
  - *LMArena Document* (`lmarenadocument`, 14 rows), *LMArena Vision* (`lmarenavision`, 17 rows) and *LMArena Search*
    (`lmarenasearch`, 10 rows): the three arenas not yet taken beside Text, WebDev and Agent. Elo, score only; each
    page's default board (Document and Search without style control, vote cutoffs 13 Sep and 24 Aug; Vision with style
    control, cutoff 28 Sep). Effort read from the model key as on the Text board (`-thinking` → `default`, the same key
    without it → `nothink`, `-high`, `-max`, `-thinking-16k/32k` → `think-16k/32k`), flagged unconfirmed. On Search
    every model runs with the arena's search tool (key suffix `-search`, flagged) and carries no effort (`default`),
    except Fable 5 at `high` by its display name. Claude 3.5 and 3 keys are not taken (no couple of the catalogue).

### Sixteenth pass, second half: the other lists of leaderboards

Eleven more lists were read the same day (SAILResearch/awesome-ai-leaderboard, onejune2018/Awesome-LLM-Eval,
wgwang/awesome-LLM-benchmarks, BenchGecko/awesome-llm-benchmarks, git-git-hurrah/awesome-llm-leaderboards,
johntron/awesome-ai-leaderboards, gray311/awesome-agentic-benchmarks and four smaller ones): 1 778 links, 383 domains
absent from the data file. Each page was fetched and searched for the recent Claude models; the eleven boards that
named them went to four Sonnet agents (12 minutes each; they stopped after two to five), and every number was re-read
from the saved sources before admission. **185 → 192 sources, 551 → 622 benchmarks, 3782 → 4015 measurements.** Opus
5.5 rests on 524 measurements in 266 benchmarks from 76 sources (484, 229, 74 before), Sonnet 5.5 on 348 in 175 from 42
(335, 164, 41).

- **Admitted.**
  - *Mercor* (mercor.com/apex, one page payload): its four APEX boards (APEX-v1, APEX-SWE under two harnesses,
    APEX-Agents, APEX-Accounting; pass@1, Opus 5.5 and Sonnet 5.5 at medium and max), ten "Mercor-extended" boards
    (public benchmarks extended with Mercor's own held-out tasks) and twenty open-source benchmarks "independently
    evaluated by Mercor" (HLE, SWE-bench Verified, SciCode, GDPval, ProgramBench, …). Score only; effort from each
    row's own field; the extended and open-source cards show their top five models only (flagged). Epoch's
    re-publication of APEX-Agents stays out: this is the primary.
  - *MathArena* (matharena.ai, 43 competition tables): accuracy with its 95 % CI and the average cost of one run on
    one problem, four runs per problem, mean tokens; 32 tables with two Claude couples or more. The four "overall"
    tables are declared as composites of their component competitions (their own columns), so that a couple measured
    on a component leaves the overall out. The ⚠️ mark (model released after the competition) is kept as a flag.
    Opus 5.5 at high on the May, June and August ArXivMath and BrokenArXiv tables.
  - *SenseBench* (word-sense disambiguation, lexEN v1): accuracy and cost per million items, one group per prompt
    set (p001–p003; p004 holds a single Claude couple). Haiku 4.5 "(low)" is kept under `req-low`; the Fable 5 row
    with an Opus 4.8 fallback is flagged. The agent read the cost as a whole-run cost; the column says "Cost / M items".
  - *YC-Bench* (final net worth after a simulated year, mean of three seeds), *JobBench* (rubric score, OpenCode),
    *PinchBench* (average score and cost over each model's submissions), *DigBench* (games beaten, two harnesses):
    older models only, no effort stated (`default`).
- **Not taken.**
  - *FrontierBench* is the official Terminal-Bench 4.0 board, already in as `tb40` (the same thirteen rows).
  - *Prophet Arena*: its Claude forecasters were scored on different events (Opus 5.5 on 18 over three days, Fable
    5.1 on 2 050), so they did not answer the same task.
  - *InferenceBench*: the Opus 5.5 (Max) run is described in the text, but the board is drawn in the browser and its
    numbers were not found.
  - The 242 JavaScript pages with no Claude name in their HTML were not reached by the agents.

## The fit after the fourteenth and fifteenth passes: a trapped chain, pre-fit checks

**What happened.** With the new sources the quality axis stopped converging: nutpie ran 35 minutes for R̂ 2.83, the
CmdStan restart 8 more for R̂ 1.016. A three-minute fit (4 × 500 + 500) reproduced it. Two chains out of four sat in a
region where the spread of the groups' gains (s_g) reached 4–6, a few groups became near-perfect discriminators and
Haiku 4.5 went to θ −28; their log density was −905 and −3385 against −510 for the two others: not another
explanation of the data but a trap. nutpie starts every chain at random in (−2, 2) on the unconstrained scale and
ignores given starting points (checked in its source: `init_mean` is not passed to Stan models), so s_g started
anywhere in 0.14–7.4; the new data made the funnel of large s_g easier to fall into. Not the cause, tested in short
fits: dropping the new Haiku rows, a τ shared by all couples, a narrower prior on s_g.

**What changed.**
- *Writing of the model:* s_g is sampled on its log scale with its origin at a plausible value (log s_g = −0.5, unit
  0.5): same prior, same density; random starts now fall around s_g 0.2–1.6. Short fit R̂ 2.8 → 1.10.
- *Pre-fit checks* (`model/precheck.py`, run by `model/fit.py`): a score beyond its label's bound stops the run
  (two found and rewritten on their labels' scale: `nnrlog-game` 100/50 → 2/1 of 2, `forgep2` 100 → 10 of 10); the
  same runs under two metrics are reported (same cost within 1 % on 3 shared couples or more, republications
  already recognised aside; one report, `ctala`/`ctala-cc`, whose costs are list-price assumptions, not duplicates);
  a fraction above 1 is reported (KernelBench); a 3-minute smoke fit must reach R̂ ≤ 1.5 before the full fit.
- *Tried and withdrawn:* reading a score at 0 % or 100 % as censored ("at least the value half a step inside the
  bound"). It kept every couple's order, moved the top couples' θ by 0.1–0.35 (intervals ±0.4–0.8) and the scores by
  0.2–0.5 point, and made the quality axis 2.5 times slower (27 min against 9).

**Fit of 30 Sep 2026** (smoke 1.14; cost 472 s, R̂ 1.002, ESS 3158; quality 624 s, R̂ 1.009, ESS 410; no
divergence). Picks before → after the two salvos:

| | before | after |
|---|---|---|
| Crown | Sonnet 5.5 high, 4.3× cheaper than the trend | Sonnet 5.5 medium, 5.0× |
| Grunt work | Sonnet 5.5 high | Sonnet 5.5 medium |
| Everyday tasks | Sonnet 5.5 high | Sonnet 5.5 high |
| Advanced reasoning | Opus 5.5 medium | Sonnet 5.5 high |
| Cutting-Edge thinking | Opus 5.5 high | Opus 5.5 high |

Sonnet 5.5 xHigh joins the frontier and Sonnet 5.5 max comes within reach; Haiku 4.5 and Opus 5.5 low leave it.

## Fifteenth pass: Opus 5.5 and Sonnet 5.5, fourth salvo

Five Sonnet agents with a 12-minute budget each (leaderboards, GitHub and Hugging Face, English, Japanese, other
languages), 30 Sep 2026; each stopped after two or three minutes and was resumed once with an absolute end time.
Every number was re-read at its source; the agents' "new" Vals boards were already in, and their draft Epoch list
was redone from the archive itself.
**172 → 185 sources, 491 → 548 benchmarks, 3435 → 3758 measurements over the two salvos** (fourteenth and
fifteenth passes together, counted as the page counts them). Opus 5.5 rests on 484 measurements in 229 benchmarks from
74 sources (432, 184, 60 before), Sonnet 5.5 on 335 in 164 from 41 (280, 122, 29).

- **Admitted.**
  - *Epoch AI's own evaluations* (benchmarking-hub archive, read 30 Sep): fifteen benchmarks with effort in the
    model-version suffix — FrontierMath (tiers 1–3 and 4, v2 and v1), GPQA Diamond, OTIS mock AIME, EBR-Bench,
    furniture assembly, MirrorCode, mystery game puzzles, chess puzzles, SimpleQA Verified, SWE-bench Verified,
    MATH level 5, Erdős problems. Score only. Suffix `_none` is `nothink`; a thinking budget (`_16K`, `_32K`) or no
    suffix stays out of the fit. The archive's `_external` files re-publish other boards and are not taken.
  - *Vals Index*: recomputed on 29 Sep with the older models dropped; the six current models move to `valsindex3`
    at the new values, the four older ones stay in `valsindex2` as the 27 Sep version.
  - *BullshitBench v2*: the group was a quote of the board in a claude-code issue; it is now the primary leaderboard
    (petergpt/bullshit-benchmark, 28 Claude couples, Opus 5.5 and Sonnet 5.5 at `low` and `max`), whose values have
    since been re-graded.
  - *Dyad app-builder* (three apps, six Claude models at Dyad's default `medium`, composite score and cost),
    *ibragim.dev* personal coding evals (Pi and Claude Code harnesses, efforts on the board, 10 tasks × 3 runs),
    *uhyo*'s React proficiency (13 specs × 3, judge pinned to Sonnet 4.6), *KernelBench* CUDA problems (fraction of
    hardware peak, which can exceed 1: read as is), *LMArena Text* (Elo), *Akita* v4 (Rails app with planted
    sabotages; effort not stated, so out of the fit).
- **Not admitted.** Usage-log analyses (ai_arai_ally, hacklog_stealth's re-pricing), a before/after where model,
  effort and app version changed at once (tenpachi), noxaudit (finding counts, effort not stated), Driftproof (Claude
  Code's default effort), single-model posts, and restatements of the launch figures in every language searched.
- **Found empty.** Aider, SimpleBench, Toolathlon, tau-bench, GDPval, BrowseComp, HLE, Vending-Bench, SWE-Lancer,
  BFCL, LiveCodeBench Pro, OpenCompass and SuperCLUE (rendered in the browser only), Hugging Face.

## Fourteenth pass: Sonnet 5.5, third salvo

Five Sonnet agents on narrow axes, 30 Sep 2026 (two leaderboard lists, GitHub and Hugging Face, the English web,
the non-English web), each resumed once when it stopped after two or three minutes. Every number below was re-read
at its source before entering the data file; several agent drafts were corrected (tables read from the articles'
images, efforts taken from the configuration, groups split by task).
Counts and effect: see the fifteenth pass, fitted together.

- **Admitted.**
  - *bug-hunt-bench*: Sonnet 5.5 is now a mean of three runs on all five rungs, like Opus 5.5 (tokens averaged
    from the repo's per-run metrics, which reproduce Opus 5.5's 346,678 exactly); the single `max` and `xhigh` runs of
    the twelfth pass were the first of those three and are replaced, not added.
  - *LMArena WebDev* (Code arena, Overall): a new score-only group, Elo with no cost; effort read from the arena's
    model key (`claude-sonnet-5-5-high`, `claude-opus-5-max-webdev`…), flagged unconfirmed. Five couples enter the
    fit; the thinking/non-thinking keys of older models are kept as `default`/`nothink`.
  - *Zapier AutomationBench*: the board now lists Sonnet 5.5 `xhigh` and `max` (36.83 %, \$0.48; 44.75 %, \$1.14);
    they replace the system-card digitisation of the same runs (36.9 / 44.7); `low`–`high` stay digitised.
  - *kamui/code-review-bench*: two groups where Sonnet 5.5 and Opus 5.5 ran the same skill snapshot on the same
    12 PRs × 3 trials at `high` (/ce-code-review, /thermo-nuclear review): recall and cohort cost. The built-in
    `/code-review` arms are not comparable (Sonnet 5 ran another built-in prompt; the Opus 5.5 baseline covered 10
    PRs, its gap runs have no cost).
  - *AI for Mortals* (Pat Simmons): five Claude Code `/goal` builds at `high` for Sonnet 5.5, Sonnet 5, Opus 5.5 and
    Fable 5.1, cost and tokens per build; no numeric score.
  - *note.com renkon40*: eight personal tasks, Sonnet 5.5 (`high`/`xhigh`/`max`) against Opus 5.5, blind AI judges,
    costs at list price — both tables read from the article's images; Opus 5.5's 3-minute slides (an earlier chat
    work) and its homepage with a skill (the others ran without) are kept as inactive rows.
  - *note.com claudecode_lab*: an invoice check, Sonnet 5.5 and Opus 5.5 × `low`/`medium`/`high`/`max`, 7/7
    everywhere (saturated, cost kept).
  - *qiita yama3133*: five tasks across five models; Sonnet 5.5 and Opus 5.5 at `medium`, the others at their
    Claude Code default (`default`, which is `high` for Sonnet 5 and Opus 5 in 2.1.284).
  - *qiita dahatake*: a spreadsheet engine and a SQL engine (two prompts) in GitHub Copilot CLI at `medium`, three
    runs each, hidden tests; cost in Copilot credits.
- **Already in.** ObviousBench PR #39 (Sonnet 5.5 entered from the PR's earlier head on 29 Sep; unchanged at
  `bb435cb`, still unmerged); the six Vals boards and the AA effort pages an agent reported as new.
- **Not admitted.** Driftproof report 013 (every arm at Claude Code's default effort, scores as ranges); an
  avenoxai repo of creative builds without a score; a Chinese case study quoted without its author.
- **Found empty.** ARC Prize, Epoch, LiveCodeBench, Kilo, OpenRouter, SimpleBench, Aider, Terminal-Bench (2.1, 4.0),
  SWE-bench, swe-rebench, DeepSWE, OSWorld, Sonar (which has added Opus 5.5, not Sonnet 5.5 yet), Hugging Face;
  SEAL, aipricing.guru and marginlab unreachable; restatements of the launch figures in English, Japanese, Chinese
  and Korean.

## Method change: the display without a reference couple, decided on the latent scale

**Why.** The page divided every value by a reference couple (Opus 5 @high = 1.00), and several display choices leaked
into the picks: the quality axis was a symmetric log around that couple's quality (constant 0.045), and the price
curve, the tier targets and windows and the crown measured quality on it; the price curve was pulled toward the
frontier by weights 1 − d/d_max that depended on the farthest couple; the tiers added a bonus of up to +20 % that
saturated within one window width and acted as a step, and tilted cost by hand-set exponents γ = 1.20 … 0.80; the crown
was a knee along the frontier, which moves when a neighbouring rung is added.

**What** (`docs/DISPLAY-METHODOLOGY.md`).
- *No reference couple.* Cost is a multiple of the cheapest couple shown; quality is the latent quality θ, labelled
  with the expected panel score it predicts (the fit now publishes θ per couple and the panel curve θ → score).
- *Every decision on the latent scale* (log cost, θ); the display scale only draws: linear in θ, compressed three times
  below the weakest tier target (the models short of today's level grouped at the bottom).
- *Frontier with the intervals.* A couple is within reach of the frontier unless another beats it on both axes with
  probability 0.84 or more; the couples within reach are the candidates of every pick.
- *Price trend* over every couple, the trend of the models: ln cost = a + λ·θ, effective-variance weights.
- *Tiers.* Targets between (1 − e)·min + e·max and (1 − e)·max + e·min of the frontier's θ, e = 0.05; score = window ×
  e^(λθ) ⁄ cost: a smooth reward for quality above the target, no bonus constant, no γ; cost weighed in ratios, as
  people perceive prices (Weber–Fechner; a power 0.88 of cost, from prospect theory's lotteries, was considered and not
  used).
- *Crown*: the couple within reach furthest below the trend.
- *Precision.* Cost multiples to two significant digits: their Monte Carlo error is about 0.3 % (the cheapest couple's
  included), and two decimals on 18× would be noise.

**Before → after** (fit of 30 September 2026, same data; the refit publishing θ: cost 446 s, R̂ 1.0019; quality 527 s,
R̂ 1.0024; no divergence).

| | before (v2026.09.29b) | after |
|---|---|---|
| Crown | Opus 5.5 xHigh (knee) | Sonnet 5.5 high, 4.3× cheaper than the trend |
| Grunt work | Sonnet 5.5 high | Sonnet 5.5 high |
| Everyday tasks | Sonnet 5.5 high | Sonnet 5.5 high |
| Advanced reasoning | Opus 5.5 high | Opus 5.5 medium |
| Cutting-Edge thinking | Opus 5.5 xHigh | Opus 5.5 high |

Price trend λ = 0.108 (one unit of θ costs 11 % more), weighted R² 0.41. Within reach but off the frontier by centres:
Opus 5.5 low, Sonnet 5.5 xHigh, Haiku 4.5.

## Method change: reading precision, and one execution counted once

**Why.** The model had a noise floor per group (the smallest observed score difference / √12) and knew nothing of
how precisely each value had been read. Two consequences showed on the cost axis. Curves digitised off the system
cards, which line up almost perfectly, passed for the most precise sources in the data file, when a digitised value is
by construction the least precise; and the same run printed in two documents, or scored with two metrics, counted as
two sources that agreed to 0.1 % — the fit read that as near-noiseless groups, weighted them heavily and sampled them
slowly (R̂ 1.028 after 13 minutes without the floor).

**What.**
- *Reading precision per value* (`cost_prec`, `score_prec` in the data file, computed by `data/precision.py`): the
  rounding of a printed number; for a digitised value, the chart's resolution times its reading error in pixels plus
  the chart's own error against the number it draws, 0.48 % of the axis span, estimated on the runs printed on two
  charts (identical scores prove the run; their costs differ by 1.6 % RMS). About 2 % on a digitised cost, against
  0.2–0.5 % from a re-reading of one image. The model adds it to each row's variance; the noise floor goes.
- *Evidence, source by source.* 14 Sonnet agents re-measured the 55 digitised charts (tick coordinates, least-squares
  calibration recomputed and checked, re-read points, annotated images), 33 more checked where every non-digitised
  value comes from (printed, primary data file, computed) with verbatim quotes; summaries in `data/precision/`.
- *One execution counts once.* Two rows are the same execution when their values agree within both reading
  precisions plus one unit of the last digit each (a rounding made the wrong way along the publisher's pipeline);
  score and cost must both agree where both are comparable; one run scored with two metrics is one execution,
  recognised by its cost; groups are compared within a benchmark family and within a publisher. Found: HLE with and
  without tools reprinted across the Opus 5, Fable 5, Fable 5.1, Sonnet 5 and Sonnet 5.5 cards, OSWorld 2.1 scored
  twice (partial credit and strict pass) in the Sonnet 5.5 card, DeepSearchQA, AutomationBench (Zapier and the Opus 5
  card), ARC-AGI-2 (ARC Prize and the Opus 4.7 card), the AA index on two pages, OSWorld charted twice — 48 cost rows
  and 68 score rows kept once (2 and 46 before).
- *Costs that were not costs.* Four effort sweeps of the Opus 4.7 and 4.8 cards (`schleeff`, `scsweproeff`,
  `scosweff`, `scodeepqa`) read tokens on a token axis and converted them at one flat price per tier: a flat price
  ignores the input/output mix, which changes with the effort (HLE Opus 4.8 low→max: ×3.9 reconstructed against ×4.7
  measured in dollars on the other cards). The 43 costs leave the cost axis, flagged with their former value; the
  scores stay.
- *Refit.* Each axis is checked as soon as it is sampled: a stuck nutpie chain restarts the axis on CmdStan from the
  last fit's draws, too few effective draws continue the same chains within a 10-minute budget, and an unchanged axis
  is not refitted. Quality draws 4 × 12,000 (ESS 584 against the 400 required).

**Result.** Cost 416 s, R̂ 1.0036, ESS 2,345; quality 557 s, R̂ 1.0024, ESS 584; 16 minutes in all (the cost
axis no longer saturates the tree depth). Crown unchanged, Opus 5.5 xHigh (1.08× the quality of Opus 5 @high for
0.75× its cost, 0.79× before); tiers Sonnet 5.5 high / Sonnet 5.5 high / Opus 5.5 high / Opus 5.5 xHigh (Sonnet 5.5
low / high / high, Opus 5.5 high in v2026.09.29). Quality moves by −4 % (Opus 5.5) to +9 % (Haiku 4.5), cost by −12 %
(Sonnet 5.5 max) to +34 % (Haiku 4.5); Opus 4.7 max costs 18 % more without the reconstructed sweeps.

**Reported, not corrected** (to check at their source): the agents flagged 27 differences between the data file and a source, and ten more on the charts
— digitised points off by more than a marker (Opus 4.8 low on the Fable 5 card's SWE-bench Pro and
FrontierCode Diamond, Sonnet 5 low on Chartography, Opus 4.7 medium on ARC-AGI-2), boards updated since collection
(Vals Corporate Finance, Terminal-Bench 2.1), a HAL score (Opus 4.1: 61.0 against 68.0 %), roundings the wrong way.

**Checks.** Held out (1,708 scores): median error 1.96 points against 4.78 for score ratios, coverage 66 % (target
68 %). Known truth: distortion 0.071–0.091, pairs in the wrong order 0.1–0.8 %, coverage 62–77 %. Without the model
vendor: cost τ 0.988 (median move 2.4 %, largest 14.6 %, Sonnet 5.5 medium), quality τ 0.960 (0.9 %, 3.5 %). The
held-out check took 35 minutes (five full quality fits), beyond the 20-minute salvo; the others stayed within it.

## Method change: the model in Stan, without a reference couple

**Why.** The latent-quality model of v2026.09.29 ran on a hand-written Gibbs sampler and missed the convergence
standard (R̂ 1.062 on costs, 1.017 on qualities). Its intervals were measured against the reference couple, fixed
at 0: every couple carried the reference's uncertainty, the reference had none and its sibling rungs looked narrow.
The ovals drew what one new benchmark would report (noise counted twice) rather than the couple's own uncertainty,
and the value index and the price curve were smeared by the ends of those bands (⅛ each), pulling values toward
parity.

**What.**
- *Stan* (`model/lqm.stan`), sampled by nutpie (quality) and CmdStan (cost), published only with R̂ ≤ 1.01, bulk
  and tail ESS ≥ 400 and no divergence on every parameter; `model/fit-cache.json` carries the fingerprint of its
  inputs and the site refuses a stale or unconverged cache.
- *No reference couple in the fit*: θ sums to zero, the page divides afterwards. Intervals are the couple's own
  (quasi-variances, Firth & de Menezes 2004); the new-source band is still computed and stored. Price curve and value
  index use centres only.
- *Review of the model* (two independent reviewers): groups split by publisher, harness, scale and cost unit;
  composites matched to their documented components (Artificial Analysis v4.3, Vals Index formula, and others);
  the binomial shape of an empirical logit's noise; half-Student-t priors; publisher and task-type effects centred
  within their sets, effects seen in one row left out; the quality read-out integrates unknown effects
  (Gauss–Hermite); Student-t tails and the early-access multiplier estimated.
- *Writing* for the sampler, which leaves the model unchanged (checked on the log density and its gradient): noise
  centred in every group, gain centred from 20 rows, sparse products, `stanc --O1` with `STAN_NO_RANGE_CHECKS`
  (−36 % per gradient).
- *Repository* reorganised into `data/`, `model/`, `site/` and `docs/`, each with its own README.

**Result** (fit of 29 September, before the reading-precision change above): costs 491 s, R̂ 1.0074; qualities
380 s, R̂ 1.0032. Crown unchanged (Opus 5.5 xHigh).

## Method change: a latent-quality fusion model

**Why.** Relative quality was the weighted median of per-benchmark score ratios to the anchor, which assumes every
benchmark is proportional to quality with the same gain. It is not: fitting one free slope per benchmark under that
assumption gave slopes from 0.05 to 4 (10th–90th percentile), about 3 on hard benchmarks (mean score under 30 %) and
0.5 on saturated ones (70 % and above). The median of ratios therefore mixed rulers graduated differently, pulled
couples tested mostly on hard benchmarks away from the anchor, and widened the bands.

**What.** Both grids now come from one model (`gen/lqm.py`, full description in `METHODOLOGY.md`): every metric on
its natural scale (empirical logit for a bounded score, log for money, points and cost, as is for an Elo or an
unknown composite); every group with its own offset, gain and noise; one latent value per couple; publisher × couple,
publisher × model and couple × task-type effects; Student-t noise; early-access runs at a third of the weight;
Gibbs sampling, four chains in parallel, cached by a fingerprint of the data. Quality is shown as the mean predicted
score over the benchmark panel relative to the reference couple, cost as the cost on a task of typical size; the
band is what one new benchmark would report. The reference couple is a display choice.

**What goes.** Score ratios and their weighted median, the √n rule per publisher, the ×0.5 weight of bridged
benchmarks, the 0.5→1 ladder-coverage weight and the Huber band: the model's own information weighting replaces all
of them. Also removed: `ratio-ids.md` and the no-think / default regime tables, which the page no longer showed.

**Tried and set aside.**
- Showing quality as exp(κ·θ), κ the slope at the anchor: the unit depended on the anchor (×3.4 with Haiku 4.5 as
  anchor), so relative values changed with the reference.
- Showing quality as the median, over benchmarks, of predicted score ratios: it extrapolated weak couples to the floor
  of hard benchmarks they never sat.
- Pooling the gains of groups that run the same benchmark. The gains of one benchmark do agree (about ±20 %, against
  more than an order of magnitude across benchmarks), but multiplying two priors on one gain broke the sampler's
  calibration, and pooling gains in metric units breaks the model's affine invariance. Its effect on the grids was
  0.4 % (median), 2.9 % at most. Families remain, to detect republished numbers and to count a benchmark once in the
  display panel.

**Found in the data.**
- `scfrontiercode` mixes the Sonnet 5 card's digitised `score%` with Cognition's `weighted-rubric`: the rubric score
  is a 0–100 percentage and is now read as one. A group whose metrics differ in nature now stops the build.
- `nnrlog-game` (`playable-of-2`, values written as percentages) and `forgep2` (`score/10`, values reaching 100):
  labels contradicted by their values; such groups are read as unknown scales, and the build reports them.
- 46 score rows were counted twice: the same experiment reprinted in two documents, mostly Anthropic system cards
  repeating an earlier card's reference column (HLE with tools, DeepSearchQA, OSWorld). They now count once.
  Two cost rows likewise.
- Sonnet 4.6 `xhigh` is measured by one publisher, through an unverified effort mapping; a couple now needs two
  publishers to be shown.

**Review.** An agent with no context reviewed the method, the code and the data. The sampler was correct; the
display, the band (51 % of observed ratios inside it, 12 % far from the anchor) and the single-publisher couple were
not; the cost gain fixed at 1 was contradicted by the data (per-benchmark slopes 0.6–1.7); the logit clip produced
residuals of −17σ on a 7-task benchmark. All were changed as described above; the band now covers 82 % (quality)
and 80 % (cost) of the observed ratios.

**What moved, same data** (Sonnet 5.5 included). Quality, then cost, relative to Opus 5 @high:

| Couple | Quality before | Quality after | Cost before | Cost after |
|---|---|---|---|---|
| Sonnet 5.5 `low` | 0.75 | 0.81 | 0.08 | 0.11 |
| Sonnet 5.5 `high` | 0.98 | 1.00 | 0.19 | 0.22 |
| Sonnet 5.5 `max` | 1.04 | 1.08 | 1.45 | 1.80 |
| Opus 5.5 `low` | 0.98 | 0.95 | 0.17 | 0.23 |
| Opus 5.5 `high` | 1.07 | 1.09 | 0.45 | 0.48 |
| Opus 5.5 `max` | 1.13 | 1.13 | 1.51 | 2.12 |
| Fable 5.1 `max` | 1.07 | 1.07 | 2.47 | 2.97 |
| Sonnet 5 `max` | 0.79 | 0.89 | 1.10 | 1.08 |
| Sonnet 4.6 `low` | 0.52 | 0.60 | 0.24 | 0.35 |
| Haiku 4.5 | 0.57 | 0.52 | 0.13 | 0.11 |

Sonnet 5 `max` no longer falls below its `xhigh`, and Opus 4.7 `xhigh` no longer below its `high`. One ladder
inversion appears on cost, Sonnet 4.6 `high` 0.70 > `max` 0.69, inside the band. The picks: best overall Sonnet 5.5
`xhigh` → Opus 5.5 `xhigh`; grunt work Sonnet 5.5 `medium` → `low`; everyday Opus 5.5 `low` → Sonnet 5.5 `high`;
advanced reasoning Opus 5.5 `medium` → Sonnet 5.5 `high`; cutting-edge Sonnet 5.5 `xhigh` → Opus 5.5 `high`.

**Checks** (scripts in `gen/validation/`): held-out prediction error 1.9 points (median) against 4.7 for the ratio
baseline; scale distortion on synthetic data with known truth equal to the baseline's where ratios are exact and
about half otherwise; uniform calibration ranks on both axes, with a deliberately wrong prior rejected; changing the
reference couple moves values within Monte Carlo error; removing the largest publisher moves quality by 1.9 % at
most and some costs by up to 13 %.

## Thirteenth pass: Sonnet 5.5, second salvo

Eleven Sonnet agents on narrow axes, 29 Sep 2026, a few hours after the twelfth pass: re-checks of the boards that
did not carry Sonnet 5.5 yet, what the first salvo left aside at AA, Vals and in the system card, new GitHub and
Hugging Face repos, English forums, Japanese/Chinese/Korean sites, tool vendors' blogs, a second look at the repos
already followed, and an audit of every Sonnet 5 cost for a leftover \$3/\$15 price (Vals had one).
**168 → 172 sources, 481 → 491 benchmarks, 3338 → 3435 measurements.** Sonnet 5.5 now rests on 280 measurements in
122 benchmarks from 28 sources.

- **Admitted.** AA payload fields outside the index, score only (Harvey LAB, Terminal-Bench-Science, MLCR, with the
  ladders AA has). The Sonnet 5.5 card's AutomationBench sweep (fig. 8.14.6.A, digitized, its Sonnet 5 and Opus 5.5
  points within 0.3 % of `zapierab`; costs are Anthropic's, computed from Zapier's token counts), FrontierSWE's score
  printed in the card (the board's cache is stale), computingforgeeks' k3s DevOps suite (Sonnet 5.5 `low`→`max`,
  Sonnet 5, Opus 5.5; the snippet the first salvo had seen was wrong). ramen-bench (four models × five rungs, cost
  only, Claude Code's own cost with the known 2.1.283 caveat), MineBench's voxel arena (Elo, measured cost for eight
  of twelve Claude models), note.com nantokanaru_log (Sonnet 5.5 vs Opus 5.5, `high`) and tank_ai's era converter.
- **Held.** tank_ai's two blind-rank tasks (rank of 6, no cost) are kept as inactive `#` rows: a rank is ordinal, and
  the grid reads a score as higher-is-better.
- **Corrected.** `lighthouse-svg` stored a subjective rank (1 = best) as its score, so the grid read Opus 5.5's
  last place as twice Fable 5.1's second: the rank moves to `confound` and the score is left blank, as for
  Willison's ordinal SVGs. `rtk-base`'s Sonnet 5 costs are Claude Code's `total_cost_usd`, and the paper's own
  calibration (sec. 6.1) shows they sit at the \$3/\$15 "standard" rate (the \$2/\$10 "introductory" rate leaves
  +33 % unexplained): re-priced ×2/3 under the eighth-pass rule.
- **Price audit.** 99 groups with a Sonnet 5 cost and no stated price basis: no other \$3/\$15 leftover (54 confirmed
  at \$2/\$10 by code, JSON or exact arithmetic, 27 real billing, 11 without enough evidence either way). One agent read two July papers as
  proof that Sonnet 5 was actually billed \$3/\$15 until mid-July; checked at the source, neither shows it (one
  calibrates against Claude Code's own table, the other never prints the rate), so the eighth pass's reading
  stands: \$2/\$10 was the launch price, the rise to \$3/\$15 scheduled for 1 Sep was cancelled on 10 Aug. Only
  `rtk-base`, whose figures are explicitly at \$3/\$15, changes. The six new Sonnet 5 runs of the Sonnet 5.5 card
  have no stated price basis and are left as they are.
- **Found empty.** Nineteen boards re-read (ARC Prize, LMArena, Epoch, Kilo, OpenRouter, aipricing.guru, marginlab,
  Vals RSI, SEAL, LiveCodeBench, SimpleBench, Aider, Zapier, Terminal-Bench, SWE-bench and Pro, swe-rebench, DeepSWE,
  OSWorld, Sonar): none had added Sonnet 5.5 yet. Thirty-five tool vendors: availability notes or Anthropic's
  figures only (the same partner-kit sentence recurs at GitHub, Snowflake and Lovable). HN has restatements only;
  Reddit is blocked from this host and the X mirrors are down since 15 Sep. The repos already followed have not
  re-run; bug-hunt's Sonnet 5.5 replicates, ObviousBench's PR #39 and merc-bench's PR #5 are still pending.

Sonnet 5.5 (quality / cost vs Opus 5 @high): `low` 0.75 / 0.08, `medium` 0.86 / 0.08, `high` 0.98 / 0.19, `xhigh`
1.09 / 0.43, `max` 1.04 / 1.45. The frontier is Sonnet 5.5 `medium`, Opus 5.5 `low`, `medium`, Sonnet 5.5 `xhigh`, Opus
5.5 `xhigh`, `max`; the page's best value overall is now Sonnet 5.5 `xhigh`. Elsewhere Fable 5.1 `xhigh` cost
2.02 → 1.78.

## Twelfth pass: Sonnet 5.5

Sonnet 5.5 went GA on 28 Sep 2026 at the Sonnet 5 rate (\$2 / \$10 per MTok, cache read \$0.20, write \$2.50 for
5 min or \$4 for 1 h), with the five rungs `low`→`max` (`high` by default on the API, `medium` in Claude Code). Thinking
cannot be disabled: the lowest setting is `between_tools`, filed `nothink`. Five agents (Opus) searched it on
29 Sep: Anthropic's own material, AA/Vals/ARC-type boards, coding and agent boards, the repos and practitioners the
repo already follows, and the open web. **160 → 168 sources, 432 → 481 benchmarks, 2894 → 3338 measurements.**
Sonnet 5.5 rests on 247 measurements in 110 benchmarks from 23 sources.

- **Anthropic.** The launch page carries its four cost × effort charts as CSV in its payload: Terminal-Bench 4.0 joins
  `an55tb40` (the Opus 5.5 series is the same run; Sonnet 5 scores only 3–10 % there, unexplained, flagged). The
  FrontierCode, CursorBench and AA-Briefcase charts restate third-party primaries and are not ingested twice. The
  system card (148 pages) gives eight cost × effort sweeps, digitized and checked against the Opus 5.5 points already
  in the repo (≤ 0.3 % on cost): Sonnet 5.5 and Sonnet 5 join `sc55hlet`, `sc55draco`, `sc55wandr`, `sc55bcad`,
  `sc55osw`, `chartogt`/`chartogn`/`sc55chartq`; new groups for HLE without tools, OSWorld strict, BenchCAD and
  Chartography without tools. Score-only tables at `max`: SWE-bench Pro, Multilingual and Multimodal, TB-Science,
  ProgramBench, OfficeQA (and Pro), Toolathlon, GMMLU, MILU, twelve life-science evals and three health benchmarks
  (PhysicianBench and HealthBench with Sonnet 5.5's labelled ladder). OSWorld's seven unlabelled Sonnet 5.5 points
  are kept as inactive `#` rows (only `max` carries a printed score). The card's OSWorld is v2.1 (files of 10 Sep, same
  configuration as the Opus 5.5 card), so `sc55osw` is relabelled. claude.dev's hillclimbing post adds an Opus 5.5 vs
  Sonnet 5 pair at `low` (`cdhillclimb`).
- **Boards.** Artificial Analysis v4.3 (payload re-read: 252 of 253 repo rows identical) adds the whole ladder to the
  index and its ten components; the GDPval-AA and AA-Briefcase runs were on a pre-release deployment with a
  structured-output bug (launch note 3, card note 21) and are flagged early access. AA's Coding Agent Index has Sonnet
  5.5 `max` first (68.4 %, \$14.19), from an EAP endpoint, flagged. Cognition's FrontierCode JSON (both v1.1 subsets,
  five rungs; Opus 4.6 gap-filled), CursorBench 4.0 (five rungs) and LiveBench (`xhigh`, and `max` held during EAP
  per PR #59; Opus 4.6 and 4.5 gap-filled). Nothing yet on ARC Prize, LMArena, Zapier, Terminal-Bench, DeepSWE,
  swe-rebench, SWE-bench, OSWorld's board, FrontierSWE, Sonar, marginlab or aipricing.guru.
- **Vals re-read.** Twenty-one Vals boards carry Sonnet 5.5 (all at `max` but TB 2.1 at `high`; refusals fall back to
  Sonnet 5 server-side, counts in `confound`). Re-reading them showed that on 27 Sep Vals re-priced its costs while
  every score stayed put: **Sonnet 5 × 2/3 everywhere** (Vals had used \$3/\$15) and Opus 5.5 up by 2–63 %, not
  uniformly. So 24 Vals groups are rewritten from the 27–28 Sep snapshot under their existing keys (old values kept in
  `prev-cost=`/`prev-score=`), rather than added beside the old ones, which would have counted each score twice.
  Along the way: RSI Index moved to v1.1 (four campaigns), CUA-bench's Fable 5.1 cost fell from \$595.9 to \$323.8,
  the archived Vals Index v1.2 has Opus 4.7 at `high` (not `max`) and Opus 4.8 at \$7.52, ProofBench now states `max`
  for Opus 5, and missing Claude models are added (Tax Agent 4 → 10 rows). The other 26 Vals groups match.
- **Repos and practitioners already followed.** vlm-exam (six tasks, `low` and `high`), bug-hunt-bench (`xhigh`, `max`:
  57/105, above Opus 5.5 `max`, at 2.6× its cost), runebench (via OpenRouter, flagged), ObviousBench (six settings, from
  the head of the unmerged PR #39), Simon Willison's pelican (`low`→`xhigh`; `max` hit the 128k cap without an SVG and
  is omitted, as it was for Opus 5.5), Senko Rašić's three games (`xhigh`). Claude Code before 2.1.284 billed Sonnet
  5.5 on the Opus 5.5 table (about 1.2× too high): CLI-reported costs from 28 Sep are flagged.
- **New sources.** Occam bench (18 procedural tasks, three plugin arms, Sonnet 5.5 and Opus 5.5 at `medium`/`max`,
  plus Haiku 4.5 and a Sonnet 5 calibration run), KillSwitch-Bench, two note.com studies (dende2023's SLA function
  `low`→`max`; riku_techlab's relative costs against Sonnet 5), Atomic Agent, a waterslide game and a flight simulator
  (cost only), MrMerkus (saturated), Box's enterprise eval by industry (score only), CodeRabbit (Sonnet 5.5 thinking
  on/off and Sonnet 5 join the Signal group, same frozen 13 cases as the Opus 5.5 post; a 44-PR set, cost only) and
  Qiita suwa_nobu's twelve-model run (no Sonnet 5.5, taken to record it).
- **Corrections.** AA index Opus 5 `low` 40 → 39 (payload 39.35). Sonar gains six Claude models (score only but Sonnet
  5); its Opus 4.7 row held suite totals for tokens and another harness label. ObviousBench's Opus 4.6 `xhigh` row is
  removed: Inspect sent `high` (the author's audit, PR #39). bug-hunt's Opus 5.5 rows priced cache writes at the 1 h rate
  (\$8), not 5 min × 1.25 (flag fixed, costs unchanged).
- **Found empty or restated:** kingy.ai, cyberq, Vellum, orcarouter and some twenty launch articles restate
  Anthropic's, AA's or Vals' figures; arXiv has nothing yet. merc-bench's unmerged PR #5 would re-price its cache
  writes at 2×: `merc-core10` to redo once merged.

Sonnet 5.5 (quality / cost vs Opus 5 @high): `low` 0.74 / 0.08, `medium` 0.85 / 0.10, `high` 0.98 / 0.19, `xhigh`
1.09 / 0.44, `max` 1.04 / 1.54. It takes the bottom of the Pareto frontier from Haiku 4.5 (0.57 / 0.13, now dominated
by Sonnet 5.5 `low`) and its `xhigh` edges out Opus 5.5 `high` (1.07 / 0.45); the frontier is now Sonnet 5.5 `low`,
`medium`, Opus 5.5 `low`, `medium`, Sonnet 5.5 `xhigh`, Opus 5.5 `xhigh`, `max`. Its `max` rung falls below `xhigh`,
as FrontierCode, LiveBench and the card's own notes show (the ladder check flags it, left as measured). Elsewhere
Opus 5.5 `medium` 1.06 → 1.04, Sonnet 4.6 `high` 0.68 → 0.72, and Sonnet 5 `max` cost 1.29 → 1.10 (the Vals
re-pricing).

## Eleventh pass: twelve Sonnet agents, narrow axes and broad sweeps

Eight agents on narrow axes (parked leads, Hugging Face, arXiv cs.SE, arXiv cs.AI/CL/LG, Japan, China and Korea,
Western blogs, new public boards) and four broad sweeps (search queries, citation chasing, older models, task
domains), 27 Sep 2026. **138 → 160 sources, 379 → 432 benchmarks, 2772 → 2894 measurements.**

- **Boards.** SWE-bench's official Verified board (its own `#leaderboard-data` JSON, mini-SWE-agent runs with
  `instance_cost`), LMArena's agent leaderboard (median \$/task), MCPMark's legacy board, aipricing.guru's live
  cost-per-task JSON (six Claude models on 49 tasks, a rolling daily board — an earlier pass had read only its blog),
  marginlab's Claude Code tracker (daily pass rate across six Opus generations, score only), FeatherBench (seven
  Claude models; an earlier pass had rejected it on one saturated cell) and Brood War Bench (a 171-game StarCraft
  round robin; model versions inferred from the date, Sonnet's cost is the page's token estimate).
- **Papers.** VEX-Bench, EffiBench IIV, an API-vs-interface reasoning-budget study (its "low/medium/high" are
  `budget_tokens` 1024/4096/16384, filed `think-1k/4k/16k`), a requirements-quality generational sweep,
  CliffCompaction (its baselines cite other primaries, flagged), MobileCybench (Claude Code, Opus 4.8 vs Opus 5;
  refusals and early access flagged), Scoring Both Directions, a Japanese stroke-order eval, Adobe's Designer-RSI
  (eight benchmarks), FinSheet-Bench and a semantic-layer SQL study.
- **Practitioners and repos.** WhiteKUMALabo's Opus 4.6 effort × difficulty study (the two held rows gain their
  scores) and its Fable 5 vs Opus 4.8 comparison, Qiita suwa_nobu's cache-state cost sweep, NTT Data's compaction
  token counts, Claude Code Camp, jev-effort (Opus 5.5 `high` vs `max`), Simbian's cyber-defense benchmark, Box's
  per-industry Opus 5 → 5.5 accuracy, Vals' web-search board (one couple per search backend), the Terminal-Bench 2.0
  submission corpus on Hugging Face (one couple per scaffold) and retort's exp-75 (Opus 5.5 on thirteen languages
  against Opus 5).
- **Found empty:** Chinese and Korean sites (restatements of vendor numbers, or blocked), translation, tutoring and
  multilingual beyond maths. The session's WebSearch quota (200, shared by all agents) ran out mid-pass; the agents
  continued through direct APIs and fetches, and the cap is now raised for future sessions.

Opus 5.5 rests on 318 measurements in 117 benchmarks from 40 sources and still holds the frontier with Haiku 4.5:
`low` 0.98 / 0.17, `medium` 1.06 / 0.32, `high` 1.07 / 0.46, `xhigh` 1.12 / 0.75, `max` 1.13 / 1.51 (quality / cost vs
Opus 5 @high). Elsewhere no quality moves by more than 0.03 (Haiku 4.5 0.52 → 0.55); the largest cost move is Fable 5.1 `max`, 2.58 → 2.52. The ladder check still flags Sonnet 5 `xhigh` 0.87 > `max` 0.79
and Opus 4.7 `high` 0.82 > `xhigh` 0.80.

## Tenth pass: a third salvo, and the held rows re-read line by line

Eight agents (Opus, low effort) closed the gaps the ninth pass left, then three Sonnet agents turned each report's
corrections into explicit operations (delete, replace, fill) that were applied and checked for duplicate keys.
**118 → 138 sources, 272 → 379 benchmarks, 2084 → 2772 measurements.**

- **Held rows re-derived.** Every github-* group was recomputed from the committed data, every pre-eighth-pass arXiv
  paper re-read, every Vals board re-read from its payload, and the remaining leaderboards (LiveBench's CSVs,
  stet.sh, Databricks, Braintrust, Quesma, Kingy, CursorBench 3.2 via the Wayback Machine) checked. Errors fixed:
  `posttrain`'s two "Opus 4.5" rows were another vendor's model (replaced by the paper's Claude Code results);
  `skillsbench` ran in OpenHands at the highest effort and averaged two conditions into one cost (split in two, `max`);
  `slopcode` and `ceobench` held v1 values that v2 superseded; `tuabench` costs are published in its
  leaderboard JSON; several `tokens_out` columns held totals (tycho-arc3, tobench, stageclaw, predev); coderev priced
  Haiku 4.5 at the Haiku 3.5 rate; ponytail's "Opus" is Opus 4.8 with thinking off; mcptox's Opus 5 and Sonnet 5 ran
  with adaptive thinking (`default`, not `nothink`); vibe-openscad's "bare" runs send no effort (`default`); ctala is a
  rolling board at provider defaults (replaced); Databricks' Opus 4.8 is `high` and its Sonnet 5 cost was at \$3/\$15
  (re-priced). **Braintrust's T25/T50 are context sizes (25K/50K tokens), not thinking budgets**: the group is split
  by context size at `default`, and the `EMAP` alias in `gen/build.py` is gone. Refs pinned to commits throughout
  (tilth to the commit before its author withdrew the table on 19 Sep, flagged).
- **Rows the held sources already had.** retort (Opus 5 ladders from exp-55, Sonnet 5 vs 4.6 vs Opus 4.8, Opus 4.7 vs
  4.8, Fable 5.1), vibe-openscad, ObviousBench and vlm-exam ladders, retroboard's other cells, runebench and bug-hunt
  rungs, Vals boards never ingested (Code Migration, HLAB, ProgramBench, ProofBench, Time Horizon, CUA-bench,
  Terminal-Bench 2.0, Public Benefits v1, AIME, CaseLaw, MedQA, Claude Code harness variants), and LiveBench rows.
- **New sources.** The Rails team's *Agents on Rails* (two stages, public raw runs), Endor Labs' Agent Security
  League, Snorkel's Terminal-Bench+, CodeRabbit's review evals, George Liu's 10-prompt Claude Code suite (Opus 5 vs
  Opus 5.5 at five rungs), Synthorai and CyberQ (Opus 5.5 ladders, list-price estimates), Qiita's coding set, and ten
  repositories: claude-effort-bench, low-or-bust, the Dealwatch orchestration benchmark, claude-code-eco,
  effortmining, wook3024's bench, forge-benchmark, an Opus 5.5 effort comparison, effort-pick, and the weather-card
  benchmark (147 token rows across Claude Code and three Cursor harnesses). Haiku 4.5 runs sent a nominal effort are
  filed `req-<rung>`; runs with a second configuration of the same couple get their own group.
- **Not reached:** Reddit and X (every route blocked), GitLab and Kaggle search (auth), aipricing.guru and
  Brood War Bench (not opened). Unverified and flagged: `vulcanbench3` (values not found in the repo), aa-index4 (no
  archived snapshot matches), the old 24-benchmark Vals Index.

**What moved.** Opus 5.5 rests on 295 measurements in 96 benchmarks from 36 sources, and still holds the whole
frontier with Haiku 4.5 (quality / cost vs Opus 5 @high): `low` 0.98 / 0.17, `medium` 1.06 / 0.32, `high` 1.07 /
0.45, `xhigh` 1.12 / 0.75, `max` 1.13 / 1.51. The older models move most: Haiku 4.5 0.64 → 0.52 in quality, Sonnet 5
up by 0.04–0.10 per rung, Opus 4.8 up by 0.05. The ladder check flags Sonnet 5 `xhigh` 0.87 > `max` 0.79 and Opus
4.7 `high` 0.82 > `xhigh` 0.80.

## Ninth pass: a second salvo, mostly verification

Eight agents (Opus, low effort), 27 Sep 2026: four re-checked held rows against their primaries, four searched
where the eighth pass could not reach. **109 → 118 sources, 250 → 272 benchmarks, 1956 → 2084 measurements.**

- **Anthropic's own pages.** The docs page *Optimizing for cost and intelligence* carries dated internal effort
  sweeps: SWE-bench Pro (478-problem subset, Opus 5.5 low→xhigh), DeepResearch Bench II, a 370-task coding set,
  four Fable 5 research benchmarks and a corpus-defect sweep (38 rows). The claude.dev post *Spending your effort*
  gives Terminal-Bench 3.0 pass rates against median tokens per attempt, from the page's embedded data (74 tasks)
  and from its effort-curve SVG (70 tasks, with Opus 5.5); unlabelled rungs placed by order are flagged, and Opus 5's
  second "max" run (raw `max`, 52.2 %) is left out in favour of the author's effort-120 run. The cookbook's
  cost-optimization notebook adds Opus 5 and Sonnet 5 × low/medium/high (mostly saturated). All three count as one
  publisher with the system cards (`PUBLISHER` in `gen/build.py`), so √n still treats Anthropic as one source.
- **Boards.** The OSWorld 2.0 board's `estimatedCostUsd` is the 108-task suite total — divided by 108 it reproduces
  the held arXiv rows exactly; its Opus 5 ladders (two releases, output tokens) and two step-budget groups join.
  Scale's SWE-Bench Pro V2 (read from the Wayback Machine; the live page is a bot wall), Surface-Evolver-Bench,
  LLMConfBench (arXiv 2609.20666), a Vectorise MCP effort test and a Copilot SVG run from Reddit.
- **Corrections.** OpenRouter's τ²-bench and GPQA boards are rolling means, so all 13 held rows had drifted; they
  are replaced by the 27 Sep snapshot, and Fable 5.1, Opus 5.5 and Sonnet 4.6 join. harnesseval's author re-judged
  the report after 7 Sep: the seven held rows give way to the six current cells (its Opus 5 `xhigh` is gone). Also:
  swe-rebench cache shares filled in, Kilo Bench identified as Terminal-Bench 2.0 under Kilo, renchris scores 7
  briefs (not 9), PetriBench's Haiku 4.5 run, renchris's Fable 5.1 `max`, PlayCode's Opus 5.5 `max`.
- **Verified unchanged:** every Opus 5.5-card number printed in the text against its held row (ArXivMath,
  FrontierCode, Chartography, OSWorld), all arXiv groups checked for newer versions (none adds Opus 5.5 or Fable
  5.1), swe-rebench, Kilo, PlayCode. No Sonnet 5 row beyond the eighth pass's five groups needed re-pricing.
- **Not reached:** LiveBench (JS shell), stet.sh, Snowflake, Databricks, Quesma, Kingy, CursorBench 3.x, the older AA
  groups; Reddit beyond one search (login wall), X, note.com, Qiita, Chinese and Korean sites; GitLab, Kaggle.

Opus 5.5 now rests on 233 measurements in 71 benchmarks from 27 sources (quality / cost vs Opus 5 @high): `low`
0.91 / 0.17, `medium` 1.05 / 0.32, `high` 1.07 / 0.44, `xhigh` 1.13 / 0.80, `max` 1.13 / 1.49. `xhigh` is again its
highest-quality rung, and `low` the best value overall. The ladder check flags Sonnet 5 (`high` 0.78 > `xhigh` 0.77 >
`max` 0.76) and Opus 4.7 (`high` 0.77 > `xhigh` 0.76).

## Re-anchoring on Opus 5 @high

The scale had been pinned to **Opus 4.8 @medium** since the first snapshot, deliberately, so numbers stayed
comparable across releases. Three releases later that couple had become a poor reference: it sat low on the
quality axis (the whole frontier read 1.1–1.5×) and only **28 of 114** benchmarks measure it, so three quarters of
them were normalised through bridges, at half weight. **Opus 5 @high** is measured directly by **60 of 114** — the
best-linked couple in the dataset once Opus 4.7 and Sonnet 4.6 are set aside — and it is Opus 5's default effort,
the baseline Anthropic's own "40 % cheaper" claim for Opus 5.5 is stated against. The frontier now reads
0.87–1.13× in quality.

This is **not a pure rescale**. Which benchmarks are anchored directly, and which are bridged, changes with the
anchor, so the weights change and a few relations move: Opus 4.8 @medium now costs 0.57× Opus 5 @high, where the old
grid had the inverse at 1.55× (0.65×). The residual Opus 5 `xhigh` > `max` quality inversion disappears (both
1.02×) — a side effect, not a goal. The mean cost band is 2.103×. Every anchor mention on the page is generated
from one setting (`GRID_ANCHOR` in `gen/build.py`), so a future move is one line. Sections of this README written
before this change quote the old scale.

The page also gained two display switches, both off by default: **Older models** (Opus 4.7, Sonnet 4.6 — hidden
from every view and fit, exactly as if unmeasured; neither touches the frontier today) and **Tier bands** on the
Quality-vs-Cost chart (each band is the quality range where one usage tier's window outweighs its neighbours;
edges sit midway, in the chart's dilated metric, between adjacent tier centres, and follow the tier sliders).

## Eighth pass: the open network, and a price that never rose

Four parallel sweeps again (leaderboards and vendor boards, preprints, practitioners, public code), 27 Sep 2026,
this time with an open network. Everything found was taken, with its caveats written into `confound` rather than
used as a reason to leave it out: **93 → 109 sources, 199 → 250 benchmarks, 1494 → 1956 measurements**.

- **Leaderboards.** ARC Prize's `evaluations.json` carries Opus 5.5's full ladder (ARC-AGI-2: 70.1 / 87.5 / 93.3 /
  92.5 / 91.7 % for \$0.24 → \$1.85; ARC-AGI-1 scores ≥ 97.5 % flagged `gen5-saturated`, as the held Opus 5 and
  Fable 5 rows already were). **Artificial Analysis was under-read a third time**: each model payload holds score and
  cost per task for all ten index components, and the repo had two; the other seven (Terminal-Bench 4.0, SciCode,
  HLE, GDP-PDF, CritPt, AA-LCR, Omniscience) join as full ladders for Opus 5.5, Opus 5, Fable 5.1 and Sonnet 5, and
  AA-Briefcase is re-read whole (its Elo was re-anchored). AA's new Coding Agent Index (Claude Code harness, max
  only) adds three couples. **DeepSWE**'s live JSON (Datacurve) is the primary behind the Opus 5 card's figure, so it
  replaces the 20 digitized `sc5deepswe` rows; its Opus 5 series is a later run. Vals AI: CyberBench, SkillsBench, a
  whole re-read of EMB (8 Claude entries, not 2), two missed entries, and ten benchmarks never ingested (LiveCodeBench,
  MMMU, CorpFin, LegalBench, MortgageTax, TaxEval, Multimodal Index, SWE-bench, GPQA and MMLU-Pro, the last two cost
  only). Zapier re-published Opus 5.5's ladder with its fallback made explicit (+1 to +2.5 pt, +8 to +13 % cost):
  the new values replace the old. Sonar adds Opus 4.7 `high`. The Opus 5.5 launch page embeds its Terminal-Bench 4.0
  chart as data: three full ladders (`an55tb40`), production safeguards on.
- **Preprints** (eleven): PetriBench, a SWE-bench effort campaign (arXiv 2608.01347), FrontierFinance, OSWorld-Pro,
  τ^τ-Bench, ProgramDistill-300, GameLogicBench, RuBench, Kimi Code Bench 2.0, FuzzingBrain-Bench and BVB (its
  LiteLLM effort mapping and \$3-per-scene cap are flagged). None yet measures Opus 5.5 or Fable 5.1 with cost.
- **Practitioners.** nnakapa's QCD labs on Zenn (three PostgreSQL tasks, ten runs each, CLI-reconciled cost, a
  hidden-test gate): eight ladders across Opus 5, Fable 5.1, Sonnet 5, Opus 4.8, Opus 4.7 and Fable 5, two of them in
  GitHub Copilot CLI. The held `zenn-qcd` rows (lab #27) had the *medium* rung's scores on the *low* rung's costs
  and missed half the ladder; replaced. Simon Willison's pelican gist has Opus 5.5 `low`→`xhigh` token counts.
- **Public code.** MERC (six models × five rungs, n = 2, scores saturated → cost only), renchris's code-review corpus
  (Opus 5.5 low→max with Opus 5 @high in the same session; Fable 5.1 low→xhigh), kaybenleroll's plan review,
  VulcanBench's Fable 5.1 and Opus 5 ladders (fallback share flagged), RampNet's Fable legs, CalorieBench (effort
  `high` sent without thinking, so filed under `nothink`), and `retort49`'s Opus 4.8 and Opus 4.7 ladders, which sat in
  the same database. Corrections: `retort49`'s `tokens_out` held *total* tokens (blanked), RampNet's Sonnet 5 `low` F1
  follows the author's 18 Aug correction (45.6 → 46.3), bug-hunt-bench's Opus 5.5 rows carry the author's own
  not-comparable note, and the seventh pass's refs are pinned to commits.

**Sonnet 5's price.** The \$2/\$10 launch price was announced as introductory until 31 Aug, then \$3/\$15. On 10 Aug
2026 Anthropic made \$2/\$10 permanent. Some producers had already switched to \$3/\$15: both September system cards
(the Fable 5.1 card's Chartography and, read off the figure, the Opus 5.5 card's, whose Sonnet 5 points sit on the
same costs), MERC's runner and the PetriBench token pricing. Those Sonnet 5 costs are re-priced ×2/3 and flagged
(`chartogt`, `chartogn`, `sc55bcad`, `merc-core10`, `petribench`), and `PRICE_OUT` in `gen/build.py` is corrected.
Artificial Analysis, LiteLLM, vercel/eve and every source that states its rate use \$2/\$10.

**What moved.** Opus 5.5 went from 134 measurements in 48 benchmarks to 218 in 67. Its quality falls at both ends
(`low` 0.98 → 0.91, `max` 1.17 → 1.13) and its cost at `high` drops (0.51 → 0.44), so `high` becomes the best value
overall (1.07× for 0.44×) and `max` barely improves on `xhigh`. No single block does it at the ends: removing any
one of the leaderboard, preprint, practitioner, code or launch-page blocks leaves `low` and `max` within 0.01 (the
public-code block alone accounts for `medium`'s 1.06 → 1.02 in that test, before AA's components); the new independent
Opus 5.5 ladders (ARC-AGI-2, Terminal-Bench 4.0, AA's components, renchris) often peak at `high` or `xhigh`. The
effort-ladder check now flags Sonnet 5 `high` 0.78 > `xhigh` 0.74 and Opus 4.7 `high` 0.77 > `xhigh` 0.76; Opus 5's
`xhigh` > `max` inversion is gone.

## Seventh pass: a closed network, and two public repos

Four parallel sweeps (leaderboards, preprints, public code, practitioners), 27 Sep 2026. **This environment's
network policy denied almost every host the pass needed** — arxiv.org, huggingface.co, cognition.com, cursor.com,
vals.ai, artificialanalysis.ai, arcprize.org, tbench.ai, reddit, HN, Medium, dev.to — leaving GitHub and
anthropic.com. Three of the four axes could only read search-engine snippets, which fails the read-the-primary
rule, so they admitted nothing. Leads parked for an open-network re-run: ARC Prize's Opus 5.5 `high` rows
(ARC-AGI-1 98.5 % / \$0.16, ARC-AGI-2 93.3 % / \$0.41 per snippets), Artificial Analysis's new *Coding Agent
Index* (Claude Code harness), two synthorai posts on dev.to claiming measured Opus 5.5 vs Opus 5 runs,
arXiv 2608.02358 (ScrambleToolBench, a Sonnet 5 effort sweep), and vercel/eve, whose CI now targets Opus 5.5
but whose results file does not yet. No Claude model has shipped since Opus 5.5.

The public-code axis re-cloned the known repositories and admitted two, both Opus 5.5 full ladders:

- **retort experiment 74** (`retort74`, `retort74go`): one REST-CRUD task in Python and in Go, n = 3 per rung,
  cost from the CLI's own total. Requirement coverage is 1.0 in all 36 runs, so cost only, as for `retort49`.
  This reverses the second and fifth passes, which dropped exp-74 on both axes under the fyve rule; it is kept
  as its own group (CLI 2.1.280, against 2.1.197 for `retort49`).
  The ladder is a cliff, not a ramp: Python `high` → `xhigh` is 3.9×, `xhigh` → `max` another 3.4×.
- **VulcanBench CII v4** (`vulcanbench-ciiv4`): 23 legacy binary-parity tasks in Claude Code 2.1.280. The rows
  the sweep proposed were wrong in an instructive way: it averaged the harness's `api_equivalent_cost_usd`,
  which prices the token counts at the *requested* model's rates without the cache-write premium (so it differs
  even at `low`, where no fallback fired: \$2.01 against \$1.70) — and the fallback was on. The author's own table
  prices each run from Claude Code's reported total, which includes them; that table is what was taken
  (\$1.70 → \$8.75 per task, monotone). The confound stays on every row: the share of replies written by
  Opus 4.8 climbs with effort, 0 % at `low` to 48 % at `max`, so the upper rungs are a blend. The same card's
  Fable 5.1 ladder was left out — it is judged under an older protocol (v3.4 against v3.15) and priced from a
  different ledger, so it is not a matched-config comparison.

Opus 5.5 `max` cost moves 1.34× → 1.42×; mean cost band 2.303× → 2.23×. Nothing else moves by more than 0.02.

## Opus 5.5, in one line

Opus 5.5 (released 22 Sep 2026, \$4/\$20 per MTok, cache reads \$0.20) **holds the Pareto frontier** with all five
rungs; the only other point on it is Haiku 4.5 (0.11× for 0.64×), cheaper than Opus 5.5 `low` but far below it in
quality. On the current scale (Opus 5 @high = 1.00) its `high` (quality 1.07×, cost 0.44×) beats Fable 5.1 at `max`
(1.09× for 2.70×) within 0.02 in quality for a sixth of the cost, its default `medium` (1.04× for 0.32×) beats Opus 5's
default `high` for a third of its cost, and `max` (1.13× at 1.49×) now adds almost nothing over `xhigh` (1.12× at 0.78×).

| Opus 5.5 (Opus 5 @high = 1.00) | low | medium | high | xhigh | max |
|---|---|---|---|---|---|
| relative cost | 0.17 | 0.32 | 0.44 | 0.78 | 1.49 |
| relative quality | 0.91 | 1.04 | 1.07 | 1.12 | 1.13 |

These values follow the √n per-source weighting (see *Diminishing returns per source*, below). After the eighth pass
Opus 5.5 rests on **218 measurements in 67 benchmarks from 24 sources**.

**Where the numbers come from.** 95 rows across 22 groups, one day after launch. Independent primaries
already carry it: **Cognition's FrontierCode** JSON (both v1.1 subsets — the card's figures 8.4.A/B are read
straight from it, and its medium/max scores match the card's text to 0.05 pt), **Cursor's CursorBench 4.0**
table (Cursor now publishes Opus 5.5's cost itself), **Zapier AutomationBench 1.0.6**, **Artificial
Analysis** (full low→max ladder on the v4.3 index, same build as the rows already held — every existing cost
matches to the cent) — plus its per-evaluation GDPval-AA and AutomationBench-AA ladders —, the **Vals Index**
and Vals' **Terminal-Bench 2.1** (at `high`), **FrontierSWE** (62.33 for \$98.87 a run at `max`), and
**Sonar**'s Java leaderboard, whose metrics JSON carries measured tokens and pass rate on 4,444 tasks for Opus 5.5
at `medium` and `high` beside Opus 5 and Opus 4.8 at `high` (costed at list price, no cache: single-shot
generation). The remaining 55 rows are ten effort sweeps digitized from the
system card, all but three with scores printed on the chart and cross-checked to ≤ 0.07 pt by the y-axis fit:
HLE with and without tools, **ArXivMath** with and without tools, DRACO, **WANDR**, OSWorld 2.0, **BenchCAD**
and Chartography. Two markers hidden under another series were recovered from their visible fragment and flagged.

**Three join decisions.** HLE-without-tools in this card is the *same run* as the Fable 5.1 card's (identical
costs and scores for Opus 5 and Fable 5.1), so Opus 5.5 joins `scf51hlen` rather than opening a second group.
HLE-with-tools, DRACO and OSWorld differ from their Fable 5.1-card namesakes and are new runs. Chartography is
the awkward one: the costs match the Fable 5.1 card to < 0.5 % — the same transcripts — but the scores were
**re-graded** (Fable 5.1 no-tools `low` 33.8 → 36.6). Opus 5.5's costs therefore go into `chartogt`/`chartogn`,
where they meet the rest of that run's costs, and the re-graded scores form a quality-only group
(`sc55chartq`); nothing is counted twice and no two gradings are mixed.

**Under-read sources, again.** Zapier's page bundle carries **every** Claude model's effort ladder, and the
repo had taken three; Opus 4.8 (then the anchor model), Opus 4.7, Sonnet 5, Sonnet 4.6 and Haiku 4.5 join
`zapierab` — except Haiku 4.5's *score*, 0.46 % (3 of 657 tasks): a metric at its floor cannot segment models any
more than a saturated one can, so it is left blank and the cost kept, the rule already applied to saturated
harnesses (it would otherwise have dragged Haiku's quality from 0.52× to 0.16×). Artificial Analysis likewise carried Sonnet 5's full ladder plus Opus 4.8 and Sonnet 4.6 at max
on the same v4.3 build, and its per-evaluation data (cost = `weightedCostPerTask` ÷ the eval's weight, which
reproduces every stored cost to the cent) fills GDPval-AA and AutomationBench-AA from 9 rows to 46. GDPval's Elo
is re-anchored whenever a model joins (Opus 5 `max` 1735 → 1708), so that group is re-read whole from one
snapshot — which matches the Opus 5.5 card's table (1846 / 1735 / 1708) — rather than mixed. One conflict is recorded, not resolved: Zapier's board now shows Opus 5 `max` at
**\$3.05**, while the Opus 5.5 card plots the same release at \$1.27 — a jump no neighbouring rung supports.
The \$1.27 row is kept and annotated.

**Second pass, same day (four Sonnet agents: leaderboards, preprints, public code, forums — foreign-language sites
included, since they had more hours since launch).** Opus 5.5 now rests on **117 rows in 34 groups from 13 sources**.
Admitted after re-checking each primary: four public benchmark repos that added Opus 5.5 within hours —
**bug-hunt-bench** (four rungs, three replicates each; tokens and cost re-derived from the per-arm metrics to the
cent), **vlm-exam** (low/high), **ObviousBench** (full ladder; the agent had shifted the scores one rung, caught
against the `strict_pass3_accuracy` column the existing rows use) and **LiveBench** (max/xhigh, cost only as
before); six **Vals AI** benchmarks read from their payloads with `compute_effort: max` on every Claude entry —
Terminal-Bench 4.0 (Opus 5.5 had 30 of 198 attempts served by the fallback model, flagged), Vibe Code Bench
(now eight models), MedCode, SAGE, BioMysteryBench, Terminal-Bench-Science and SRE-Bench (which is binary reverse
engineering, not site reliability); and a **Qiita** write-up by Takuya that ran Opus 5.5 at medium and high beside
Opus 5 and Fable 5.1 on 19 reasoning questions × 3 runs in Claude Code, costs re-derived from recorded tokens. Its
per-question cost covers all 19 questions while the article's headline accuracy covers only the 9 hard ones, so
the combined accuracy (57 runs) is used to keep cost and score on the same task.

Rejected in that pass, beyond the general run of launch re-writes: **runebench** (its "opus55" runs are dated
18 Sep, four days before release — an early-access checkpoint, not verifiably the shipped model), **retort** exp-74
and Qiita's coding set (quality saturated at 100 %: a task that cannot separate the rungs is dropped on both axes,
the rule the fyve withdrawal set), **Classmethod** (one run per rung, no score, a non-monotone cost ladder),
**CodeRabbit** and an HN comment (no cost, or no quality), **Zenn** "ultracode" (a 16-agent swarm against a solo
agent), Vals **programbench** (every model at the floor) and **Code-Migration** (two inconsistent data blocks in
one payload). No preprint yet measures more than one effort rung of any recent Claude model, and the Chinese,
Japanese, Korean and European leaderboards publish no per-effort cost. Mean cost band now 2.155×.

The effort-ladder check's whitelist matched the documented Sonnet 4.6 `high` > `max` dip by its printed *values*,
so the re-anchoring silently un-whitelisted it; it now matches on model and rungs.

**Third pass (four Sonnet agents, 06:11 UTC).** Admitted after re-checking each payload: eight more **Vals AI**
benchmarks — Finance Agent v2, Legal Research, MedScribe, Tax Agent, Public Benefits v1.1, Vibe Code Bench 1-100
(Opus 5.5 at `xhigh` there), IOI and MysteryMechanism — read entry by entry with each model's own
`compute_effort`; Haiku 4.5 enters only where Vals ran its default configuration (Public Benefits), not its
"thinking" variant. Opus 5.5 now rests on **125 rows in 42 groups from 13 sources**. Rejected: a second read of
Cognition's v1.1 main subset (the same run as `fcodemain`, only a different score column), APEX-Accounting
(one model at one effort under four dollar caps, three of them nominal), KernelBench-CUDA (pre-release runs,
resumed sessions, inconsistent token fields), Vals ProofBench (saturated) and a round of forum posts with no
measurement. Mean cost band 2.164×.

**Two open questions, flagged rather than decided** (both since settled, below). *Early-access runs:* this morning's rule "an Opus 5.5 run
dated before 22 Sep is early access, reject" is not tenable as written — LiveBench's two rows say so explicitly
(runs of 19 Sep, "held back while the model was in EAP") and Sonar's `high` run is timestamped 21 Sep, but every
launch-day number (the system card, Cursor, Cognition, Zapier, Artificial Analysis, Vals, FrontierSWE) necessarily
comes from pre-release evaluation too. The three explicitly dated rows carry an `EAP-run` flag and stay in; runebench,
rejected on that ground alone, stays out until the rule is settled. *Source concentration:* Vals AI now supplies
15 of the groups that measure Opus 5.5 at `max`. Each is a single-rung, bridged benchmark (weight ×0.25 under the
ladder and bridge factors), but together they are the largest block behind that cell.

**Early-access rule, settled.** A run that its source dates before the model's public release carries an
`EAP-run` flag and counts for **a third** of a source in the weighted median (`EAPW = 1/3` in `ratio_grid`),
rather than being rejected. Launch-day numbers that carry no explicit pre-release date (system card, vendor
leaderboards) are not flagged. That lets **runebench** back in: Opus 5.5 at `medium` (API default, set in its run
script) and `xhigh`, both run on 18 Sep (per `jobName`), with cost and tokens summed from `tokenUsage` over the
16 skills and matching the repo's own totals. Five rows are now flagged (LiveBench ×2, Sonar `high`, runebench ×2).
Effect on Opus 5.5: cost `high` 0.41 → 0.39, `xhigh` 0.64 → 0.67; quality unchanged.

**Diminishing returns per source (method change).** Each measurement used to vote in the weighted median with a
weight that counted the sources measuring it, so a publisher with many benchmarks voted many times: behind Opus 5.5,
the Anthropic system card held 9 of the 18–22 measurements at every rung from `low` to `xhigh`, and Vals AI 15 of the
35 at `max`. Now a source with **n** measurements of a couple weighs **√n** in total, shared equally among them
(1 → 1, 4 → 2, 16 → 4), and every measurement keeps its own vote. √n is the usual scaling for n correlated
measurements: a lab with one harness brings more than one data point, but not n independent ones. Two alternatives
were simulated and set aside: merging each source into a single vote first (a lone one-benchmark source then weighed
as much as a 17-benchmark lab, and the median swung with which sources happened to measure each rung — five
effort-ladder inversions), and a log curve capped at 2 (too harsh on the large sources). A source is a
**publisher**: Anthropic's launch-blog chart (`anthropic-chart`) and its system cards (`anthropic-syscard`) are one
source. This settles the source-concentration question above.

Effect: Opus 5.5 costs more at its low rungs (0.07 → 0.11 at `low`, 0.24 → 0.32 at `medium`) — the system card, which
showed it cheapest there, no longer outweighs everyone — and scores higher everywhere; `max` is no longer dominated.
Two effort-ladder inversions remain and are left as measured: Opus 5 quality `xhigh` > `max` (1.03 > 1.02) and
Sonnet 5 quality `high` > `xhigh` (0.79 > 0.72). Sonnet 4.6's documented `high` > `max` dip no longer occurs.

**Tier windows become half bells.** A tier's window used to be a full Gaussian around its target quality q\*, so a
couple *above* the target was penalised as hard as one below: with Haiku 4.5 on the frontier, the bottom tier sat
exactly on it and picked it over Opus 5.5 `low`, which costs barely more for far more quality. Now a couple below q\*
is penalised as before, while one at or above it clears the bar and earns a small bonus that saturates fast —
1 + 0.2·(1 − e^(−Δ/(σ/2))), at most +20 % — so being better never hurts. The tier bands follow: each runs from its
tier's q\* to the next one's. Tier bands are now also available on the Pareto chart.

**Page header.** It said "95 independent measurement sources" while counting benchmarks; it now reads
**93 sources · 196 benchmarks · 1479 measurements** (current models, after the fifth pass). The `xhigh` rung is capitalised `xHigh`.

**Fourth pass (ten Haiku agents), restricted to publications at least 30 minutes after the announcement
(22 Sep 2026, 16:31 UTC): nothing admitted.** Leaderboards, code and agentic boards, GitHub, Hugging Face, arXiv,
and Chinese, Japanese/Korean, European and English-language sites were searched. What surfaced was already held
(Sonar, VLM Exam, ObviousBench, BugHuntBench, Qiita Takuya, Vals), re-cited Anthropic or Artificial Analysis figures
(Vellum, Kingy AI, Habr, pragma-code, GeekNews, note.com posts), had saturated scores (llm-challenges 100/100,
FeatherBench 28/28), or measured cost without a per-effort split (CodeRabbit, explainx, dev.to).

**Fifth pass (four Sonnet agents, then a wider second round on lesser-known sites): two new sources, one new
benchmark, one new rung — 32 measurements.** Admitted after reading each raw page or file: **Playcode**'s one-shot
MacBook SVG benchmark (19 measurements: high/xhigh/max for seven grid models, provider-billed cost, quality ordinal so
cost only; Opus 5.5 `max` left out — it spent its whole 128K output ceiling and returned nothing, a censored cost —
and Sonnet 4.6 `xhigh`, which the API rejected); **Senko Rašić**'s vibecode games (6 measurements: flight sim, voxel
and RTS, Opus 5.5 vs Opus 5 at `xhigh`, Claude-Code-reported cost, cost only); **Vals AI's RSI Index** (6
measurements, six Claude models at `max`, cost = sum of the five campaign costs, which reproduces the board's own
profile totals; the board is dated 21 Sep, so the Opus 5.5 row counts as early access); and **bug-hunt-bench**'s new
Opus 5.5 `low` rung (mean of 3, same method as its four other rungs). Rejected: Vercel's next-evals-oss (four models
at 30/31, and older models measured on 23 of the 31 tasks), nuxt-evals (no effort), retort exp-74 (saturated, as
before), Qiita Takuya's coding set (100 %), aipricing.guru (49/49), llm-stats and OpenRouter (no per-effort split), an
HN review comparison with no effort stated, and a round of re-cited launch figures across Japanese, Chinese, Korean
and European sites. Effect on Opus 5.5: `low` 0.11 → 0.13 in cost and 0.95 → 0.98 in quality (bug-hunt's new rung),
which brings Haiku 4.5 back onto the frontier.

**Rejected, one day in:** CodeRabbit (a token delta against a baseline, no cost, no per-rung tokens), Kingy AI and
most launch write-ups (they re-cite Anthropic, AA or Cursor), Simon Willison's pelican (only the failed `max` run —
128 k tokens, \$2.56, no answer — carries numbers), Kilo (effort undocumented). ARC Prize, Terminal-Bench 4.0,
Epoch AI and OpenRouter have no Opus 5.5 cost yet.

**A method change: weight by ladder coverage.** Without it, Opus 5.5's quality came out *higher* at `xhigh`
(1.43) than at `max` (1.39), although `max` wins in 13 of the 14 benchmarks that measure both. The cause was
structural: the Vals Index measures `max` only, so it entered one cell's median and not its neighbour's. Each
benchmark's weight for a model is now multiplied by how much of that model's effort ladder it sweeps —
**×0.5 for a single rung, rising linearly to ×1 for the full ladder**. A sweep carries within-model
information that a one-rung leaderboard entry does not. The factor was set on that principle, not tuned
against the symptom: on the old data it moves the mean cost band by 0.2 % (1.828× → 1.831×). One residual
inversion is left as the data give it — **Opus 5 quality `xhigh` 1.27 vs `max` 1.26**, within noise, with
`max` ahead in 25 of the 37 benchmarks measuring both.

**The bands widened, and that is the expected direction.** Mean cost band 1.831× → 2.071× (1.964× leaving
Opus 5.5 out; both on the old Opus 4.8 @medium scale). Opus 5.5 is wide at the bottom of its ladder — its `low` band
spans 4.6× (0.05–0.23): the benchmarks disagree most about how cheap its cheapest rung is — and the new Zapier and AA ladders widen
Sonnet 5 and Haiku 4.5, whose cost cells had rested on fewer, more agreeable sources.

## Fable 5.1, in one line

Fable 5.1 is the first release that moves the frontier **down and to the right at once**: it holds five of the
eight Pareto-frontier couples — **all five of its rungs are on the frontier** — and it owns everything above
quality 0.73×. Its `low` (quality 1.11×, cost 0.66×) beats Fable 5 at `max` (1.19× for 4.81×) on
quality-per-dollar by a wide margin, and costs a third of the Opus 4.8 anchor it is measured against. Its
price per token is unchanged from Fable 5 — the whole gain is fewer tokens for the same work, plus a 75 % cut
on cache reads.

Where it does *not* win is the top of its own ladder: `xhigh` and `max` cost 2.52× and 3.70× for 1.24× and
1.26× quality, so the usual advice inverts — on Fable 5.1 the cheap rungs are the interesting ones.

## A pricing fact that affects rows across the repo

Three independent repositories reconcile, to the cent, on the same finding: **Claude Code runs bill the
one-hour cache-write bucket at 2× input** — \$20/MTok on Fable 5.1, \$10/MTok on Opus 5 — not the five-minute
1.25× rate. `tsumegobench` reconciles four of five runs exactly on that basis; `harnesseval`'s committed
`costUSD` values reconcile exactly at \$20/MTok and come out ~28 % low at \$12.50; and it is the documented
mechanism behind `runebench`'s own admitted 12–15 % undercount on two Opus 5 cells. Any figure elsewhere that
prices a Claude Code run at 1.25 × cache-write is low by roughly 10–15 %. Fable 5.1's cache **read** is
confirmed at \$0.25/MTok in all three.

This does not change what the repo stores — the numbers here are taken as each source publishes them — but it
explains a slice of the spread between sources, and it is why `runebench`'s two mispriced Opus 5 cells were
omitted rather than silently corrected: the `cacheWriteTokens` needed to fix them are never committed.

## Sixth pass: a source the repo already had, read only a third of the way

The most valuable thing this pass found was not new. `cognition.com/data/frontiercode-leaderboard/data.json`
has been in the repo since the third scan, and it publishes **two board versions × eight Claude models × five
effort rungs × two task subsets**. The repo had taken three models. Filling that in adds Opus 4.8, Sonnet 5,
Opus 4.7 and Sonnet 4.6 to both v1.1 subsets, and opens the v1 extended subset as a group of its own.

The structural win is the anchor. `fcodemain` and `scf51fcode` had no Opus 4.8 @medium, so both were *bridged*
groups — anchored indirectly through shared couples and down-weighted ×0.5. They now carry the anchor
directly, at full weight.

It also settled a double-count. `scfrontiercode` was digitized off the Sonnet 5 card's p117 chart, and it **is**
FrontierCode v1 main: across the ten Opus 4.8 and Sonnet 4.6 couples the scores agree with the primary to
within 0.03 points, which no chart-reading produces by chance. The costs do not agree nearly as well — 0.2–3.4 %
on Fable 5 and Opus 4.8, but **8–11 % on Sonnet 4.6**, whose points sit exactly where a log x-axis compresses
hardest. Those thirteen rows are replaced by the primaries and re-attributed to Cognition. Sonnet 5 stays from
the card, which is the only place it was run on that suite.

| | before | after |
|---|---|---|
| mean cost band | 2.016× | **1.811×** |
| Sonnet 4.6 `low` | 3.36× | **1.19×** |
| Sonnet 4.6 `medium` | 1.83× | **1.08×** |
| Sonnet 4.6 `max` | 2.33× | 1.89× |
| Opus 4.7 `xhigh` | 1.53× | **1.16×** |
| Sonnet 5 `max` | 3.48× | 3.37× |

Two boards were also read from their own payloads rather than their rendered pages: **CursorBench 4.0**, a
harder suite shipped 10 Sep on which Fable 5.1 at `max` falls from 73.4 % to 51.8 % (the fifteen Claude points
are in the chart's `aria-label` attributes), and the four missing **Terminal-Bench 4.0** effort rungs, which
also yielded exact figures for two rows the repo stored rounded to two significant figures. Fable 5.1 scores
57.88 % at both `xhigh` and `max` there — 191 of 330 trials each, a real tie rather than a misread row.

## The leads this pass left open, closed

Every lead the sweeps flagged as "worth revisiting" was chased down rather than carried forward. Most died,
and recording *why* is the point — a lead that is merely unresolved gets re-opened every pass.

- **`uhyo/react-profession-bench`** was the most promising: an explicit rubric, a fixed judge, unsaturated
  scores across thirteen specs. It has no cost data at all. Its tree holds 199 files and not one mentions
  cost, tokens or usage, and the two most recent reports (Fable 5.1, Opus 5) never name a price. Not a
  source to watch — a source with nothing to measure.
- **arXiv 2602.22953** (General Agent Evaluation) reads its cost-efficiency appendix in real dollars, but the
  only Claude model in it is **Opus 4.5**, outside this lineage, and "effort" appears in the paper only as
  prose. **arXiv 2604.26954** turns out to evaluate OpenAI and Google models exclusively.
- **`SammyTourani/road-to-52`** quotes per-task dollars, all carrying `measured_by_us: false` and sourced
  from the ARC Prize leaderboard this repo already ingests. Secondary citation of an admitted source.
- **Harvey's Legal Agent Benchmark** states no effort setting anywhere, so its rows could only ever be
  `default`, and its two in-scope models (Opus 4.7, Sonnet 4.6) form a pair already covered. Digitizing its
  Figure 3 — whose labels are outlined vector paths — would have bought nothing.
- **Terminal-Bench 2.1 can no longer be verified.** Every leaderboard route on tbench.ai now serves the 4.0
  dataset byte-for-byte, including `/terminal-bench/2.1`. The six `tb21` rows are from a board that is gone;
  they are flagged as such rather than silently trusted or silently dropped.
- **morphllm.com** answered 429 to every route and every client tried.

One lead paid off. **frontierswe.com** publishes mean reward and mean cost per trial over 170 runs for Fable
5.1, Opus 5 and Fable 5 on a 34-task ultra-long-horizon suite, and its v2 write-up states the setting the
leaderboard page does not: *"We evaluate each model at its maximum reasoning effort."* That makes them `max`
rungs rather than unlabelled runs, which is what lets them into the grid. Its cost basis is undocumented, so
they carry the same flag the Terminal-Bench rows carry. The Kilo leaderboard payload also turned out to hold
measured output-token counts for the seven Claude rows already ingested from it, which the repo had left empty.

## What this pass rejected, and why it matters

Three candidate blocks were dropped after checking them against their sources, and the reasons generalise:

- **Vals AI's RSI Index** (25 rows) — two failures at once. The published table does not match the rows
  proposed from it: one model's figures had been duplicated onto a second model on two of the five tasks, which
  is what an "identical to the decimal" coincidence usually turns out to be. And the benchmark runs actual
  training jobs while documenting nothing about what its \$200–\$2900 per task covers. If that figure includes
  GPU spend, the ratio stops measuring the model, which is the one thing every row here has to measure.
- **Token counts alongside the CursorBench 4.0 figures** — the costs and scores are exact, but the token counts
  offered with them appear nowhere on the page. Cost and score were kept; the tokens were dropped.
- **PinchBench** — neither the board nor its repo states whether its cost is metered spend or list price ×
  tokens. That is the same gap that keeps BenchLM and llm-stats out.

- **fyve.co.jp — admitted, then withdrawn.** Five per-task Claude Code sweeps, cost read from the tool's own
  `modelUsage.costUSD`. Its checklist scores were saturated (7/7, 8/8, 3/3), so only the costs were taken.
  That was not careful enough. The rows moved Fable 5.1 `low` from 0.66× to 0.91× and **inverted the effort
  ladder**: `low` came out dearer than `medium`. The underlying data was never the problem — in all seventeen
  benchmarks that measure both rungs, `medium` costs 1.20–1.54× what `low` costs, without exception. The
  artifact is structural: fyve ran `low` and `high` but never `medium`, on three single-run toy tasks with no
  anchor, so `low` and `medium` ended up consolidated over different benchmark sets and their medians stopped
  being comparable. A saturated score and a task too small to segment effort are the same defect on both axes;
  the cost side is no safer than the quality side. Withdrawn.

Two genuinely new sources survive, both small: an AIME effort contrast (arXiv 2608.16956, whose `sonnet-5`
high-vs-omitted pair is the first measurement here of what *omitting* the effort parameter costs), and
`vercel/eve`'s committed benchmark results — plus frontierswe.com, below. The thin-third-party-field problem
is unchanged: three weeks after Fable 5.1 shipped, the field is still mostly vendors and leaderboards.

**`gen/build.py` now prints an effort-ladder check on every build.** Within a model, a higher rung costing
less than a lower one is almost never a measurement — it means the two couples were consolidated over
different benchmark sets. One documented exception is whitelisted: Sonnet 4.6's quality falls after `high`,
which the Sonnet 5 card prints itself. Anything else is flagged loudly. This inversion reached a published
commit and a pushed tag before a reader caught it by eye; the check is so that the next one cannot.

## Third scan: the blocked sources, opened

The four axes of the second salvo left five sources unread, each blocked by JavaScript-only rendering or
repeated HTTP 429s. A targeted scan opened four of them, and two of those changed data already in the repo
rather than only adding to it.

**Cognition's FrontierCode leaderboard** publishes its data at
`cognition.com/data/frontiercode-leaderboard/data.json`, reachable by reading the fetch URL out of the page's
Next.js chunks. Two consequences. The Fable 5.1 card's figure 8.4.A **is** that board's Extended subset — the
digitisation matched the primary to within 0.5 %, so those fifteen rows were replaced with exact values and
re-attributed to Cognition instead of being counted twice. And FrontierCode has **no "\$ per completed task"
metric at all**: its cost field is *"the mean USD spend per rollout"*, so every secondary source quoting
\$2.68 / \$3.51 / \$5.84 under that name is quoting per-rollout Extended figures under a wrong label. The real
trap is subset mixing — `main` (100 tasks) and `extended` (150) are separate groups here.

**CursorBench 3.2** turned out to be the single most valuable source in the matrix: a complete 3 × 5 matrix —
all three models at all five rungs — on one suite, with measured tokens and a stated method (*"published
per-million-token pricing applied to the tokens it used on each task"*). It is now the backbone of the Fable 5.1
effort curve in place of the system card. It also corrected the one value flagged as uncertain when it was
digitised: `opus-5@low`, read off an occluded hollow marker at 2.285/63.70, is really 2.55/62.8.

**ARC Prize's \$3.12 vs \$4.49 was never a conflict** — they are the `xhigh` and `max` rungs, both scoring
90.0 % on ARC-AGI-2. Per-effort costs sit in the page payload, so Fable 5.1's five rungs now complete the
`arcagi1` / `arcagi2` groups that already held Fable 5 and Opus 5.

**Terminal-Bench 4.0**, read from its RSC payload, answers a question in the negative: no effort rungs have
been added. Every Claude row is still `max`, while the schema carries the other rungs for other vendors — a
real absence, not a limitation. It also corrected a mistake introduced here: the Snorkel mirror's
2.7 B / 6.5 B / 3.8 B are *total* tokens; output is 63.1 M / 66.0 M / 58.6 M.

**Artificial Analysis shipped three mutually incomparable index scales in seven days** — the 1 Sep launch
article, v4.2 on the 4th, v4.3 on the 7th (Terminal-Bench 2.1 → 4.0, AutomationBench-AA added, run totals
differ). Each is its own group, and the launch-article rows carry a note that their scores do not cross the
rebaseline. Any figure citing Fable 5.1 at index 66 or \$3.76/task is stale.

Reddit, unreachable in the previous salvo, was opened through an Anubis-challenged redlib mirror. It yielded
one admissible row set out of fourteen candidates, and confirmed the dominant forum failure mode: spend
reported with no quality result, or rate-card arithmetic presented as measurement. The most useful find was
elsewhere — **Simon Willison's five-rung Fable 5.1 sweep**, whose shape is the point: `low`, `medium` and
`high` all land at ~\$0.10–0.13 for ~2 k output tokens, then `xhigh` jumps 14× and `max` 25×. The effort ladder
is not a ramp; it is a cliff between `high` and `xhigh`.

**OpenHands Index** was reached through its REST API and rejected outright: no effort dimension in the schema,
and a cache stale since 1 Sep that leaves two of the three target models absent.

## The second salvo: coverage bought, bands not tightened

Four parallel sweeps — public leaderboards, preprints, public code, practitioner write-ups — restricted to
Fable 5.1, Fable 5 and Opus 5. Twelve sources were admitted out of roughly forty examined.

The richest vein was **public code**: benchmark harnesses whose result files are committed to the repo that
produced them. ObviousBench (inspect-ai, 144 items × 3 epochs), bug-hunt-bench (105 planted bugs, blind
judge), roboflow/vlm-exam (133 identical images), harnesseval (six PRs common to every cell), vibe-openscad
and nurb-benchmarks all publish measured tokens or the CLI's own metered cost alongside an explicit
`--effort` / `output_config.effort` setting. Add Terminal-Bench 4.0's Harbor index, Kingy AI's 30-case
gateway run, and three preprints: **SWE Refactor Bench** (arXiv 2608.23564, 20 whole-repository migrations,
measured API spend), **QuoteBench** (2608.13547, provider-reported output tokens across three models' full
ladders, the anchor included) and **AI4AI-Bench** (2608.20318, measured exploration spend).

**Where a harness's metric saturates, the score is left blank and only the cost is kept.** vibe-openscad
scores 7/7 in every cell, nurb-benchmarks 1.0000, Kingy 30/30 with a stated 0.0-point difference. Entering a
flat metric would tell the quality grid that every effort rung is identical — the same reason the Zenn 3/3
sweep was excluded in the fourth pass. The datasets that genuinely separate quality by effort are
ObviousBench (Fable 5.1 pass@3 0.861 → 0.993), bug-hunt-bench (29 → 33 → 43 fixes of 105), vlm-exam and
harnesseval.

**Result: coverage, not precision.** Fable 5.1 went from 39 rows / 4 sources / 9 benchmarks to **68 / 11 /
18**, and the independent measurements pull its cost well below what the vendor sweeps alone implied —
`xhigh` 4.08× → 2.52×, `max` 5.63× → 4.14×. The mean cost band nonetheless *widened*, 1.856× → 1.973×, with
10 couples narrower and 18 wider. Sonnet 5 was the exception and tightened where it was worst
(`max` 3.60 → 3.46, `xhigh` 2.74 → 2.40, `high` 2.11 → 1.99). For a model six days old this is the expected
order of events: the spread is discovered first and narrowed later.

**No academic paper reports cost or tokens for Fable 5.1.** Of 13,013 arXiv abstracts from 20 Jul – 8 Sep
2026 and 1,135 full texts machine-scanned, exactly one mentions the model and it publishes no cost table.
Every Fable 5.1 cost figure in existence today is vendor or leaderboard material.

Two calibration facts worth recording, both from papers that were otherwise rejected. QuoteBench measured
what the *unset* effort field actually does: **Opus 5's unset arm behaves like `medium`**, Opus 4.8's like
`xhigh`. And arXiv 2608.16956 confirms against Anthropic's documentation that **Fable 5's omitted effort maps
to `high`**. The repo holds a large number of `default` rows (thinking unstated) that sit outside the effort
grid; these two facts are the beginning of a case for placing some of them, but that is a method change and
has not been applied.

Rejections worth recording, because they are the shape of the field: **Terminal-Bench 3.0** varies the
harness per row (mini-SWE-agent for Opus 5, Claude Code for Fable 5), so it is not a matched-config ratio.
**CodeRabbit** published a real Fable 5.1 low-vs-high sweep and disqualified it in one sentence — *"this
evaluation did not record reliable input and output token totals"*. **Cognition's** FrontierCode teardown is
the best-instrumented cost measurement found anywhere (every LLM call across 3,000 sessions parsed) and never
states the effort setting. **BenchLM**, **llm-stats** and the entire Japanese blog corpus price from the rate
card. **Aider's** leaderboard has no model newer than Opus 4. And the widely-cited Lance Martin thread turns
out to be a pointer at CursorBench 3.2.0 with no numbers of its own.

Two conflicts are recorded rather than resolved: Terminal-Bench 4.0's official board gives Fable 5.1 57.9 %
and Fable 5 44.5 % where Anthropic's launch page says 55.8 % / 42.0 % (different runs); and ARC Prize
publishes ARC-AGI-2 for Fable 5.1 at \$3.12/task on X but \$4.49/task on its own results page, at the same
score. Neither is guessed at.

Two sub-axes remain genuinely unswept: **Reddit** is unreachable from this environment, and **Cognition's
FrontierCode** leaderboard and Devin blog — probably the single best cross-model cost source for these three
models — returned JS-only pages and repeated HTTP 429s.

## Chartography, and a pass that widened the bands

The sixth pass added one benchmark: **Chartography** from the Fable 5.1 card (p186) — Fable 5.1, Fable 5,
Opus 5 and Sonnet 5, five efforts each, cost per task in real dollars. The figure overlays two curves per
model, solid for with-tools and dashed for without, in the same colour; they were separated by sampling the
segment between every pair of markers and measuring what fraction of it carries the series colour (≈1.0 solid,
≈0.7 dashed). The Opus 4.8 series was joined in from the **Opus 5** card's copy of the same figure (p171),
which makes the benchmark *anchored* rather than bridged.

That join was checked before it was made, and the check turned up something worth recording. Opus 5 appears in
both cards' versions of this figure and matches to within 0.3 % on all five efforts — the same run, on the same
cost scale, so joining is safe. **Sonnet 5, however, has identical scores in the two cards but costs in a
constant 1.502× ratio** — exactly 15/10. The Fable 5.1 card (1 Sep) priced Sonnet 5 at the \$3/\$15 rate that had
been scheduled for 1 Sep; the Opus 5 card priced it at \$2/\$10. That increase never happened: Anthropic made the
\$2/\$10 price permanent on 10 Aug 2026 (pricing page, footnote 3: the increase "will not occur"). Sonnet 5 is taken
from p186 and **re-priced ×2/3** (eighth pass), which puts it back on the Opus 5 card's scale, never mixed across the two.

The **without-tools** curves are kept in the data but held out of the effort grid, labelled `nt-*`. Stripping
the tools from a benchmark that needs them is a regime change, not an effort setting — the same reason
`nothink` is already excluded. The numbers say so plainly: without tools the anchor costs almost nothing, so
Fable 5.1 at max comes out at **27.6×** the anchor against 5.4× everywhere else.

**This pass widened the intervals rather than narrowing them:** mean cost band 1.856× → 1.938×, 15 couples
wider against 9 narrower, and Fable 5.1's centres moved a long way (`xhigh` 4.08 → 2.53, `max` 5.63 → 4.46).
Chartography is a short multimodal task, and on it Fable 5.1 is far cheaper relative to the anchor than on the
long agentic benchmarks that make up most of the set. With only nine benchmarks carrying Fable 5.1, one
divergent-but-real measurement moves it. That is the honest reading: the band was narrow because the coverage
was narrow, and this is what task-type variance looks like when you sample a new corner of it. The measurement
was kept — dropping a verified vendor sweep because it widens a band would be choosing the data to fit the
conclusion.

## What the fifth pass changed, and what it did not

This pass went after the *intervals* rather than after new models. The diagnostic first: of the 35 (model, effort)
couples, the widest cost bands were Sonnet 4.6 `low` (4.05× between the band's ends), Sonnet 5 `max` (3.78×) and
Sonnet 4.6 `medium` (2.06×) — the Sonnet family, plus every `low` rung. Haiku 4.5 was worse than any of them: it
rests on **one** benchmark, so its band is degenerate rather than wide.

The most useful find was not a new source but an old one read badly. The `cursorbench` and `scfrontiercode`
groups are the two effort sweeps in the **Sonnet 5 system card** (p118 and p117), and they had been entered by
eye: costs rounded to one decimal, and Sonnet 4.6's high/max scores recorded as 48.8/49.0 when the chart prints
**48.2/47.5** — a curve that falls after `high`, entered as one that rises. Re-digitizing both (X-axis fit
residual 0.2 px, scores taken from the printed labels) corrected 42 rows. Added on top: the Opus 4.7 card's
OSWorld-by-effort figure (p209, output tokens × price, three models × four efforts) and two Artificial Analysis
model-page rows (Opus 4.8 and Sonnet 5 at max) that complete `aa-index4`.

The result is honest rather than flattering: the mean cost band narrowed only from 1.854× to 1.826×, with **15
couples narrower and 13 wider**. The targets moved the right way — Sonnet 4.6 `low` 4.05×→3.40×, `medium`
2.06×→1.73×, `max` 2.37×→2.09×, Sonnet 5 `max` 3.78×→3.60×, Opus 4.8 `max` 1.82×→1.73× — while several Fable 5
bands widened. That widening is the point: the old rounded values understated the spread between benchmarks, so
those bands were not narrow, they were wrong.

Four candidate sources were examined and **rejected**, for reasons worth recording:

- **BenchLM** quotes cost from published list prices and assumed token counts, not measured spend.
- **HAL (Princeton)** and **swe-rebench** publish cost *and* score on the same task, but neither has ingested
  any model newer than Sonnet 4.5 / Fable 5 — swe-rebench lists no Haiku 4.5 and no Fable 5.1 at all.
- The **Opus 4.8 card's** DeepSearchQA (p206) and DRACO (p209) effort figures plot *total* tokens, not output
  tokens. Turning that into a cost ratio assumes both models share an input/output mix, which is the same kind
  of assumption that gets list-price sources excluded here — so they were left out.
- The **Haiku 4.5 system card** contains no cost-versus-effort figure at all.

## Haiku 4.5 stops being a single point

Haiku carried 44 rows with a cost, and exactly **one** of them reached the grid. The rest were labelled
`default` — thinking unstated — and the grid admits only the explicit effort rungs plus the `solo` node.

But `default` is not a configuration choice on Haiku: the API rejects `output_config.effort` on it, so a
`default` run **is** its only configuration, which is precisely what `solo` denotes. Those 22 rows are now
labelled `solo` (`nothink` and the ARC Prize `think-*` budget ladder stay distinct, since those are genuinely
different regimes). Haiku goes from one benchmark to six — `officeqa`, `ceobench`, `automationbench`, `ctala`,
`drona23`, `ponytail` — and the correction is large:

| | before (1 benchmark) | after (6 benchmarks) |
|---|---|---|
| relative cost | 0.50 (degenerate band) | **0.24** [0.17, 0.30] |
| relative quality | 0.59 (degenerate band) | **0.58** [0.36, 0.80] |

The single arXiv measurement had overstated Haiku's cost by a factor of two, and the degenerate band displayed
that as certainty. Haiku now sits on the Pareto frontier and takes the grunt-work tier, which is where a cheap
small model belongs and which the report could not show while one measurement stood in for six.

**The caveat, stated rather than hidden:** in five of those six groups Haiku's partner runs at `high` or `max`,
so the ratio compares Haiku-in-its-only-configuration against another model pushed hard. That is the Haiku
exception `comparisons()` already applies on the ratio side, and it is why the quality band is so wide
([0.36, 0.80]) — the six benchmarks genuinely disagree about Haiku. Read the cost figure as *what Haiku costs
relative to models being run properly*, not as a matched-effort comparison, which is not available for a model
with no effort dial.

## A note on double-counting, from this pass

The CursorBench 3.2.0 figure in the Fable 5.1 system card is **the same measurement** as the `cursorbench32`
rows already ingested from Cursor's own leaderboard: five couples matched to within 0.1 %. Admitting it as a
new group would have counted one benchmark twice and doubled its weight in the source-weighted median. It was
folded into the existing group instead, which is what the extra couples (Fable 5 at low/medium/high, Opus 5 at
low/medium, and all five Fable 5.1 rungs) are doing there. The same check cleared HLE, DRACO and OSWorld: each
system card re-runs them, and the numbers differ enough between cards to be genuinely independent runs.

Artificial Analysis needed the mirror-image care. Its launch article and its per-model pages report the
Intelligence Index on **different builds** — Fable 5.1 at max scores 66 for \$3.76/task in the article and 57 for
\$10,816 per suite on the model page. Mixing them would have compared two different tasks, so they are two
groups (`aa-index-pertask3`, `aa-index4`), never one.

## A correctness note from the fourth pass

**Haiku 4.5 has no effort dial** — the API rejects `output_config.effort` on it (it predates the
dial and uses `budget_tokens`). Sonnet 4.6 has no `xhigh` either; that level arrived with Opus 4.7.
The ingest scripts now refuse any `(model, effort)` pair the API does not expose, which is what
caught the one real data-integrity problem of the pass: two sources report an "effort sweep" on
Haiku 4.5, which cannot be what it says it is. Their measurements are kept under `req-*` effort
labels that cannot feed the effort grid, flagged `effort-flag-unsupported-on-haiku`.

Haiku 4.5 therefore stays a single `solo` node in the grid, by design and not by omission. What
ARC Prize contributes for it is a **thinking-budget** ladder (none / 1K / 8K / 16K / 32K), labelled
`think-*` — a real and useful axis, but a different one from the effort dial.

---
name: research-literature-review
description: Search, verify and synthesize scientific literature into evidence maps, accurate references, thematic related work and research directions. Use for literature surveys, representative-paper discovery, large multi-agent reviews, citation verification, bibliography generation or updating a research landscape.
---

# Research Literature Review

Build a reliable account of what is known and where useful research could go. Keep skill documentation in English; deliver the research in the user's requested language, including Chinese. Preserve original paper titles in references.

## Establish a focused review

1. Identify the task, research question, target application, input/output conditions, time horizon and intended deliverables. Use existing context before asking questions. Distinguish a comprehensive survey from a quick targeted review.
2. Define inclusion criteria and a compact search plan before collecting papers. Cover foundational work, recent advances, closest competitors, alternative explanations and relevant negative results. Search neighboring terminology and fields, not only the proposed method's name.
3. For requests such as 50–100 papers, aim for broad, relevant coverage without padding the count. Report verified unique works separately from candidate leads. Deduplicate preprint and published versions, recording substantive version differences.

## Extract literature that changes research decisions
For a stalled project, organize the search around the demonstrated failure and rival explanations, plus mechanisms from adjacent fields that could address it (including loss design, attention, representation, supervision and inference where relevant). Do not limit the search to one incumbent algorithm. When the user requests a full-text count, count only unique papers whose requested full text, methods, experiments and relevant ablations were actually read; distinguish all candidate leads, inaccessible works and partial readings. Do not inflate the count through duplicate versions or abstracts.

For each serious transferable method, record the specific component or idea, the original evidence location (section/table/figure), assumptions, whether the current method already implements an equivalent mechanism, what must differ, a predicted discriminating outcome, and the practical path to testing. Rank by scientific value and probability of resolving the bottleneck, not ease of module insertion. Preserve a citation-ready synthesis for introduction/related work as well as notes on candidate experiments. If Zotero import is requested, deduplicate, import only verified records and check the resulting collection/keys rather than claiming success from a generated RIS file. Preserve exact citation metadata; use venue-quality filters requested for the project without mistaking them for proof of suitability.

## Retrieve and verify

4. Use current search tools and primary sources: publisher pages, proceedings, author manuscripts, institutional repositories, official code and dataset pages. Use secondary summaries to discover leads, not as substitutes for reading technical claims.
5. Read full methods and experiments for central papers and nearest competitors. Record abstract-only or inaccessible sources explicitly. Do not imply that an abstract-only source supports implementation details or a full critical assessment.
6. Track the evidence in the lightweight ledger in [references/review-ledger.md](references/review-ledger.md). Verify title, authors, year, venue/version and DOI or stable source. Link important technical claims to a section, page, figure or table. Separate author claims from your interpretation and independently observed behavior.
7. Check code availability, licensing, weights, data, compute and implementation gaps before recommending a method as runnable. Treat an official code link as availability evidence, not proof of a successful reproduction.
8. Follow backward and forward citations for the closest work. Recheck recent literature before making novelty or state-of-the-art claims; state the search date and scope instead of claiming exhaustive global coverage.

## Find strong external baselines

For publication-oriented work, shortlist the closest strong published comparisons before building the proposed method. Prefer recent papers that solve the same task and have comparable inputs, supervision, outputs and evaluation. Look for recent state-of-the-art claims, but verify them against the original task and evaluation before using that label; select recent strong methods even if they are not state of the art. Include established classics where they are genuinely informative, not as a substitute for recent comparable work. Record publication year and source, relevance, author implementation and weights, data access, and whether a complete matched run looks feasible. Report a gap explicitly if no recent fair comparator is available. This is a shortlist, not evidence that code runs.

## Hand off evidence before method design

For a new publication-oriented project, deliver a concise nearest-prior matrix before recommending a build. Compare the actual task, mechanism, data, train/inference inputs, supervision, output reference and evaluation conditions. Identify whether the proposed mechanism has already been demonstrated, which distinction remains unverified, and the search scope. Distinguish paper-only leads, retrieved code, verified official runs and matched evaluations; report missing assets rather than assuming a public repository works. Hand the closest overlap and at least one feasible external comparator with a candidate shared protocol to `research-innovation-design`. Experimental qualification belongs to `research-experiment-audit`; this stage does not claim reproducibility from availability alone.

## Scale with parallel work

9. When breadth warrants agents, divide by complementary questions or method families. Give each worker the same inclusion criteria, ledger fields, citation rules and output language. Reserve complex synthesis and disputed evidence for suitably capable available agents; follow the user's model/cost preferences. Do not hardcode unavailable model names.
10. Merge ledgers, deduplicate and resolve contradictory readings against the primary source. Independently check all central references and a sample of peripheral entries. The coordinator owns completeness and accuracy; worker output is not automatically verified evidence.

## Synthesize useful research outputs

11. Organize the landscape by scientific problem, assumptions and mechanism, not a chronological list of abstracts. Compare information requirements, supervision, evaluation conditions, strengths and unresolved questions. Do not rank metrics collected under incompatible protocols as if they were one benchmark.
12. Draft related work around a clear argument: what each family enables, what remains unresolved for the target task, and how the proposed work relates. Cite the closest work precisely and avoid straw-man descriptions or defensive limitation catalogues.
13. Produce references in the requested format, such as BibTeX or a formatted bibliography. Verify metadata and every citation-to-entry link; never invent missing DOIs, page numbers, results or quotations. Do not import into a user's reference manager or publish externally without applicable authorization.
14. Offer research directions as evidence-grounded hypotheses, distinguishing an observed gap from an opportunity inferred from several sources. Include the most promising starting papers and practical feasibility. Use `research-innovation-design` for deeper candidate design and contribution evaluation.

## Deliver and maintain

Deliver the requested review, reference list and concise evidence map. Keep search logs and detailed extraction ledgers as working records, not automatic manuscript supplements. Use `evidence-led-manuscript` to integrate related work into a full paper; use `research-experiment-audit` for execution and reproducibility checks. Avoid duplicating those workflows.

When updating a survey, retain provenance and previous records, mark superseded findings, and update affected directions and citations. Improve this reusable skill from repeated feedback through the personal-skill workflow, without copying private projects, credentials, proprietary manuscripts or third-party skill text into it.

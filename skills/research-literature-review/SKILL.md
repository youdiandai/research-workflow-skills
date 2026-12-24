---
name: research-literature-review
description: Search, verify and synthesize scientific literature into evidence maps, accurate references, thematic related work and research directions. Use for paper checks, citation repair, mechanism searches, systematic or multi-agent reviews and bibliography updates.
---

# Research Literature Review

## Choose the scope

- **Lite mode** covers one paper, a few incomplete citations or a targeted mechanism search. Verify the requested claims and return the relevant sources, corrections and remaining gaps. Skip unrelated survey records.
- **Full mode** covers systematic reviews, broad updates and large multi-agent searches. Define the search and inclusion criteria, merge evidence records and audit coverage before synthesis.

Use the requested language, including Chinese. Preserve original paper titles in references. Apply the same verification standards in both modes.

## Establish a focused review

Identify the research question, task, application, input and output conditions, time horizon and deliverables. Use existing context before asking questions. Define inclusion criteria and a compact search plan. Cover foundational work, recent advances, closest competitors, alternative explanations and relevant negative results. Search neighboring terminology and fields.

For a requested paper count, prioritize relevance without padding. Deduplicate preprints and published versions, preserving substantive differences. Separate verified unique works from candidate leads. Count a paper toward a full-text target only after reading the requested full text, including methods, experiments and relevant ablations. Track partial readings, abstracts and inaccessible works separately.

## Extract literature that changes research decisions

For a stalled project, organize the search around the observed failure, rival explanations and mechanisms from adjacent fields. Look beyond the incumbent method. For each transferable idea, record the component, evidence location, assumptions, any equivalent in the current method, the necessary change, a discriminating prediction and a feasible test.

Rank ideas by scientific value and likelihood of resolving the bottleneck. Preserve a citation-ready synthesis for the introduction and related work alongside candidate experiments. Apply requested venue filters without treating prestige as evidence of suitability.

## Retrieve and verify

- Use current search tools and primary sources, including publisher pages, proceedings, author manuscripts, institutional repositories and official code and dataset pages. Use secondary summaries for discovery. Read the methods and experiments of central papers and nearest competitors. Never infer implementation details from an abstract.
- Use the relevant fields in [review-ledger.md](references/review-ledger.md). Verify title, authors, year, venue, version and DOI or stable source. Tie important technical claims to a section, page, figure or table. Separate author claims, interpretation and independently observed behavior.
- Check code availability, licensing, weights, data access, compute and implementation gaps before assessing feasibility. A public code link alone cannot establish reproduction.
- Follow backward and forward citations for the closest work. Recheck recent literature before novelty or state-of-the-art claims. Give the search date and scope. Avoid claims of exhaustive global coverage.

## Find strong external baselines

Before a publication-oriented build, shortlist strong published methods for the same task with comparable inputs, supervision, outputs and evaluation. Prioritize recent eligible methods even without a leadership claim. Verify any state-of-the-art label against the original task and evaluation. Include informative classics without letting them displace recent comparisons.

Record publication year, source, relevance, author implementation, available weights, data access and feasibility of a complete matched run. Report any missing assets or absence of a fair recent comparator. A shortlist alone provides no execution evidence.

## Hand off evidence before method design

For a new publication project, deliver a nearest-prior matrix before recommending a build. Compare task, mechanism, data, training and inference inputs, supervision, output reference and evaluation conditions. State what prior work already demonstrates, which distinction remains unverified and the scope of the search.

Distinguish paper-only leads, retrieved code, verified official runs and matched evaluations. Hand the closest overlap and at least one feasible external comparator with a candidate shared protocol to `research-innovation-design`. If none qualifies, document the blocker. Refer experimental qualification and reproducibility checks to `research-experiment-audit`.

## Scale with parallel work

When authorized and useful, divide a broad review by complementary questions or method families. Give each worker the same inclusion criteria, ledger fields, citation rules and output language. Respect model and cost preferences. Assign disputed evidence and complex synthesis to capable available reviewers.

The coordinator owns accuracy and completeness. Merge ledgers, deduplicate versions, resolve contradictory readings against primary sources and independently check every central reference and a sample of peripheral entries.

## Synthesize useful research outputs

Organize the review by problem, assumptions and mechanism. Compare information requirements, supervision, evaluation conditions, strengths and unresolved questions. Never rank incompatible protocols as one benchmark. Explain what each family enables, what remains open and how the proposed work relates. Represent the closest work fairly.

Offer directions as hypotheses grounded in the evidence. Distinguish observed gaps from opportunities inferred across sources. Include promising starting papers and feasibility. Use `evidence-led-manuscript` for full-paper integration.

Deliver the requested review, concise evidence map and references in the requested format, including BibTeX when asked. Verify metadata and every citation-to-entry link. Never invent DOIs, page numbers, results or quotations. Require authorization for external publication or library changes. For a requested Zotero import, deduplicate and import verified records only. Confirm the resulting collection and keys before reporting success. An exported RIS file alone cannot establish import.

Keep detailed extraction ledgers and search logs as working records. When updating a survey, retain provenance and prior records, mark superseded findings and revise affected directions and citations.

## Improve from feedback

- Review explicit feedback after each round. Keep author acceptance, technical verification and untested proposals distinct.
- Keep private material out of reusable rules. Test transferable lessons on a fresh task and a counterexample.
- Update only an authorized personal skill, preserving its previous version. Otherwise propose the change or record why none is needed. Leave system and plugin skills and custom instructions untouched.

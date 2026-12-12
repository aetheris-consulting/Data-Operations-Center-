# DOC v0.4-RC1 — changes, provenance and release decisions

**Date:** December 12, 2026 · Editorial candidate; not approved or published.

## Status vocabulary

- Historical source: preserved earlier artifact, not necessarily validated.
- Recovered design: documented in a later specification or conversation; not evidence of implementation.
- RC1 proposal: new reconciliation or editorial design pending owner acceptance and testing.
- Experimental: explicitly exploratory, not a mandatory core requirement.

## Changes against v0.3

| Change | Source | RC1 disposition |
|---|---|---|
| Separate DOC/C2 operational control plane from companion capabilities | September MVP lineage; current modularization request | DOC Core first, integrated reference optional |
| Agent worker / workflow inventory, WTN/WID/GID/LID, invoice, ledger, WCT | September manifests/handoff; AWCP | Core operational semantics; separate WEOF module |
| Five maps and three operational locus families | September 7–8 summaries; architecture manifest | Cross-referenced topologies; distinct from historical eight-loci and mesh coordinates |
| Bring your own agent, brownfield admission, supervision modes | September 7–8 summaries | Recovered design; L0–L6 precise intermediate labels proposed |
| 0gOg pre-work vs continuous orientation | September SOURCE_LINEAGE, AWCP README | Proposed bridge: pre-work orientation and successor LID on material change |
| AHA harness grammar vs runtime vs DCI substrate | June 7 summary | Separate OAIS/AHA module; do not conflate harness grammar with DOC |
| Capability-first composition, runner, trusted adapters, external handoffs, peer audit | AWCP v0.2.0 README | Optional implementation companion; test count reported, not rerun |
| ECAS role switch and consent state | ECAS-AITX v1.0 draft README | Optional governance implementation; authorization required independent of module |
| Action authorization / promotion / WCT | v0.3 §14, September workflow manifest, AWCP | Proposed crosswalk; post-commit reconciliation failure flag and recovery |
| ACIM-E Gate 0 and implementation lifecycle, benchmarks | ACIM-E v1.0 and benchmark v1.1 README | Independent methodology and evaluation module |
| OKC/WFKB/WFKC and single-boundary FOIA | Dec 4–6 integrated intelligence draft §5.4 and FOIA master | Local ownership, optional export off; no cross-agency runtime federation |
| IC, uncertainty, NRTP, D2L | Dec 9 IC draft; Dec 6 integrated baseline | Linked conceptual companion; no prediction guarantee or assumed causal truth |
| User/AI/external runtime delegation taxonomy | Recent research discussions, AWCP handoff contract | Candidate extension, human agency and scoped authority |
| Prototype X extensions | Prototype X §8 | Separate experimental module, no retroactive mandate |
| Historical thresholds and strictest-wins semantics | v0.3 | Preserve verbatim but require calibration and explicit conflict handling |

## Original v0.3 preservation and modular mapping

All original 29 numbered sections (0–28) are retained in `archive/DOC-OAIS-WEOF-v0.3.md`. The integrated master embeds that original unchanged after RC1 material. Companion module extracts retain source numbering and text, accompanied by clearly labeled modern reconciliation; they do not represent newly approved revisions of the original independent frameworks.

| v0.3 section | Location in modular view |
|---|---|
| 0–3, 18, 20–24, 27–28 | DOC Core, integration, historical archive; exact source in archive |
| 4–5, 8 | OAIS/AHA bounded runtime |
| 6, 25 | Governance / MENTOR |
| 7 | WEOF |
| 9, 19.1 | Blackboard |
| 10–11, 26, 19.2 | Simulation |
| 12–14, 19.3 | Knowledge and evidence |
| 15–16 | Organizational intelligence / unknowns |
| 17 | ACIM-E implementation tracks |

## Primary accessible sources

- Original v0.3 Markdown recovered from May 30, 2026 Library source (90,469 bytes) and attached 63-page PDF verified against June archive during previous audit. v0.1 and v0.2 remain available in public archive; v0.2 header error retained historically.
- [DOC historical archive](https://github.com/aetheris-consulting/Data-Operations-Center-), [HISTORY](https://github.com/aetheris-consulting/Data-Operations-Center-/blob/main/HISTORY.md), [SPEC](https://github.com/aetheris-consulting/Data-Operations-Center-/blob/main/SPEC.md). v3.2 is a retrospective reconstruction, not verbatim November 2025 artifact.
- September MVP `ARCHITECTURE.yaml`, `WORKFLOWS.yaml`, `ASTRA_HANDOFF.md`, `SOURCE_LINEAGE.md`, `BUILD_VERIFICATION.md`, exact library copies included. The workflow manifest was missing at its expected public archive path when checked. Historical test report is not a fresh result.
- [AWCP v0.2.0](https://github.com/aetheris-consulting/aetheris-work-control-plane/blob/main/README.md), [ECAS-AITX](https://github.com/aetheris-consulting/ECAS-AITX-Governance-Protocol/blob/main/README.md), [ACIM-E](https://github.com/aetheris-consulting/ai-core-implementation-model/blob/main/README.md) were retrieved in the prior audit. Their independent versions remain unchanged.
- `Aetheris_Integrated_Intelligence_Master_v0.2-draft.md` (December 6; includes Dec 4 FOIA master) and `AETHERIS_Influence_Cartography_System_v0.1-draft.md` (December 9): exact source drafts reviewed for architecture distinctions; not bundled verbatim because they contain broader research beyond DOC. Public-safe summaries are candidate module guides, not replacements for those sources.
- Recovered June 7 and September 7–8 conversation summaries: AHA framing, brownfield admission, integration levels, Hermes test and left/right-seat supervision. Secondary evidence, not complete transcripts. Later unlocated sources and private projects may still contain additional work.

## Release gates

1. Owner review of modular boundaries, naming, scope and proposed v0.4-RC1 version; select license and verify publication rights. Exclude private, proprietary and nonpublic agency information.
2. Resolve independent module versioning, formal names (FOIA acronym collision, WEOF historical variants), API/schema authority and gate namespaces. Review proposed L0–L6 definitions and recovery behavior.
3. Recover/rebuild runnable DOC MVP, independently reproduce tests and run actual brownfield adapter test. Test authorization, pause/stop, post-commit reconciliation, data isolation and ledger integrity. Publish test evidence separately from targets.
4. Verify links, architecture consistency, source hashes and public release content. Publish via branch/review, then tag an approved version. No license change, release tag or repository mutation was made in this candidate.

## Outstanding research questions

- Exact AHA, GDCN, CIF, THOS/THRP/THVB/WHVB interfaces and versions need independent source reconciliation before claiming formal compatibility.
- Should WEOF verification and WCT be bundled as a reference adapter or separately distributed? The architectural ownership is separated either way.
- What constitutes sufficient independent evidence for each workflow class, and how do delegated humans/agents return it? Define authority and threat model by effect.
- How do heterogeneous runtime adapters reliably implement control under network partitions and partial execution?
- What is the authoritative commit policy for changes that cannot be reversed? How do WCT and compensation interact across external systems?
- Calibrate numerical metrics and test simulation fidelity; no production guarantee from v0.3 thresholds.

The candidate is intentionally conservative about unvalidated research. The full historical specification is preserved so future review can promote, revise or retire details without erasing provenance.

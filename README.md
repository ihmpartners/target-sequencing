# Target Sequencing

Design documents for an embedded system that controls clay pigeon shooting traps: stand controllers that run games described in the Clay Target Markup (CTM), arm up to 24 traps per stand over a Thread mesh, and release them over a dedicated 868 MHz channel. Scoring is in scope.

**Status:** design stage. No code yet — implementation starts only when the owner gives the go-ahead.

## Contents

| File | What it holds |
| --- | --- |
| [`docs/design-context.md`](docs/design-context.md) | Decisions so far, proposals awaiting confirmation, background and open questions |
| [`docs/architecture.md`](docs/architecture.md) | System tiers, the two radio planes, turn lifecycle and trap safety states |
| [`docs/ctm-spec.md`](docs/ctm-spec.md) | CTM design specification, draft 0.3: layers, schemas, target grammar, flow, scoring, compilation |
| [`docs/hardware/trap-node-parts.csv`](docs/hardware/trap-node-parts.csv) | Shortlist of Thread modules, 868 MHz receivers and prototype kit |
| [`docs/reference/Clay_Target_Markup_language_v0.2.docx`](docs/reference/) | The owner's original CTM document (v0.2, Dec 2019), company confidential |

## Live working copies

These documents were exported from working copies that may have moved on since:

- CTM specification (editable doc): https://claude.ai/artifact/3GQeHFbAZwmGB1pNsbLDpT
- Architecture whiteboard: https://claude.ai/artifact/YGEKLoX56B3SCDvGgbMDZV
- Parts shortlist (sheet): https://claude.ai/artifact/Upd2CcjTMZT4kodcoARStH

## Confidentiality

The reference CTM document is marked Company Confidential. Keep this repository private.

# Acknowledgments

## scientific-writing (AiMl-hub)

The general writing discipline (question-first drafting, IMRaD section roles, the revision workflow, cover letters, responses to reviewers and the science-tuned humanizer pass) comes from the scientific-writing skill written by the AiMl-hub team, which this merged skill replaces.

## ml-paper-writing (Orchestra Research)

Much of this skill's ML-conference track comes from the **ml-paper-writing** skill (v1.0.0) by **Orchestra Research**, licensed under MIT and distributed in Daniel Avila's [claude-code-templates](https://github.com/davila7/claude-code-templates):

- Source: <https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/ai-research/ml-paper-writing/SKILL.md>

Reused or adapted from it:

- the narrative principle (What / Why / So What) and the one-sentence contribution;
- the introduction, methods, experiments, related work and limitations guidance;
- the citation verification workflow and `references/citation-workflow.md`;
- the venue requirements table, conversion workflow and template workflow;
- `references/writing-guide.md`, `references/checklists.md`, `references/reviewer-guidelines.md`, `references/sources.md`;
- the selection of LaTeX templates in `templates/` (the files now come from the official conference sources listed in `scientific-writing/templates/README.md`).

Changes made in this merge: hedging restricted to the Limitations section; "use the accurate verb" in place of the original "never say combine/modify/extend" advice; signposting allowed only when it states a claim; a problem-to-evidence abstract in place of Farquhar's 5-sentence formula; colons used only to introduce lists; active voice without "we" or "our"; venue-dependent section structure; a "draft first, flag with the draft" autonomy rule; and literature handling that differs between drafting and revision.

## Writing advice behind the skill

The ml-paper-writing skill synthesizes advice from Neel Nanda, Sebastian Farquhar, George Gopen and Judith Swan, Zachary Lipton, Jacob Steinhardt, Ethan Perez and Andrej Karpathy. Links are in `scientific-writing/references/sources.md`.

## LaTeX templates

The style files belong to NeurIPS, ICML, ICLR, the Association for Computational Linguistics, AAAI and COLM, and remain under their own terms.

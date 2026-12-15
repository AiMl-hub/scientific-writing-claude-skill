# scientific-writing

A Claude skill for drafting, revising and humanizing scientific papers, with a dedicated track for ML conferences (NeurIPS, ICML, ICLR, ACL/EMNLP, AAAI, COLM).

It merges two skills into one consistent set of rules:

- a general **scientific-writing** discipline: IMRaD structure, a large-to-small revision workflow, cover letters, responses to reviewers, and a science-tuned humanizer pass;
- the **ml-paper-writing** skill by Orchestra Research: narrative framing, LaTeX conference templates, citation verification and venue checklists.

## What it does

- **Two venue tracks.** Journals get IMRaD. ML conferences get contribution bullets, standalone Related Work and Limitations, and the venue checklist.
- **Problem-to-evidence abstracts.** Context, problem, gap, what was done, results with baselines, implication.
- **Assertive prose.** Hedges (may, could, suggest…) appear only in the Limitations section, apart from one "suggest" in the abstract's closing implication when the claim goes beyond what was tested. Colons introduce lists and are avoided elsewhere. Claims elsewhere are narrowed until they are true as stated.
- **The author's voice.** Active sentences with the framework or "this paper" as the subject where possible, and "we" for the authors' own actions. The author's wording stays.
- **No invented citations.** Every reference is verified in two sources and fetched by DOI or arXiv ID; anything unverifiable becomes a visible placeholder.
- **Revision workflow.** Light, standard and deep edits; reverse outlines; author queries (`[AQ: …]`) instead of invented content; tracked changes for .docx.
- **LaTeX templates** for NeurIPS 2026, ICML 2026, ICLR 2027, ACL, AAAI-27 and COLM 2026, plus a venue-conversion workflow.
- **Humanizer pass.** Removes AI-writing tells while keeping field conventions. Uses a humanizer skill if one is installed, with a built-in fallback. This skill's own rules take priority, and the final check runs after it.

American spelling is the default; British spelling is kept when the author or venue uses it.

## Install

### Claude Code

Personal (all projects):

```bash
git clone https://github.com/AiMl-hub/scientific-writing-claude-skill.git /tmp/sw
mkdir -p ~/.claude/skills
cp -r /tmp/sw/scientific-writing ~/.claude/skills/
```

Project only: copy `scientific-writing/` into `.claude/skills/` at the root of your project.

### Claude apps (claude.ai, desktop, mobile)

1. Download the repository as a ZIP, or zip the `scientific-writing/` folder so that `SKILL.md` sits inside one top-level folder.
2. Upload the ZIP in the skills section of Claude's settings (your organization may need to allow custom skills).

### Optional extras

- **Citation search:** the skill uses web search, Semantic Scholar, arXiv and CrossRef. Claude Code users can add Exa MCP for faster paper search:
  `claude mcp add exa -- npx -y mcp-remote "https://mcp.exa.ai/mcp"`
- **Python packages** for the citation scripts: `pip install semanticscholar arxiv habanero requests`
- **LaTeX:** TeX Live with `latexmk` to compile the templates.

## Usage

Ask Claude naturally, for example:

- "Draft an ICLR paper from this repo."
- "Revise my Discussion section, standard edit."
- "Convert this NeurIPS paper to ACL format."
- "Write the response to reviewers for these comments."
- "Humanize this abstract."

## Structure

```
scientific-writing/
├── SKILL.md                  # the skill
├── references/
│   ├── writing-guide.md      # Gopen & Swan, Perez, Lipton, Steinhardt
│   ├── citation-workflow.md  # Semantic Scholar / CrossRef / arXiv code
│   ├── checklists.md         # venue checklists
│   ├── reviewer-guidelines.md
│   └── sources.md
└── templates/                # LaTeX templates per venue
```

Venue requirements change every year. Check page limits and required sections against the venue's current call for papers.

## Acknowledgments

See [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md). This skill builds directly on
[ml-paper-writing](https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/ai-research/ml-paper-writing/SKILL.md)
by Orchestra Research, and on the scientific-writing skill by the AiMl-hub team. The ml-paper-writing skill is distributed in [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) under the MIT license.

## License

MIT. See [LICENSE](LICENSE). LaTeX style files in `templates/` remain under the terms set by their respective conferences.

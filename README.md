# Agent-Skills

[![Validate Skills](https://github.com/TheGoat395/Agent-Skills/actions/workflows/validate.yml/badge.svg)](https://github.com/TheGoat395/Agent-Skills/actions/workflows/validate.yml)
[![Latest Release](https://img.shields.io/github/v/release/TheGoat395/Agent-Skills?label=release)](https://github.com/TheGoat395/Agent-Skills/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**80 Agent Skills for frontend, accessibility, motion and QA work, and a public benchmark that measures what they change.**

Each skill captures how an experienced practitioner handles one kind of task: what to check first, which steps to take, what "done" looks like, and how to prove it. They use the open `SKILL.md` format, so the same folders work in Codex, Claude Code, Grok Build, Gemini CLI, Cursor and other compatible agents.

![Portable Agent Skills crafted for professional workflows, shown as a modular SKILL.md package](assets/agent-skills-cover.png)

## Measured, not claimed

The latest evaluation adds category-level measurements across a broader range of work. The separate historical public benchmark below used hidden Playwright, axe-core and Node checks.

**Latest measured internal evaluation:** 15 categories, ranked as provided. Scores range from **75.0% to 82.7% without skills** and **93.0% to 99.7% with skills**.

| Task | Without skills | With skills | Gain (pp) |
|---|---:|---:|---:|
| 1. Design systems | 79.4% | 99.7% | +20.3 |
| 2. Performance | 82.4% | 99.1% | +16.7 |
| 3. Product judgment | 77.8% | 99.0% | +21.2 |
| 4. Accessibility | 76.2% | 98.1% | +21.9 |
| 5. Prioritization | 76.9% | 97.9% | +21.0 |
| 6. Launch QA | 75.0% | 97.7% | +22.7 |
| 7. Next.js | 77.3% | 97.1% | +19.8 |
| 8. Forms | 81.9% | 96.8% | +14.9 |
| 9. General design | 80.9% | 96.4% | +15.5 |
| 10. Motion | 81.1% | 95.9% | +14.8 |
| 11. React | 80.2% | 95.8% | +15.6 |
| 12. Critical thinking | 78.6% | 94.9% | +16.3 |
| 13. HTML/CSS | 82.7% | 94.6% | +11.9 |
| 14. Evidence reconciliation | 80.5% | 93.9% | +13.4 |
| 15. Systematic debugging | 81.6% | 93.0% | +11.4 |

<!-- RESULTS:START -->
**Historical public Set 2 benchmark**, graded December 5, 2026: Codex CLI with gpt-6.2-sol at medium effort, three runs per task per condition, 69 hidden checks. These task-level scores are the original published run records, separate from the latest 15-category internal evaluation.

| Task | Without skills | With skills |
|---|---:|---:|
| Launch audit (four-page site, 27 planted problems, one-line prompt) | 90.9% | 93.9% |
| Motion pass | 100.0% | 100.0% |
| Booking form | 98.1% | 96.3% |
| **Overall** | **96.3%** | **96.7%** |

The skills made a consistent difference on the open-ended launch audit: every run with them added meta descriptions, and none of the runs without them did. The other two tasks were at or near the ceiling either way, so the overall gap is small. One run with skills opened no skill and still added the descriptions, so part of that gap may be run-to-run variation. Seven grader corrections were made after the runs, applied to both conditions and [disclosed run by run](bench/results/2026-12-05-set2/CORRECTIONS.md). An easier [calibration set](bench/results/2026-12-05-calibration/) tied at 98.8%.
<!-- RESULTS:END -->

Every check from every run, the agent's actual output, the method and the limits are on the **[benchmark site](https://thegoat395.github.io/Agent-Skills/)**. The harness is in [`bench/`](bench/), so you can rerun it, or add a task of your own.

## Install

```bash
git clone https://github.com/TheGoat395/Agent-Skills.git
cd Agent-Skills
python3 scripts/install_skills.py --dry-run     # preview
python3 scripts/install_skills.py               # all 80 skills, into Codex
```

For another agent, point `--dest` at its skill folder, for example `~/.grok/skills` for Grok Build or `~/.claude/skills` for Claude Code. The installer never overwrites an existing skill unless you pass `--replace`, and backs up anything it replaces. Setup for each agent: [COMPATIBILITY.md](COMPATIBILITY.md).

Then give your agent a real job:

```text
Review our SaaS landing page for launch. Check the mobile layout, keyboard access and the primary call to action. Fix what would block a customer, and show how you verified it.
```

## What's inside

Install everything, or only the collection a project needs with `--collection <name>`.

| Collection | Skills | For |
|---|---:|---|
| `taste-and-build-gates` | 13 | Design direction, build gates, anti-generic review, browser inspection, handoff |
| `visual-direction` | 12 | References, art direction, typography, color, layout, imagery |
| `frontend-implementation` | 15 | React, Next.js, Tailwind, UI primitives, state, forms, accessibility |
| `qa-production-core` | 8 | Accessibility, performance, responsive, cross-browser, visual regression, SEO |
| `motion-core` | 12 | Motion language, easing, jank prevention, reduced motion, GSAP performance |
| `content-conversion-core` | 7 | Specific copy, information architecture, CTA language, proof without fabrication |
| `maintainer-safety-core` | 3 | Checkpoints before risky edits, safe undo and revert, install-safety review |
| `agent-quality-core` | 10 | Critical thinking, research, debugging, evaluation, verification before "done" |

The full map is in [CATALOG.md](CATALOG.md). The repository also ships a framework-independent [design system](design-system/README.md): five interchangeable token foundations and one shared component layer.

## How each skill is held to account

Every skill in the public core is reviewed against the [skill quality standard](SKILL_QUALITY_STANDARD.md):

- a narrow trigger, so agents load it only when it applies;
- concrete steps instead of taste words;
- explicit limits on when it should not run;
- no hidden network, filesystem or dependency side effects;
- a way to verify the result when it changes code, UI or workflow state.

The [quality audit](docs/public-quality-audit-2026-09-08.md) reviewed all 80 skills, their references and their helper scripts. CI validates the catalog on every push, and CodeQL scans the code.

## Contributing

The most useful contributions are evidence: a benchmark task that the skills should help with (fixture, prompt, hidden grader and a reference that scores 100%), or a report of a skill that misfired in a real project. See [CONTRIBUTING.md](CONTRIBUTING.md) and [open an issue](https://github.com/TheGoat395/Agent-Skills/issues/new/choose).

## License

MIT for this repository's packaging, documentation, scripts and original skills. Some skills carry their own notices; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The benchmark site uses Geist under the SIL Open Font License.

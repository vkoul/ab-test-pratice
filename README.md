# A/B Testing in Practice

A hands-on, project-based course for learning to design, analyze, and communicate A/B test results like a product data scientist.

## Course Overview

You play a **product data scientist** at **FamilyNest** (Airbnb for families with young kids), working through realistic experimentation scenarios across 4 weeks:

| Week | Topic | Key Skills |
|------|-------|------------|
| 1 | Designing A/B Tests | Metrics, hypotheses, power analysis, duration, launch decisions |
| 2 | Validity Threats | Assignment imbalance (SRM), targeting errors, segment analysis |
| 3 | Early Results | Peeking problem, novelty effects, stakeholder communication |
| 4 | Concurrent Tests | Multi-arm designs, interactions, factorial experiments |

## Structure

Each week includes:
- **Study Notes** — theory, formulas, and worked examples
- **Assignment** — scaffolded practice with hints
- **Solution** — fully solved reference notebooks

Plus cross-cutting reference materials:
- Comprehensive course notes
- Cheat sheet
- Concept map
- 30 Critical Questions for self-assessment

## Getting Started

### Online (recommended)
Click the Colab badge at the top of any notebook to run it interactively in Google Colab.

### Local
```bash
git clone https://github.com/vkoul/ab-test-practice.git
cd ab-test-practice
pip install -r requirements.txt
jupyter lab
```

## Live Site

The course is deployed as a Jupyter Book at: https://vkoul.github.io/ab-test-practice/

## How to Learn from This Course

### Recommended Workflow (per week)

1. **Study Notes first** — Read actively, not passively. Run every code cell, change the parameters, see what breaks. The notes are designed as worked examples, not lectures.
2. **Attempt the Assignment blind** — Don't look at the solution. The assignments have progressive hints (expandable sections) — try without hints first, then use them if stuck. Struggle is where learning happens.
3. **Compare with the Solution** — Don't just check if your answer matches. Look at *how* the solution structures the analysis, communicates results, and makes decisions. The narrative matters as much as the code.
4. **Self-assess with 30 Critical Questions** — After all 4 weeks, answer from memory. The answer reference guide (at the bottom) tells you where each concept lives if you need to revisit.

### Tips

- **Do the weeks in order** — each builds on the previous (Week 2 assumes you can do Week 1's analysis, Week 3 assumes you know validity threats, etc.)
- **Write the stakeholder responses seriously** — the communication exercises (especially Week 3 with "Max") are where most practitioners actually fail in practice
- **Pay attention to the decision framework** — the course's real value isn't the formulas (those are googleable), it's the structured thinking: when to ship, when to wait, when to kill
- **Revisit Week 2's full checklist** after finishing all 4 weeks — by then you'll appreciate why each step exists

### Time Estimate

~2-3 hours per week if you do everything thoroughly. A focused learner can complete the full course in a weekend.

## Prerequisites

- Python basics (pandas, numpy)
- Basic statistics (mean, variance, distributions)
- No prior A/B testing experience required

## Disclaimer

This course was created with the assistance of AI (Claude by Anthropic). While the content has been reviewed for accuracy, the statistical formulas verified, and the code tested, it is provided as an educational resource "as is." The fictional company (FamilyNest), scenarios, and datasets are entirely synthetic. Always validate approaches against your own domain context before applying them in production.

<div align="center">

# Community Dev Guides

### Real data from real developers. Not another LLM-generated listicle.

[![Guides](https://img.shields.io/badge/guides-5-blue)]()
[![Community Reports](https://img.shields.io/badge/total_data_points-147-green)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Every guide is built from real community discussions: actual benchmarks, tested solutions, and gotchas reported by practitioners. All claims include numbered source references linking to the original threads. Not generic advice an LLM could produce on demand.

</div>

---

## Guides

### AI / Local LLMs

| Guide                                                                             | Data Points                         | Source                     |
| --------------------------------------------------------------------------------- | ----------------------------------- | -------------------------- |
| **[48GB VRAM LLM Playbook](https://github.com/essentialols/48gb-vram-llm-guide)** | 38 data points from 72 user reports | r/LocalLLaMA (124 upvotes) |

> Model selection, quantization configs, VRAM calculator with formulas, multi-GPU PCIe bandwidth analysis, and real performance data. All claims source-linked with numbered references.

### DevOps / Infrastructure

| Guide                                                                                                   | Data Points                    | Source                 |
| ------------------------------------------------------------------------------------------------------- | ------------------------------ | ---------------------- |
| **[AI for Infrastructure as Code](https://github.com/essentialols/ai-infrastructure-as-code-guide)**    | 16 data points from 30 reports | r/devops (45 upvotes)  |
| **[DevOps to Platform Engineering](https://github.com/essentialols/devops-platform-engineering-guide)** | 30 data points from 49 reports | r/devops (151 upvotes) |

> How teams actually use LLMs for Terraform/CloudFormation, and career paths for the DevOps -> Platform Eng transition. Includes skills readiness matrix.

### Software Engineering

| Guide                                                                                             | Data Points                   | Source                |
| ------------------------------------------------------------------------------------------------- | ----------------------------- | --------------------- |
| **[Go Modular Monolith Architecture](https://github.com/essentialols/go-modular-monolith-guide)** | 7 data points from 17 reports | r/golang (34 upvotes) |

> Real patterns and pitfalls for structuring large Go codebases without drowning in complexity.

### Career

| Guide                                                                                                | Data Points                    | Source                 |
| ---------------------------------------------------------------------------------------------------- | ------------------------------ | ---------------------- |
| **[Entry-Level Dev Survival Guide](https://github.com/essentialols/entry-level-dev-survival-guide)** | 56 data points from 97 reports | r/webdev (355 upvotes) |

> What actually works for landing dev jobs in 2025-2026. Hiring data, portfolio strategies, and career paths aggregated from 200+ comments.

---

## Repository layout

Each guide's full source also lives in this repository under `guides/`:

- `guides/48gb-vram-llm-guide`: 48GB VRAM LLM Playbook (from the standalone 48gb-vram-llm-guide repo)
- `guides/ai-infrastructure-as-code-guide`: AI for Infrastructure as Code (from the standalone ai-infrastructure-as-code-guide repo)
- `guides/devops-platform-engineering-guide`: DevOps to Platform Engineering (from the standalone devops-platform-engineering-guide repo)
- `guides/entry-level-dev-survival-guide`: Entry-Level Dev Survival Guide (from the standalone entry-level-dev-survival-guide repo)
- `guides/go-modular-monolith-guide`: Go Modular Monolith Architecture (from the standalone go-modular-monolith-guide repo)

Every guide folder holds the guide itself (`README.md`), a `LICENSE`, a `.gitignore` and a `requirements.txt`. Only `guides/48gb-vram-llm-guide` has code: `benchmarks/run_benchmark.py` and `examples/compare_quant_quality.py`, which need `llama-cpp-python>=0.3.0` (see its `requirements.txt`). As committed, both scripts still have Markdown code-fence lines at the top and bottom, which must be removed before they run.

The rest of the repository:

- `index.html`: the landing page for GitHub Pages, a static page with the same guide list and totals as this README
- `scripts/scan_demand.py`: the demand scanner described below
- `.github/workflows/scan-demand.yml`: the workflow that runs the scanner
- `CONTRIBUTING.md`: how to contribute data, fixes and topic ideas
- `requirements.txt`: empty apart from a comment; the scanner uses only the Python standard library

The guide count and the data point totals appear in this README, in `index.html` and in the repository description, and are kept in step by hand.

---

## How These Guides Are Made

1. **Demand scanning**: Reddit and StackOverflow are monitored for high-engagement questions (20+ comments, specific technical topics)
2. **Community data harvesting**: Thread comments are scraped and classified into benchmarks, solutions, gotchas, and configurations
3. **Enriched generation**: An LLM generates the guide structure, but real community data points are woven throughout
4. **Quality check**: Community citations are verified against source threads

The result: guides that contain information you can't get by just asking ChatGPT, because the value comes from aggregated real-world experience.

### What is automated in this repository

Of the steps above, only demand scanning has code here, and it covers Reddit only:

```
python3 scripts/scan_demand.py
```

The script reads the week's top posts of eight subreddits (LocalLLaMA, webdev, devops, python, nextjs, golang, rust, kubernetes), keeps posts with at least 20 comments and a score of at least 15, drops titles that match a topic an existing guide already covers, and writes the five with the most comments to `/tmp/issue_body.md`. It needs no packages and no credentials.

`.github/workflows/scan-demand.yml` runs the script with Python 3.12 every Monday at 09:00 UTC, or on manual dispatch, and opens an issue labelled `demand-signal` when the scan finds something.

The data harvesting, guide generation and citation check are not part of this repository.

## Contributing

- **Found an error?** Open an issue or PR on the specific guide repo
- **Have a topic suggestion?** Open an issue here
- **Want to add your own data?** PRs with real benchmarks/experiences are always welcome

## License

All guides are MIT licensed.

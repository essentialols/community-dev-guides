# AGENTS.md

## What this is

The hub repository for a set of five developer guides written from Reddit community threads. It holds an index of the guides (`README.md` and a GitHub Pages landing page, `index.html`), a copy of each guide's source under `guides/`, and one small Python script with a GitHub Actions workflow that scans Reddit for new guide topics. It is mostly Markdown; there is no application, no build and no test suite.

## Commands

- Demand scan: `python3 scripts/scan_demand.py`. Standard library only. It makes live requests to reddit.com, writes `/tmp/issue_body.md`, and appends `has_signals` and `count` to the file named by `GITHUB_OUTPUT` (to standard output when that variable is not set).
- There is no install, build, lint or test command. The root `requirements.txt` holds only a comment.
- `guides/48gb-vram-llm-guide/benchmarks/run_benchmark.py <model.gguf> [--max_tokens N] [--n_gpu_layers N]` and `guides/48gb-vram-llm-guide/examples/compare_quant_quality.py <model1.gguf> <model2.gguf> [--n_gpu_layers N]` are the only other code. They need `llama-cpp-python>=0.3.0`, local model files and, for the VRAM figures, `nvidia-smi`. See the gotchas before relying on them.

## Layout

- `README.md`: the public index. Guides grouped by category, each row linking to the guide's standalone repository under `essentialols`, with data point counts and the source subreddit.
- `index.html`: static landing page for GitHub Pages. One file, inline CSS, no JavaScript. It repeats the guide list and shows totals (guides, data points, user reports).
- `CONTRIBUTING.md`: contribution and style rules for the guides.
- `LICENSE`: MIT text.
- `scripts/scan_demand.py`: scans the week's top posts in the subreddits listed in `SUBREDDITS`, filters by `MIN_COMMENTS` (20) and `MIN_SCORE` (15), skips titles containing a string from `EXISTING_TOPICS`, keeps the top five by comment count.
- `.github/workflows/scan-demand.yml`: "Weekly Demand Scan". Cron Monday 09:00 UTC plus manual dispatch, Python 3.12, `issues: write`. Runs the script and, when `has_signals` is `true`, opens an issue with the label `demand-signal`.
- `guides/<name>/`: one folder per guide (`48gb-vram-llm-guide`, `ai-infrastructure-as-code-guide`, `devops-platform-engineering-guide`, `entry-level-dev-survival-guide`, `go-modular-monolith-guide`). Each has `README.md` (the guide), `LICENSE`, `.gitignore`, `requirements.txt`. The commit history shows they were imported from the standalone repositories as subtrees on 2026-10-29.

## Conventions the content follows

- A guide is a single `README.md`, written in the first person.
- Community claims carry numbered references `[N]` defined as Markdown reference links at the bottom, under a `## Sources` section, followed by `## License`. Upvote counts are quoted as collected and marked as not independently verified.
- `CONTRIBUTING.md` asks for numbered sources on every claim, explicit flags on unverified reports, tables with real numbers, and five numbered takeaways at the end.
- Guide titles, counts and descriptions in `README.md` and `index.html` are written by hand.

## Things that must change together

- Adding or removing a guide, or changing its counts: the tables in `README.md`, the badges at the top of `README.md` (guide count, total data points), the cards and the three totals in `index.html`, the "Repository layout" list in `README.md`, the list in `CONTRIBUTING.md`, and `EXISTING_TOPICS` in `scripts/scan_demand.py`. The repository description on GitHub and the owner's profile README repeat the same counts and are outside this repository.
- The current totals are 5 guides, 147 data points and 265 user reports. The per-guide figures in `README.md` add up to these.

## Do not hand-edit without the owner

- The guides under `guides/` are copies. `README.md`, `index.html` and `CONTRIBUTING.md` all point readers to the standalone repositories, and nothing in this repository keeps the two in sync. Ask the owner where a content fix should land before editing a guide here.
- Do not add quotes, upvote counts, user names, benchmarks or sources to a guide that you have not read in the source thread yourself. The guides' value rests on the references being real.

## Gotchas found by reading

- `guides/48gb-vram-llm-guide/benchmarks/run_benchmark.py` and `examples/compare_quant_quality.py` begin with a Markdown code-fence line (three backticks and the word `python`) and end with a closing fence line. As committed they are not valid Python. The guide's own README does not mention either script.
- `guides/go-modular-monolith-guide/README.md` has no title heading and breaks off in the middle of a code block in "Real-world Patterns"; the fence is never closed, so the Sources section renders inside the code block.
- `guides/entry-level-dev-survival-guide/README.md` breaks off the same way, inside a JavaScript block in Phase 3.
- Only the 48GB and the DevOps guides end with a takeaways section, although `CONTRIBUTING.md` lists it as a rule.
- `README.md` and `index.html` describe the 48GB guide as including a VRAM calculator with formulas and a PCIe bandwidth analysis; the copy under `guides/` has no such sections. `index.html` also mentions Bicep, which the infrastructure-as-code guide does not.
- `scripts/scan_demand.py` ends the issue body with an instruction to run `scripts/batch_publish.py`. That file is not in this repository.
- The workflow passes `--label "demand-signal"`. On 2026-12-16 the repository had no label of that name, no issue had ever been opened by the workflow, and GitHub listed the workflow as disabled for inactivity.
- The scan treats an HTTP or URL error for a subreddit as a warning and moves on, so a blocked or rate-limited run reports "no signals" without failing.
- The root `LICENSE` stops after the warranty paragraph; the final liability paragraph of the MIT text is missing, and no copyright holder is named. The `LICENSE` files under `guides/` are complete but also name no holder.
- Four older branches (`add-contributing`, `add-landing-page`, `add-weekly-scan`, `update-descriptions`) date from 2026-05-20 and are far behind `main`. `main` holds the newest work.

## Not without the owner

- Anything that publishes: pushing to `main` changes the public README and the GitHub Pages site.
- Re-enabling or manually dispatching the workflow, which opens public issues.
- Changing license text or adding a copyright holder.
- Changing data point counts, upvote figures or source attributions.

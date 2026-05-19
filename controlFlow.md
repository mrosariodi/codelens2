# Control Flow Diagram Process for a C Codebase (Using Clang Static Analyzer)

This document defines a repeatable process to generate control flow diagrams (CFGs) from a C codebase using Clang Static Analyzer infrastructure.

## Goals

- Produce per-function control flow diagrams from real build settings.
- Keep the process reproducible for local analysis and CI.
- Store generated artifacts in a predictable folder structure.

## Tooling

- clang
- clang static analyzer (via `scan-build` and analyzer checkers)
- graphviz (`dot`) for rendering diagrams
- a compilation database (`compile_commands.json`)

Optional helpers:

- `bear` (if the build system does not natively emit `compile_commands.json`)
- `python3` for lightweight parsing/automation scripts

## Output Convention

Use this output layout at repository root:

```text
analysis/
	cfg/
		txt/    # raw CFG dumps
		dot/    # graphviz source files
		png/    # rendered diagrams
```

## Step 1: Install Dependencies

On Ubuntu:

```bash
sudo apt update
sudo apt install -y clang clang-tools scan-build graphviz bear python3
```

Note: package names can vary by distro release. If `scan-build` is missing, install the package that provides clang static analyzer tools for your distribution.

## Step 2: Generate a Compilation Database

The analyzer must see the same flags/includes/macros as your normal build.

Choose one method:

1. If your build already exports `compile_commands.json`, use it directly.
2. If it does not, capture it during build:

```bash
bear -- make -j"$(nproc)"
```

Verify:

```bash
test -f compile_commands.json && echo "compile db ready"
```

## Step 3: Build Once with Clang Static Analyzer

Run an analyzer pass to validate the toolchain integration and collect baseline static analysis results:

```bash
scan-build --status-bugs --keep-going --use-analyzer clang make -j"$(nproc)"
```

This step is primarily a sanity check that Clang analyzer can parse and analyze your full project configuration.

## Step 4: Dump CFG for Target Translation Units

The checker `debug.DumpCFG` emits textual CFGs for each function in a translation unit.

Example for one source file:

```bash
mkdir -p analysis/cfg/txt
clang -Xclang -analyze -Xclang -analyzer-checker=debug.DumpCFG \
	-fno-color-diagnostics -c path/to/file.c \
	> analysis/cfg/txt/file.cfg.txt 2>&1
```

Important:

- Use the same include paths/macros as the real build.
- Best practice is to derive exact flags from `compile_commands.json` for each file.

## Step 5: Convert CFG Text to DOT

`debug.DumpCFG` output is text, not Graphviz DOT. Convert it with a small parser script.

Recommended script behavior:

- Parse function boundaries from CFG dump.
- Map basic blocks (for example `B0`, `B1`, ...) to DOT nodes.
- Extract successor edges and emit DOT edges.
- Write one DOT file per function for easier review.

Suggested naming:

- `analysis/cfg/dot/<translation_unit>__<function>.dot`

## Step 6: Render DOT to Images

```bash
mkdir -p analysis/cfg/png
for f in analysis/cfg/dot/*.dot; do
	base=$(basename "$f" .dot)
	dot -Tpng "$f" -o "analysis/cfg/png/${base}.png"
done
```

## Step 7: Optional Direct Graph Visualization from Analyzer

For deep path exploration (exploded graph, not plain CFG), Clang analyzer can emit Graphviz files:

```bash
clang -Xclang -analyze \
	-Xclang -analyzer-checker=core \
	-Xclang -analyzer-viz-egraph-graphviz \
	-c path/to/file.c
```

Use this when you need path-sensitive reasoning, while CFG diagrams remain the canonical control-flow view.

## Step 8: Automate End-to-End

Create a small script (for example `scripts/generate_cfg.sh`) that:

1. Ensures `compile_commands.json` exists.
2. Iterates over selected `.c` files (or all files from compile db).
3. Runs `debug.DumpCFG` with exact compile flags.
4. Converts dump text to DOT.
5. Renders PNG/SVG.
6. Writes a run summary (files processed, failures, output paths).

## Step 9: CI Integration

In CI:

- Run CFG generation on changed C files or selected critical modules.
- Publish `analysis/cfg/png` as artifacts.
- Optionally fail CI if CFG generation fails for any targeted file.

## Quality Checks

For each generated diagram, verify:

- Entry and exit blocks exist.
- Branch nodes have the expected successors.
- Loop back-edges are present.
- Error paths (`goto fail`, cleanup labels, early returns) are visible.

## Recommended Initial Scope for This Repository

Start with a narrow pilot and scale out:

1. Select 3 to 5 non-trivial `.c` files in core logic.
2. Generate CFG diagrams for all functions in those files.
3. Validate diagrams with maintainers.
4. Expand to the rest of the codebase after parser accuracy is confirmed.

## Known Limitations

- Preprocessor-heavy code can make CFG dumps harder to parse.
- Generated CFG shape depends on compile flags and macro expansion.
- Very large functions can produce dense diagrams that may need simplified rendering rules.

## Minimal Repeatable Command Set

```bash
# 1) Ensure compile database
bear -- make -j"$(nproc)"

# 2) Dump CFG for one file (replace with real flags from compile_commands.json)
mkdir -p analysis/cfg/txt
clang -Xclang -analyze -Xclang -analyzer-checker=debug.DumpCFG \
	-Iinclude -DMY_DEFINE=1 -c path/to/file.c \
	> analysis/cfg/txt/file.cfg.txt 2>&1

# 3) Convert text to dot (project script)
python3 scripts/cfg_text_to_dot.py analysis/cfg/txt/file.cfg.txt analysis/cfg/dot

# 4) Render dot
dot -Tpng analysis/cfg/dot/file__function.dot -o analysis/cfg/png/file__function.png
```

This process keeps Clang analyzer at the center, while producing diagram artifacts that are easy to review and automate.

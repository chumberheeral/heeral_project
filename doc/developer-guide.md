# ContrastCheck Developer Guide

Start with the [user guide](../README.md) for installation and a first run.
The application entry point is `main.py`. The root-level `WIP1.py` and
`hello_CH.py` are earlier coursework and are separate from the application.

## Implemented scope

ContrastCheck is a command-line tool that reads one Figma Design file, walks
its pages and nested layers, and produces a plain-text contrast report.
Supported solid foreground and ancestor background pairs receive a pass or
fail. Unsupported cases receive a manual-review reason. The CLI uses 4.5:1
for normal text, 3:1 for qualifying large text, and a conservative 4.5:1 for
layers with character style overrides.

## Developer setup

Use Python 3.10 or newer and install `requirements.txt` in a virtual
environment. The only third-party runtime dependency is `requests`.
For a live run, use your own Figma token in the `FIGMA_TOKEN` environment
variable and explicitly supply a file URL you can open. The built-in demo
file key does not grant access. The previously exposed token was revoked.

From the repository root, run the offline regression suite:

```sh
python3 -m unittest discover -s tests -v
```

The suite exercises color math, eligibility thresholds, background lookup,
report generation and API error handling with local data or mocked calls.
For live validation, run the CLI on several accessible files and give each
run its own `--output` path. Compare representative pass, fail and review
rows to the rendered Figma canvas. Record the file and observed outcome.

## Live validation

ContrastCheck successfully scanned the LifeGpt UX Case Study through the
Figma API and saved a local report. The report contained **217 passes,
28 failures, and 0 manual-review entries** after deduplication. This run
confirmed that an authorized file could be fetched, scanned, and reported.
The totals describe the tool's results under its background assumptions.

To reproduce the workflow, open a Figma Design file your account can access
and use a personal access token with the `file_content:read` permission.
Set `FIGMA_TOKEN` privately in the same terminal, then run:

```sh
python3 main.py "YOUR_FIGMA_DESIGN_URL" --output live-test-report.txt
```

Use your own token and file access when reproducing the run. The
generated LifeGpt report stays local because it contains design text.
Testing additional files and walking through a live manual-review result
remain open. A useful next case is text inside a frame with a visible
gradient fill, which should trigger an unsupported-background reason.

## Walkthrough

All production functions live in `main.py`. The application uses functions
and dictionaries rather than a class hierarchy.

| User action | Code path |
| --- | --- |
| Start the CLI and supply a file | `main()` calls `parse_arguments()`, reads the token, and uses `parse_file_key()` to normalize the input. |
| Load the file | `fetch_figma_file()` requests the file JSON. `main()` checks for a document and scans each page. |
| Inspect text | `extract_text_nodes()` recursively carries background state. `get_background_from_node()` identifies candidate fills, `get_text_color()` reads the foreground, and `get_text_contrast_requirement()` selects the threshold. |
| Read or save results | `build_report_lines()` deduplicates results and calls `calculate_contrast_ratio()`, which uses `relative_luminance()`. `write_report()` prints and saves the same results and totals. |

## Manual review in Figma

A manual-review row gives the text snippet, node ID, and reason. Open the
source file and locate the snippet using Figma's layer search or Layers panel.
If the snippet repeats, use the node ID to distinguish instances. The report
currently prints the ID as plain text. The user can inspect the selected
layer and the artwork directly underneath it on the canvas. For a simple
solid pair, compare the text and actual background colors in a contrast
checker. For images, gradients, or transparency, inspect the rendered area
where the text appears, since a single fill color may be misleading.

## Known issues and future work

- **Background inference.** Ancestor fills approximate the background. An
  overlapping sibling shape can go undetected even when an ancestor produces
  a pass or fail. Confirm visually when the canvas contains overlapping art.
- **Result location.** Deduplication can hide repeated instances. Add page and
  layer paths or direct selection links to make review easier, and retain all
  locations when grouping equivalent results.
- **Mixed styles.** Applying 4.5:1 to the entire layer can flag text whose
  individual spans all qualify as large. Keep the stricter rule for the
  course scope. Per-span checks are future work.
- **Run failures.** Missing file access, rejected credentials, and network
  timeouts stop the scan. Confirm access by opening the same file in Figma
  and check that the token is current. For an unwritable output location,
  choose a different path with `--output`.
- **Validation.** Prioritize testing more real files before refining report
  wording. A graphical interface and color-vision simulation remain outside
  the implemented scope.

# ContrastCheck

ContrastCheck is a Python command-line accessibility tool that checks text
contrast in a Figma file. It reads the file through the Figma REST API, finds
text layers, matches supported text with the nearest solid ancestor
background, and creates a WCAG AA contrast report.

## What ContrastCheck does

The current application can:

- accept a Figma file key or a full Figma design URL;
- scan text inside nested pages, frames, components, and instances;
- match text with its nearest opaque, solid ancestor background;
- calculate WCAG contrast ratios and apply the correct AA threshold: 4.5:1
  for normal text or 3:1 for qualifying large text;
- mark gradients, images, transparency, missing fills, and missing backgrounds
  as `MANUAL REVIEW` instead of producing an unreliable score;
- remove duplicate results;
- save pass, fail, and manual-review totals to a text report; and
- show readable errors for missing credentials, invalid URLs, API failures,
  timeouts, missing files, and report-writing failures.

## Requirements

- Python 3.10 or newer. The guide was verified with Python 3.13.11.
- A Figma personal access token
- View access to the Figma file being checked

## 1. Install

Open Terminal in the downloaded or cloned project folder. This is the folder
that contains `main.py` and `requirements.txt`. Run:

```bash
python3 -m pip install -r requirements.txt
```

If you use Windows PowerShell, replace `python3` in this guide with `py`.

## 2. Set up your Figma token

Open your Figma account settings, select **Security**, and generate a
personal access token with the **`file_content:read`** permission. Copy the
token while Figma displays it and store it securely. Use the same account
that can open the design you want to scan. See
[Figma's token instructions](https://developers.figma.com/docs/rest-api/personal-access-tokens/).

In macOS Terminal (zsh), copy and run this single line:

```sh
read -rs 'FIGMA_TOKEN?Paste your Figma token, then press Enter: ' && export FIGMA_TOKEN
```

When the prompt appears, copy your token from Figma, paste it, and press
Enter. The input is hidden. Keep using this same terminal window.

In Bash (common on Linux), use:

```bash
read -rsp 'Paste your Figma token, then press Enter: ' FIGMA_TOKEN && export FIGMA_TOKEN
```

On Windows PowerShell, copy the token in Figma, then type the following
command into PowerShell without replacing the token on your clipboard:

```powershell
$env:FIGMA_TOKEN = (Get-Clipboard).Trim()
```

Keep your token out of source files, screenshots, and GitHub. If it is
exposed, revoke it in Figma and generate a replacement.

## 3. Run the checker

Pass either a full Figma URL:

```bash
python3 main.py "https://www.figma.com/design/FILE_KEY/FILE_NAME"
```

or only the file key:

```bash
python3 main.py FILE_KEY
```

Choose a different report filename with:

```bash
python3 main.py FILE_KEY --output my-contrast-report.txt
```

Replace the example URL or key with your own. The default demo file may
require separate access. During a live run, the terminal shows the API
connection followed by the pages being scanned. The illustration below
shows that startup sequence from the earlier version.

![Illustrated Version 1 terminal walkthrough showing connection and page scanning](docs/images/version1-console-demo.png)

## 4. Read the report

Open `report.txt` (or your chosen output file) from the project folder in any
text editor. Look at `SUMMARY` for totals, then find any `FAIL` or
`MANUAL REVIEW` rows.

Each supported text/background pair is marked `PASS` or `FAIL`. The report
includes its ratio, text sample, Figma node ID, foreground color, background
color, background container, text-size category, and required threshold. Text
at least 24 px is treated as large text. Bold text with a weight of at least
700 is treated as large beginning at 18.66 px. Missing or invalid style data
uses the stricter normal-text threshold. Layers containing mixed character
styles also use 4.5:1 because a smaller span may not qualify as large text.
Results that cannot be calculated honestly are marked `MANUAL REVIEW` with a
reason. Use the text snippet and node ID to locate the layer in Figma, then
inspect what is actually behind the text on the canvas. For a solid
foreground and background, compare the rendered colors in a contrast
checker. Use extra care with gradients, images, and transparent layers.

The LifeGpt live run below shows 217 passed results, 28 failed results, and
zero manual-review entries. The totals describe the results after duplicate
entries are grouped.

![Live LifeGpt terminal output showing the contrast results and saved report](docs/images/lifegpt-live-results.png)

## Troubleshooting

| What you see | What to do |
| --- | --- |
| Python cannot open `main.py` | Open the project folder in Terminal and run the command there. |
| `No module named 'requests'` | Run the installation command with the same Python command you use to start the app. |
| `FIGMA_TOKEN is missing` | Set the token in the same terminal window before running the app. |
| Figma rejected the token or file access | Check token expiration, the `file_content:read` permission, and that the token's account can open the file. |
| File was not found | Copy the full Figma Design URL again and try it inside quotes. |
| Request timed out | Check your network connection and retry. |
| Report could not be saved | Pick an output filename or folder where you can write files. |

## Current limitations

- ContrastCheck supports the nearest single, opaque, solid ancestor fill.
- It does not determine whether a sibling shape overlaps the text.
- Images, gradients, multiple fills, and transparency require manual review.
- The tool reads Figma's reported font size and weight but does not independently
  verify whether a font's visual appearance matches its numeric weight.
- Color-vision simulation and a graphical interface remain optional future
  features and are not part of the working application yet.

Use the results as a starting point for visual review. For implementation,
automated tests, and project structure, see the
[developer guide](doc/developer-guide.md).

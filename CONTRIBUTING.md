# Contributing

Thanks for considering a contribution to Mod & Game Integrity Analyzer.

## Ways to help

- Report bugs and false positives/negatives with the issue templates.
- Improve the sample report, schema, or interactive dashboard.
- Suggest new heuristic checks or loader detection improvements.
- Improve documentation and examples.

## Development setup

There is no build step.

- **Launcher / scanner:** edit `ModIntegrityAnalyzer.bat` on Windows 10 or 11. Keep
  line endings as **CRLF**. Do not change the bootstrap section between
  `#__BOOTSTRAP__` and `#__END_BOOTSTRAP__` unless the change is intentional and tested.
- **Dashboard:** edit `docs/scanner.html`; it is a single self-contained HTML file with
  inline CSS and JavaScript and loads no external resources.
- **Report example / schema:** keep `docs/example_scan_report.json` valid against
  `docs/scan-report-schema.json` whenever either file changes.

## Testing your change

1. Run the launcher on a disposable Windows VM or test machine.
2. Verify every phase prints its OK line and the final summary renders correctly.
3. Test the `auto` argument with a saved code / `activation.txt`:
   `ModIntegrityAnalyzer.bat auto`.
4. Open `docs/scanner.html` in a current Chrome, Edge or Firefox and check:
   - Start scan, playback speeds, and Skip to results.
   - Live log, mod inventory and JSON tabs.
   - The final result panel shows **NO THREATS DETECTED**, 12 mods and risk 0/100.
5. Confirm `git ls-files --eol ModIntegrityAnalyzer.bat` still reports `w/crlf`.

## Pull requests

- Keep changes focused and describe the user-visible effect in the PR description.
- Include before/after output or a screenshot for UI changes.
- Do not commit personal data, verification codes, access tokens, or local test
  artifacts.
- By contributing, you agree that your contributions are licensed under the MIT
  License (see `LICENSE`).

## Code style

- **Batch:** use `set "VAR=value"` quoting, keep labels lowercase, avoid trailing spaces.
- **HTML/CSS/JS:** no frameworks or trackers; prefer clear semantic markup and
  dependency-free JavaScript.
- **JSON:** two-space indentation and a trailing newline.
- **Markdown:** wrap prose near 80 columns where practical.

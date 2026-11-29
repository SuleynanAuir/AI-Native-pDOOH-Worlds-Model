# Reports

- [Chinese operational handover](handover-report-zh.html): standalone HTML with embedded screenshots.
- [English technical report](ai-native-pdooh-report.pdf): final four-page PDF with ten references.
- [LaTeX source](latex-pdooh/report.tex): editable manuscript; compilation instructions in [README.txt](latex-pdooh/README.txt).

Recreate an Overleaf package when needed; generated ZIP files are not retained:

```bash
cd reports/latex-pdooh
zip -r ../latex-pdooh-source.zip report.tex README.txt figures
```

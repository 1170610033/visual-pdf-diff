# Visual PDF Diff — Offline Visual & Semantic PDF Regression

100% offline, pure-JVM visual and semantic PDF diffing for **JetBrains IDEs** (IntelliJ IDEA, PyCharm, WebStorm, Rider, GoLand, DataGrip 2024.3+) plus a free **Apache-2.0 Headless CI CLI**.

Built for backend & QA teams generating invoices, bank statements, contracts, and compliance reports (JasperReports, iText, WeasyPrint, Playwright, ReportLab, LaTeX).

## Free Headless CI CLI (Apache 2.0)

Download `visual-pdf-diff-cli-1.0.0.jar` from **Releases** (zero license-server calls — runs cleanly in air-gapped CI runners):

```bash
java -jar visual-pdf-diff-cli-1.0.0.jar \
  baseline-pdfs/ \
  generated-pdfs/ \
  --ignore .pdfdiffignore.json \
  --changed-only \
  --html build/pdf-diff-report.html \
  --junit build/pdf-diff-junit.xml \
  --json build/pdf-diff-summary.json \
  --fail-on-diff
```

## JetBrains IDE Plugin (Freemium)

- Install directly from **[JetBrains Marketplace](https://plugins.jetbrains.com/plugin/37127-visual-pdf-diff)** (or search `Visual PDF Diff` inside `Settings → Plugins → Marketplace`).

- **Free (Personal & Ad-hoc Review):** Unlimited continuous split/overlay/swipe viewing, word-level red/green visual diff highlights, search, zoom, and drag-and-drop PDF comparison.
- **Pro ($24/yr Individual · $79/yr Org · 30-day Free Trial):** Smart Page Alignment, interactive single-page/all-pages Draw-to-Ignore `Mask` authoring `.pdfdiffignore.json`, Production Structural `Audit` (SHA-256, unembedded fonts, hyperlinks, AcroForm, annotations, signatures), Batch Folder Regression, one-click `Accept Right as Baseline`, PR Markdown, and Audit HTML reports.

## Legal & Support

- [Privacy Policy](PRIVACY.md)
- [End User License Agreement (EULA)](EULA.md)
- Bug reports & feature requests: GitHub Issues

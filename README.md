# summarize_docs

Batch summarize documents with Claude AI.

## Quick Start

```bash
pip install anthropic
export ANTHROPIC_API_KEY="your-key-here"

python summarize_docs.py ./docs/ --format md
```

## Features

- Summarize entire folders or single files
- Supports: txt, md, py, js, ts, html, csv, json, yaml, pdf
- 3 summary styles: bullet (default), paragraph, tldr
- Output as text or markdown

## Usage

```bash
# Single file
python summarize_docs.py report.txt

# Entire folder
python summarize_docs.py ./docs/

# Markdown output
python summarize_docs.py ./docs/ --format md --output summary.md

# Paragraph style
python summarize_docs.py ./docs/ --style paragraph

# TL;DR
python summarize_docs.py report.txt --style tldr
```

## Requirements

- Python 3.10+
- `anthropic` package
- ANTHROPIC_API_KEY environment variable

Optional: `pypdf2` for PDF support

```bash
pip install pypdf2
```

## Cost

~$0.001 per document with Claude Haiku.

## License

MIT

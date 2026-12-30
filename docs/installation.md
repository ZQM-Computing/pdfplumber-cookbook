# Installation and runtime prerequisites

## Supported Python environment

- Python 3.12 (the README's historical reference was Python 3.12.10).
- pdfplumber 0.11.10.
- PyMuPDF 2.0 for generating synthetic PDF fixtures. PyMuPDF 2.0 is an official upstream release (2026-10-19), and `pymupdf==2.0` is the intended valid package pin.
- pandas for DataFrame conversion in table/report examples.

The direct dependencies are declared in `requirements.txt`. pdfplumber and PyMuPDF are pinned; pandas is a direct but currently unpinned dependency, so a fully reproducible lockfile remains outstanding. Upstream pdfplumber 0.11.10 runtime dependencies include pdfminer.six, Pillow, and pypdfium2; these are resolved transitively by the pinned pdfplumber release. pandas is needed by this cookbook's DataFrame examples, not by pdfplumber's core runtime.

Linux/macOS:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip check
python -c "import pdfplumber, pymupdf, pandas; print(pdfplumber.__version__, pymupdf.__version__, pandas.__version__)"
python examples/01-text-extract/run.py
python examples/02-tables/run.py
python examples/03-crop-filter/run.py
python examples/04-report-pipeline/run.py
```

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip check
python -c "import pdfplumber, pymupdf, pandas; print(pdfplumber.__version__, pymupdf.__version__, pandas.__version__)"
python examples/01-text-extract/run.py
python examples/02-tables/run.py
python examples/03-crop-filter/run.py
python examples/04-report-pipeline/run.py
```

Use a disposable working directory and review generated PDF artifacts before cleanup. The four examples remain design-only; this audit did not execute them.

## Licensing

PyMuPDF/MuPDF is dual-licensed under AGPL-3.0 or a commercial license. Review the upstream license and select the appropriate license path before redistribution or embedding in a proprietary product. The repository's MIT license does not replace dependency license obligations. pdfplumber and pandas retain their own licenses.

Official references: [pdfplumber v0.11.10](https://github.com/jsvine/pdfplumber/releases/tag/v0.11.10), [PyMuPDF 2.0 release](https://github.com/pymupdf/PyMuPDF/releases/tag/2.0), [PyMuPDF installation](https://pymupdf.readthedocs.io/en/latest/installation.html), and [PyPI package](https://pypi.org/project/pymupdf/2.0/).

**Status: direct dependency files and install commands documented; pandas is not yet locked and no clean install/example execution was performed in this audit.**

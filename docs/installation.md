# Installation and runtime prerequisites

## Supported Python environment

- Python 3.12 (the README's historical reference was Python 3.12.10).
- pdfplumber 0.11.10.
- PyMuPDF 2.0 for generating synthetic PDF fixtures. PyMuPDF 2.0 is an official upstream release (2026-10-19), and `pymupdf==2.0` is the intended valid package pin.
- pandas 3.1.2 for DataFrame conversion in table/report examples.

The direct dependencies are declared in `requirements.txt`. pdfplumber and PyMuPDF are pinned; pandas is a direct pinned dependency (`pandas==3.1.2`), selected from the latest upstream pandas release on 2026-12-29; upstream metadata supports Python >=3.11. This is not a complete lockfile: transitive dependencies and wheel resolution still need clean-environment validation. Upstream pdfplumber 0.11.10 declares `pdfminer.six==20260107`, `Pillow>=12.2.0`, and `pypdfium2>=5.9.0`; these are resolved transitively by the pinned pdfplumber release. pandas is needed by this cookbook's DataFrame examples, not by pdfplumber's core runtime. The newer upstream pdfplumber 0.11.11 release (2026-11-20) raises the Pillow and pypdfium2 minimums; the cookbook deliberately retains 0.11.10 until the newer dependency set and examples are validated.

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

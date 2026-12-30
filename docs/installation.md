# Installation and runtime prerequisites

## Version and dependency boundary

The README records pdfplumber 0.11.10, Python 3.12.10, and a historical “PyMuPDF 2.0” fleet dependency; pandas was inherited from a separate Streamlit environment. These are not a reproducible project dependency declaration. Do not rely on another application's environment or assume the PyMuPDF version label is a valid package release.

## Isolated environment

Use Python 3.12 and install direct dependencies in a dedicated virtual environment. The repository currently has no pinned requirements file; resolve and record exact compatible versions of pdfplumber, pandas, and PyMuPDF from their official installation documentation before treating the environment as reproducible.

Linux/macOS:
```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

Windows PowerShell:
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

Use the official [pdfplumber documentation](https://github.com/jsvine/pdfplumber) for package installation and supported Python versions. Add explicit dependency pins/lockfile before running the design-only patterns. PyMuPDF is only needed if the examples use it to generate PDFs; pandas is needed for DataFrame conversion, not for basic text extraction.

**Status: isolated environment instructions documented; dependency pins and all four examples remain unverified.**

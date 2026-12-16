# PY File Sorter

## In Simple Terms
- **What it is for:** Cleaning up messy folders (like `Downloads` or `Desktop`) automatically with one click.
- **What it does:** Scans a folder you select in a desktop window and moves files into neat category subfolders (images, documents, videos, archives, code, etc.).
- **How it works:** Built with Python and PyQt5 (`file_organizer.py`), it checks each file extension in the target folder, creates category directories as needed, and moves files safely while showing a progress bar.

---

## Full Technical Details

### Files
- `file_organizer.py` — Main PyQt5 GUI application and sorting engine
- `creating file.py` — Helper script to generate sample test files for testing sorting rules
- `docs/` — Supporting notes and documentation
- `icon.png`, `screenshot.png`, `shorted.png`, `unshorted.png` — App icon and before/after previews

### Requirements & Run
```bash
pip install PyQt5
python3 file_organizer.py
```

Repository: `https://github.com/princewithwifi/PY-File-shorter`

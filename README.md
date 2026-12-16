<p align="center">
  <img src="icon.png" width="96" alt="PY File Sorter Icon"/>
</p>

<h1 align="center">📂 PY File Sorter</h1>

<p align="center">
  <strong>One-click PyQt5 desktop app to organize cluttered folders by file type</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/GUI-PyQt5-41CD52?style=flat-square&logo=qt&logoColor=white" alt="PyQt5">
  <img src="https://img.shields.io/badge/Repo-PY--File--shorter-181717?style=flat-square&logo=github" alt="GitHub">
</p>

> **In Simple Terms:** **PY File Sorter** cleans up messy folders like `Downloads` or `Desktop` in seconds. You pick a folder in the desktop window, click organize, and it automatically sorts every file into clean subfolders (`Images`, `Videos`, `Documents`, `Music`, `Archives`, `Code`) while showing a live progress bar.

---

## 🖼️ Screenshots & Before / After

<p align="center">
  <img src="screenshot.png" width="600" alt="PY File Sorter App Screenshot"/>
</p>

<table>
  <tr>
    <td align="center"><img src="unshorted.png" width="380" alt="Before Sorting"/><br/><sub><b>Before (Unsorted Folder)</b></sub></td>
    <td align="center"><img src="shorted.png" width="380" alt="After Sorting"/><br/><sub><b>After (Sorted into Categories)</b></sub></td>
  </tr>
</table>

---

## 🗂️ Supported Categories

| Category Folder | File Extensions Matched |
| :--- | :--- |
| **Images** | `.jpg`, `.jpeg`, `.png`, `.gif`, `.bmp`, `.svg`, `.webp` |
| **Videos** | `.mp4`, `.mkv`, `.flv`, `.avi`, `.mov`, `.wmv` |
| **Documents** | `.pdf`, `.docx`, `.doc`, `.txt`, `.xlsx`, `.pptx`, `.csv` |
| **Music** | `.mp3`, `.wav`, `.aac`, `.flac`, `.ogg` |
| **Archives** | `.zip`, `.rar`, `.7z`, `.tar`, `.gz` |
| **Code** | `.py`, `.js`, `.html`, `.css`, `.cpp`, `.java`, `.c`, `.php` |

---

## ⚙️ How It Works

```text
Select Target Folder (QFileDialog)
        │
        ▼
Scan entries & match file extension against category map
        │
        ▼
Create missing category folders ──► Move files safely + update QProgressBar
```

Includes `creating file.py` to generate a realistic test directory of mixed dummy files for safe testing.

---

## 📁 Project Structure

```text
PY-File-shorter/
├── file_organizer.py   # PyQt5 GUI & extension-based file sorting engine
├── creating file.py    # Test-folder generator for trying out sorting
├── docs/               # Additional project notes
├── icon.png            # Application icon
├── screenshot.png      # Main window screenshot
├── unshorted.png       # Before-sorting preview
└── shorted.png         # After-sorting preview
```

---

## 🚀 Installation & Run

```bash
git clone https://github.com/princewithwifi/PY-File-shorter.git
cd PY-File-shorter
pip install PyQt5
python3 file_organizer.py
```

---

<p align="center">Built by <a href="https://github.com/princewithwifi">princewithwifi</a></p>

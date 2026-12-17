# 📁 File Organizer

A Python automation tool that organizes files into different categories, reducing the manual effort required to keep folders organized.

## 🎯 Purpose

File Organizer scans a specified directory and automatically moves files into designated folders based on their file extensions.

For example:

```text
.jpg  → Images
.pdf  → Documents
.xlsx → Spreadsheets
.mp4  → Videos
.mp3  → Audio
.zip  → Archives
```

## ✨ Features

- Automatic file organization
- Automatic creation of destination folders
- File classification by extension
- Automatic file movement
- Prevention of accidental overwriting of existing files
- Operation logging
- Execution summary report
- Counters for files found, successfully moved, and failed

## 🛠️ Technologies

- Python 3
- `pathlib`
- `shutil`
- `datetime`

## 📂 Supported Categories

The organizer currently supports categories such as:

- Images
- Documents
- Spreadsheets
- Presentations
- Audio
- Videos
- Archives

## ▶️ How to Run

### 1. Clone the Repository

```bash
git clone URL_DO_REPOSITORY
```

Replace `URL_DO_REPOSITORY` with the actual repository URL.

### 2. Navigate to the Project Directory

```bash
cd File-organizer
```

### 3. Run the Program

```bash
python main.py
```

The program will scan the configured directory and automatically organize its files.

## 📊 Example Output

```text
Files found: 11
Successfully moved: 11
Errors: 0

Log file: organizer.log
```

## 📋 Project Structure

```text
File-organizer/
├── main.py
└── README.md
```

## 🚧 Planned Improvements

- Graphical user interface (GUI)
- User-configurable file categories
- Dry-run mode to preview changes before moving files
- More flexible file extension handling
- Improved handling of unsupported or unknown file types
- More detailed execution reports

## 👨‍💻 Author

Leandro Manfrotti

Developed as part of a Python automation portfolio.

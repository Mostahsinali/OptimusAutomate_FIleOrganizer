# OptimusAutomate_FIleOrganizer
"""
TASK 3: File Organizer Script
Optimus Automate — Python Programming Internship
"""

import os
import shutil
import argparse
import logging
from datetime import datetime
from pathlib import Path

# ─── CATEGORY RULES ────────────────────────────────────────────────────────────

DEFAULT_RULES = {
    "Documents": [".pdf", ".doc", ".docx", ".txt", ".odt", ".rtf", ".md"],
    "Images":    [".jpg", ".jpeg", ".png", ".gif", ".bmp", ".svg", ".webp", ".ico"],
    "Videos":    [".mp4", ".mkv", ".avi", ".mov", ".wmv", ".flv", ".webm"],
    "Audio":     [".mp3", ".wav", ".flac", ".aac", ".ogg", ".m4a"],
    "Archives":  [".zip", ".tar", ".gz", ".rar", ".7z", ".bz2"],
    "Code":      [".py", ".js", ".ts", ".html", ".css", ".java", ".cpp", ".c",
                  ".cs", ".php", ".rb", ".go", ".rs", ".json", ".xml", ".yaml", ".yml"],
    "Data":      [".csv", ".xlsx", ".xls", ".db", ".sql", ".sqlite"],
    "Executables": [".exe", ".msi", ".apk", ".dmg", ".sh", ".bat"],
}

# ─── LOGGING SETUP ─────────────────────────────────────────────────────────────

def setup_logger(log_dir: Path, dry_run: bool) -> logging.Logger:
    log_dir.mkdir(parents=True, exist_ok=True)
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    mode = "dryrun" if dry_run else "run"
    log_file = log_dir / f"organizer_{mode}_{timestamp}.log"

    logger = logging.getLogger("FileOrganizer")
    logger.setLevel(logging.INFO)

    # File handler
    fh = logging.FileHandler(log_file)
    fh.setFormatter(logging.Formatter("%(asctime)s | %(levelname)s | %(message)s"))
    logger.addHandler(fh)

    # Console handler
    ch = logging.StreamHandler()
    ch.setFormatter(logging.Formatter("%(message)s"))
    logger.addHandler(ch)

    logger.info(f"{'[DRY RUN] ' if dry_run else ''}Log file: {log_file}")
    return logger


# ─── ORGANIZER LOGIC ───────────────────────────────────────────────────────────

def build_extension_map(rules: dict) -> dict:
    """Invert rules dict: ext -> folder_name"""
    ext_map = {}
    for folder, extensions in rules.items():
        for ext in extensions:
            ext_map[ext.lower()] = folder
    return ext_map


def organize_directory(
    target_dir: Path,
    dry_run: bool,
    rules: dict,
    logger: logging.Logger,
    by_date: bool = False
):
    ext_map = build_extension_map(rules)
    moved = 0
    skipped = 0
    errors = 0

    files = [f for f in target_dir.iterdir() if f.is_file()]
    logger.info(f"Found {len(files)} files in '{target_dir}'")
    logger.info(f"Mode: {'DRY RUN (no changes)' if dry_run else 'LIVE RUN'}")
    logger.info("─" * 50)

    for file in files:
        ext = file.suffix.lower()
        category = ext_map.get(ext, "Others")

        if by_date:
            mod_time = datetime.fromtimestamp(file.stat().st_mtime)
            dest_folder = target_dir / category / mod_time.strftime("%Y-%m")
        else:
            dest_folder = target_dir / category

        dest_path = dest_folder / file.name

        # Handle name conflicts
        if dest_path.exists():
            stem = file.stem
            suffix = file.suffix
            counter = 1
            while dest_path.exists():
                dest_path = dest_folder / f"{stem}_{counter}{suffix}"
                counter += 1

        action = f"MOVE  '{file.name}'  →  '{dest_path.relative_to(target_dir)}'"

        if dry_run:
            logger.info(f"[DRY RUN] {action}")
            moved += 1
        else:
            try:
                dest_folder.mkdir(parents=True, exist_ok=True)
                shutil.move(str(file), str(dest_path))
                logger.info(f"✅  {action}")
                moved += 1
            except Exception as e:
                logger.error(f"❌  FAILED '{file.name}': {e}")
                errors += 1

    logger.info("─" * 50)
    logger.info(f"Summary → Moved: {moved}  |  Skipped: {skipped}  |  Errors: {errors}")
    return moved, skipped, errors


def undo_last_run(log_dir: Path, target_dir: Path, logger: logging.Logger):
    """Parse the latest non-dry-run log and reverse moves."""
    logs = sorted(log_dir.glob("organizer_run_*.log"), reverse=True)
    if not logs:
        logger.info("No previous run log found to undo.")
        return

    latest = logs[0]
    logger.info(f"Undoing moves from: {latest.name}")

    undone = 0
    with open(latest) as f:
        for line in f:
            if "MOVE" in line and "→" in line:
                try:
                    parts = line.split("MOVE")[1].strip().split("→")
                    src_name = parts[0].strip().strip("'")
                    dest_rel = parts[1].strip().strip("'")
                    dest_abs = target_dir / dest_rel
                    src_abs  = target_dir / src_name
                    if dest_abs.exists():
                        shutil.move(str(dest_abs), str(src_abs))
                        logger.info(f"↩  Restored '{src_name}'")
                        undone += 1
                except Exception as e:
                    logger.error(f"Undo error: {e}")

    logger.info(f"Undone: {undone} file(s)")


# ─── CLI ───────────────────────────────────────────────────────────────────────

def main():
    parser = argparse.ArgumentParser(
        description="📁 File Organizer — Optimus Automate Internship Task 3"
    )
    parser.add_argument(
        "directory",
        nargs="?",
        default=".",
        help="Directory to organize (default: current directory)"
    )
    parser.add_argument(
        "--dry-run",
        action="store_true",
        help="Preview changes without moving any files"
    )
    parser.add_argument(
        "--by-date",
        action="store_true",
        help="Also group files into YYYY-MM subfolders by modification date"
    )
    parser.add_argument(
        "--log-dir",
        default="organizer_logs",
        help="Directory to save log files (default: organizer_logs)"
    )
    parser.add_argument(
        "--undo",
        action="store_true",
        help="Undo the last live run using its log file"
    )

    args = parser.parse_args()

    target_dir = Path(args.directory).resolve()
    log_dir    = Path(args.log_dir).resolve()

    if not target_dir.exists():
        print(f"❌  Directory not found: {target_dir}")
        return

    logger = setup_logger(log_dir, dry_run=args.dry_run)

    print(f"\n📁 File Organizer")
    print(f"   Target : {target_dir}")
    print(f"   Mode   : {'DRY RUN' if args.dry_run else 'LIVE'}")
    print(f"   By Date: {'Yes' if args.by_date else 'No'}")
    print()

    if args.undo:
        undo_last_run(log_dir, target_dir, logger)
    else:
        organize_directory(target_dir, args.dry_run, DEFAULT_RULES, logger, args.by_date)


if __name__ == "__main__":
    main()

# Dumitru's Photo & Screenshot Duplicate Cleaner (Perceptual Hashing, Python)

This is a Python tool for finding **visually identical or near-identical images** inside a folder (photos, screenshots, exports, re-saved copies, etc.).

Instead of checking if files are byte-for-byte the same, it uses **perceptual hashing** to detect images that *look* the same even when they were resized, recompressed, or saved again.

You can then:

- Review the detected groups in a simple **Streamlit UI**.
- Keep one image per group and **move** the rest to another folder.
- Or **delete** the extra copies (use with care).

It only works on existing image files (it does not capture from a camera).

---

## Quickstart (recommended: Streamlit UI)

1) Install dependencies:

```bash
pip install -r requirements.txt
```

2) Start the UI:

```bash
python -m streamlit run streamlit_app.py
```

3) In the app:

- Set **Folder path** to the directory that contains your images.
- Click **Scan for duplicates**.
- Review groups and choose **Move duplicates** or **Delete duplicates**.

---

## What this project does (in plain words)

Think of it as a “duplicate finder” that groups images by how similar they look:

1. It lists image files in your folder (optionally including subfolders).
2. It generates a compact visual fingerprint (“hash”) for each image.
3. It compares hashes to measure similarity.
4. It outputs groups of images that are likely duplicates/near-duplicates.

---

## Features

- **Duplicate detection** via perceptual hashes:
  - Supports `phash`, `ahash`, `dhash`, `whash` via `imagehash` library
  - Configurable hash size and Hamming distance threshold
- **Visual inspection**:
  - Streamlit UI to view each duplicate group with thumbnails
- **File management**:
  - Move duplicates to a chosen folder (keeps 1 image per group)
  - Optionally delete duplicates directly from disk
- Two ways to use:
  - CLI (command line)
  - Streamlit web UI

---

## Core Idea (Perceptual Hashing)

Instead of comparing raw files (which would only detect exact binary duplicates), we use **perceptual hashing**, which tries to capture *how an image looks*.

High level:

1. Load image → resize → grayscale.
2. Compute a small hash (e.g. 8×8 = 64 bits).
3. Similar-looking images have similar hashes.
4. Compare hashes using **Hamming distance**:
   - Distance = number of differing bits.
   - Distance ≤ threshold → images are considered near-duplicates.

This makes the method robust to:
- Small resizes
- Slight crops
- Minor brightness/contrast changes
- Re-encoding artifacts

---

## How to use (Streamlit UI)

Run:

```bash
python -m streamlit run streamlit_app.py
```

Main controls (sidebar):

- **Folder path**: where your photos/screenshots are.
- **Scan recursively**: include subfolders.
- **Hash type**:
  - `phash`: good general default for photos.
  - `dhash`: often good for screenshots/UI.
  - `ahash`: fastest but less robust.
  - `whash`: can work well for some image styles.
- **Hash size**: higher is more precise but slower (default `8` is fine).
- **Similarity threshold** (Hamming distance):
  - lower = stricter (fewer matches)
  - higher = more tolerant (more near-duplicates)
- **Keep strategy**:
  - `first`: keeps the first discovered image in each group
  - `largest`: keeps the largest file in each group

Actions:

- **Move duplicates**: moves non-kept images into your destination folder.
- **Delete duplicates in place**: permanently deletes non-kept images.

Safety tip: start with **Move duplicates** until you trust the settings.

---

## How to use (CLI)

The CLI is useful when you want automation, JSON output, or to run it without a UI.

### 1) Help

```bash
python main.py --help
```

### 2) Scan a folder

```bash
python main.py "C:\\path\\to\\your\\images" -r
```

### 3) Save a JSON report

```bash
python main.py "C:\\path\\to\\your\\images" -r --output-json duplicates.json
```

### 4) Move duplicates (keep one per group)

```bash
python main.py "C:\\path\\to\\your\\images" -r --move-duplicates-to "C:\\path\\to\\duplicates_moved" --keep-strategy largest
```

---

## JSON output format

If you pass `--output-json`, the tool saves groups like this:

- A list of groups
- Each group contains:
  - `reference`: the image that is kept
  - `duplicates`: the other images in that group

This is useful for auditing before moving/deleting.

---

## How it’s implemented (code map)

- `duplicate_cleaner/image_loader.py`: finds supported image files in a folder.
- `duplicate_cleaner/hashing.py`: computes perceptual hashes using Pillow + imagehash.
- `duplicate_cleaner/similarity.py`: compares hashes and groups similar images.
- `duplicate_cleaner/report.py`: prints groups to console / saves JSON.
- `duplicate_cleaner/actions.py`: moves (and related file operations).
- `duplicate_cleaner/cli.py` + `main.py`: command line entry point.
- `streamlit_app.py`: Streamlit UI for scanning + actions.

---

## Troubleshooting

### Streamlit opens but shows no images

- Make sure **Folder path** points to the folder with your image files.
- Try enabling **Scan recursively**.

### Too many false duplicates

- Lower the **Similarity threshold** (e.g. from `5` down to `3`).
- Increase **Hash size** a bit (e.g. `8` → `10`).

### Not finding duplicates you expect

- Increase the **Similarity threshold** (e.g. `5` → `7`).
- Try switching `phash` ↔ `dhash`.

### Delete is scary

- Use **Move duplicates** first, inspect the moved folder, then delete later if needed.

---

## Project Structure

```text
photo_duplicate_cleaner/
├─ duplicate_cleaner/
│  ├─ __init__.py           # exports CLI main() if needed
│  ├─ cli.py                # CLI entrypoint (argparse)
│  ├─ image_loader.py       # file discovery (iterating image files)
│  ├─ hashing.py            # perceptual hashing (imagehash + Pillow)
│  ├─ similarity.py         # HashedImage model, grouping via Union-Find
│  ├─ report.py             # console + JSON reports
│  ├─ actions.py            # move/delete duplicate files
├─ main.py                  # simple entrypoint for CLI
├─ streamlit_app.py         # Streamlit UI for visual inspection & actions
├─ requirements.txt         # Python dependencies
└─ README.md                # (this documentation)

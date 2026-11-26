# Genre Lens — Local Web UI for IDC409 Music Genre Classification

A 100% local web application tailored directly to `KalsiBros4/idc409-music-genre-classification`.

## What It Does
- **Exact Repo Model & Features**: Uses the 57 GTZAN audio features and the repository's winning **SVM (RBF, C=10, StandardScaler)** pipeline alongside **Logistic Regression** and **Random Forest** for comparison.
- **Audio Clip Analysis**: Upload `.wav`, `.au`, `.mp3`, `.m4a`, `.flac`, or `.ogg` clips (clips longer than 30s are analysed from the middle 30 seconds).
- **Verdict & Warnings**: Predicted genre, confidence %, runner-up, plain-English summary, uncertainty warnings, and out-of-distribution detection.
- **Why It Thinks So**: Compares all 57 measurements against typical database values for the winning genre and runner-up across **Rhythm, Brightness, Loudness, Harmony, and Timbre**, highlighting strongest supporting traits and opposing traits.
- **Clip Info**: Tempo (BPM), estimated musical key, loudness (dBFS), dynamic range, brightness (Hz), percussive share (%), 12-bin pitch-class chart, mel spectrogram, and interactive waveform playback.
- **Closest Clips & SQLite Integration**: Finds the top 5 most similar tracks via cosine similarity on standardized 57 features and syncs with `data/music_genre.db` via `src/database_utils.py`.

## Running Locally

The Python 3.12 virtual environment (`.venv`) and `ffmpeg` (`imageio-ffmpeg`) are already installed in this folder.

### 1. Train on Your Real GTZAN Database
Either from `features_30_sec.csv`:
```powershell
.venv\Scripts\python.exe train_model.py --csv path\to\features_30_sec.csv
```
Or from an audio folder (`genres_original`, one subfolder per genre):
```powershell
.venv\Scripts\python.exe train_model.py --audio path\to\genres_original
```
(You can also upload `features_30_sec.csv` or enter your local folder path directly inside the web UI via **Database & Model**.)

### 2. Start the Web Page (No Antigravity Required)
Double-click the **Genre Lens** shortcut on your Desktop (or [start_genre_lens.bat](start_genre_lens.bat) in this folder) — it starts the local server using `.venv` and automatically opens `http://127.0.0.1:5000` in your browser once ready. Keep the terminal window open while using the app, and close it to stop the server.

Or run from a terminal:
```powershell
.venv\Scripts\python.exe app.py --open
```

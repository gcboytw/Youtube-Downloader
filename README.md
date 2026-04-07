# YouPy - YouTube Downloader (Yt-Dlp Powered)

一個基於 `yt-dlp` 的高效 YouTube 下載工具，支援命令列操作與多種實用功能。本專案目前已遷移至 `uv` 進行套件管理。

---

## ✨ 主要功能

- **多模式下載**：支援單一影片、播放清單 (Playlist) 以及從檔案讀取連結進行批次下載。
- **字幕抓取**：支援自動偵測並提取 YouTube 字幕 (srt 格式)，優先抓取繁體中文。
- **高品質音訊**：可選擇音訊模式 (`-ao`)，自動下載最高畫質音訊流。
- **多平台支援**：完美相容 Windows、macOS 與 Linux，自動開啟下載資料夾。
- **終端機預覽**：支援在終端機顯示影片縮圖 (Thumbnail) 預覽。
- **現代化管理**：使用 `uv` 進行極速套件同步與環境管理。

---

## 🚀 快速開始

### 1. 安裝環境

請確保您的系統已安裝 [uv](https://github.com/astral-sh/uv)。

```bash
# Clone 專案後進入目錄
git clone https://github.com/Ryen-042/Youtube-Downloader-Yt-Dlp
cd Youtube-Downloader-Yt-Dlp

# 同步環境與相依套件
uv sync
```

### 2. 下載影片

您可以直接使用 `uv run` 呼叫執行檔：

```bash
# 啟動互動式選單
uv run youpy

# 下載單一影片（模式 1）
uv run youpy 1 "https://www.youtube.com/watch?v=..."

# 下載單一影片 + 字幕
uv run youpy 1 "網址" -s

# 僅下載最高音質（不經詢問）
uv run youpy 1 "網址" -ao

# 僅下載字幕（不經詢問，跳過下載影片）
uv run youpy 1 "網址" -so
```

---

## 🛠️ 命令列參數說明

| 參數 | 完整名稱 | 說明 |
| :--- | :--- | :--- |
| `-s` | `--subtitles` | 下載影片字幕/逐字稿。 |
| `-so` | `--subtitles-only` | **僅下載字幕**，跳過影片/音訊下載。 |
| `-ao` | `--audio-only` | 下載最高畫質音訊流，不下載影片。 |
| `-d` | `--description` | 同步存儲影片說明為文字檔。 |
| `-st` | `--show-thumbnails` | 在終端機顯示影片縮圖。 |
| `-spt` | `--show-playlist-table` | 在下載播放清單前顯示影片列表。 |
| `-h` | `--help` | 顯示說明訊息。 |

---

## 📂 專案結構

- `youpy/`：核心程式碼目錄。
  - `main.py`：程式入口點。
  - `youtubeCore.py`：基於 `yt-dlp` 的下載核心。
  - `common.py`：共用工具與 Rich Console 設定。
- `pyproject.toml`：專案配置與套件管理。
- `change.md`：開發變更歷程。

---

## 🧑‍💻 開發者資訊

- **作者**：Ahmed Tarek
- **環境需求**：Python >= 3.10
- **開發工具**：整合 `ruff` 與 `flake8`。

如果您有任何建議或發現 Bug，歡迎提交 Issue 或 Pull Request！

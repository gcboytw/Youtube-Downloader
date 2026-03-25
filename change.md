# 專案變更歷程 (Change Log)

## [2026-03-25] - 整合 YouTube 字幕下載功能

### 新增功能
- **YouTube 字幕抓取**：整合 `youtube-transcript-api` 套件，支援從 YouTube 影片中提取字幕。
- **CLI 參數支援**：新增 `-s` 或 `--subtitles` 參數，使用者可在下載影片時選擇一併下載字幕。
- **自動語系偵測**：實作了字幕語言優先序偵測（繁體中文 `zh-Hant` > 簡體中文 `zh-Hans` > 英文 `en`），若無指定語言則抓取首個可用字幕。
- **格式轉換**：抓取的字幕會自動轉換成 `.srt` 格式並存放在影片同目錄下。

### 使用語法 (Usage)
在執行 `youpy/main.py` 時，加入 `-s` 或 `--subtitles` 即可：

- **下載單一影片字幕**：
  ```bash
  python youpy/main.py 1 "影片網址" -s
  ```
- **下載播放清單中所有影片的字幕**：
  ```bash
  python youpy/main.py 3 "播放清單網址" -s
  ```
- **多部影片連結下載字幕**：
  ```bash
  python youpy/main.py 4 -s
  ```

### 內部改進
- **動態延伸 Path**：在 `main.py` 啟動時動態將 `youtube-transcript-api` 加入 `sys.path`，確保在不影響全域開發環境的情況下能正確載入套件。
- **核心邏輯更新**：更新 `youtubeCore.py` 與 `downloadHelper.py` 的下載介面，支援 `download_subtitles` 布林值傳遞。
- **更新相依性**：已將 `youtube-transcript-api` 新增至 `requirements.txt`。

### 錯誤修正 (Bug Fixes)
- **跨平台相容性修正**：
    - 修正了 `main.py` 在 macOS 上執行 `os.startfile` 會報錯的問題（現在支援 Windows/macOS/Linux 自動切換）。
    - 針對 `yt-dlp` 預設僅啟用 Deno 的警告（No supported JavaScript runtime could be found），在全案（`youtubeCore.py`, `streamsHelper.py`, `guiService.py`, `downloadHelper.py`）中明確指定使用 Node.js 執行階段。
    - 採用 `{"node": {}}` 通用字典格式，移除 `guiService.py` 中硬編碼的 Windows 路徑，確保在 Windows 及 macOS 上皆能自動尋找路徑並正常執行。
- **修正字幕 API 呼叫**：修正了 `downloadHelper.py` 中錯誤的 `YouTubeTranscriptApi` 方法呼叫，恢復字幕下載功能。

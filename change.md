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
    - 移除了 `youtubeCore.py` 中硬編碼的 Windows Node.js 路徑，改由系統自動尋找，避免在 Mac 上執行出錯。
- **修正字幕 API 呼叫**：修正了 `downloadHelper.py` 中錯誤的 `YouTubeTranscriptApi` 方法呼叫，恢復字幕下載功能。
***
## [2026-03-27] - YouTube 直播影片下載能力調查與問題排查

### 問題與現象
- **下載無反應**：嘗試使用 mode 1 下載帶有 `/live/` 字眼的 YouTube 影片網址（即使直播已結束）時，程式會直接跳過下載並詢問「Download another video?」。
- **解析器死結**：發現 AI 代理工具在解析包含大量 `：` 與 `[[ ]]` 的 Markdown 檔案（如 `change.md`）時，容易觸發工具呼叫循環（Repetition Limit）導致崩潰。

### 技術分析
- **Metadata 缺失**：直播影片在 `yt-dlp` 提取資訊時，`duration` (影片長度) 與 `filesize` 等欄位可能為 `None` 或缺失。
- **程式邏輯漏洞**：`youtubeCore.py` 與 `streamsHelper.py` 多處直接對 `meta['duration']` 進行數學運算或格式化，導致處理直播影片時因型別錯誤（TypeError）或選不到串流（Empty Dict）而提前返回。

### 解決建議
- **使用原生工具**：針對直播影片，目前最穩定的做法是直接透過終端機執行 `yt-dlp "網址"`，繞過本專案的包裝層。
- **程式碼修補預想**：
    1. 在 `youtubeCore.py` 增加對 `duration` 的 null 檢查（例如：`duration = meta.get('duration') or 0`）。
    2. 修改進度條與檔案命名邏輯，以適應直播影片未知總大小的特性。

***
## [2026-04-07] - 遷移至 uv 套件管理與環境現代化

### 核心變更
- **套件管理遷移**：全面棄用傳統的 `setup.py` / `setup.cfg` 與 `requirements.txt` 流程，改由 `uv` 進行管理。
- **初始化 `pyproject.toml`**：將專案名稱 (`youpy`)、版本 (`0.1.0`)、描述及所有相依套件整併至符合 PEP 621 標準的 `pyproject.toml` 設定檔。
- **新增執行指令 (Console Script)**：設定入口點，現在可直接透過 `uv run youpy` 啟動主程式，不再需要手動執行 `python youpy/main.py`。
- **開發端工具整合**：將 `ruff` 與 `flake8` 納入開發相依性 (`dependency-groups.dev`)，提升程式碼品質控管。

### 相容性與內部維護
- **Python 版本升級**：為確保 `yt-dlp[curl-cffi]` 能正確運作，將 `requires-python` 從 `3.6` 調升至 `3.10` 以上。
- **引用路徑優化 (Import Fix)**：修正了 `youpy/main.py` 在作為套件執行時發生的 `ModuleNotFoundError: No module named 'common'` 問題。透過動態調整 `sys.path` 確保內部模組 (`common`, `downloadHelper`, `tui` 等) 的引用路徑一致。
- **環境同步**：產生 `uv.lock` 檔案，確保團隊開發環境的套件版本百分之百一致。

### 使用建議 (Usage with uv)
1. **安裝環境**：執行 `uv sync`。
2. **啟動程式**：執行 `uv run youpy` (支援所有原本的參數，如 `-s`, `-ao` 等)。
- **新增功能**：支援 `-so` (`--subtitles-only`) 參數，可單獨下載字幕而無需下載影片。
- **優化**：調整核心流程，支援對大型影片進行快速元數據擷取以提取字幕。

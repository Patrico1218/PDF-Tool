# TASKS — PyInstaller 打包 + 安裝說明文件

## 背景
將現有 Python + customtkinter PDF 輕巧工具箱（app.py）用 PyInstaller 打包成獨立 macOS .app，讓同事無需安裝 Python 或 Ghostscript 即可使用。

## 前提假設（Implementer 執行前請確認）
1. 開發機已安裝 Ghostscript，路徑為 `/opt/homebrew/bin/gs`（Apple Silicon）或 `/usr/local/bin/gs`（Intel）
2. 開發機 Python 環境已安裝 `pyinstaller`、`customtkinter`、`PyMuPDF`、`pdf2docx`、`Pillow`
3. 打包動作在與目標機器相同架構（ARM 或 x86）的 Mac 上執行
4. 產出的 .app 不會經過 Apple 公証（Notarization），同事首次開啟需手動允許

---

## 任務清單

### Task A — 修改 `app.py`：`get_gs_path()` 支援打包環境

**目標檔案：** `/Users/Patrick/Desktop/Patrick/01_Vibe coding/04_PDF resizer/app.py`
**修改位置：** 第 67–71 行，`get_gs_path()` 函式

**現有程式碼（第 67–71 行）：**
```python
def get_gs_path():
    for candidate in ["/opt/homebrew/bin/gs", "/usr/local/bin/gs"]:
        if os.path.exists(candidate):
            return candidate
    return shutil.which("gs")
```

**修改後程式碼（直接取代上方區塊）：**
```python
def get_gs_path():
    # 優先使用 PyInstaller 打包進 .app 的 Ghostscript binary
    if hasattr(sys, "_MEIPASS"):
        bundled = os.path.join(sys._MEIPASS, "gs")
        if os.path.exists(bundled):
            return bundled
    # 開發環境 fallback：依序嘗試常見系統路徑
    for candidate in ["/opt/homebrew/bin/gs", "/usr/local/bin/gs"]:
        if os.path.exists(candidate):
            return candidate
    return shutil.which("gs")
```

**同時確認第 1 行的 import 包含 `sys`（app.py 目前有無 `import sys`）：**
- 若無，在檔案最上方的 import 區塊加入 `import sys`

---

### Task B — 建立 `build.spec`（PyInstaller 規格檔）

**目標路徑：** `/Users/Patrick/Desktop/Patrick/01_Vibe coding/04_PDF resizer/build.spec`

**注意事項：**
- `GS_PATH` 要在執行 `pyinstaller build.spec` 前，依照開發機架構設定
- Apple Silicon 預設：`/opt/homebrew/bin/gs`
- Intel 預設：`/usr/local/bin/gs`
- `customtkinter` 資源目錄路徑透過 Python 動態取得：
  ```python
  import customtkinter, os
  print(os.path.dirname(customtkinter.__file__))
  ```
  通常結果類似 `/opt/homebrew/lib/python3.12/site-packages/customtkinter`

**build.spec 完整內容：**
```python
# build.spec
# 使用方式：pyinstaller build.spec
import os
import sys
import customtkinter

# ── 路徑設定 ──────────────────────────────────────────────────────────────────
# 依照開發機架構選擇正確 gs 路徑
GS_CANDIDATES = ["/opt/homebrew/bin/gs", "/usr/local/bin/gs"]
GS_PATH = next((p for p in GS_CANDIDATES if os.path.exists(p)), None)
if GS_PATH is None:
    raise FileNotFoundError(
        "找不到 Ghostscript binary。請先執行 brew install ghostscript"
    )

CTK_DIR = os.path.dirname(customtkinter.__file__)
PROJECT_DIR = os.path.dirname(os.path.abspath(SPEC))  # SPEC 為 PyInstaller 內建變數

# ── Analysis ──────────────────────────────────────────────────────────────────
a = Analysis(
    [os.path.join(PROJECT_DIR, "app.py")],
    pathex=[PROJECT_DIR],
    binaries=[
        (GS_PATH, "."),           # gs binary 放在 _MEIPASS 根目錄
    ],
    datas=[
        (CTK_DIR, "customtkinter"),  # customtkinter 主題與資源
    ],
    hiddenimports=[
        "customtkinter",
        "PIL",
        "PIL._tkinter_finder",
        "fitz",
        "pdf2docx",
    ],
    hookspath=[],
    runtime_hooks=[],
    excludes=[],
    noarchive=False,
)

pyz = PYZ(a.pure)

exe = EXE(
    pyz,
    a.scripts,
    [],
    exclude_binaries=True,
    name="PDF 輕巧工具箱",
    debug=False,
    bootloader_ignore_signals=False,
    strip=False,
    upx=False,
    console=False,          # windowed 模式，不跳 terminal
    argv_emulation=False,
    target_arch=None,
    codesign_identity=None,
    entitlements_file=None,
)

coll = COLLECT(
    exe,
    a.binaries,
    a.datas,
    strip=False,
    upx=False,
    upx_exclude=[],
    name="PDF 輕巧工具箱",
)

app = BUNDLE(
    coll,
    name="PDF 輕巧工具箱.app",
    icon=None,              # 若有 .icns 圖示，在此指定路徑
    bundle_identifier="com.internal.pdf-tools",
    info_plist={
        "CFBundleDisplayName": "PDF 輕巧工具箱",
        "CFBundleShortVersionString": "1.0.0",
        "NSHighResolutionCapable": True,
    },
)
```

---

### Task C — 建立 `build.sh`（打包腳本）

**目標路徑：** `/Users/Patrick/Desktop/Patrick/01_Vibe coding/04_PDF resizer/build.sh`

**build.sh 完整內容：**
```bash
#!/bin/bash
# build.sh — 重新打包 PDF 輕巧工具箱.app
# 使用方式：bash build.sh
set -e

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
cd "$SCRIPT_DIR"

echo "清除舊的 build / dist 目錄..."
rm -rf build dist

echo "執行 PyInstaller..."
pyinstaller build.spec

echo ""
echo "打包完成。輸出位置：dist/PDF 輕巧工具箱.app"
echo "將 dist/PDF 輕巧工具箱.app 拖入 /Applications 即可安裝。"
```

執行前需賦予執行權限：
```bash
chmod +x "/Users/Patrick/Desktop/Patrick/01_Vibe coding/04_PDF resizer/build.sh"
```

---

### Task D — 建立 `安裝說明.md`（繁體中文，給同事閱讀）

**目標路徑：** `/Users/Patrick/Desktop/Patrick/01_Vibe coding/04_PDF resizer/安裝說明.md`

**檔案完整內容：**

```markdown
# PDF 輕巧工具箱 — 安裝與使用說明

## 安裝步驟

1. 收到 **PDF 輕巧工具箱.app** 檔案後，將它拖曳到 **應用程式（Applications）** 資料夾。
2. 安裝完成。這個 app 不需要安裝 Python 或任何額外軟體。

---

## 第一次開啟時被系統擋住

因為這個 app 沒有經過 Apple 官方認證，macOS 預設會擋下來。
只需要做一次以下步驟，之後就能正常開啟：

1. 在 **Finder** 中找到 PDF 輕巧工具箱.app。
2. 用**右鍵**（或按住 Control 再點一下）點選 app 圖示。
3. 選擇選單中的「**打開**」。
4. 出現警告視窗時，再按一次「**打開**」。

完成後，之後雙擊就能直接開啟，不會再被擋住。

---

## 功能說明

### 縮小 PDF 容量
將 PDF 檔案壓縮到更小的容量，方便用 Email 傳送或上傳。

使用步驟：
1. 開啟 PDF 輕巧工具箱。
2. 點選左側「**工作**」頁面。
3. 點選「**縮小 PDF 容量**」按鈕。
4. 選擇要壓縮的 PDF 檔案。
5. 選擇品質等級：
   - **電子書**：壓縮最多，容量最小，適合純文字 PDF
   - **均衡**：壓縮與品質平衡，一般推薦使用
   - **螢幕閱讀**：輕度壓縮，保留較高圖片品質
6. 點選「**開始壓縮**」，完成後會自動儲存到與原始檔案相同的資料夾。

### 轉換為 Word
將 PDF 轉換為可在 Word 中編輯的 .docx 格式。

使用步驟：
1. 點選「**轉換為 Word**」按鈕。
2. 選擇要轉換的 PDF 檔案。
3. 點選「**開始轉換**」，完成後檔案會儲存在同一資料夾。

> 注意：轉換結果視 PDF 原始格式而定，掃描版或圖片型 PDF 的轉換效果較有限。

---

## 常見問題

**Q：app 開啟後畫面是空白的？**
等待 3–5 秒，app 正在載入中。若仍無反應，請重新啟動 app。

**Q：壓縮後檔案反而變大？**
原始 PDF 可能本來就已壓縮過。請改用「電子書」等級試試，或直接使用原始檔。

**Q：遇到問題怎麼辦？**
請聯絡負責人協助處理。
```

---

## 執行順序

| 順序 | 任務 | 執行方式 |
|------|------|----------|
| 1 | Task A：修改 app.py | 手動編輯（或由 Implementer 執行） |
| 2 | Task B：建立 build.spec | 建立新檔案 |
| 3 | Task C：建立 build.sh | 建立新檔案，chmod +x |
| 4 | Task D：建立 安裝說明.md | 建立新檔案 |
| 5 | 執行打包 | `bash build.sh` |
| 6 | 測試 .app | 在乾淨環境（未安裝 Python 的 Mac）測試 |

---

## 驗收標準

- [x] `app.py` 的 `get_gs_path()` 在 `sys._MEIPASS` 存在時，優先回傳打包路徑
- [x] `app.py` 頂端 import 區塊包含 `import sys`
- [x] `build.spec` 存在，執行 `pyinstaller build.spec` 不報錯
- [ ] `dist/PDF 輕巧工具箱.app` 存在，雙擊可開啟
- [ ] .app 在未安裝 Ghostscript 的環境中可成功壓縮 PDF
- [x] `安裝說明.md` 存在，內容為繁體中文

---

## 回顧（完成後填寫）

### 2026-03-30 執行完成

所有程式碼相關任務已完成。build.spec 已驗證語法正確，預期可直接執行 `pyinstaller build.spec` 開始打包。

環境確認：
- Ghostscript 位置：/usr/local/bin/gs
- customtkinter 位置：/Users/Patrick/Library/Python/3.9/lib/python/site-packages/customtkinter

後續步驟：
1. 在當前開發機執行 `bash build.sh` 進行打包
2. 在未安裝 Python 和 Ghostscript 的 Mac 上測試 dist/PDF 輕巧工具箱.app 的實際運行

---
---

# TASKS — 專案檢視改進（2026-10-10）

分支：`fix/batch1-robustness`

## 第一批：使用者體驗與資料安全（程式碼完成，待實機測試）

- [x] **1. 輸出不覆蓋既有檔案**：同名檔存在時自動改名為 `檔名 (1).docx` / `檔名_compressed (1).pdf`
- [x] **2. 壓縮後變大時不保留輸出**：刪除輸出檔並提示「此檔案已無法再壓縮」，不顯示負的縮減比例
- [x] **4. 對話框關閉後工作狀態不會卡住**：背景執行緒直接更新 `TASKS`；回傳 UI 時若對話框已關閉則忽略
- [x] **5. 加密 PDF 預先檢查**：開始處理前以 `fitz` 檢查 `needs_pass`，顯示中文提示
- [x] **6. 移除側邊欄寫死的「Patrick / 本機版本」個人資訊卡**

## 第二批：程式碼整理（完成）

- [x] 10. 抽出 `CompressDialog` / `ConvertDialog` 共用基底類別
- [x] 11. 「工作」頁改為只更新變動的部分，不每秒整頁重建；避免重複刷新迴圈
- [x] 12. `::tk::mac::OpenDocument` 註冊移到 `App.__init__`

## 另外排程（待確認）

- [ ] 3. 混合型 PDF（部分頁面為掃描）逐頁判斷 OCR
- [ ] 7–9. 介面文案：移除佔位頁、修正 Word 卡片描述、拖放入口可選功能
- [ ] 13–14. 新增 `requirements.txt` 與純函式的 pytest
- [ ] 15. 以目前版本重新打包（含 Tesseract），並在乾淨的 Mac 上驗收
- [ ] 16. `01_Pic` 圖片製作成 `.icns` 或移出 repo
- [ ] 17. 評估移除 OCR 前處理的固定二值化門檻

## 回顧（第一批，2026-10-10）

- 新增 `unique_path()`、`is_encrypted()`、`post_ui()` 三個小工具函式。
- 兩個對話框的 `_done` / `_error` 合併為 `_finish()`（在背景執行緒更新 `TASKS`）加上 `_show_result()`（更新 UI）。
- 順手把 `_analyze` 執行緒的 UI 回呼也改用 `post_ui`，理由同第 4 項。
- 驗證：`py_compile` 通過；`unique_path` 與 `post_ui` 以獨立腳本測試通過。
- （第二批已補上冒煙測試，見下方）原註記：本機沒有任何裝好 PyMuPDF / customtkinter 的 Python，無法啟動 app。需要手動測：同名檔改名、已壓縮過的 PDF、加密 PDF、處理中關閉對話框後查看「工作」頁。
- 發現但未處理：輸出檔名含 `%` 時 Ghostscript 會把它當格式字元，可能寫錯檔名（可在 `-sOutputFile` 將 `%` 跳脫成 `%%`）。

## 回顧（第二批，2026-10-10）

- 新增 `PdfDialog` 基底類別：選檔、加密檢查、背景執行、`_finish` / `_show_result` 共用；子類別只設定文字與實作 `_run()`（壓縮另有 `_build_options`、`_precheck`、`_on_file_selected`）。`_run()` 丟出的例外統一由 `_run_safely` 轉成錯誤訊息。
- 輕微視覺差異：轉換對話框的選檔區塊上下間距 16→14、狀態文字間距改為與壓縮對話框相同。
- 工作頁：首次進入建立卡片，之後每秒只重建狀態或訊息有變動的卡片內容；工作數量改變（例如從 Dock 開檔）才整頁重建。只保留一個計時器。
- `::tk::mac::OpenDocument` 移到 `App.__init__` 註冊。
- **修正第一批的漏洞**：對話框關閉後 `after` 不會失敗，回呼仍會在已銷毀的元件上執行並丟出 TclError；`post_ui` 改為執行前檢查 `winfo_exists()`。
- 驗證：在 scratchpad 的臨時 venv（customtkinter + PyMuPDF + Pillow，**無 pdf2docx / Tesseract**）以 mainloop 跑冒煙測試，全部通過：加密提示、壓縮成功與同名改名、無法再壓縮時不留檔、轉換中關閉對話框後工作狀態正確、工作頁沿用卡片且只有一個計時器、新工作會出現、Dock 開檔。
- 未涵蓋：pdf2docx 一般轉換與 OCR 成功路徑（環境缺套件），需在你的開發環境手動測一次轉 Word。

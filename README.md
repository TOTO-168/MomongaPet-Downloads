# 小桃桌寵（MomongaPet）— 公開安裝檔下載

吉伊卡哇「小桃（モモンガ）」原生 macOS 桌面寵物安裝檔發布頁（原始碼位於私人倉庫）。

## 下載安裝檔

👉 **[前往最新版本下載頁面（Releases）](https://github.com/TOTO-168/MomongaPet-Downloads/releases/latest)**

- **檔案**：`MomongaPet-1.0.0-universal.dmg`（Universal Binary，同時支援 Apple Silicon M 系列與 Intel Mac）
- **系統需求**：macOS 13.0 或更新版本

---

## 安裝步驟

1. 下載最新的 `MomongaPet-1.0.0-universal.dmg` 並雙擊打開。
2. 將 **`小桃桌寵.app`** 拖進 **`Applications`（應用程式）** 資料夾。
3. 從「應用程式」或 Spotlight 打開 `小桃桌寵`。

> **若首次開啟顯示「無法驗證開發者 / 損毀」提醒：**
> 本安裝檔採本地簽章（Ad-hoc signed），可在終端機執行一次移除隔離屬性即可正常開啟：
> ```bash
> xattr -cr /Applications/小桃桌寵.app
> ```
> 或對著 `小桃桌寵.app` 按右鍵 → 點選「打開」。

---

## 主要特色

- 🐾 **原生輕量 AppKit**：支援多螢幕與 macOS 桌面（Spaces）無閃現滑出＋追進場。
- ⬇️ **貼底站立與 Dock 聯動**：平時貼齊螢幕實底邊散步，Dock 欄彈出時即時站到 Dock 上方，收回時自然落回底層。
- 🍓 **餵點心與好感度記憶**：5 款點心隨機或指定投餵、腮幫子嚼嚼動畫、好感度／鬧彆扭情緒記憶與哄好機制。
- 🪟 **視窗頂端停駐與自主跳躍**：可拎起降落在 App 視窗頂端，或由地面自主跳上低矮視窗。
- 🔕 **全螢幕避讓、智慧休息提醒與可愛音效**：支援 3 種全螢幕模式、鍵鼠閒置感測喝水提醒、內建合成音效開關與一鍵召喚回游標螢幕。

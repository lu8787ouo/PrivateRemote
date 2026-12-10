# PrivateRemote

自己架設的 Windows 遠端桌面。每個人架自己的一套：一台電腦當帳號主機，其他電腦登入同一個帳號後就能互相連線，不經過別人的伺服器。

- **下載**：[GitHub Releases](https://github.com/lu8787ouo/PrivateRemote/releases)。
- **安裝與使用**：見 [docs/INSTALL.md](docs/INSTALL.md)。
- **授權**：GPL-3.0，見 [LICENSE](LICENSE)。內含修改後的 Sunshine 與 Moonlight（同為 GPL-3.0），第三方元件見 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
- **原始碼**：每一版都附在該版 Release 的 `PrivateRemote-<版本>-Source.zip`。

## 從原始碼建置

需要 Windows x64 與 CPython 3.12。

- **主程式**：建立 `.venv`，安裝 `requirements-lock.txt`，執行 `scripts/build.ps1`。
- **被控核心**：見 `host/README.md`（修改後的 Sunshine，固定上游版本與依賴）。
- **整合播放器**：見 `native/SOURCE-README.md`（修改後的 Moonlight，固定上游版本與依賴）。
- **測試**：`scripts/test.py`。
- **打包**：見 [docs/RELEASING.md](docs/RELEASING.md)。

Sunshine、Moonlight、Cloudflare 等名稱屬於各自的權利人；PrivateRemote 與它們沒有隸屬關係。

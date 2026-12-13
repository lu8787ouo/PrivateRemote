# PrivateRemote

自己架設的 Windows 遠端桌面。每個人架自己的一套：一台電腦當帳號主機，其他電腦登入同一個帳號後就能互相連線，不經過別人的伺服器。

<p>
  <img src="docs/tutorial-images/app-devices.png" alt="我的裝置：列出帳號底下的電腦並連線" width="49%">
  <img src="docs/tutorial-images/app-server.png" alt="管理主機：自己的私人服務與安全狀態" width="49%">
</p>

## 快速開始

1. 到 [Releases](https://github.com/lu8787ouo/PrivateRemote/releases) 下載 `PrivateRemote-Setup-<版本>-Windows-x64.exe`，核對 SHA-256 後安裝（[第 1 節](docs/TUTORIAL.md#1-安裝)）。
2. **自己架設**：在一台常開機的電腦建立私人服務，需要免費的 Cloudflare 帳號和一個網域（[第 2 節](docs/TUTORIAL.md#2-在帳號主機建立私人服務)）。
3. 其他電腦填入私人服務網址、用同一組帳號登入，再到已登入的電腦按「允許」，就能互相連線（[第 3～5 節](docs/TUTORIAL.md#3-加入你的其他電腦)）。

**使用朋友架設的服務**：向對方要私人服務網址和帳號密碼，安裝後照[第 6 節](docs/TUTORIAL.md#6-使用朋友架設的服務)登入即可。

完整步驟見[圖文教學](docs/TUTORIAL.md)；文字版與安全須知見 [docs/INSTALL.md](docs/INSTALL.md)。

## 授權與原始碼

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

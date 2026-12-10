# 第三方元件與授權

PrivateRemote 本身以 **GNU General Public License v3.0（GPL-3.0）** 授權，全文見 [LICENSE](LICENSE)。
以下列出安裝包內含或執行時使用的主要第三方元件。各元件以其隨附的授權檔案為準；這份清單只是索引，不取代原授權條款。

## 修改後隨附的 GPL 元件

| 元件 | 上游 | 授權 | 修改與原始碼 |
|---|---|---|---|
| Sunshine（被控串流核心，安裝目錄中為 `vendor/host-native/PrivateRemoteHost.exe`） | LizardByte/Sunshine | GPL-3.0 | PR 修改版的原始碼與上游提交記錄在 `host/`；安裝包內的授權檔在 `vendor/host-native/licenses/`（`HOST-LICENSE` 為 Sunshine 授權，`components/` 各資料夾與上游元件的對應記在 `sources/host-inventory.json`）；依賴與編解碼器聲明見 `docs/HOST-NOTICE-INVENTORY.md`、`docs/HOST-CODEC-NOTICES.md`、`docs/HOST-NV-CODEC-NOTICES.md` |
| Moonlight（串流播放器，安裝目錄中為 `vendor/player/<版本>/PrivateRemotePlayer.exe`） | moonlight-stream/moonlight-qt | GPL-3.0 | 修改版原始碼在 `native/source/`，上游提交記錄在 `native/source-lock.json`；安裝包內的授權為 `PLAYER-LICENSE.txt` 與 `licenses/` |

每個 GitHub Release 都附有該版的 PrivateRemote 對應原始碼 ZIP（`PrivateRemote-<版本>-Source.zip`），包含建置所需的全部程式與上述修改版原始碼。

## 播放器隨附的元件（未修改）

授權檔與來源位置在安裝包的播放器資料夾 `vendor/player/<版本>/licenses/`（含 `SOURCE-LOCATIONS.txt` 與 Qt 的 SBOM）。

| 元件 | 授權 |
|---|---|
| Qt 6 | LGPL-3.0（另附 Qt GPL exception） |
| SDL | zlib |
| FFmpeg 等 Moonlight 依賴套件（moonlight-qt-deps） | 各依其授權，見 `licenses/` |
| Microsoft Visual C++ 可轉散布元件 | Microsoft 授權，原樣隨 Moonlight 官方發行版附帶 |

## PR 程式本身使用的 Python 套件

版本鎖定在 `requirements-lock.txt`。

| 套件 | 授權 |
|---|---|
| CPython 執行環境 | PSF License |
| PySide6（Qt for Python，管理介面）與 Qt 6 的 QtCore／QtGui／QtWidgets、shiboken6 | LGPL-3.0（Qt 以動態連結的原樣 DLL 隨附，可自行替換；原始碼見 https://code.qt.io/ ） |
| aiortc、aioice、pylibsrtp | BSD-3-Clause |
| PyAV（av，內含 FFmpeg 程式庫） | BSD-3-Clause；FFmpeg 為 LGPL-2.1 以上 |
| cryptography | Apache-2.0 或 BSD-3-Clause |
| pyOpenSSL | Apache-2.0 |
| cffi、ifaddr、pyee | MIT |
| pycparser | BSD-3-Clause |
| dnspython | ISC |
| google-crc32c | Apache-2.0 |
| typing_extensions | PSF License |
| PyInstaller 開機程式（bootloader） | GPL-2.0，附例外條款，允許用於任何授權的程式 |

## 執行時才取得的元件

| 元件 | 授權 | 說明 |
|---|---|---|
| cloudflared | Apache-2.0 | 不在安裝包內。「建立我的私人服務」精靈從 Cloudflare 官方 GitHub Releases 下載鎖定版本，並先核對 SHA-256 才使用（見 `src/device_app/tunnel_setup.py`） |

## 商標

Sunshine、Moonlight、Cloudflare、Windows 等名稱屬於各自的權利人。PrivateRemote 是獨立專案，與這些專案或公司沒有隸屬關係。

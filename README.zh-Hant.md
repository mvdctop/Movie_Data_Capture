# MDC · Movie Data Crawler

![](images/MDC_social_preview.jpg)

[English](README.md) | [简体中文](README.zh-Hans.md) | [繁体中文](README.zh-Hant.md) | [日本語](README.ja-JP.md)

[![Release](https://img.shields.io/github/v/release/mvdctop/Movie_Data_Capture)](https://github.com/mvdctop/Movie_Data_Capture/releases) [![GitHub stars](https://img.shields.io/github/stars/mvdctop/Movie_Data_Capture)](https://github.com/mvdctop/Movie_Data_Capture/stargazers)

MDC 可整理本機的電影和影集。它根據檔名比對資料來源，將片名、演員和劇情簡介等寫入 `.nfo` 檔，並把海報和背景圖存放在影片旁。整理後可直接在 MDC 中瀏覽，也可將輸出資料夾加入 Plex、Emby、Jellyfin 或 Kodi 媒體庫。

MDC 支援建立硬連結、符號連結及產生 STRM 檔案，讓你無須移動原始檔案即可整理媒體庫。

### [官網](https://www.mvdc.top/)

**下載後須註冊才能使用，[註冊即享](https://user.mvdc.top/user/register) 50 個檔案的免費擷取額度。訂閱只要 [5 美元起](https://www.mvdc.top/zh-HK/pricing)。**

## AI 辨識檔名與網頁擷取

MDC 使用 AI 從混有發佈組、解像度、編碼和字幕標記的雜亂檔名中，辨識片名、年份、季集編號或作品編號，再以這些線索向已設定的資料來源重新比對，擷取中繼資料和圖片。

資料來源提供的資訊不足時，可以指定作品網頁。MDC 可從不同版面的網頁擷取可取得的片名、演員、簡介及圖片。快速解析讀取指定網頁，深度解析可進一步查看相關連結。核對結果後即可儲存 NFO 和圖片。

AI 檔名辨識與網頁擷取需使用 BYOK（自備 API 金鑰）。在 MDC 中設定自己的 AI 服務供應商 API 金鑰後，即可啟用這些功能。

### 辨識前的原始檔名範例

<img src="images/exp1.jpg" width="420" alt="單檔擷取視窗從原始檔名辨識出 The Matrix">

```text
[GROUP][MKVSUB][Orbit]2024[1080p][WEB-DL][x265][MultiSub].mkv
[WEBRip]Harbor.2025.S02E03.2160p.HDR.x265-GROUP[MultiSub].mkv
[REPACK][E07]North_Pier--2023__[S03][2160p.WEB-DL][HDR10+][DDP5.1.Atmos][H265]-GROUP[MultiSub].mkv
[e.g.com]ABC-001_1080p.mp4
```

可能辨識出的結果依次為 **Orbit (2024)**、**Harbor (2025) 第 2 季第 3 集**、**North Pier (2023) 第 3 季第 7 集**和 **ABC-001**。結果視乎檔名線索及可用資料來源。

## 媒體瀏覽器

開啟本機資料夾即可**免費瀏覽**現有的 NFO 和圖片，無須產生快取。透過海報牆尋找影片、查看詳情及編輯中繼資料。

| 影片詳情 | 中繼資料編輯 | 海報牆 |
| --- | --- | --- |
| <img src="images/exp2.jpg" width="280" alt="影片詳情"> | <img src="images/exp3.jpg" width="280" alt="中繼資料編輯"> | <img src="images/exp4.jpg" width="280" alt="海報牆"> |

## MDC 開源元件

- [MDC Player](https://github.com/mvdctop/mdc-player) — 以 NiceGUI 打造的本機影片播放器，可在瀏覽器播放影片，支援切換音軌、字幕與跳轉章節。
- [MDC FaceDetector](https://github.com/mvdctop/mdc-facedetector) — 以 YuNet 為基礎的輕量級 Python 人臉偵測函式庫，可在 CPU 上離線執行，無須安裝 NumPy 或 OpenCV。

## 從一部電影開始

1. 前往[GitHub Releases](https://github.com/mvdctop/Movie_Data_Capture/releases) 取得 Windows 或 macOS 版本。在 Linux 或 NAS 上部署可參閱 [Docker 部署指南](https://docs.mvdc.top/zh-Hant/clients#%F0%9F%90%B3-docker)。
2. 選擇來源和輸出資料夾，再依媒體類型設定資料來源。例如，電影和影集可使用 TMDB。先比對一個檔案，核對片名、年份和海報，再進行批次處理。
3. 選擇命名規則並儲存。整理後的電影資料夾可能如下：

```text
Orbit.2024/
├── {OriginalMovieName}.mkv
├── {OriginalMovieName}.nfo
├── {OriginalMovieName}-poster.jpg
├── {OriginalMovieName}-fanart.jpg
└── {OriginalMovieName}-thumb.jpg
```

## 常見用法

- **檔名難以辨識。** 一般比對失敗時，AI 可從檔名辨識片名或作品編號，再次搜尋。也可以提供作品網頁，在儲存前核對並修正擷取結果。使用 AI 需要自備 API 金鑰，解析網頁另需 Chrome。[AI 比對與網頁解析](https://www.mvdc.top/zh-HK/ai-metadata-scraper)
- **影片存放在 NAS 或掛載磁碟上。** 可就地整理、移動檔案，或透過硬連結、符號連結或 STRM 檔另建媒體庫。可用方式取決於檔案系統和掛載設定。[媒體庫整理指南](https://www.mvdc.top/zh-HK/media-library-organizer)
- **已有 NFO 和海報。** 在媒體瀏覽器開啟資料夾，即可搜尋片名、依演員或類型篩選，或從海報牆進入詳情並編輯資料。瀏覽本機中繼資料免費，線上擷取另設試用額度與付費方案。[媒體瀏覽器](https://www.mvdc.top/zh-HK/media-library-browser) · [價格與試用](https://www.mvdc.top/zh-HK/pricing)

## 設定資料來源與比對規則

1. 依媒體類型設定查詢順序。一般電影和影集可使用 TMDB，`[e.g.com]ABC-001_1080p.mp4` 之類以作品編號命名的檔案可選用對應來源。
2. 核對片名、年份及封面。比對有誤時，可補充檔名線索或改用其他來源。部分來源需要另外設定存取憑證。
3. 一般比對失敗時，可用 AI 辨識檔名後重新搜尋，也可提供已知的作品網頁補齊欄位。快速解析處理指定網頁，深度解析還可查看相關連結。儲存前請核對擷取結果。

## 電影、影集和編號檔案的命名

| 媒體類型 | 命名示範 | 建議保留的識別資訊 |
| --- | --- | --- |
| 電影 | `Orbit.2024.1080p.WEB-DL.mkv` | 片名和上映年份 |
| 影集 | `Harbor.S02E03.2025.2160p.WEBRip.mkv` | 劇名與季集標記 |
| 編號檔案 | `ABC-001.mp4` | 完整作品編號 |

影集檔名可使用 `S02E03` 或 `2x03`。若只有 `EP03` 這類集數標記，MDC 會視為第 1 季第 3 集。 [媒體檔案命名指南](https://docs.mvdc.top/naming)

## 選擇檔案整理方式

| 方式 | 輸出結果 |
| --- | --- |
| 就地整理 | 在現有影片旁寫入 NFO 和圖片 |
| 移動 | 將影片及相關中繼資料整理至目標資料夾 |
| 硬連結 | 在支援硬連結的檔案系統上，為同一影片建立另一個目錄項目 |
| 符號連結 | 建立指向原始影片的連結，媒體伺服器需能解析目標路徑 |
| STRM | 寫入播放參照，媒體伺服器需能開啟參照的資源 |

使用 NAS 或掛載磁碟時，確認 MDC 可寫入輸出資料夾，媒體伺服器可讀取輸出檔案及被參照的影片。使用 Docker 時，請在各容器內分別檢查路徑。確認目錄結構後，可設定背景處理，沿用同一套規則整理新加入的影片。[媒體庫整理指南](https://www.mvdc.top/zh-HK/media-library-organizer)

## 匯入 Plex、Emby、Jellyfin 或 Kodi

1. 在 MDC 中開啟輸出資料夾，檢查片名、簡介、演員及圖片，並修正有誤的項目。[NFO 產生和編輯](https://www.mvdc.top/zh-HK/nfo-generator)
2. 將整理好的資料夾加入對應的電影或影集媒體庫並掃描。在 Kodi 中，將資料夾新增為影片來源並設定內容類型。
3. 抽查匯入的項目。如果海報或 NFO 欄位遺漏，先檢查檔名、本機中繼資料設定及讀取權限，再重新整理該項目。[Jellyfin 指南](https://www.mvdc.top/zh-HK/integrations/jellyfin) · [Emby 指南](https://www.mvdc.top/zh-HK/integrations/emby)

Plex Media Server 1.43.1 或更新版本可透過 **Plex NFO Movie** 或 **Plex NFO Series** 讀取本機 NFO。請在媒體庫的進階設定選擇對應代理程式。 [Plex NFO](https://support.plex.tv/articles/using-nfo-metadata-files-with-plex/) · [Kodi NFO](https://kodi.wiki/view/NFO_files)

## 常見問題

**可以直接開啟現有媒體庫嗎？** 可以，在媒體瀏覽器開啟含相容 XML NFO 和圖片的資料夾，即可在本機搜尋、篩選和編輯項目。

**一般擷取需要 AI 金鑰嗎？** 一般比對使用已設定的資料來源。如目前設定需要 TMDB 等來源的金鑰，請與 AI 金鑰分開設定。

**在哪裡查看設定說明和更新紀錄？** 請參閱**[文件](https://docs.mvdc.top)**和[更新紀錄](https://docs.mvdc.top/blog/updates)。

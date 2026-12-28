# MDC · Movie Data Crawler

![](images/MDC_social_preview.jpg)

[English](README.md) | [简体中文](README.zh-Hans.md) | [繁体中文](README.zh-Hant.md) | [日本語](README.ja-JP.md)

[![Release](https://img.shields.io/github/v/release/mvdctop/Movie_Data_Capture)](https://github.com/mvdctop/Movie_Data_Capture/releases) [![GitHub stars](https://img.shields.io/github/stars/mvdctop/Movie_Data_Capture)](https://github.com/mvdctop/Movie_Data_Capture/stargazers)

MDC 用于整理本地电影和剧集。它根据文件名匹配元数据，把片名、演员、剧情简介等写入 `.nfo` 文件，并将海报和背景图保存在视频旁。整理后可以直接在 MDC 中浏览，也可以把输出目录交给 Plex、Emby、Jellyfin 或 Kodi 扫描。

MDC 支持创建硬链接和软链接，也能生成 STRM 文件，让你无需移动原始文件即可整理媒体库。

### [官网](https://www.mvdc.top/)

**下载后需注册，[注册即享](https://user.mvdc.top/user/register) 50 个文件免费刮削额度。订阅仅需 [5 美元起](https://www.mvdc.top/zh-CN/pricing)。**

## AI 识别文件名与网页刮削

MDC 能用 AI 从脏文件名中识别标题、年份和影片编号，剧集文件名还可提取季号与集号。即使这些信息混在发布组、分辨率、编码和字幕标签之间，MDC 也能用提取出的线索到配置的数据源重试匹配，抓取元数据和图片。

数据源信息不足时，可以提供作品网页。MDC 能从不同布局的网页提取可用的片名、演员、简介和图片。快速解析读取指定页面，深度解析可继续查看相关链接。核对提取结果后，即可保存 NFO 和图片。

AI 文件名识别与网页刮削需要 BYOK（自备 API 密钥）。在 MDC 中配置自己的 AI 服务商 API 密钥后，即可启用这些功能。

### 识别前的原始文件名示例

<img src="images/exp1.jpg" width="420" alt="单文件刮削窗口从原始文件名中识别出 The Matrix">

```text
[GROUP][MKVSUB][Orbit]2024[1080p][WEB-DL][x265][MultiSub].mkv
[WEBRip]Harbor.2025.S02E03.2160p.HDR.x265-GROUP[MultiSub].mkv
[REPACK][E07]North_Pier--2023__[S03][2160p.WEB-DL][HDR10+][DDP5.1.Atmos][H265]-GROUP[MultiSub].mkv
[e.g.com]ABC-001_1080p.mp4
```

可能的识别结果依次为 **Orbit (2024)**、**Harbor (2025) 第 2 季第 3 集**、**North Pier (2023) 第 3 季第 7 集**和 **ABC-001**。结果取决于文件名中的线索和可用的数据源。

## 媒体浏览器

打开本地目录即可**免费浏览**已有的 NFO 和图片，无需生成缓存。通过海报墙查找影片、查看详情和编辑元数据。

| 影片详情 | 元数据编辑 | 海报墙 |
| --- | --- | --- |
| <img src="images/exp2.jpg" width="280" alt="影片详情"> | <img src="images/exp3.jpg" width="280" alt="元数据编辑"> | <img src="images/exp4.jpg" width="280" alt="海报墙"> |

## MDC 开源组件

- [MDC Player](https://github.com/mvdctop/mdc-player) — 基于 NiceGUI 的本地视频播放器，在浏览器中播放视频，支持切换音轨、字幕和跳转章节。
- [MDC FaceDetector](https://github.com/mvdctop/mdc-facedetector) — 基于 YuNet 的轻量级 Python 人脸检测库，可在 CPU 上离线运行，无需安装 NumPy 或 OpenCV。

## 从一部影片开始

1. 在[下载页](https://www.mvdc.top/zh-CN/download)获取 Windows 或 macOS 版。在 Linux 或 NAS 上部署可参考同页的 Docker 指南。
2. 选择来源目录和输出目录，按媒体类型设置数据源。例如，电影和剧集可使用 TMDB。先匹配一个文件，核对片名、年份和海报，再批量处理。
3. 选择命名规则并保存。整理后的电影目录可以是这样：

```text
Orbit.2024/
├── {OriginalMovieName}.mkv
├── {OriginalMovieName}.nfo
├── {OriginalMovieName}-poster.jpg
├── {OriginalMovieName}-fanart.jpg
└── {OriginalMovieName}-thumb.jpg
```

## 常见用法

- **文件名难以识别。** 常规匹配失败时，AI 可以从文件名中提取片名或编号，再次查找。也可以提供作品网页，在保存前核对和修正提取结果。使用 AI 需要自备 API 密钥，解析网页还需要 Chrome。[AI 匹配与网页解析](https://www.mvdc.top/zh-CN/ai-metadata-scraper)
- **原片保存在 NAS 或挂载盘上。** 可以原地整理、移动文件，也可以用硬链接、软链接或 STRM 文件单独建立媒体库。可用方式取决于文件系统和挂载设置。[媒体库整理指南](https://www.mvdc.top/zh-CN/media-library-organizer)
- **已有 NFO 和海报。** 在媒体浏览器中打开目录，即可搜索片名、按演员或类型筛选，也能从海报墙进入详情并编辑条目。浏览本地元数据免费，在线抓取另有试用额度和付费方案。[媒体浏览器](https://www.mvdc.top/zh-CN/media-library-browser) · [价格与试用](https://www.mvdc.top/zh-CN/pricing)

## 配置数据源与匹配规则

1. 按媒体类型设定查询顺序。普通电影和剧集可用 TMDB，`[e.g.com]ABC-001_1080p.mp4` 这类编号文件可选对应的数据源。
2. 检查匹配结果的片名、年份和封面。识别错误时，可以补全文件名中的线索或切换数据源。部分数据源需要单独配置凭据。
3. 常规匹配失败时，可用 AI 识别文件名后重试，也可提供已知的作品网页补齐字段。快速解析处理提供的页面，深度解析还可访问相关链接。保存前核对提取结果。

## 电影、剧集和编号文件命名

| 媒体类型 | 命名示范 | 建议保留的标识 |
| --- | --- | --- |
| 电影 | `Orbit.2024.1080p.WEB-DL.mkv` | 片名和上映年份 |
| 剧集 | `Harbor.S02E03.2025.2160p.WEBRip.mkv` | 剧名与季集标记 |
| 编号文件 | `ABC-001.mp4` | 完整编号 |

剧集文件名可使用 `S02E03` 或 `2x03`。只有 `EP03` 这样的集号时，MDC 会按第 1 季第 3 集识别。 [媒体文件命名指南](https://docs.mvdc.top/naming)

## 选择文件整理方式

| 方式 | 输出结果 |
| --- | --- |
| 原地整理 | 在现有视频旁写入 NFO 和图片 |
| 移动 | 将视频及配套元数据整理到目标目录 |
| 硬链接 | 在支持硬链接的文件系统上为同一视频建立另一个目录项 |
| 软链接 | 在目标目录创建指向原视频的链接，媒体服务器需要能解析目标路径 |
| STRM | 写入播放引用，媒体服务器需要能打开它指向的资源 |

使用 NAS 或挂载盘时，确认 MDC 可写入输出目录，媒体服务器可读取输出文件和被引用的视频。使用 Docker 时，分别从各容器内检查路径。验证目录结构后，可配置后台处理，使用同一套规则整理新入库文件。[媒体库整理指南](https://www.mvdc.top/zh-CN/media-library-organizer)

## 导入 Plex、Emby、Jellyfin 或 Kodi

1. 在 MDC 中打开输出目录，检查片名、简介、演员和图片，修正识别错误的条目。[NFO 生成与编辑](https://www.mvdc.top/zh-CN/nfo-generator)
2. 将整理好的目录加入对应的电影或剧集库并扫描。在 Kodi 中，将目录添加为视频源并设置内容类型。
3. 抽查导入结果。如果海报或 NFO 字段缺失，先检查命名、本地元数据设置和读取权限，再刷新对应条目。[Jellyfin 指南](https://www.mvdc.top/zh-CN/integrations/jellyfin) · [Emby 指南](https://www.mvdc.top/zh-CN/integrations/emby)

Plex Media Server 1.43.1 或更新版本可通过 **Plex NFO Movie** 或 **Plex NFO Series** 读取本地 NFO。在媒体库的高级设置中选择对应代理。 [Plex NFO](https://support.plex.tv/articles/using-nfo-metadata-files-with-plex/) · [Kodi NFO](https://kodi.wiki/view/NFO_files)

## 常见问题

**可以直接打开已有媒体库吗？** 可以，在媒体浏览器中打开含兼容 XML NFO 和图片的目录，即可在本地搜索、筛选和编辑条目。

**常规抓取需要 AI 密钥吗？** 常规匹配使用已配置的元数据源。若当前配置需要 TMDB 等数据源的密钥，它与 AI 密钥分别设置。

**去哪里看配置说明和更新记录？** 参阅**[文档](https://docs.mvdc.top)**和[更新日志](https://docs.mvdc.top/blog/updates)。

# MDC · Movie Data Crawler

![](images/MDC_social_preview.jpg)

[English](README.md) | [简体中文](README.zh-Hans.md) | [繁体中文](README.zh-Hant.md) | [日本語](README.ja-JP.md)

[![Release](https://img.shields.io/github/v/release/mvdctop/Movie_Data_Capture)](https://github.com/mvdctop/Movie_Data_Capture/releases) [![GitHub stars](https://img.shields.io/github/stars/mvdctop/Movie_Data_Capture)](https://github.com/mvdctop/Movie_Data_Capture/stargazers)

MDC organizes movie and TV files into a local media library. It matches filenames to metadata sources and saves an XML `.nfo` file and artwork beside each video. You can review the collection in MDC or scan the organized folder with Plex, Emby, Jellyfin or Kodi.

MDC supports hardlinks, symlinks and generated STRM files, so you can organize your media library without moving the original files.

### [Official website](https://www.mvdc.top/)

**[Sign up](https://user.mvdc.top/user/register) after downloading to use MDC and scrape 50 files for free. Subscriptions start at just [US$5](https://www.mvdc.top/en-US/pricing).**

## AI filename recognition and webpage scraping

MDC uses AI to identify titles, years, episode markers or catalog IDs buried in messy filenames packed with release tags and technical labels. It uses those clues to retry matching against configured sources and fetch metadata and artwork.

If the available sources come up short, provide a work page. MDC can extract available titles, cast, synopses and images from different page layouts. Use fast parsing for the supplied page or deep parsing to follow relevant links, then review the result before saving NFO and artwork.

AI filename recognition and webpage scraping require BYOK (Bring Your Own Key). Add your own AI provider API key in MDC to enable these features.

### Example input before matching

<img src="images/exp1.jpg" width="420" alt="Single-file scraping dialog with The Matrix recognized from the filename">

```text
[GROUP][MKVSUB][Orbit]2024[1080p][WEB-DL][x265][MultiSub].mkv
[WEBRip]Harbor.2025.S02E03.2160p.HDR.x265-GROUP[MultiSub].mkv
[REPACK][E07]North_Pier--2023__[S03][2160p.WEB-DL][HDR10+][DDP5.1.Atmos][H265]-GROUP[MultiSub].mkv
[e.g.com]ABC-001_1080p.mp4
```

Possible matches: **Orbit (2024)**, **Harbor (2025) · S02E03**, **North Pier (2023) · S03E07**, and **ABC-001**. Results depend on the clues in the filename and the available sources.

## Media browser

Open a local folder and browse its existing NFO files and artwork without generating a cache. **This feature is free.** Use the poster wall to find titles, view details and edit metadata.

| Media details | Metadata editor | Poster wall |
| --- | --- | --- |
| <img src="images/exp2.jpg" width="280" alt="Media details"> | <img src="images/exp3.jpg" width="280" alt="Metadata editor"> | <img src="images/exp4.jpg" width="280" alt="Poster wall"> |

## MDC open-source components

- [MDC Player](https://github.com/mvdctop/mdc-player) — A NiceGUI player for watching local videos in the browser, with selectable audio tracks and subtitles and chapter navigation.
- [MDC FaceDetector](https://github.com/mvdctop/mdc-facedetector) — A lightweight Python face detection library based on YuNet. It runs offline on a CPU and requires neither NumPy nor OpenCV.

## Try it on one title

1. [Download MDC](https://www.mvdc.top/en-US/download) for Windows or macOS, or follow the Docker guide on the download page for Linux and NAS.
2. Select a source folder and a destination. Choose a metadata source, such as TMDB for movies and TV shows, then match one file. Check the title, year and poster before running a batch.
3. Choose a naming rule and save the result. A movie folder might look like this.

```text
Orbit.2024/
├── {OriginalMovieName}.mkv
├── {OriginalMovieName}.nfo
├── {OriginalMovieName}-poster.jpg
├── {OriginalMovieName}-fanart.jpg
└── {OriginalMovieName}-thumb.jpg
```

## Working with your library

- **Difficult filenames.** If a lookup fails, AI can identify a likely title or catalog ID and retry the search. You can also supply a webpage, review the extracted fields and correct them before saving. AI features use your own API key. Webpage parsing also requires Chrome. [AI matching and extraction](https://www.mvdc.top/en-US/ai-metadata-scraper)
- **Files on a NAS or mounted drive.** Organize in place, move files, or build a separate library with hardlinks, symlinks or STRM files. Available modes depend on the filesystem and mount. [Library organization](https://www.mvdc.top/en-US/media-library-organizer)
- **An existing NFO collection.** Open a folder in the media browser to search titles, filter by cast or genre, and edit a record from the poster wall. Browsing existing local metadata is free. Online metadata retrieval has a separate trial and paid plans. [Media browser](https://www.mvdc.top/en-US/media-library-browser) · [Pricing](https://www.mvdc.top/en-US/pricing)

## Metadata sources and matching

1. Set the lookup order for your media type. Use TMDB for general movies and TV, or a configured catalog source for files named with a work identifier such as `[e.g.com]ABC-001_1080p.mp4`.
2. Check the matched title, release year and artwork. If the result is wrong, try a more explicit filename or a different source. Some sources require their own credentials.
3. Use AI filename recognition to retry a failed match, or provide a known work page to fill missing fields. Fast parsing focuses on the supplied page, while deep parsing can follow relevant links. Review the result before writing it to disk.

## Naming movies, episodes and catalog files

| Media | Naming example | What to keep in the name |
| --- | --- | --- |
| Movie | `Orbit.2024.1080p.WEB-DL.mkv` | Title and release year |
| TV episode | `Harbor.S02E03.2025.2160p.WEBRip.mkv` | Series title and season/episode marker |
| Code-named file | `ABC-001.mp4` | Full catalog identifier |

Episode filenames can use `S02E03` or `2x03`. An episode-only marker such as `EP03` is treated as season 1, episode 3. [Media file naming guide](https://docs.mvdc.top/naming)

## Choose how to handle the source files

| Mode | What MDC writes |
| --- | --- |
| Organize in place | NFO and artwork beside the existing videos |
| Move | Video files and their metadata under the configured output path |
| Hardlink | A second directory entry for the same video on a filesystem that supports hardlinks |
| Symlink | A link to the original file at a path your media server can resolve |
| STRM | A playback reference your media server must be able to open |

For a NAS or a mounted drive, verify that MDC can write to the output folder and that the media server can read both the output and any referenced videos. With Docker, check paths from inside each container. After validating the layout, you can reuse the same rules for new files with configured background processing. [Media library organization](https://www.mvdc.top/en-US/media-library-organizer)

## Import into Plex, Emby, Jellyfin or Kodi

1. Open the output in MDC and review the title, plot, cast and artwork. Edit incorrect entries before scanning. [NFO generator and editor](https://www.mvdc.top/en-US/nfo-generator)
2. Add the prepared folder to the corresponding movie or TV library and scan it. In Kodi, add the folder as a video source and set its content type.
3. Inspect a few imported titles. If a poster or NFO field is missing, check naming, local metadata settings and read permissions before refreshing the affected entry. [Jellyfin guide](https://www.mvdc.top/en-US/integrations/jellyfin) · [Emby guide](https://www.mvdc.top/en-US/integrations/emby)

Plex Media Server 1.43.1 or newer can read local NFO through **Plex NFO Movie** or **Plex NFO Series**. Select the agent in the library’s advanced settings. [Plex NFO](https://support.plex.tv/articles/using-nfo-metadata-files-with-plex/) · [Kodi NFO](https://kodi.wiki/view/NFO_files)

## FAQ

**Can I use MDC with an existing library?** Open a folder with compatible XML NFO files and artwork in the media browser. You can search, filter and edit existing entries locally.

**Do I need an AI key for ordinary scraping?** Standard matching uses configured metadata sources. A source-specific key, such as a TMDB key when required by your setup, is separate from your AI key.

**Where can I find setup instructions?** See **[Docs](https://docs.mvdc.top)** or [release notes](https://docs.mvdc.top/blog/updates).

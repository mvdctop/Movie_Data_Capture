# MDC · Movie Data Crawler

![](images/MDC_social_preview.jpg)

[English](README.md) | [简体中文](README.zh-Hans.md) | [繁体中文](README.zh-Hant.md) | [日本語](README.ja-JP.md)

[![Release](https://img.shields.io/github/v/release/mvdctop/Movie_Data_Capture)](https://github.com/mvdctop/Movie_Data_Capture/releases) [![GitHub stars](https://img.shields.io/github/stars/mvdctop/Movie_Data_Capture)](https://github.com/mvdctop/Movie_Data_Capture/stargazers)

MDC は、手元の映画やドラマのファイルを整理するツールです。ファイル名をもとに作品を検索し、タイトル、出演者、あらすじを `.nfo` ファイルに書き出します。ポスターや背景画像も動画と同じフォルダーに保存します。整理した作品は MDC で閲覧でき、Plex、Emby、Jellyfin、Kodi のライブラリにも追加できます。

MDC はハードリンク、シンボリックリンクの作成と STRM ファイルの生成に対応しており、元のファイルを移動せずにメディアライブラリを整理できます。

### [公式サイト](https://www.mvdc.top/)

**ご利用にはダウンロード後に[登録](https://user.mvdc.top/user/register)が必要です。登録すると50ファイル分のメタデータを無料で取得でき、サブスクリプションはわずか[5米ドルから](https://www.mvdc.top/ja-JP/pricing)。**

## AI によるファイル名認識とウェブページからの情報取得

MDC は AI を使って、リリースグループ、解像度、コーデック、字幕などが混在する雑然としたファイル名から、タイトル、公開年、シーズン・エピソード番号、作品番号を読み取ります。その情報をもとに設定済みの情報源で再検索し、メタデータと画像を取得します。

情報源だけでは情報が足りない場合は、作品ページを指定できます。MDC は異なるレイアウトのページから、取得できるタイトル、出演者、あらすじ、画像を抽出します。高速解析では指定ページを読み込み、詳細解析では関連リンクもたどれます。結果を確認してから NFO と画像を保存できます。

AI によるファイル名認識とウェブページからの情報取得を有効にするには、BYOK（Bring Your Own Key）が必要です。MDC にご自身の AI プロバイダーの API キーを設定してください。

### 認識前のファイル名の例

<img src="images/exp1.jpg" width="420" alt="元のファイル名から The Matrix を認識した単一ファイルの情報取得画面">

```text
[GROUP][MKVSUB][Orbit]2024[1080p][WEB-DL][x265][MultiSub].mkv
[WEBRip]Harbor.2025.S02E03.2160p.HDR.x265-GROUP[MultiSub].mkv
[REPACK][E07]North_Pier--2023__[S03][2160p.WEB-DL][HDR10+][DDP5.1.Atmos][H265]-GROUP[MultiSub].mkv
[e.g.com]ABC-001_1080p.mp4
```

認識結果の例は、順に **Orbit (2024)**、**Harbor (2025) シーズン2・第3話**、**North Pier (2023) シーズン3・第7話**、**ABC-001** です。結果はファイル名の手がかりと利用できる情報源によって変わります。

## メディアブラウザー

ローカルフォルダーを開くと、キャッシュを生成せず**無料で**既存の NFO ファイルや画像を閲覧できます。ポスター一覧から作品を探し、詳細の確認やメタデータの編集ができます。

| 作品の詳細 | メタデータ編集 | ポスター一覧 |
| --- | --- | --- |
| <img src="images/exp2.jpg" width="280" alt="作品の詳細"> | <img src="images/exp3.jpg" width="280" alt="メタデータ編集"> | <img src="images/exp4.jpg" width="280" alt="ポスター一覧"> |

## MDC のオープンソースコンポーネント

- [MDC Player](https://github.com/mvdctop/mdc-player) — ローカル動画をブラウザーで再生できる NiceGUI ベースのプレーヤー。音声トラックや字幕の切り替え、チャプター移動に対応しています。
- [MDC FaceDetector](https://github.com/mvdctop/mdc-facedetector) — YuNet を使った軽量な Python 顔検出ライブラリ。NumPy や OpenCV のインストールは不要で、CPU 上でオフライン動作します。

## まずは映画を1本整理する

1. [ダウンロードページ](https://www.mvdc.top/ja-JP/download)から Windows 版または macOS 版を入手します。Linux や NAS では、同じページの Docker 導入ガイドを参照してください。
2. 入力フォルダーと出力先を選び、作品の種類に合わせて情報源を設定します。映画やドラマには TMDB が使えます。まず1本だけ検索し、タイトル、公開年、ポスターが正しいことを確認してから一括処理します。
3. 命名規則を選んで保存します。整理後のフォルダー構成の一例です。

```text
Orbit.2024/
├── {OriginalMovieName}.mkv
├── {OriginalMovieName}.nfo
├── {OriginalMovieName}-poster.jpg
├── {OriginalMovieName}-fanart.jpg
└── {OriginalMovieName}-thumb.jpg
```

## 用途別ガイド

- **ファイル名から作品を特定しにくい場合**　通常の検索で見つからないときは、AI でタイトルや作品番号を読み取り、再検索できます。作品ページを指定して情報を抽出し、保存前に修正することもできます。AI の利用にはご自身の API キーが、ウェブページの解析には Chrome も必要です。[AI による照合と情報抽出](https://www.mvdc.top/ja-JP/ai-metadata-scraper)
- **NAS やマウントしたドライブを使う場合**　動画を元の場所で整理するほか、移動したり、ハードリンク、シンボリックリンク、STRM ファイルで別のライブラリを作ったりできます。利用できる方式はファイルシステムとマウント設定によって異なります。[ライブラリの整理](https://www.mvdc.top/ja-JP/media-library-organizer)
- **すでに NFO とポスターがある場合**　メディアブラウザーでフォルダーを開くと、タイトル検索や出演者・ジャンルでの絞り込みができます。ポスターから作品の詳細を開いて編集することもできます。既存のローカルデータの閲覧は無料です。オンラインでの情報取得には別途トライアルと有料プランがあります。[メディアブラウザー](https://www.mvdc.top/ja-JP/media-library-browser) · [料金とトライアル](https://www.mvdc.top/ja-JP/pricing)

## 情報源と照合ルールを設定する

1. メディアの種類ごとに検索する情報源の順序を設定します。一般的な映画やドラマには TMDB、`[e.g.com]ABC-001_1080p.mp4` のようなファイルには作品番号に対応した情報源を使えます。
2. タイトル、公開年、画像を確認します。別の作品が見つかった場合は、ファイル名に手がかりを加えるか、別の情報源を試します。情報源によっては認証情報が必要です。
3. 通常の検索で見つからない場合は、AI でファイル名を読み取って再検索するか、作品ページを指定して不足している項目を補います。高速解析は指定ページを対象とし、詳細解析では関連リンクもたどれます。保存前に抽出結果を確認します。

## 映画・エピソード・作品番号の命名例

| メディア | ファイル名の例 | ファイル名に残す情報 |
| --- | --- | --- |
| 映画 | `Orbit.2024.1080p.WEB-DL.mkv` | タイトルと公開年 |
| エピソード | `Harbor.S02E03.2025.2160p.WEBRip.mkv` | シリーズ名とシーズン・話数の表記 |
| 作品番号付き動画 | `ABC-001.mp4` | 完全な作品番号 |

エピソードのファイル名には `S02E03` や `2x03` を使えます。`EP03` のように話数だけを指定すると、シーズン1の第3話として認識されます。 [メディアファイルの命名ガイド](https://docs.mvdc.top/naming)

## 元のファイルの扱いを選ぶ

| 方式 | 出力内容 |
| --- | --- |
| 元の場所で整理 | 既存動画と同じ場所に NFO と画像を保存 |
| 移動 | 動画と付随するメタデータを出力先に整理 |
| ハードリンク | 対応するファイルシステム上で、同じ動画を参照する別のディレクトリエントリを作成 |
| シンボリックリンク | 元の動画へのリンクを作成。メディアサーバーからリンク先にアクセスできる必要あり |
| STRM | 再生先を記したファイルを作成。メディアサーバーから参照先を開ける必要あり |

NAS やマウントしたドライブを使う場合は、MDC が出力先に書き込めることと、メディアサーバーが出力と参照先の動画を読み込めることを確認します。Docker では各コンテナの内部からパスを確認してください。構成を確認したら、バックグラウンド処理を設定して新着ファイルにも同じルールを適用できます。[メディアライブラリの整理](https://www.mvdc.top/ja-JP/media-library-organizer)

## Plex・Emby・Jellyfin・Kodi に取り込む

1. MDC で出力先を開き、タイトル、あらすじ、出演者、画像を確認して、誤りのある項目を修正します。[NFO の作成と編集](https://www.mvdc.top/ja-JP/nfo-generator)
2. 整理したフォルダーを映画やドラマのライブラリに追加し、スキャンします。Kodi ではフォルダーを動画ソースとして追加し、コンテンツの種類を設定します。
3. 取り込んだ作品を数件確認します。ポスターや NFO の項目が表示されない場合は、ファイル名、ローカルメタデータの設定、読み取り権限を確認してから該当の作品を更新します。[Jellyfin ガイド](https://www.mvdc.top/ja-JP/integrations/jellyfin) · [Emby ガイド](https://www.mvdc.top/ja-JP/integrations/emby)

Plex Media Server 1.43.1 以降では、**Plex NFO Movie** または **Plex NFO Series** を使ってローカルの NFO を読み込めます。ライブラリの詳細設定で対応するエージェントを選択します。 [Plex NFO](https://support.plex.tv/articles/using-nfo-metadata-files-with-plex/) · [Kodi NFO](https://kodi.wiki/view/NFO_files)

## よくある質問

**既存のライブラリを開けますか？** 対応する XML NFO と画像があるフォルダーをメディアブラウザーで開くと、ローカルで作品を検索、絞り込み、編集できます。

**通常の検索にも AI のキーが必要ですか？** 通常の検索では設定済みの情報源を使います。設定によって必要になる TMDB などのキーは、AI のキーとは別に設定します。

**設定手順や更新内容はどこで確認できますか？** **[ドキュメント](https://docs.mvdc.top)**と[更新履歴](https://docs.mvdc.top/blog/updates)を参照してください。

# Kiko Viewer

[日本語](#japanese) | [English](#english)

<a id="japanese"></a>

## 日本語

Kiko Viewer は、地図で選んだ日本の地点の、1 時間ごとの気象データを作る Windows のアプリです。気象データは [ArcClimate](https://github.com/DEE-BRI/arcclimate-go) で作ります。作った気象データは、チャートで見たり、CSV・EPW・`.99`（TRNSYS の Type99 用）に書き出したりできます。MCP サーバーも付いているので、Claude などの AI アプリからも気象データを使えます。

読み: キコウビューア。Kikō は日本語の「気候」です。

このリポジトリは、Kiko Viewer のインストーラーを配るためのものです。

### ダウンロード

インストーラーは [Releases](https://github.com/TRNSYSJP/kiko-viewer-releases/releases/latest) からダウンロードしてください。

| ファイル | 内容 |
|---|---|
| `KikoViewer-Setup-<版>.exe` | インストーラー（日本語・英語） |

マニュアル（HTML、日本語・英語）はアプリと一緒にインストールされ、アプリの **ヘルプ**（F1 キー）で開けます。

### 主な機能

- **地点を選ぶ**: 拡張アメダス相当の地点（841 地点）か、任意の地点を選びます。地形が分かる地図（地理院タイル）に表示し、地点を通る地形の断面も出せます。
- **気象データを作る**: 選んだ地点の、標準年（1 年分。EA 方式）と複数年（既定は 2011〜2025 年の 15 年分）の気象データを、1 時間ごとに作ります。
- **チャート**: 概要、気温（暖房期間・冷房期間と最暑日・最寒日つき）、クリモグラフ、パッシブ気候図、空気線図、日射・太陽（周りの地形つきの太陽位置図）、風、周りの地形（3D）、降水、年ごとの比較。
- **書き出す**: ArcClimate の CSV、EnergyPlus などで使う EPW、TRNSYS の Type99 で使う `.99`。
- **AI アプリから使う（MCP サーバー）**: AI アプリのチャットで頼むだけで、地点の気象データを集計したり、図を描いたり、EPW・`.99` に書き出したりできます。Claude Desktop、Claude Code、Antigravity、ChatGPT デスクトップアプリで使えます。MCP サーバーはお使いの PC の中で動き、Kiko Viewer を起動しておく必要はありません。
- **.NET のランタイムは要りません。** 画面とマニュアルは日本語・英語です。

### 動作に必要なもの

- Windows 10 以降（64 ビット）
- インターネット接続。地図の表示と、ArcClimate の計算に必要です（ArcClimate は、計算のたびに計算に使うデータをダウンロードします）

### インストール

1. `KikoViewer-Setup-<版>.exe` を実行します。管理者の権限は要りません。
2. **使用許諾契約書の同意** の画面で、使用許諾（[利用条件](#利用条件)）を読み、**同意する** を選んで **次へ** を押します。同意しないとインストールできません。この画面はインストールのたびに出ます（上書きでインストールするときや、アプリから新しい版にするときも）。そのため、画面を出さないインストール（`/SILENT`・`/VERYSILENT`）はできません。
3. 画面に従ってインストールします。ログインしているユーザーの分だけインストールします。インストール先の既定は `%LOCALAPPDATA%\Programs\Kiko Viewer` です。
4. **追加タスクの選択** の画面に、この PC で見つかった AI アプリのチェックボックスが出ます。チェックを付けた AI アプリに MCP サーバーを登録します。あとからアプリの **AI アプリに接続** で登録することもできます。

- インストーラーにはコード署名をしていないため、「Windows によって PC が保護されました」（Windows SmartScreen）と表示されることがあります。そのときは **詳細情報** を押し、**実行** を押してください。
- 新しい版が出ると、アプリを起動したときに知らせます。**更新する** を押すと、新しい版のインストーラーをダウンロードして起動します。新しいインストーラーをダウンロードして、そのまま実行してもかまいません（上書きでインストールします。先にアンインストールする必要はありません）。
- アンインストールは、Windows の **設定** の **アプリ** で **Kiko Viewer** を選んで行います。

### 利用条件

Kiko Viewer（アプリ、MCP サーバー、インストーラー、マニュアルなど）は、株式会社クアトロの使用許諾契約（使用許諾）に従って使えます。商用・個人の利用を問わず、無償で使えます。使用許諾は日本語の文が正本で、英語の文は参考の訳です。

- [使用許諾（日本語、正本）](EULA.ja.txt)
- [使用許諾（英語、参考の訳）](EULA.en.txt)

配布についての要点です。会社などの団体は、インストーラーを組織の中で配り、組織の中の人に使わせることができます。組織の外の人には、インストーラーやインストールしたファイルを配らず、このリポジトリの [Releases](https://github.com/TRNSYSJP/kiko-viewer-releases/releases) を案内してください。ここに書いたのは一部です。ほかに禁止していることや、保証・責任の扱いなども書いてあるので、使う前に全文を読んでください。

### 気象データ

| 項目 | 内容 |
|---|---|
| 作れる場所 | 北緯 22.4〜47.6°、東経 120〜150°（日本のほぼ全域。沖ノ鳥島や南鳥島などの離島は含まれません） |
| 作れる期間 | 日本時間で 2011 年 1 月 1 日〜2025 年 12 月 31 日 |
| 時間の間隔 | 1 時間ごと |

### 書き出した気象データを使うとき

書き出した CSV・EPW・`.99` は、気象庁のデータ（メソモデル（MSM））を ArcClimate で加工したものです。報告書や論文など、このデータを使った成果物には、気象庁のデータを加工したものであることと、加工の主体を書いてください。書き出したデータをさらに加工して使うときは、その加工と主体（例: 〇〇株式会社）も書き足してください。記載例です。

- 気象庁「メソモデル（MSM）」（https://www.data.jma.go.jp/suishin/cgi-bin/catalogue/make_product_page.cgi?id=MesModel）を ArcClimate で加工して作成

気象庁のコンテンツは、[公共データ利用規約（第 1.0 版）](https://www.jma.go.jp/jma/kishou/info/coment.html)に従って利用できます。加工したデータを、あたかも気象庁が作成したかのような態様で公表・利用してはいけません。

### 注記

- ArcClimate は ArcClimate Development Team が開発し、MIT ライセンスで公開しているプログラムです。
- 地図は国土地理院の地理院タイルです。
- アプリが使っている ArcClimate、地図、データ、ライブラリのライセンスと出典は、アプリの **バージョン情報** の **ライセンスと出典** と、インストール先のフォルダーの `THIRD-PARTY-NOTICES.txt` で確かめられます。

Copyright © 2026 株式会社クアトロ All rights reserved.

---

<a id="english"></a>

## English

Kiko Viewer is a Windows application that creates hourly weather data for a location in Japan selected on a map. The weather data is created with [ArcClimate](https://github.com/DEE-BRI/arcclimate-go). You can view the weather data in charts, and export it to CSV, EPW, or `.99` (for TRNSYS Type99). It also includes an MCP server, so that you can use the weather data from AI apps such as Claude.

"Kikō" is the Japanese word for "climate".

This repository distributes the installer of Kiko Viewer.

### Download

Download the installer from [Releases](https://github.com/TRNSYSJP/kiko-viewer-releases/releases/latest).

| File | Contents |
|---|---|
| `KikoViewer-Setup-<version>.exe` | Installer (English / Japanese) |

The manual (HTML, English and Japanese) is installed with the application, and opens with **Help** (F1 key) in the application.

### Features

- **Select a location**: one of the EA-equivalent locations (the 841 locations of the Expanded AMeDAS (EA) Weather Data), or any location. Locations are shown on a map that shows the terrain (GSI Tiles), and a section of the terrain through the location can be shown.
- **Create weather data**: hourly weather data for the selected location, for a standard year (one year, EA method) and for multiple years (by default, the 15 years from 2011 to 2025).
- **Charts**: Summary, Temperature (with the heating and cooling seasons and the hottest and coldest days), Climograph, Passive climatic chart, Psychrometric chart, Solar radiation and sun (sun path diagram with the surrounding terrain), Wind, Surrounding terrain (3D), Precipitation, and Year-by-year comparison.
- **Export**: the ArcClimate CSV, EPW for EnergyPlus and other programs, and `.99` for TRNSYS Type99.
- **Use from AI apps (MCP server)**: in the chat of an AI app, ask it to aggregate the weather data of locations, draw charts, or write EPW and `.99` files. Works with Claude Desktop, Claude Code, Antigravity, and the ChatGPT desktop app. The MCP server runs on your PC, and you do not need to start Kiko Viewer.
- **No .NET runtime required.** The user interface and the manual are in English and Japanese.

### Requirements

- Windows 10 or later (64-bit)
- An Internet connection, to show the map and for the ArcClimate calculation (ArcClimate downloads the data for the calculation every time it calculates)

### Installation

1. Run `KikoViewer-Setup-<version>.exe`. Administrator rights are not required.
2. On the **License Agreement** screen, read the license agreement (see [Terms of use](#terms-of-use)), select **I accept the agreement**, and click **Next**. You cannot install without accepting it. This screen appears at every installation (also when you install over the current version and when you update from the application). For this reason, you cannot install without screens (`/SILENT` or `/VERYSILENT`).
3. Follow the instructions on the screen. The application is installed only for the signed-in user. The default installation folder is `%LOCALAPPDATA%\Programs\Kiko Viewer`.
4. On the **Select Additional Tasks** screen, check boxes are shown for the AI apps found on the PC. The MCP server is registered with the selected AI apps. You can also register it later with **AI apps** in the application.

- The installer is not code-signed, so Windows SmartScreen may show "Windows protected your PC". Click **More info**, and then **Run anyway**.
- When a new version is available, the application tells you when you start it. Click **Update** to download and start the new installer. You can also download the new installer and run it yourself. It installs over the current version, and you do not need to uninstall first.
- To uninstall, select **Kiko Viewer** in **Apps** in Windows Settings.

### Terms of use

Kiko Viewer (the application, the MCP server, the installer, the manual and so on) can be used under the license agreement of quattro corporate design Co., Ltd. It is free of charge for both commercial and personal use. The Japanese text of the license agreement is the original, and the English text is a reference translation.

- [License agreement (Japanese, original)](EULA.ja.txt)
- [License agreement (English, reference translation)](EULA.en.txt)

The main points about distribution: a company or other organization may distribute the installer within the organization and let its members use the application. Do not give the installer or the installed files to anyone outside your organization; point them to the [Releases](https://github.com/TRNSYSJP/kiko-viewer-releases/releases) of this repository instead. This is only part of the agreement. It also has other prohibitions and terms on warranties and liability, so read the full text before you use the application.

### Weather data

| Item | Description |
|---|---|
| Area | Latitude 22.4 to 47.6° N, longitude 120 to 150° E (almost all of Japan; remote islands such as Okinotorishima and Minamitorishima are not included) |
| Period | January 1, 2011 to December 31, 2025 (Japan Standard Time) |
| Time step | Hourly |

### When you use the exported weather data

The exported CSV, EPW and `.99` files are data of the Japan Meteorological Agency (Meso-Scale Model (MSM)) processed by ArcClimate. In a report, a paper, or any other work that uses this data, state that it is processed data based on JMA data, and who processed it. If you process the exported data further, also state that processing and who did it (for example, Company YY). Example:

- Based on "Meso-Scale Model (MSM)" (Japan Meteorological Agency) (https://www.jma.go.jp/jma/en/Activities/nwp.html), processed with ArcClimate

JMA content can be used under the [Public Data License (Version 1.0)](https://www.jma.go.jp/jma/en/copyright.html). Do not publish or use the processed data in a way that suggests the JMA created it.

### Notes

- ArcClimate is developed by the ArcClimate Development Team and is released under the MIT License.
- The map is GSI Tiles of the Geospatial Information Authority of Japan.
- The licenses and attributions of ArcClimate, the maps, the data and the libraries used by the application are shown in **About > Licenses and attributions**, and in `THIRD-PARTY-NOTICES.txt` in the installation folder.

Copyright © 2026 quattro corporate design Co., Ltd. All rights reserved.

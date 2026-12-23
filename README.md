# Media Converter

**[Windows x64 版をダウンロード · v1.0.0 ZIP](https://github.com/nxezewski-dev/MediaConverter/releases/download/v1.0.0/MediaConverter-v1.0.0-win-x64.zip)**　｜　[最新版と更新履歴](https://github.com/nxezewski-dev/MediaConverter/releases/latest)　｜　[English](#english)

URL や手元のファイルを MP3・MP4・WAV・M4A に変換し、音楽の BPM と拍の位置を調べられます。日本語と英語に対応しています。

## 初めて使うとき

1. 上の ZIP を「すべて展開」して `MediaConverter.exe` を開きます。
2. 「日本語」または「ENG」を選び、「取得して開始」を押します。初回は必要なプログラムを各配布元から取得します。
3. 「フォルダを選択」で保存先を選びます。「ビデオ」を使うこともできます。次回からは同じ exe を開くだけです。

Windows 10 / 11 の x64 版と .NET Framework 4.8 系を想定しています。初回は約 255 MB の通信と、素材の保存分に加えて 1 GB 以上の空き容量が必要です。Windows のコード署名証明書は付いていません。入手元を確認できないファイルは実行しないでください。

## 変換する

- **URL**　出力形式を選んでからリンクを貼ると保存が始まります。YouTube の単体動画、X の動画付き投稿、SoundCloud の単体曲、音声・動画ファイルへの直接リンクに対応します。
- **ファイル**　手元の素材を選択するかドロップして「変換して保存」を押します。動画は元の解像度を保って再エンコードします。
- **MP4**　フレームレートは Original / 30fps / 60fps から選べます。30fps を 60fps にするときはフレームを複製します。YouTube では配信されている範囲で最大 4K まで選べます。音声だけの素材から MP4 を作ると波形付きの動画になります。

指定した場所に次のフォルダを作り、出力形式ごとに自動で保存します。

```text
MediaConverter/
├── Audio/    MP3 · WAV · M4A
└── Video/    MP4
```

「保存先を変更」は次の変換から有効です。既存のファイルは移動せず、同じ名前があれば連番が付きます。変換結果の隣の `.beats.json` に、先頭 3 分までの推定 BPM と拍の時刻を保存します。拍が分からない場合にも変換結果は残ります。

保存・利用が許可された素材だけに使用してください。配信元の仕様や視聴制限によって取得できない場合があります。URL は 30 分まで、音声出力時は 1 GiB、MP4 出力時は 8 GiB までです。手元のファイルは 60 分・8 GiB までです。

## アップデート

起動時に新しい版があればお知らせします。「更新を確認」を押すと、その場で最新の公開版を確認できます。URL の入力や GitHub へのログインは不要です。

- 新しい版があれば「更新して開く」を押してください。更新情報の署名とファイルを検証し、アプリが新版に切り替わります。
- 「起動時に更新を確認する」で自動確認を切り替えられます。「ZIPから更新」では、新しい配布用 ZIP を展開せずに指定できます。
- 配布を始める前の試用版を使っていた場合は、初回だけこのページの ZIP を新しいフォルダに展開し、そちらの exe を開いてください。

手元のファイルの変換・解析はこの PC で行います。初回セットアップ、URL からの取得、更新の確認と適用にはインターネット接続を使います。

## English

**[Download Media Converter v1.0.0 for Windows x64 (ZIP)](https://github.com/nxezewski-dev/MediaConverter/releases/download/v1.0.0/MediaConverter-v1.0.0-win-x64.zip)**

Extract the ZIP, open `MediaConverter.exe`, select **ENG** and click **Download and start**. The first setup downloads about 255 MB and needs at least 1 GB of free space in addition to your media. The executable does not have a Windows code signing certificate. Only run files from a source you trust.

Choose a parent folder. The app remembers your choice and creates `MediaConverter/Audio` for MP3, WAV and M4A, and `MediaConverter/Video` for MP4. Use **Change folder** to choose a new location for future conversions.

Select the output format, then paste a supported URL or choose a local file. Only save content you have permission to use. Local conversion and BPM analysis run on your PC. The adjacent `.beats.json` file contains beat times and a BPM estimate for up to the first three minutes.

Click **Check for updates** to check the latest release. If an update is available, choose **Update and open**. The app verifies the update and opens the new version. No GitHub sign-in is required.

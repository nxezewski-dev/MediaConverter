# Media Converter

Windows 10 / 11 (x64)　MP4&nbsp;·&nbsp;MP3&nbsp;·&nbsp;WAV&nbsp;·&nbsp;M4A&nbsp;·&nbsp;FLAC

| 日本語 | English |
| :--- | :--- |
| 動画や音声のファイル形式を変換するアプリです。<br>曲のテンポ（BPM）も自動で測れます。 | Convert audio and video files.<br>Detect the tempo (BPM) of your music. |
| **[最新版をダウンロード（.exe）](https://github.com/nxezewski-dev/MediaConverter/releases/latest/download/MediaConverter.exe)** | **[Download the latest version (.exe)](https://github.com/nxezewski-dev/MediaConverter/releases/latest/download/MediaConverter.exe)** |
| ダウンロードしたファイルを開いて、<br>「**取得して開始**」をクリックしてください。 | Open the file and select **ENG**.<br>Then click **Download and install**. |
| 初回は約255 MBのダウンロードが必要です。 | Setup downloads about 255 MB. |
| [更新履歴](https://github.com/nxezewski-dev/MediaConverter/releases) | [Release notes](https://github.com/nxezewski-dev/MediaConverter/releases) |

<details>
<summary><strong>日本語</strong>　使い方・更新方法・動作環境</summary>

### 初めて使うとき

1. 上のリンクから `MediaConverter.exe` をダウンロードし、ダブルクリックで開きます。
2. 「取得して開始」をクリックすると、必要なファイル（約255 MB）のダウンロードが始まります。画面が英語で表示されたら、右上の「日本語」で切り替えられます。
3. 準備が終わったら、「フォルダを選択」をクリックして、変換したファイルの保存先を決めます。Windows のビデオフォルダも選べます。

初めて使う場合は、ZIP ファイルや `latest.json` をダウンロードする必要はありません。

保存先やファイル形式、画質、音質、テーマは、アプリを閉じても次回に引き継がれます。設定ファイルは自動で作成されます。

### 動画や音声を変換する

- **パソコンにあるファイルを変換するには**、「ファイル」タブを開き、変換したいファイルをドラッグ＆ドロップします。保存形式を選んで「変換して保存」をクリックします。
- **URLから保存するには**、先に保存形式を選んでから「URL」欄にリンクを貼り付けます。初期設定では、貼り付けるとすぐに変換が始まります。YouTube、X、SoundCloud のほか、動画や音声ファイルへの直接リンクにも対応しています。

音声だけを保存する場合は **Audio** から MP3・WAV・M4A・FLAC のいずれかを選びます。WAV と FLAC は「元の音質を維持」がオンになっています。サンプルレートやビット深度を指定したいときはオフにしてください。

動画は **Video** から H.264・H.265（HEVC）・AV1 を選べます。保存形式はすべて MP4 です。迷ったら、多くの機器で再生できる H.264 を選んでください。

音声は `MediaConverter/Audio`、動画は `MediaConverter/Video` に保存されます。変換が終わったら「保存先を開く」をクリックすると、保存したファイルを確認できます。

### アプリを更新する

起動時に更新の案内が出たら「更新して開く」をクリックします。v1.0.2 をお使いの方は「はい」を選んでください。画面上部の「更新を確認」からも更新できます。起動時の確認は、この画面でオフにできます。

更新後の初回起動時に、主な変更点をお知らせします。詳しくは[更新履歴](https://github.com/nxezewski-dev/MediaConverter/releases)をご覧ください。

**ZIP ファイルを使って手動で更新する場合**

1. [最新リリース](https://github.com/nxezewski-dev/MediaConverter/releases/latest)から、名前の末尾が `-win-x64.zip` のファイルをダウンロードします。
2. アプリの「更新を確認」を開き、「その他の更新方法」の中にある「ZIPから更新」をクリックします。v1.0.2 では「ZIPから更新」が最初から表示されています。
3. ダウンロードした ZIP ファイルを**展開せずに**選び、画面の案内に沿って更新します。

### 動作環境と注意点

- Windows 10 / 11（64ビット、x64）・.NET Framework 4.8・[WebView2 ランタイム](https://developer.microsoft.com/microsoft-edge/webview2/#download-section)
- 初回セットアップにはインターネット接続と 1 GB 以上の空き容量が必要です。
- v1.0.0・v1.0.1 の Edge 画面から手動で更新した場合は、一度その画面を閉じて `MediaConverter.exe` を開き直してください。
- Windows のコード署名証明書は付いていません。入手元を確認してから実行してください。
- 保存や利用が許可されている素材をお使いください。

</details>

<details>
<summary><strong>English</strong> · Setup, updates and requirements</summary>

### Get started

1. Download `MediaConverter.exe` from the link above and double-click it. You don’t need the ZIP file or `latest.json` to get started.
2. Select **ENG** in the top right, then click **Download and install**. The app downloads about 255 MB of required software.
3. Click **Choose folder** to select where to save your files, or select **Use the Videos folder**.

The app creates its own settings files. It remembers your format, video and audio settings, and theme for your Windows account on this PC.

### Convert audio or video

Choose MP3, WAV, M4A, or FLAC under **Audio**. The **Video** options all save MP4 files. Choose H.264 for broad compatibility, or H.265 (HEVC) or AV1 for devices that support them.

- **From a URL** — Choose a format and paste a YouTube, X, SoundCloud, or direct media link. By default, conversion starts as soon as you paste.
- **From your PC** — Drop a file into the app, choose a format, and click **Convert and save**.

WAV and FLAC default to **Keep source quality**. Turn it off to set the sample rate and bit depth.

Audio goes to `MediaConverter/Audio` and video to `MediaConverter/Video`. Click **Open folder** to find your file.

### Update the app

When prompted at startup, choose **Update and restart** (**Yes** in v1.0.2). You can also click **Check for updates** in the app. To turn off automatic checks, disable **Check for updates on startup** there.

After an update, the app shows the highlights once. See the [release history](https://github.com/nxezewski-dev/MediaConverter/releases) for details.

To update manually, download the file ending in `-win-x64.zip` from the [latest release](https://github.com/nxezewski-dev/MediaConverter/releases/latest). Click **Check for updates** → **Other ways to update** → **Update from ZIP** and select the ZIP file **without extracting it**. Follow the prompts to finish updating. In v1.0.2, **Update from ZIP** is visible immediately.

### Requirements and notes

- Windows 10 or 11 (x64), .NET Framework 4.8, and the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/#download-section).
- Initial setup requires an internet connection and at least 1 GB of free space.
- If you updated manually from the Edge window in v1.0.0 or v1.0.1, close that window and reopen `MediaConverter.exe` once.
- The app isn’t digitally signed for Windows. Check the download source before running it.
- Only save content you have permission to use.

</details>

# Media Converter

動画や音声をMP4・MP3・WAV・M4Aに変換できるWindowsアプリです。曲のBPMも自動で解析します。

**[Windows版をダウンロード（ZIP）](https://github.com/nxezewski-dev/MediaConverter/releases/download/v1.0.2/MediaConverter-v1.0.2-win-x64.zip)**　v1.0.2 · [更新履歴](https://github.com/nxezewski-dev/MediaConverter/releases)

## 使い方

ZIPを展開して `MediaConverter.exe` を開きます。初回は「取得して開始」を押して、保存先を選んでください。

- **URLから**　形式を選んで、YouTubeやX、SoundCloudなどのリンクを貼ると保存が始まります。
- **PCから**　ファイルをドロップし、形式を選んで「変換して保存」を押します。

音声は `MediaConverter/Audio`、動画は `MediaConverter/Video` に保存されます。「保存先を開く」でファイルを確認できます。

<details>
<summary>動作環境と注意点</summary>

- Windows 10 / 11（64ビット、x64）・.NET Framework 4.8・[WebView2 ランタイム](https://developer.microsoft.com/microsoft-edge/webview2/#download-section)
- 初回は約255 MBのダウンロードと、1 GB以上の空き容量が必要です。
- 新しいバージョンが出ると、起動時にお知らせします。
- v1.0.0・v1.0.1の画面から手動で更新した場合は、一度画面を閉じて `MediaConverter.exe` を開き直してください。
- Windowsのコード署名証明書は付いていません。
- 保存や利用が許可されている素材をお使いください。

</details>

<details>
<summary>English</summary>

**[Download for Windows x64 (ZIP)](https://github.com/nxezewski-dev/MediaConverter/releases/download/v1.0.2/MediaConverter-v1.0.2-win-x64.zip)**

Convert audio and video to MP4, MP3, WAV, or M4A. Media Converter also detects each track’s BPM.

Extract the ZIP and open `MediaConverter.exe`. Select **ENG**, click **Download and install**, then choose a folder.

- **URL** — Choose a format and paste a link to start the conversion.
- **File** — Drop a file, choose a format and click **Convert and save**.

Audio goes to `MediaConverter/Audio` and video to `MediaConverter/Video`. Click **Open folder** to find your file.

The app requires the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/#download-section). If you updated from within v1.0.0 or v1.0.1, close the old window and reopen `MediaConverter.exe` once.

The initial download is about 255 MB. You’ll need at least 1 GB of free space. The app isn’t digitally signed for Windows. Only save content you have permission to use.

</details>

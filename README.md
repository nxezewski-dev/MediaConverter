# Media Converter

Windows 10 / 11 (x64)　MP4&nbsp;·&nbsp;MP3&nbsp;·&nbsp;M4A&nbsp;·&nbsp;WAV&nbsp;·&nbsp;FLAC

| 日本語 | English |
| :--- | :--- |
| 動画や音声の変換、切り抜き、結合ができるWindowsアプリです。曲のテンポ（BPM）も自動で解析します。 | Convert audio and video, trim and join compatible clips without re-encoding, and detect BPM. |
| **[最新版をダウンロード（.exe）](https://github.com/nxezewski-dev/MediaConverter/releases/latest/download/MediaConverter.exe)** | **[Download the latest version (.exe)](https://github.com/nxezewski-dev/MediaConverter/releases/latest/download/MediaConverter.exe)** |
| ダウンロードした `MediaConverter.exe` を開き、<br>「**取得して開始**」をクリックします。 | Open `MediaConverter.exe`, select **ENG**,<br>then click **Download and install**. |
| 初回は約255 MBのダウンロードが必要です。 | Setup downloads about 255 MB. |
| [更新履歴](https://github.com/nxezewski-dev/MediaConverter/releases) | [Release notes](https://github.com/nxezewski-dev/MediaConverter/releases) |

<details>
<summary><strong>日本語</strong>　使い方・更新方法・動作環境</summary>

### 初めて使うとき

1. 上のリンクから `MediaConverter.exe` をダウンロードし、ダブルクリックで開きます。
2. 「取得して開始」をクリックすると、必要なファイル（約255 MB）のダウンロードが始まります。画面が英語で表示されたら、右上の「日本語」で切り替えられます。
3. 準備が終わったら、「フォルダを選択」をクリックして、変換したファイルの保存先を決めます。Windows のビデオフォルダも選べます。

最初にダウンロードするのは `MediaConverter.exe` だけです。同じフォルダに ZIP や `latest.json` を置く必要はありません。

右上の「設定」の隣にある色見本で、テーマを切り替えられます。

「アプリの音量」は、変換後の試聴と編集中のプレビューで共通です。スピーカーのアイコンをクリックすると、ミュートのオン・オフを切り替えられます。保存するファイルの音量は変わりません。

保存先やファイル形式、画質、音質、テーマ、アプリの音量、ミュートの設定は、アプリを閉じても保持されます。

### 動画や音声を変換する

- **パソコンにあるファイルを変換するには**、「ファイル」タブを開き、変換したいファイルをドラッグ＆ドロップします。保存形式を選んで「変換して保存」をクリックします。
- **URLから保存するには**、先に保存形式を選んでから「URL」欄にリンクを貼り付けます。初期設定では、貼り付けるとすぐに変換が始まります。YouTube、X、SoundCloud のほか、動画や音声ファイルへの直接リンクにも対応しています。

音声だけを保存する場合は **Audio** から MP3・M4A・WAV・FLAC のいずれかを選びます。WAV と FLAC は「元の音質を維持」がオンになっています。サンプルレートやビット深度を指定したいときはオフにしてください。

動画は **Video** から H.264・H.265（HEVC）・AV1 を選べます。保存形式はすべて MP4 です。迷ったら、多くの機器で再生できる H.264 を選んでください。

音声は `MediaConverter/Audio`、動画は `MediaConverter/Video` に保存されます。変換が終わったら「保存先を開く」をクリックすると、保存したファイルを確認できます。

「設定」→「ハードウェアアクセラレーションを有効」は最初からオンです。対応する GPU を使って MP4 の変換を高速化します。GPU が使えないときは自動で CPU に切り替わります。

### 必要なところだけ切り抜く

1. **編集**タブに動画や音声をドラッグ＆ドロップします。変換したファイルは、変換結果の「このファイルを編集」から開けます。
2. タイムラインをクリックするか、時刻を入力します。動画では、上の青い目盛りがキーフレーム、黄色い◆が「分割候補」です。目盛りが重なって見えるときは、虫眼鏡のボタンで拡大できます。
3. 「分割」をクリックするか `B` キーを押すと、「分割候補」の位置に境界線が入ります。再生しながら続けて分割できます。一時停止中に分割しても、自動で再生されることはありません。位置を調整するときは、境界線を左右にドラッグします。
4. 残したい区間にチェックを付けます。タイムラインと一覧の色・番号は共通です。区間を右クリックすると、その区間を再生したり、「この区間だけを選択」で残す区間を一つに絞ったりできます。
5. 「選択した区間を保存」をクリックします。初期設定では、チェックした区間が1つずつ元のファイルと同じフォルダに保存されます。斜線が付いた区間は保存されません。

**途中だけカットして、前後をつなぐには**　残す区間を2つ以上選び、「**1つに結合**」→「**1つにまとめて保存**」をクリックします。たとえば1番と3番を選ぶと、2番を除いた1本の動画になります。

映像や音声は再エンコードせずに切り抜きます。動画はキーフレーム、音声はデータの区切りに合わせるため、指定した時刻から少しずれることがあります。字幕やチャプター、2本目以降の映像トラックは引き継ぎません。

**設定 → 編集**で、保存先や、書き出したあとに元のファイルを残すかどうかを選べます。初期設定では元のファイルを残します。作業の途中で閉じても、同じ素材を開けば続きから編集できます。

### 複数のファイルをつなげる

1. 「編集」にまとめてドロップするか、「追加」をクリックしてファイルを選びます。一度に開けるファイルは最大16個です。
2. 「**つなげて編集**」を選びます。ファイルごとに編集して保存したいときは「**別々に開く**」を選んでください。
3. 上のタブをドラッグするか、左右のボタンで再生順に並べます。各タブでは、必要な区間だけ選べます。ファイルを丸ごと使う場合は、分割せずにそのまま進めます。
4. 「**1つに結合**」が選ばれていることと合計時間を確認し、「**タブ順に結合して保存**」をクリックします。

初期設定では、先頭のタブのファイルと同じフォルダに `試合 joined.mp4` のような名前で保存されます。複数のファイルを結合した場合は、ごみ箱に移す設定がオンでも、元のファイルはすべて残ります。

再エンコードせずに結合できるのは、形式やコーデック、解像度、映像の向き、音声の設定などが合うファイルです。選んだ区間の合計で **60分・8 GiB** までです。タブの並びは、アプリを閉じるとリセットされます。

### アプリを更新する

起動時に更新の案内が出たら「更新して開く」をクリックします。v1.0.2 をお使いの方は「はい」を選んでください。画面上部の「更新を確認」からも更新できます。起動時の確認をオフにするには、右上の「設定」を開きます。

更新後、初めてアプリを開くと主な変更点が表示されます。「リリースノートを見る」を押すと、今回の更新内容を詳しく読めます。

過去の更新内容は、画面上部のバージョン番号をクリックして、読みたいバージョンを選ぶと表示されます。オフラインでも読めます。「更新を確認」→「リリースノート」からも同じ一覧を開けます。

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
<summary><strong>English</strong> · Setup, editing, updates and requirements</summary>

### Get started

1. Download `MediaConverter.exe` from the link above and double-click it. You don’t need the ZIP file or `latest.json` to get started.
2. Select **ENG** in the top right, then click **Download and install**. The app downloads about 255 MB of required software.
3. Click **Choose folder** to select where to save your files, or select **Use the Videos folder**.

Choose a theme using the swatches next to **Settings**. The app remembers your save location, format, audio and video settings, and theme on this PC.

**App volume** controls playback in both **Convert** and **Edit**. Click the speaker icon to mute or unmute. Both settings are saved for next time and have no effect on the volume of exported files.

### Convert audio or video

Choose MP3, M4A, WAV, or FLAC under **Audio**. The **Video** options all save MP4 files. Choose H.264 for broad compatibility, or H.265 (HEVC) or AV1 for devices that support them.

- **From a URL** — Choose a format and paste a YouTube, X, SoundCloud, or direct media link. By default, conversion starts as soon as you paste.
- **From your PC** — Drop a file into the app, choose a format, and click **Convert and save**.

WAV and FLAC default to **Keep source quality**. Turn it off to set the sample rate and bit depth.

Audio goes to `MediaConverter/Audio` and video to `MediaConverter/Video`. Click **Open folder** to find your file.

**Enable hardware acceleration** is on by default in **Settings**. The app uses a compatible GPU to speed up MP4 encoding and switches to the CPU automatically when needed.

### Trim a video or audio file

1. Drop a file into the **Edit** tab. After a conversion, you can also click **Edit this file**.
2. Click the timeline or enter a time. For video, blue ticks mark keyframes and a yellow diamond marks the **Proposed cut**. Use the magnifying glass to zoom in if the ticks are close together.
3. Click **Split** or press `B` to cut at the proposed time. You can keep making cuts as the file plays. If you split while paused, playback stays paused. Drag a boundary to adjust the cut.
4. Check the segments you want to keep. Colors and numbers match across the timeline and the list. Right-click a segment to preview it or choose **Select only this segment**.
5. Click **Save selected segments**. Striped segments are skipped. By default, the app saves each selected segment as a separate file next to the original, with a name like `Match cut.mp4`.

**To cut out the middle and keep one file**, select two or more segments and choose **Join into one** → **Save as one file**. For example, keep segments 1 and 3 to remove segment 2.

Cuts snap to video keyframes or audio packet boundaries so you can trim without re-encoding. The actual cut may be earlier or later than the time you choose. Subtitles, chapters, and additional video tracks aren’t included.

Open **Settings → Edit** to change where clips are saved and what happens to the original. The app keeps the original by default. If you close the app mid-edit, reopen the same file to pick up where you left off.

### Join multiple files

1. Drop up to 16 files into **Edit** or click **Add**.
2. Choose **Edit together** to join them, or **Open separately** to work on each one individually.
3. Drag tabs or use the arrow buttons to set the order. In each tab, select the segments you want to keep. To include an entire file, leave it as is.
4. Make sure **Join into one** is selected, check the total time, and click **Join in tab order**.

By default, the result is saved next to the first file, with a name like `Match joined.mp4`. Joining multiple files always keeps all originals, even if the Recycle Bin option is on.

To join files without re-encoding, their formats, codecs, resolutions, video orientation, and audio settings must be compatible. The combined selection is limited to **60 minutes and 8 GiB**. Tab order resets when you close the app.

### Update the app

When prompted at startup, choose **Update and restart** (**Yes** in v1.0.2). You can also click **Check for updates** in the app. To turn off automatic checks, open **Settings** and disable **Check for updates on startup**.

The first time you open the app after an update, you’ll see a brief summary of what’s new. Choose **View release notes** for the full list of changes.

To read past release notes offline, click the version number at the top of the app and select a version. You can also open the list from **Check for updates** → **Release notes**.

To update manually, download the file ending in `-win-x64.zip` from the [latest release](https://github.com/nxezewski-dev/MediaConverter/releases/latest). Click **Check for updates** → **Other ways to update** → **Update from ZIP** and select the ZIP file **without extracting it**. Follow the prompts to finish updating. In v1.0.2, **Update from ZIP** is visible immediately.

### Requirements and notes

- Windows 10 or 11 (x64), .NET Framework 4.8, and the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/#download-section).
- Initial setup requires an internet connection and at least 1 GB of free space.
- If you updated manually from the Edge window in v1.0.0 or v1.0.1, close that window and reopen `MediaConverter.exe` once.
- The app isn’t digitally signed for Windows. Check the download source before running it.
- Only save content you have permission to use.

</details>

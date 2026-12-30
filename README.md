# Media Converter

**[最新版をダウンロード（.exe）](https://github.com/nxezewski-dev/MediaConverter/releases/latest/download/MediaConverter.exe)**　·　**[Download the latest version (.exe)](https://github.com/nxezewski-dev/MediaConverter/releases/latest/download/MediaConverter.exe)**

Windows 10 / 11 (x64)　MP4&nbsp;·&nbsp;MKV&nbsp;·&nbsp;MP3&nbsp;·&nbsp;M4A&nbsp;·&nbsp;WAV&nbsp;·&nbsp;FLAC

| 日本語 | English |
| :--- | :--- |
| 動画や音声を変換・切り抜き・結合できるWindowsアプリです。動画のサイズ指定や曲のテンポ（BPM）の自動解析にも対応しています。 | Convert audio and video, trim and join compatible clips, compress videos to fit a file size limit, and detect BPM. |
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
- **URLから保存するには**、「URL」タブで保存形式を選び、リンクを貼り付けます。初期設定では、動画は保存ボタンを押すと、音声はリンクを貼ると保存が始まります。「貼り付けたら自動で保存」の設定は音声と動画で別々に記憶されます。YouTube、X、SoundCloud のほか、動画や音声ファイルへの直接リンクにも対応しています。

音声だけを保存する場合は **Audio** から MP3・M4A・WAV・FLAC のいずれかを選びます。WAV と FLAC は「元の音質を維持」がオンになっています。サンプルレートやビット深度を指定したいときはオフにしてください。

**動画をそのまま保存する**　「URL」タブで **Video** の **Original** を選び、YouTube や X のリンク、または動画の直接リンクを貼り付けて「**元のまま保存**」をクリックします。配信されている映像と音声を再エンコードせずに MP4 で保存します。MP4 に対応していない形式は MKV で保存します。

**動画を変換する**　AV1 など、機器によっては再生できない形式があります。スマホやパソコンで幅広く再生できる形式に変換するには **MP4 / H.264** を選んでください。H.265（HEVC）や AV1 も選べます。解像度やフレームレートを元のままにしても、変換時に映像は再エンコードされます。

**保存前にサイズを確認する**　リンク先の情報を取得できる場合は、Original、MP3（V0 を除く）、M4A、WAV で保存サイズの目安が表示されます。Original では映像と音声のコーデックも確認できます。容量を指定して動画を保存する場合は MP4 への変換を選び、「出力ファイルサイズの上限」を設定してください。

MP4 への変換では「**元の音声を優先**」が初期設定でオンになっています。映像を変換しても、対応する AAC 音声は再エンコードせずにそのまま保存します。音声をそのまま使えない場合は AAC 256 kbps に変換します。ファイルサイズの上限を指定すると、必要に応じて音声のビットレートも下がります。

音質を自分で指定するには「元の音声を優先」をオフにしてください。128・192・256・320 kbps から選べます。一度オンにしても、手動で選んだ値は記憶されます。この設定は「編集」での保存には影響しません。

音声は `MediaConverter/Audio`、動画は `MediaConverter/Video` に保存されます。変換が終わったら「保存先を開く」をクリックすると、保存したファイルを確認できます。

「設定」→「ハードウェアアクセラレーションを有効」は最初からオンです。対応する GPU を使って MP4 の変換を高速化します。GPU が使えないときは自動で CPU に切り替わります。

### 必要なところだけ切り抜く

1. **編集**タブに動画や音声をドラッグ＆ドロップします。変換したファイルは、変換結果の「このファイルを編集」から開けます。
2. タイムラインをクリックするか、時刻を入力します。動画では、上の青い目盛りがキーフレーム、黄色い◆が「分割候補」です。目盛りが重なって見えるときは、虫眼鏡のボタンで拡大できます。
3. 「分割」をクリックするか `B` キーを押すと、「分割候補」の位置に境界線が入ります。再生しながら続けて分割できます。一時停止中に分割しても、自動で再生されることはありません。位置を調整するときは、境界線を左右にドラッグします。
4. 残したい区間にチェックを付けます。タイムラインと一覧の色・番号は共通です。区間を右クリックすると、その区間を再生したり、「この区間だけを選択」で残す区間を一つに絞ったりできます。
5. 「選択した区間を保存」をクリックします。初期設定では、チェックした区間が1つずつ元のファイルと同じフォルダに保存されます。斜線が付いた区間は保存されません。

**途中だけカットして、前後をつなぐには**　残す区間を2つ以上選び、「**1つに結合**」を選びます。必要に応じてチェック欄の左にある6つの点をドラッグして順番を変え、「**1つにまとめて保存**」をクリックします。たとえば1番と3番を選ぶと、2番を除いた1本の動画になります。

「分割をすべて解除」を押すと、今のタブの分割をまとめて取り消せます。元に戻すには `Ctrl+Z` を押します。

「サイズ上限」が「制限なし」のときは、再エンコードせずに切り抜きます。動画はキーフレーム、音声はデータの区切りに合わせるため、指定した時刻から少しずれることがあります。字幕やチャプター、2本目以降の映像トラックは引き継ぎません。

編集中の分割位置とチェックは自動で記録され、同じファイルを開くと復元されます。結合する順番と保存方法はリセットされます。初期設定では、保存が完了するとそのファイルの編集記録を消去します。保存後も記録を残したい場合は、**設定 → 編集** で「保存後にこのファイルの編集記録を消去」をオフにしてください。

### 保存後の元ファイルをどうするか選ぶ

**設定 → 編集** で「**切り抜き後の元ファイル**」と「**結合後の元ファイル**」を別々に設定できます。初期設定はどちらも「**毎回確認**」です。

- **毎回確認**　保存前に、元ファイルを残すか、ごみ箱に移すかを選びます。
- **そのまま残す**　確認画面を表示せず、元ファイルを残します。
- **自動でごみ箱に移動**　すべての保存が完了してから、元ファイルをごみ箱に移します。ごみ箱が使えない場合は元の場所に残ります。

同じファイルの複数の区間を1本にまとめる場合は、切り抜きの設定が適用されます。旧版で自動移動をオンにしていた場合は、切り抜きの設定に引き継がれます。

### 複数のファイルをつなげる

1. 「編集」にまとめてドロップするか、「追加」をクリックしてファイルを選びます。一度に開けるファイルは最大16個です。
2. 「**つなげて編集**」を選ぶと、すべてのファイルが1本のタイムラインに並びます。ファイルごとに別のタブで編集する場合は「**別々に開く**」を選びます。
3. 必要なところで分割し、残したい区間にチェックを付けます。ファイル全体を使う場合は、分割する必要はありません。
4. 「**結合する順番**」で、チェック欄の左にある6つの点を上下にドラッグします。移動しても区間の番号と色は変わりません。「**元の順に戻す**」を押すと、分割位置やチェックを保ったまま並び順だけを戻せます。
5. 再生ボタンを押すと、チェックした区間だけを上から順に確認できます。合計時間を確認し、「**結合して保存**」をクリックします。

初期設定では、先頭に選んだ区間の元ファイルと同じフォルダに、`試合 joined.mp4` のような名前で保存されます。「毎回確認」では、**残す元ファイルにチェックを入れます**。最初はすべてチェックされています。チェックを外したファイルだけが、保存後にごみ箱に移ります。

再エンコードせずに結合できるのは、形式やコーデック、解像度、映像の向き、音声の設定などが合うファイルです。選んだ区間の合計で **60分・8 GiB** までです。

### 動画を指定したサイズ以内に収める

- **変換**では、MP4 を選び、**Video** の右にある「**出力ファイルサイズの上限**」を開きます。10・20・50・100 MB から選ぶか、1〜1000 MB の整数を入力します。この設定は次回も引き継がれます。
- **編集**では、「**サイズ上限**」からサイズを指定し、映像コーデックを選んで「**適用**」を押します。H.264（初期設定）・H.265・AV1 から選べます。新しく開いた動画は「制限なし」で始まります。

**上限は保存するファイルごとに適用されます。** たとえば上限を 20 MB にして2つの区間を個別に保存すると、それぞれが 20 MB 以内になります。結合する場合は、完成した1本が 20 MB 以内になります。保存後はファイル名の横で1本ずつサイズを確認できます。

「編集」でサイズを指定すると、動画を再エンコードして MP4 に圧縮します。音声がある場合は先頭の音声トラックだけを AAC 128 kbps で保存します。圧縮する場合も、元ファイルの扱いは切り抜き・結合の設定に従います。

上限に合わせてビットレートを調整するため、画質が下がることがあります。収まらない場合は上限を大きくするか、動画を短くしてください。1 MB は 1,000,000 バイトです。

### キャッシュや編集記録を整理する

**設定 → ストレージ管理** で、表示キャッシュ、編集用の一時ファイル、編集記録を個別に削除できます。元の動画や音声、保存したファイル、アプリの設定は残ります。

- 強制終了などで残った一時ファイルは、次回起動時に自動で整理されます。使用中のファイルや復旧用のコピーは対象外です。
- 旧版の一時ファイルは自動では削除されません。「一括削除」で、24時間以上更新されていないものをごみ箱に移せます。
- 一時ファイルや編集記録を整理するには、「編集」で開いているファイルをすべて閉じてください。消去した編集記録は元に戻せません。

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

Choose MP3, M4A, WAV, or FLAC under **Audio**. Under **Video**, choose **MP4 / H.264** for broad compatibility, or H.265 (HEVC) or AV1 for devices that support them. These options re-encode the video even if you keep the original resolution and frame rate.

- **From a URL** — Choose a format and paste a YouTube, X, SoundCloud, or direct media link. By default, videos wait for you to click the save button, while audio saves as soon as you paste. The app remembers **Save on paste** separately for audio and video.
- **From your PC** — Drop a file into the app, choose a format, and click **Convert and save**.

**Save without re-encoding** — In the **URL** tab, choose **Original** under **Video**, paste a YouTube, X, or direct video link, and click **Save original**. The app saves the video and audio streams as MP4, or MKV if MP4 doesn’t support the codecs. Some devices may not play formats such as AV1.

**Check the size before saving** — When the link provides enough information, you’ll see a size estimate for Original, MP3 (except V0), M4A, and WAV. Original also shows the expected video and audio codecs when available. To set a file size limit, choose an MP4 conversion and click **Output file size limit**.

**Prefer Source Audio** is on by default for MP4 conversions. The app copies compatible AAC audio without re-encoding it, even when you change the video codec. Other audio is converted to 256 kbps AAC. If you set a file size limit, the app may lower the audio bitrate to fit.

To choose 128, 192, 256, or 320 kbps yourself, turn off **Prefer Source Audio**. The app remembers your previous bitrate. This setting only applies to **Convert**.

WAV and FLAC default to **Keep source quality**. Turn it off to set the sample rate and bit depth.

Audio goes to `MediaConverter/Audio` and video to `MediaConverter/Video`. Click **Open folder** to find your file.

**Enable hardware acceleration** is on by default in **Settings**. The app uses a compatible GPU to speed up MP4 encoding and switches to the CPU automatically when needed.

### Trim a video or audio file

1. Drop a file into the **Edit** tab. After a conversion, you can also click **Edit this file**.
2. Click the timeline or enter a time. For video, blue ticks mark keyframes and a yellow diamond marks the **Proposed cut**. Use the magnifying glass to zoom in if the ticks are close together.
3. Click **Split** or press `B` to cut at the proposed time. You can keep making cuts as the file plays. If you split while paused, playback stays paused. Drag a boundary to adjust the cut.
4. Check the segments you want to keep. Colors and numbers match across the timeline and the list. Right-click a segment to preview it or choose **Select only this segment**.
5. Click **Save selected segments**. Striped segments are skipped. By default, the app saves each selected segment as a separate file next to the original, with a name like `Match cut.mp4`.

**To cut out the middle and keep one file**, select two or more segments and choose **Join into one**. Drag the six dots next to a checkbox to change the order, then click **Save as one file**. For example, keep segments 1 and 3 to remove segment 2.

Click **Clear all cuts** to remove all cuts in the current tab. Press `Ctrl+Z` to undo.

With **Size limit** set to **No limit**, clips are saved without re-encoding. Cuts snap to video keyframes or audio packet boundaries. The actual cut may be earlier or later than the time you choose. Subtitles, chapters, and additional video tracks aren’t included.

The app remembers your cuts and selections when you reopen a file. The join order and save mode reset. By default, it clears those edits after a successful export. To keep them, turn off **Clear this file’s edit history after export** in **Settings → Edit**.

### Choose what happens to originals

In **Settings → Edit**, set **Original after trimming** and **Originals after joining** separately. Both default to **Ask every time**.

- **Ask every time** — Before export, choose whether to keep the originals or move them to the Recycle Bin after saving.
- **Keep in place** — Keep the originals without asking.
- **Move to Recycle Bin** — Move the originals automatically after all exports succeed. If the Recycle Bin is unavailable, the files stay in their original folders.

Joining segments from a single file uses the trimming setting. If you previously enabled automatic moves to the Recycle Bin, that choice carries over to trimming.

### Join multiple files

1. Drop up to 16 files into **Edit** or click **Add**.
2. Choose **Edit together** to put all the files on one timeline. To work on each file in its own tab, choose **Open separately**.
3. Split the clips as needed and check the segments you want to keep. To include an entire file, leave it uncut.
4. Under **Join order**, drag the six dots to the left of a checkbox up or down. Each segment keeps its number and color. **Reset order** restores the original sequence without changing your cuts or selections.
5. Press Play to preview only the checked segments, from top to bottom. Check the total duration, then click **Join and save**.

By default, the app saves the result next to the source file for the first selected segment, with a name like `Match joined.mp4`. With **Ask every time**, **keep the box checked next to each file you want to keep**. All files start checked. Only the files you uncheck move to the Recycle Bin after export.

To join files without re-encoding, their formats, codecs, resolutions, video orientation, and audio settings must be compatible. The combined selection is limited to **60 minutes and 8 GiB**.

### Fit a video within a file size limit

- In **Convert**, choose an MP4 format, then click **Output file size limit** next to **Video**. Pick 10, 20, 50, or 100 MB, or enter a whole number from 1 to 1,000 MB. The app remembers this setting.
- In **Edit**, click **Size limit**, choose a size and a video codec, then click **Apply**. Choose H.264 (default), H.265, or AV1. Each new video starts with **No limit**.

**The limit applies to each output file.** With a 20 MB limit, two clips saved separately can each be up to 20 MB. Join them and the whole video will fit within 20 MB. After export, you can see each clip’s size next to its file name.

Setting a limit in **Edit** re-encodes the video as an MP4. If there’s audio, only the first audio track is saved, as 128 kbps AAC. Your settings for originals after trimming or joining also apply to compressed exports.

Lowering the bitrate to meet the limit can reduce picture quality. If a video won’t fit, increase the limit or shorten the clip. One MB is 1,000,000 bytes.

### Manage storage

In **Settings → Storage**, you can clear the display cache, temporary editing files, and saved edits separately. This leaves your original media, exports, and app settings intact.

- On startup, the app clears leftover temporary files from interrupted editing sessions. It skips files in use and recovery copies.
- Temporary files from earlier versions stay in place until you choose **Delete all**. This moves copies that haven’t changed in at least 24 hours to the Recycle Bin.
- Close all files in **Edit** before clearing temporary files or saved edits. Clearing saved edits can’t be undone.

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

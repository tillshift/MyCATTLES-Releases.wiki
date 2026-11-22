# インストール・Chrome連携

対象はMyCATTLES Windows版 v0.2.3（Windows x64）と、ブラウザ連携時に利用するMyCATTLES Bridge v1.1.0です。Windowsアプリ内でのアカウント管理や保存済みTOTPのコード生成には、Chrome拡張機能は不要です。

## 1. 配布ファイルを取得する

[v0.2.3のリリースページ](https://github.com/tillshift/MyCATTLES-Releases/releases/tag/v0.2.3)の **Assets** から取得します。

| ファイル | 用途 |
| --- | --- |
| `MyCATTLES-Setup-0.2.3-win-x64.exe` | WindowsアプリとChrome連携用のNative Messaging Host |
| `SHA256SUMS.txt` | ダウンロードしたファイルの整合性確認 |

## 2. Windowsアプリをインストールする

1. インストーラーを取得し、必要に応じて後述の手順でSHA256を確認します。
2. インストーラーを実行し、画面の案内に従います。
3. MyCATTLESを起動し、初期画面が表示されることを確認します。

発行元やSmartScreenの警告が出た場合は、[Troubleshooting](Troubleshooting)を参照してください。

## 3. Chrome拡張機能を追加する

通常の導入では、[ChromeウェブストアのMyCATTLES Bridge](https://chromewebstore.google.com/detail/mycattles-bridge/iomnjcehdaoifhnmjdbljikfdndccfja?hl=ja)を開き、「Chromeに追加」を選択します。ウェブストア版を使う場合、ZIPのダウンロードは不要です。

### ZIPから手動で導入する場合

1. [v0.2.2のリリースページ](https://github.com/tillshift/MyCATTLES-Releases/releases/tag/v0.2.2) の **Assets** から `MyCATTLES-Chrome-1.1.0.zip` を取得し、展開します。
2. Chromeで `chrome://extensions/` を開き、「デベロッパーモード」を有効にします。
3. 「パッケージ化されていない拡張機能を読み込む」を選び、`manifest.json` のある展開先フォルダーを指定します。
4. 拡張機能が表示されることを確認します。Chromeとの接続に使う32文字の拡張機能IDは、必要に応じて詳細画面で確認できます。

拡張機能は展開先から読み込まれます。フォルダーの移動・削除には注意してください。

## 4. WindowsアプリとChromeの接続を確認する

1. MyCATTLESを起動し、ChromeでMyCATTLES Bridgeを開きます。
2. 拡張機能でWindowsアプリとの接続状態を確認します。
3. 手動導入版で拡張機能IDがインストーラーの登録内容と異なる場合は、実際のIDを指定してPowerShellで次を実行し、Chromeを再起動します。

```powershell
& "$env:LOCALAPPDATA\Programs\MyCATTLES\host\register_github_extension.ps1" -ExtensionId "ここに32文字の拡張機能IDを入力"
```

## 5. Chrome連携を試す

Chromeで対象ページを開き、Bridgeの「フォームを解析」を実行します。入力フォームがある場合はフォーム・入力項目を、対応するTOTP設定用QRコードが表示されている場合はQRの検出件数を確認できます。フォームが0件のページでも、QRを検出できれば件数が表示されます。

フォームへの入力や、TOTP設定の取り込み・保存は [User Guide](User-Guide) を参照してください。

## 6. SHA256を確認する

ダウンロード先のPowerShellで確認します。

```powershell
Get-FileHash '.\MyCATTLES-Setup-0.2.3-win-x64.exe' -Algorithm SHA256
```

結果を同じリリースの `SHA256SUMS.txt` にある対象ファイルの値と照合します。ハッシュの一致はファイルの整合性を確認するもので、配布元の確認と併せて行ってください。

手動導入用ZIPのハッシュは、ZIPの配布元である [v0.2.2](https://github.com/tillshift/MyCATTLES-Releases/releases/tag/v0.2.2) の `SHA256SUMS.txt` と照合してください。

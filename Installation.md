# インストール・Chrome連携

対象：**MyCATTLES Windows版 v0.2.1**／Google Chrome（ブラウザ連携時）

> このページは公開済みv0.2.1の配布・検証結果を基にしています。旧導入資料の「Draft」「ZIP未配布」「アンインストール未対応」などの記載は、現在の配布状態には当てはまりません。

## 1. 配布ファイルを取得する

[MyCATTLES v0.2.1](https://github.com/tillshift/MyCATLLES-Releases/releases/tag/v0.2.1) の **Assets** から取得します。

| ファイル | 用途 |
|---|---|
| `MyCATTLES-Setup-0.2.1-win-x64.exe` | WindowsアプリとNative Messaging Host |
| `MyCATTLES-Chrome-1.0.0.zip` | Chrome拡張機能 |
| `SHA256SUMS.txt` | ダウンロードファイルの照合 |

Windowsアプリのみを使う場合、Chrome拡張機能は必須ではありません。

## 2. Windowsアプリをインストールする

1. `MyCATTLES-Setup-0.2.1-win-x64.exe` を実行します。
2. インストーラーの案内に従って進めます。
3. MyCATTLESを起動し、初期画面が表示されることを確認します。

**セキュリティ上の注意：** 現在の配布物は自己署名証明書による署名です。Windows SmartScreenなどで警告される場合があります。配布元とファイルの整合性を確認し、信頼できないファイルは実行しないでください。

## 3. Chrome拡張機能を追加する

1. `MyCATTLES-Chrome-1.0.0.zip` をダウンロードし、任意のフォルダーに展開します。
2. Chromeで `chrome://extensions/` を開きます。
3. **デベロッパーモード**を有効にします。
4. **パッケージ化されていない拡張機能を読み込む**を選択します。
5. `manifest.json` のある展開先フォルダーを指定します。
6. MyCATTLES拡張機能が表示されることを確認し、**拡張機能ID（32文字）**を控えます。

> Chromeウェブストアからの配布には現時点で対応していません。ZIPそのものではなく、**展開したフォルダー**を指定してください。展開先を移動・削除すると拡張機能が正常に動作しなくなる場合があります。

## 4. WindowsアプリとChromeを連携する

WindowsインストーラーはNative Messaging Hostを配置・登録します。ただし、展開方式で導入したChrome拡張機能のIDは環境によって異なる場合があります。

接続できない場合、Chromeの拡張機能詳細画面でIDをコピーし、PowerShellで次を実行してください。

```powershell
& "$env:LOCALAPPDATA\Programs\MyCATTLES\host
egister_github_extension.ps1" -ExtensionId "ここに32文字の拡張機能IDを入力"
```

Chromeを再起動し、MyCATTLESを起動した状態で接続を確認します。

## 5. フォーム連携を試す

1. MyCATTLESを起動します。
2. Chromeで入力フォームのあるページを開きます。
3. 拡張機能からフォーム情報の取得を実行します。
4. アプリ側で受信内容を確認し、登録・生成情報を選択します。
5. 拡張機能からフォームへの入力を実行します。
6. **送信前に入力内容を必ず確認してください。**

Webサイトの構造や選択肢によって、一部の項目は検出・入力できない場合があります。フォーム送信・登録確定は利用者が行います。

## 6. SHA256を確認する

ダウンロード先のPowerShellで実行します。

```powershell
Get-FileHash '.\MyCATTLES-Setup-0.2.1-win-x64.exe' -Algorithm SHA256
Get-FileHash '.\MyCATTLES-Chrome-1.0.0.zip' -Algorithm SHA256
```

v0.2.1の確認値：

- Windowsインストーラー：`b954fdfe0d73f97479ccc648d15665d4af43c54cb314b7a502377f99b8eeb622`
- Chrome拡張機能：`88ff5a5a75b9e187422bb35a18cce8c3b588c6ba437d5a416523dbbce65c4207`

ハッシュの一致はファイルの同一性を確認するためのものであり、配布元の真正性や安全性を単独で保証するものではありません。

関連：[[Troubleshooting]]／[[User-Guide]]

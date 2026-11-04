# トラブルシューティング

対象：MyCATTLES Windows版 v0.2.1／Chrome拡張機能 v1.0.0

## Chrome拡張機能が表示されない

- Chromeで `chrome://extensions/` を開き、デベロッパーモードが有効か確認してください。
- ZIPを直接指定せず、展開したフォルダーを読み込んでください。
- 選択したフォルダーに `manifest.json` があるか確認してください。

## Chrome拡張機能からWindowsアプリへ接続できない

1. MyCATTLESアプリが起動しているか確認します。
2. `chrome://extensions/` でMyCATTLESの拡張機能ID（32文字）を確認します。
3. PowerShellで次を実行してIDを登録します。

```powershell
& "$env:LOCALAPPDATA\Programs\MyCATTLES\host
egister_github_extension.ps1" -ExtensionId "ここに32文字の拡張機能IDを入力"
```

4. Chromeを再起動して再度接続します。

スクリプトが存在しない場合、Windowsアプリのインストールが正常に完了しているか確認してください。手順は [[Installation]] を参照してください。

## フォームの一部項目が入力されない

- サイト側のフォーム構造、選択肢、iframe、独自UIなどにより対応できない場合があります。
- アプリ側で対象サービス・アカウントと入力候補を確認してください。
- 非対応項目は手動で入力し、**送信前に必ず内容を確認してください。**

## Windowsで発行元の警告が表示される

v0.2.1のインストーラーは自己署名証明書を使用しています。SmartScreenなどで警告される場合があります。配布元とハッシュ値を確認し、不明なファイルは実行しないでください。

```powershell
Get-FileHash '.\MyCATTLES-Setup-0.2.1-win-x64.exe' -Algorithm SHA256
```

期待値：`b954fdfe0d73f97479ccc648d15665d4af43c54cb314b7a502377f99b8eeb622`

## 再インストール時にファイル使用中の警告が出る

ChromeがNative Messaging Hostを使用している可能性があります。ChromeとMyCATTLESを終了してから再試行してください。v0.2.1ではHost停止処理を含むインストーラーのインストール・アンインストール試験が成功していますが、すべての環境での動作を保証するものではありません。

## 生成候補が登録済み情報として表示されない

生成候補と登録済み情報は別管理です。候補の保存だけでは、Webサイト側での登録やアプリ側の登録確認は完了しません。

## データ出力後のJSONやCSVが心配

緊急JSONやブラウザの認証情報CSVは平文の秘密情報を含む場合があります。共有・クラウド同期・保管場所に注意し、不要になったファイルの安全な削除を検討してください。

## 解決しない場合

[GitHub Issues](https://github.com/tillshift/MyCATLLES-Releases/issues) に、アプリ・拡張機能のバージョン、再現手順、期待した動作、実際の結果を記載してください。**パスワード、認証コード、氏名、住所などの秘密情報は投稿しないでください。**

関連：[[Home]]／[[Installation]]／[[User-Guide]]

# トラブルシューティング

対象はMyCATTLES Windows版 v0.2.3／MyCATTLES Bridge v1.1.0です。初回導入は [Installation](Installation) を参照してください。

## Chrome拡張機能が表示されない

- **ウェブストア版**。 `chrome://extensions/` を開き、MyCATTLES Bridgeがインストールされ、有効になっているか確認します。未導入の場合は [Chromeウェブストア](https://chromewebstore.google.com/detail/mycattles-bridge/iomnjcehdaoifhnmjdbljikfdndccfja?hl=ja) から追加します。
- **ZIPから手動導入した場合**。デベロッパーモードと、読み込んだ展開先フォルダーを確認します。指定するのは `manifest.json` があるフォルダーです。

## Windowsアプリへ接続できない

1. MyCATTLESを起動し、ChromeでBridgeが有効か確認します。
2. ChromeとMyCATTLESを再起動し、Bridgeの接続状態を確認します。
3. ZIPから手動導入した場合は、現在の拡張機能IDが登録済みのIDと一致するか確認します。IDを登録し直す手順は [Installation](Installation) にあります。登録用スクリプトが見つからない場合は、Windowsアプリのインストール状況を確認します。

## フォームの一部項目が入力されない

対象サービス・アカウントと入力候補を確認します。サイトのフォーム構造、選択肢、iframe、独自UIなどで反映できない項目は手動で入力し、送信前に内容を確認してください。

## TOTP設定が取り込めない

| 状況 | 確認すること |
| --- | --- |
| QR検出が0件 | アクティブなタブに二段階認証の設定用QRコードを表示し、「フォームを解析」を実行します。フォーム0件でも、TOTP QRが検出される場合があります。サイトの構造やQR形式によって検出できない場合は、WindowsアプリのQR読み取りや手動登録を確認してください。 |
| QRは検出されたがアプリに届かない | Windowsアプリとの接続を確認し、「入力済み情報を取り込む」を実行して、機密情報の取得と転送を許可します。 |
| アプリに届いたが登録済み項目に出ない | Windowsアプリで受信内容と対象サービス・アカウントを確認し、保存します。生成候補に保存した場合は、登録済み情報への確定操作を確認します。 |

## Windowsで発行元の警告が表示される

GitHub Releasesの配布元を確認し、[Installation](Installation) の手順に沿って、インストーラーのSHA256を対象リリースの `SHA256SUMS.txt` と照合します。配布元や整合性を確認できない場合は実行を控えてください。

## 再インストール時に「ファイル使用中」と表示される

ChromeがNative Messaging Hostを使用している可能性があります。ChromeとMyCATTLESを終了してから再試行してください。

## 生成候補が登録済み情報として表示されない

生成候補と登録済み情報は別管理です。候補を保存した後、Webサイト側での登録状況とアプリ側での登録確認をそれぞれ確認してください。

## 出力したJSONやCSVの扱い

緊急JSONやブラウザの認証情報CSVには平文の機密情報が含まれる場合があります。意図しない共有やクラウド同期を避け、利用後は保管先を確認してください。

## 解決しない場合

[GitHub Issues](https://github.com/tillshift/MyCATTLES-Releases/issues) に、Windowsアプリと拡張機能のバージョン、拡張機能の導入方法、再現手順、期待した動作、実際の結果を記載してください。パスワード、TOTP設定用QRコード、共有秘密鍵、認証コード、氏名、住所などは投稿しないでください。

関連：[Home](Home) ／ [Installation](Installation) ／ [User Guide](User-Guide)

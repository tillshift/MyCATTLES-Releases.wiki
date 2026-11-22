# MyCATTLES Wiki

個人情報は、私自身が必要なものを判断する。

MyCATTLESは、Webサービスごとの登録先・アカウント・認証情報・提供情報を、利用者自身が管理するためのWindowsアプリケーションです。必要に応じて代替情報を生成・管理し、同じ情報の使い回しや不要な共有を減らすことを目指します。

Windows版 v0.2.3では、パスワードに加えて、サービス・アカウントごとにTOTP（時間ベースのワンタイムパスワード）を管理できます。Chrome拡張機能 MyCATTLES Bridge v1.1.0を利用すると、対応する二段階認証の設定用QRコードをWindowsアプリへ取り込めます。

Windows版 v0.2.3では、開示画面と生成画面のアクセシビリティを改善し、Windowsアプリのアイコンとサイドバーのロゴを更新しました。

## ドキュメント

| ページ | 内容 |
| --- | --- |
| [Installation](Installation) | Windowsアプリの導入、ChromeウェブストアまたはZIPからの拡張機能の追加、接続確認 |
| [User Guide](User-Guide) | サービス・アカウント、代替情報、パスワード、TOTP、フォーム連携の操作 |
| [Product Specification](Product-Specification) | 公開版の提供範囲、設計上の機能、開発フェーズ |
| [Troubleshooting](Troubleshooting) | インストール、Chrome連携、TOTPの検出・転送・保存で困ったとき |

## ダウンロード

- [最新版の配布ページ](https://github.com/tillshift/MyCATTLES-Releases/releases/latest)
- [v0.2.3 リリースノート](https://github.com/tillshift/MyCATTLES-Releases/releases/tag/v0.2.3)
- [不具合報告・改善要望](https://github.com/tillshift/MyCATTLES-Releases/issues)

## 利用上の注意

- MyCATTLESは完全な匿名性や情報漏えいの防止を保証しません。登録先サービスの利用規約・法令に従って利用してください。
- 製品仕様には設計上の対象も含まれます。配布版で利用できる機能と制限は、対象バージョンのリリースノートをご確認ください。
- 不具合報告にはパスワード、TOTP設定用QRコード、共有秘密鍵、認証コード、氏名、住所などを記載しないでください。

開発・公開：TILLSHIFT

# My Custom Umbrel App Store

umbrelOS 向けの Community App Store リポジトリです。

## Included Apps

- **Hyperion** (`mystore-hyperion`) — アンビエントライト制御用アプリ

## Shared Folder & Permissions

- 設定データは `${APP_DATA_DIR}/config` に保存されます。
- 共有フォルダから設定ファイルを閲覧・編集する際は、`chmod -R u+rwX,g+rwX,o+rX` で権限を整え、必要に応じて umbrelOS のアプリ設定から共有フォルダを追加してください。

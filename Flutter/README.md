# KUgentica — Flutter モバイルアプリ

> 本READMEは日本語版です。ご確認のほどよろしくお願いいたします。

韓国の若者向け政策情報を検索し、AIチャットボットへの相談や申請日程の管理を行うモバイルアプリです。2025年オープンソース開発者コンテストで開発した「청년알리미E」のフロントエンドを担当するリポジトリです。

> ※ 本リポジトリは開発当時の成果物を紹介するものです。外部APIやクラウドサービスの稼働状況によっては、現在そのまま動作しない場合があります。

[プロジェクト全体の紹介（日本語）](https://github.com/KUgentica/.github/blob/main/profile/README.md) | [デモ動画](https://youtu.be/ITibEvvmX4c)

## 主な機能

| 画面・機能 | 内容 |
| --- | --- |
| ホーム・政策一覧 | 政策情報やおすすめ制度の表示、カテゴリ別の閲覧 |
| 検索・詳細 | キーワード検索、申請期間・条件・リンクの表示、関連政策の保存 |
| お気に入り | 政策や若者支援センターの保存・削除、ピン留め、検索 |
| カレンダー | 保存した政策の申請締切を月ごとに表示 |
| AIチャットボット | WebSocketによる質問・回答、政策カードやセンター情報の表示、会話履歴の管理 |
| アカウント | 会員登録、ログイン、プロフィール設定、メールアドレス重複確認 |
| 通知 | Firebase Cloud Messagingの通知許可・端末トークン登録 |

## 使用技術

- Flutter / Dart（SDK 3.8.1以上の3.x系）
- Material Design 3
- HTTP / REST API（http）
- WebSocket（web_socket_channel）
- SharedPreferences
- Firebase Core / Firebase Cloud Messaging
- geolocator、flutter_markdown、flutter_linkify、url_launcher

## システム構成

```mermaid
flowchart TD
    UI["Flutter UI"] --> PS["PolicyService / CenterApiService"]
    UI --> BS["BookmarkService"]
    UI --> AS["AuthService"]
    PS -->|REST API| S["Spring Boot"]
    BS -->|REST API| S
    AS -->|REST API| S
    UI --> C["ChatBotScreen"]
    C -->|WebSocket| N["Node.js AIサーバー"]
    UI --> F["FirebaseApi"]
    F -->|FCMトークン登録| S
    S -.->|プッシュ通知| UI
```

## 主なソース構成

| ファイル・ディレクトリ | 役割 |
| --- | --- |
| `lib/main.dart` | アプリ起動・Firebase初期化・画面ルーティング |
| `lib/home.dart`, `lib/list.dart`, `lib/search.dart`, `lib/detail.dart` | 政策の閲覧・検索・詳細表示 |
| `lib/bookmark.dart`, `lib/calendar.dart` | お気に入りとカレンダー |
| `lib/chatbot_screen.dart` | WebSocket通信、チャット画面、会話履歴、位置情報連携 |
| `lib/login.dart`, `lib/signup.dart`, `lib/onboarding_screen.dart` | 認証・初期設定画面 |
| `lib/services/` | 認証・政策・センター・お気に入り・通知API |
| `lib/models/` | 政策・センター・お気に入り・カレンダーのデータモデル |
| `lib/pages/`, `lib/widgets/` | アカウント関連画面、共通UI部品 |

## 工夫した点

### 政策検索とAPI連携

サーバーから取得した政策情報をモデルに変換し、検索結果・詳細画面・お気に入りで共通して扱う構成にしました。検索文字列はURLエンコードしてAPIへ送信し、申請期間の情報から締切表示を整えています。

### お気に入りとカレンダーの連携

政策保存時に政策ID、タイトル、説明、申請締切をサーバーに送信します。サーバーで管理されたカレンダー情報を取得して月別に表示し、お気に入りの登録・削除とスケジュール管理を連携させています。

### AIチャットボットとのリアルタイム通信

WebSocketでNode.jsサーバーと接続し、接続切断時の再接続処理を実装しています。テキストに加え、構造化された政策・センター情報を画面に表示し、会話履歴はREST APIを通じて保存・取得します。

## 関連リポジトリ

- [Spring Boot REST API](https://github.com/KUgentica/spring)
- [Node.js AIチャットボット](https://github.com/KUgentica/Node.js)

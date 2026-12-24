# KUgentica — Spring Boot バックエンド

> 本READMEは日本語版です。ご確認のほどよろしくお願いいたします。

若者向け政策支援アプリ「청년알리미E」のREST APIサーバーです。政策・センター情報、ユーザー認証、お気に入り、カレンダー、会話履歴およびFCM通知のデータを管理します。

> ※ 本リポジトリは開発当時の成果物を紹介するものです。外部APIやクラウドサービスの稼働状況によっては、現在そのまま動作しない場合があります。

[プロジェクト全体の紹介（日本語）](https://github.com/KUgentica/.github/blob/main/profile/README.md) | [デモ動画](https://youtu.be/ITibEvvmX4c)

## 使用技術

| 分類 | 技術 |
| --- | --- |
| 言語・フレームワーク | Java 17、Spring Boot 3.5.4 |
| API・認証 | Spring Web、Spring Security、JJWT |
| データ管理 | Spring Data MongoDB、Spring Data Redis |
| 通知 | Firebase Admin SDK 9.5.0 |
| ビルド | Gradle |

## 主な機能

- 政策のキーワード・カテゴリ検索、おすすめ政策の提供
- 若者支援センターの名称・住所検索
- 会員登録、メールアドレス重複確認、プロフィール管理
- JWT認証、ログイン・ログアウト、トークン再発行
- お気に入りの登録・削除・ピン留めと申請締切のカレンダー連携
- 会話履歴の保存・取得・削除（フォルダ別の管理を含む）
- FCM端末トークンの管理、政策締切の前日にリマインド通知

## 主なREST API

| メソッド | パス | 用途 |
| --- | --- | --- |
| POST | `/user/register` | 会員登録 |
| POST | `/user/check-email` | メールアドレス重複確認 |
| GET | `/user/profile/get` | プロフィール取得 |
| PUT | `/user/profile/update` | プロフィール更新 |
| POST | `/reissue` | トークン再発行 |
| GET | `/policy/search` | 政策検索 |
| GET | `/policy/recommended` | おすすめ政策取得 |
| GET | `/policy/search/centers` | センター検索 |
| POST | `/star/save` | お気に入り登録 |
| GET | `/star/get` | お気に入り取得 |
| DELETE | `/star/delete/{itemId}` | お気に入り削除 |
| PATCH | `/star/pin/{policyId}` | ピン留め切り替え |
| GET | `/star/getCalendar/{year}/{month}` | 月別カレンダー取得 |
| GET | `/chat/get` | 会話履歴取得 |
| POST | `/chat/save` | 会話履歴保存 |
| DELETE | `/chat/clear` | 会話履歴削除 |
| POST | `/notification/fcmToken/save` | FCMトークン登録 |

## システム構成

```mermaid
flowchart TD
    U["Flutterアプリ"] --> C["REST Controller"]
    C --> S["Service"]
    S --> R["Repository"]
    R --> M[("MongoDB")]
    C --> J["Spring Security / JWT"]
    S --> D[("Redis")]
    T["EventNotificationScheduler"] --> R
    T --> F["Firebase Admin SDK"]
    F -->|通知| U
```

## 主なソース構成

`src/main/java/com/example/kugentica/` 配下：

- `controller/`：各REST APIのエンドポイント
- `service/`：政策検索、認証、ユーザープロフィール、お気に入り、会話、通知の業務ロジック
- `repository/`：MongoDBへのアクセス
- `entity/`：政策・ユーザー・カレンダー等のデータモデル
- `dto/`：APIのリクエスト・レスポンス
- `jwt/`, `configuration/`：認証フィルター、トークン管理、DB・Firebase設定
- `scheduler/`：政策締切の通知処理

## 工夫した点・課題解決

### 政策・センター検索の重複除去

政策IDで重複した検索結果を排除し、件数に上限を設定します。センター検索では名称・住所・詳細住所の結果を統合し、センターIDで重複を除去します。おすすめ政策は登録済みの政策から最大6件を抽出します。

### お気に入りとカレンダーの整合性

政策のお気に入り登録に合わせて申請期限をカレンダーへ連携し、登録解除時には対象ユーザーと政策IDに対応する予定も削除します。CalendarEventにはユーザーIDと政策IDの複合ユニークインデックスを定義し、重複登録の防止を図っています。

月別カレンダーの検索では開始日以上・翌月初日未満の範囲を用い、月をまたぐデータが混在しないようにしています。

### 締切前のプッシュ通知

定期実行処理で翌日が締切のカレンダー予定を取得し、対象ユーザーのFCMトークンを利用してFirebase経由の通知を送信します。

## 関連リポジトリ

- [Flutter モバイルアプリ](https://github.com/KUgentica/Flutter)
- [Node.js AIチャットボット](https://github.com/KUgentica/Node.js)

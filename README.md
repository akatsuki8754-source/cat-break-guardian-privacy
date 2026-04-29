# プライバシーポリシー / Privacy Policy

最終更新日: 2026-04-29

## 日本語

「スマホ使いすぎで猫ちゃんが画面妨害するアプリ」（以下「本アプリ」）は、ユーザーのプライバシーを尊重し、以下の方針に従って情報を取り扱います。

### 収集する情報

| 情報 | 取得方法 | 用途 | 外部送信 |
|---|---|---|---|
| ユーザーが選択した SNS アプリの使用時間 | Android `UsageStatsManager` API | アプリ機能（上限到達判定） | しない（端末内のみで処理） |
| ユーザー設定（上限時間、休憩時間、対象アプリ、言語等） | アプリ内入力 | 設定保存 | しない |
| 広告 ID | Google Mobile Ads SDK 経由 | 広告配信 | する（Google AdMob） |
| アプリのクラッシュ情報 | Firebase Crashlytics（導入時） | 不具合解析 | する（Google Firebase） |

### 収集しない情報

- 氏名、メールアドレス、電話番号などの個人を識別する情報
- 連絡先、写真、位置情報、マイク、カメラ
- 他アプリの内部データ（テキスト本文、画像、メッセージ内容等）

本アプリは、`UsageStatsManager` で取得できる「アプリの使用時間」のみを利用し、各 SNS アプリ内のコンテンツや投稿内容には一切アクセスしません。

### 広告

本アプリは Google AdMob を使用し、バナー広告およびリワード広告を表示します。AdMob は広告 ID を利用してパーソナライズ広告を提供します。AdMob のプライバシーに関する詳細は <https://policies.google.com/technologies/ads> を参照してください。

ユーザーは Android の設定 > Google > 広告 から、広告 ID をリセット、またはパーソナライズ広告をオプトアウトできます。

### データの保管期間

ユーザー設定および累積使用時間はアプリのデータ領域に保存され、アプリのアンインストールにより削除されます。サーバーへの送信は一切行いません。

### 子どもの利用について

本アプリは 13 歳未満の子どもを主たる対象としていません。

### お問い合わせ

本ポリシーに関するご質問は、本アプリの公開元（GitHub リポジトリの Issue）までご連絡ください。

---

## English

This app respects user privacy and handles information according to the following policy.

### Information collected

| Item | Source | Purpose | Sent off-device |
|---|---|---|---|
| Foreground time of SNS apps the user selected | Android `UsageStatsManager` API | Detect when limit is reached | No (processed only on device) |
| User settings (limit, break length, target apps, language) | App UI | Persist settings | No |
| Advertising ID | Google Mobile Ads SDK | Ad delivery | Yes (Google AdMob) |
| Crash logs | Firebase Crashlytics (when integrated) | Bug diagnosis | Yes (Google Firebase) |

### Information NOT collected

- Personally identifiable information (name, email, phone)
- Contacts, photos, location, microphone, camera
- Internal data of other apps (text bodies, images, message contents)

The app only uses foreground-time data exposed by `UsageStatsManager`, and never reads in-app content of social-media apps.

### Advertising

The app uses Google AdMob to show banner and rewarded ads. AdMob may use the Advertising ID for personalized ads. See <https://policies.google.com/technologies/ads>. You can reset the Advertising ID or opt out of personalization in Android Settings → Google → Ads.

### Data retention

Settings and accumulated usage are stored in the app's local data directory and deleted on uninstall. No data is sent to our servers (we don't operate any).

### Children

This app is not primarily directed to children under 13.

### Contact

Please file an issue on this app's GitHub repository for any privacy questions.

# お知らせ情報管理 詳細設計書

| 項目 | 内容 |
| --- | --- |
| ステータス | WIP（詳細設計の見本） |
| 要件元 | [overview.md](../overview.md) |
| 対象画面 | お知らせ情報管理（`/announcements`） |
| 対象者 | ログイン済みでお知らせの閲覧権限を持つ利用者。新規登録・削除にはそれぞれの権限が必要 |
| 関連文書 | [フロントエンド詳細設計書の書き方](./frontend-detailed-design-guide.md) |

## 1. 対象機能と設計上の仮定

| ID | 機能 | 受け入れ条件 |
| --- | --- | --- |
| F-01 | ログインユーザーID表示 | 画面表示前に取得済みのユーザーIDを画面上部に表示する |
| F-02 | お知らせ検索 | 全て・緊急・通常の選択、有効期間、メッセージ内のキーワードを組み合わせて検索できる |
| F-03 | 結果の一覧表示 | 検索結果、総件数、現在の表示範囲を表示し、ページを移動できる |
| F-04 | お知らせ削除 | 一覧から1件を指定し、確認して削除できる |
| F-05 | お知らせ新規登録 | 優先度・メッセージ・有効期間を入力し、登録できる |

| 項目 | この見本で採用する仕様（実案件では要確認） |
| --- | --- |
| 認証・認可 | 一覧・登録・削除の権限を既存の認証情報から参照する。APIは同一オリジンのセッションCookieで利用者を識別する |
| 日時 | 画面は日本標準時（`Asia/Tokyo`）、24時間制、分単位。APIはUTC。掲載開始を含み掲載終了を含まない |
| 期間検索 | お知らせの有効期間と重なるものを抽出する。開始・終了の片方でも検索できる |
| 一覧 | 初期表示で全件の1ページ目を取得する。1ページ20件、登録日時の降順、同時刻はIDの降順とする |
| 登録 | 優先度、メッセージ、有効期間を登録する。同じ内容を別操作で登録できる |
| 削除 | 削除者と削除日時を記録する論理削除とする |
| API・データ | パス、権限の割当、論理テーブル、文字数、二重登録防止の契約は見本用。運用時の削除データ・操作記録の保持期間はレビューで確定する |

## 2. 画面構成と項目

```text
お知らせ情報管理                         ログインユーザーID: admin-001
                                                            [新規登録]
優先度 [全て ▾]    有効期間（開始）[                 ]
                   有効期間（終了）[                 ]
キーワード [                              ]           [検索] [クリア]

検索結果   21–40件 / 全48件
ID       優先度     メッセージ      有効期間（JST）   登録日時（JST）  操作
…        緊急       …              …                …               [削除]
                                               [前へ] 2 / 3 [次へ]
```

### 2.1 ヘッダーと検索フォーム

| 項目 | 種別 | 初期値・取得元 | 動作・制約 |
| --- | --- | --- | --- |
| ログインユーザーID | テキスト | 既存認証状態の `user.id` | 読み取り専用。画面遷移後にユーザー情報を取得する通信は発生しない |
| 新規登録 | ボタン | 登録権限がある場合に表示 | 登録ダイアログを開く |
| 優先度 | セレクト | 全て（`ALL`） | 全て／緊急（`URGENT`）／通常（`NORMAL`）から選択 |
| 有効期間（開始） | テキスト | 空 | 任意。`YYYY/MM/DD hh:mm`（24時間制） |
| 有効期間（終了） | テキスト | 空 | 任意。同形式。開始も指定した場合は開始より後 |
| キーワード | テキスト | 空 | 任意。メッセージの部分一致。前後の空白を除いて200文字以内 |
| 検索 | 送信ボタン | — | フォームを検証し、条件を適用して1ページ目を取得する。フォーム内のEnterでも実行できる |
| クリア | ボタン | — | 入力と入力エラーを初期状態に戻し、全件の1ページ目を取得する |

期間欄に「日本時間で入力してください（例 2026/12/03 09:00）。指定期間と有効期間が重なるお知らせを検索します。」と表示する。検索条件をすべて省略した場合は、閲覧可能な掲載前・掲載終了のお知らせも対象に含める。

### 2.2 検索結果

| 表示項目 | データ | 表示・動作 |
| --- | --- | --- |
| 件数／ページ操作 | `total`、`page`、`pageSize` | 1始まりの表示範囲と総件数を表示する。前へ／次へは先頭／末尾でそれぞれ無効。0件では「該当するお知らせはありません」と表示し、ページ操作を隠す |
| お知らせID | `items[].id` | 行の識別子。セル内で折り返せるようにする |
| 優先度 | `items[].priority` | 「緊急」「通常」のラベル付きバッジ |
| メッセージ | `items[].message` | プレーンテキスト。改行を保持し、長い文字列を折り返す（例 `whitespace-pre-wrap wrap-anywhere`） |
| 有効期間 | `items[].validFrom` / `validTo` | 開始・終了をどちらもJSTの `YYYY/MM/DD hh:mm` で表示 |
| 登録日時 | `items[].createdAt` | JSTの `YYYY/MM/DD hh:mm`。秒以下は表示上省略する |
| 削除 | `items[].id`、削除権限 | 権限がある場合に行ごとに表示。押下時点のIDとメッセージを確認ダイアログに渡す |

### 2.3 ダイアログ

| ダイアログ | 項目・初期値 | 操作 |
| --- | --- | --- |
| 新規登録 | 優先度は「通常」。メッセージ（複数行）、有効期間の開始・終了は空。全項目必須 | 「登録」で検証後に送信。「キャンセル」で閉じ、再度開くと初期値を表示 |
| 削除確認 | 対象IDとメッセージの冒頭80文字。81文字以上は末尾に「…」を付ける | 「削除」で表示中の対象IDを送信。「キャンセル」で閉じる。初期フォーカスは「キャンセル」 |

## 3. 入力検証と検索条件

### 3.1 検証・正規化

| 入力 | 検証・変換 | エラー文言例 |
| --- | --- | --- |
| 優先度 | 検索は `ALL / URGENT / NORMAL`、登録は `URGENT / NORMAL` | 優先度を選択してください |
| キーワード | 前後の空白を除去。正規化後に200文字以内。空ならAPIパラメーターを省略 | キーワードは200文字以内で入力してください |
| メッセージ | CRLF・CRをLFに統一し、前後の空白を除去。正規化後に1〜1,000文字 | メッセージを1〜1,000文字で入力してください |
| 日時 | 前後の空白を除去。検索は空を許容し、登録は必須。半角数字の桁数、区切り、実在する日付、時 `00–23`、分 `00–59` を検証 | 日時を入力してください／日時を YYYY/MM/DD hh:mm 形式で入力してください |
| 開始・終了の関係 | 両方が有効な場合に開始 < 終了を検証。エラーは終了欄に割り当てる | 終了日時は開始日時より後を指定してください |

文字数はUnicodeコードポイントで数える。日時は半角数字と書式を確認したうえで、Luxonの `DateTime.fromFormat` に `yyyy/MM/dd HH:mm`、`zone: 'Asia/Tokyo'`、`locale: 'ja-JP'`、`numberingSystem: 'latn'` を指定する。有効な日時であり、同じ書式に戻した値が入力と一致することを確認する。変換後はUTCの `Z` 表記、秒 `00` で送信する。例えば `2026/12/03 00:15` は `2026-12-02T15:15:00Z` となる。受信日時も明示的にJSTへ変換する。 [Luxon API](https://moment.github.io/luxon/api-docs/index.html)

VeeValidate v4の `useForm` に、フォームごとのZod 3スキーマを `toTypedSchema` で渡す。全項目の初期値を定義し、日時の項目間検証は `superRefine` で行う。送信時の検証に失敗した場合は通信せず、最初のエラー欄にフォーカスを移す。APIでも型、正規化後の長さ、日時、前後関係、権限を検証する。 [VeeValidate v4のZod連携](https://vee-validate.logaretm.com/v4/integrations/zod-schema-validation/)

### 3.2 検索パラメーター

| パラメーター | 型・制約 | 省略時 | 意味 |
| --- | --- | --- | --- |
| `priority` | `string`、`URGENT` または `NORMAL` | 優先度で絞り込まない | 「全て」の場合は省略する |
| `periodFrom` | `string`、`format: date-time` | 下限なし | 検索対象期間の開始（含む） |
| `periodTo` | `string`、`format: date-time` | 上限なし | 検索対象期間の終了（含まない） |
| `keyword` | `string`、1〜200文字 | メッセージで絞り込まない | 正規化後のリテラル部分一致 |
| `page` | `integer`、1以上 | `1` | 1始まりのページ番号。画面から明示して送信する |
| `pageSize` | `integer`、1〜100 | `20` | 画面では `20` 固定 |

条件はANDで結合する。キーワードのURLエンコードはHTTPクライアントに委ねる。ログインユーザーIDはセッションで識別するため、検索パラメーターには含めない。検索条件は画面内に保持し、画面URLのクエリには反映しない。

### 3.3 参照テーブルと抽出規則（API側）

| 論理テーブル | 主要項目 | 用途 |
| --- | --- | --- |
| お知らせ設定 | `priority_code`（主キー）、`label` | `URGENT`（緊急）と `NORMAL`（通常）の優先度設定 |
| お知らせ管理 | `id`（主キー）、`priority_code`（外部キー）、`message`、`valid_from`、`valid_to`、`created_at`、`created_by`、`deleted_at`、`deleted_by` | 本体、有効期間、登録・削除の記録 |

1. 両テーブルを `priority_code` で結合し、`deleted_at IS NULL` と利用者の閲覧範囲を適用する。優先度の指定がある場合は `priority_code` で絞り込む。画面の2つの優先度ラベルはAPIの列挙値に対応する固定文言とする。
2. `periodFrom` があれば `valid_to > periodFrom`、`periodTo` があれば `valid_from < periodTo` を適用する。例えば `09:00〜10:00` の検索に対し、`08:00〜09:00` と `10:00〜11:00` は対象外、`09:30〜10:30` は対象となる。
3. キーワードは大文字・小文字、全角・半角を区別する。SQLの `LIKE` を用いる場合は比較規則を合わせ、`%`、`_` とエスケープ文字自体を文字どおりに扱い、検索値をバインドする。
4. 一覧と総件数は同じ条件・読み取り時点で取得する。`created_at DESC, id DESC` で整列し、`(page - 1) × pageSize` をオフセットとする。範囲外の正のページ番号には、200で空の `items` と実際の `total`、要求した `page` と `pageSize` を返す。

## 4. REST API契約

### 4.1 エンドポイントとデータ型

| HTTP・パス | `operationId` | 入力 | 成功時 |
| --- | --- | --- | --- |
| `GET /api/v1/announcements` | `listAnnouncements` | §3.2のクエリ | `200`、`AnnouncementPage` |
| `POST /api/v1/announcements` | `createAnnouncement` | `CreateAnnouncementRequest` のJSON、必須ヘッダー `Idempotency-Key`（UUID） | `201`、`Announcement` |
| `DELETE /api/v1/announcements/{announcementId}` | `deleteAnnouncement` | 必須パスパラメーター `announcementId`（UUID文字列） | `204`、ボディなし |

| スキーマ | フィールド |
| --- | --- |
| `Priority` | `URGENT` または `NORMAL` の文字列 |
| `UtcDateTime` | `string`、`format: date-time`、UTCの `Z` 表記。検索・登録の入力は分単位（秒は `00`、小数秒なし） |
| `CreateAnnouncementRequest` | `priority: Priority`、`message: string`（正規化後1〜1,000文字）、`validFrom: UtcDateTime`、`validTo: UtcDateTime` |
| `Announcement` | `CreateAnnouncementRequest` の全項目、`id: string`（UUID）、`createdAt: UtcDateTime` |
| `AnnouncementPage` | `items: Announcement[]`、`total: integer`（0以上）、`page: integer`（1以上）、`pageSize: integer`（1〜100） |
| `ApiError` | `code: string`、`requestId: string`。任意の `fieldErrors` は入力名をキー、利用者向けのエラーが入った `string[]` を値とする |

スキーマ表の各フィールドは `ApiError.fieldErrors` を除き必須。200・201およびアプリケーションの4xx・5xxはJSONを返す。OpenAPI 3.1.1の `openapi/announcements.yaml` に、`servers.url: /api/v1` とその配下の `/announcements`、`/announcements/{announcementId}`、入力・出力スキーマ、§6のエラーレスポンスを定義する。期間の前後関係・検索の境界・再送時の意味は操作の `description` にも記載する。 [OpenAPI Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)

登録リクエスト例。JSTの12月3日09:00から18:00まで掲載する場合。

```json
{
  "priority": "URGENT",
  "message": "システムメンテナンスのお知らせです。",
  "validFrom": "2026-12-03T00:00:00Z",
  "validTo": "2026-12-03T09:00:00Z"
}
```

検索レスポンスの例（該当なし）。

```json
{ "items": [], "total": 0, "page": 1, "pageSize": 20 }
```

### 4.2 生成クライアントと認証

- Orvalは `client: 'axios-functions'` で型とリクエスト関数を生成し、`override.mutator` で共通Axiosインスタンスを使用する。Viteの開発用プロキシと本番の同一オリジン配信で `/api/v1` に接続し、生成されるパスとクライアントの設定でプレフィックスを一度だけ付与する。タイムアウトは例として10秒とし、GETの `AbortSignal` をAxiosまで渡す。204は本文の読み取りを要求しない。 [Orvalの出力設定](https://orval.dev/docs/reference/configuration/output/) · [OrvalのAxios設定](https://orval.dev/docs/guides/custom-axios/)
- POST・DELETEに既存認証基盤指定のCSRFヘッダーを付け、サーバーで検証する。サーバーは操作ごとに権限と対象範囲を検証し、登録者・削除者はセッションの利用者IDで記録する。セッション情報や本文・検索語をクライアントの永続ストレージやログに保存せず、API側のアクセスログでも除外する。検索レスポンスは `Cache-Control: no-store` とし、画面用キャッシュはメモリ内で管理する。

### 4.3 更新の整合性

- POSTのキーは利用者の登録操作ごとに生成する。サーバーは利用者・操作・キーの組で一意性を確保し、登録と成功結果を同じトランザクションで確定する。成功結果は24時間保存し、同一キー・同一の正規化済み入力には同じ201とレスポンスを返す。処理中と異なる入力でのキー再利用は、それぞれ異なる409コードを返す。
- DELETEは削除日時と削除者を同時に記録する。閲覧・削除できる対象がすでに論理削除済みの場合も204とする。対象が存在しないか閲覧範囲外なら404、閲覧範囲内で削除権限がない場合は403とする。再送には同じIDを使用する。

## 5. 状態管理と画面イベント

### 5.1 状態の所有者

| 所有者 | 状態 | 更新の責務 |
| --- | --- | --- |
| 既存の認証状態 | ユーザーID、操作権限、セッションごとのキャッシュ識別子 | 画面遷移時に参照。ログアウト、期限切れ、利用者切り替えで古いセッションの通信を中止しキャッシュを破棄する |
| VeeValidate | 編集中の検索条件、登録入力、各フォームの項目エラー | 入力時点では一覧に検索条件を適用せず、送信時に検証する |
| `useAnnouncementList`（TanStack Vue Query v5） | キーごとの `AnnouncementPage`、取得状態、取得エラー | Orvalの検索関数を `useQuery` から呼ぶ。サーバーの一覧・件数を共有ストアに複製しない |
| ページ | 適用条件、ページ番号、一覧再確認の要否、ダイアログの開閉・対象ID | 検索・ページ移動でクエリキーを変更する。更新後の一覧再取得とフォーカスを制御する |
| `useAnnouncementMutations` とダイアログ | 登録・削除の送信状態、操作エラー、登録の再試行キーと送信済み入力 | `useMutation` から更新関数を呼ぶ。ダイアログ内で再試行に必要な値を保持する |

一覧キーは `['announcements', sessionScope, 'list', normalizedFilters, page, 20]` とする。`sessionScope` はセッションごとに生成する画面内部の識別子とし、認証資格情報は使わない。`normalizedFilters` は§3.2の4条件から未指定項目を除いたオブジェクト。キーとGETに同じ条件を使う。例として `staleTime: 30_000`、`gcTime: 300_000`、`retry: false`、`refetchOnWindowFocus: false`、`refetchOnReconnect: false` とする。キーが変わった場合は別条件の結果を一時表示に使わず、同じキーの取得済みデータがあれば更新中の表示を添える。GETにはクエリが提供するシグナルを渡し、キー変更や画面離脱後の応答で現在の一覧を上書きさせない。 [TanStack Queryのキャンセル](https://tanstack.com/query/latest/docs/framework/vue/guides/query-cancellation)

### 5.2 イベントと処理順序

| イベント | 処理 | 完了・例外時の挙動 |
| --- | --- | --- |
| 初期表示 | 既存認証状態と閲覧権限を確認し、既定条件の1ページ目を取得 | 未認証ならログインへ遷移。閲覧権限がなければGETせず権限エラーを表示 |
| 検索／クリア | 検証後の条件／既定条件とページ1を適用し、そのキーを取得する | 選択したキーのキャッシュが新しい場合もGETする。取得中の同一キーへの操作は進行中のGETに合流する |
| ページ移動 | 適用済み条件を保持し、ページ番号だけを変更 | フォームに編集中の条件は検索に反映しない |
| 登録確定 | 検証、キー生成、POSTの順で実行 | 201で閉じて「お知らせを登録しました」と通知し、適用済み条件の1ページ目を再取得。絞り込み中は条件により新規登録分が表示されない場合がある旨を案内 |
| 削除確定 | 確認中のIDを使ってDELETEを実行 | 204で閉じて「お知らせを削除しました」と通知し、適用済み条件の現在ページを再取得。404時は対象を確認できない旨を通知して同様に再取得 |
| 一覧の再試行 | 現在の適用条件・ページでGETを再実行 | 一覧を再表示し、再取得エラーを解除する。更新APIの呼び出しは発生しない |

更新成功時とDELETEの404時は、一覧を再確認中とする。既存の一覧GETを取り消し、現在のセッションの一覧キーを `invalidateQueries`（`refetchType: 'none'`）で失効させ、表にある対象ページを一度だけ取得する。ページが変わる場合は新しいキーの取得に任せ、同じ場合は明示的に再取得する。再取得が失敗した場合も更新の完了通知は維持し、一覧に再試行を表示する。 [TanStack Queryのキャッシュ無効化](https://tanstack.com/query/latest/docs/framework/vue/guides/query-invalidation)

GET成功時、現在ページが `max(1, ceil(total / pageSize))` より大きければ、その最終ページを自動取得する。補正は元の操作につき1回とし、補正先も別の同時更新で範囲外になった場合は「一覧が更新されました」と表示し、1ページ目を取得するボタンを出す。古いクエリキーの完了をきっかけにページを補正しない。

ダイアログは同時に1つだけ開く。送信中は確認・キャンセル・Escapeによる閉じる操作を無効にし、送信ハンドラーでも二重実行を防ぐ。送信がタイムアウトまたは失敗した時点で再試行・終了を選べる。登録・削除の自動再試行は無効にする。セッション切り替えや画面離脱後に完了した更新は、離脱前の画面に通知や再取得を発生させない。

### 5.3 一覧の表示状態

| 状態 | 表示・操作 |
| --- | --- |
| 現在のキーにデータがなく取得中 | スケルトンと「お知らせを取得中」を表示。行操作とページ移動は無効 |
| 同じキーのデータがあり再取得中 | 既存行と「一覧を更新中」を表示。行操作とページ移動は無効 |
| 取得成功、1件以上 | 一覧と件数を表示。権限に応じて行操作を有効化する |
| 取得成功、0件 | 空結果メッセージを表示する。範囲外ページは§5.2のページ補正を優先する |
| 取得失敗 | 一覧領域内にエラーと再試行を表示。同じキーの取得済みデータがあれば「以前の取得結果」と明示し、行操作とページ移動を無効にする |
| 更新後の再確認中／失敗 | 再取得の進捗またはエラーを表示し、一覧が確認できるまで登録・削除とページ移動を無効にする。検索・クリアまたは再試行で復旧できる |

401・閲覧権限の403では§6の処理を優先する。

## 6. エラーと復旧

| 対象・HTTP | APIコード例 | 表示と復旧 |
| --- | --- | --- |
| GET／POSTの400 | `INVALID_QUERY`／`INVALID_REQUEST` | 入力対応が取れるものは項目直下、それ以外は該当フォーム上部に表示。GETの項目エラーは送信時の値と一致する入力にのみ紐付ける。`periodFrom`／`periodTo` は検索期間、`validFrom`／`validTo` は登録期間の各欄に対応する |
| DELETEの400 | `INVALID_ID` | 「削除対象を確認できません」と表示し、一覧を再取得できるようにする |
| 全操作の401 | `UNAUTHENTICATED` | 古い認証・画面状態を破棄し、既存のログイン画面へ遷移する |
| 全操作の403 | `FORBIDDEN` | GETなら画面の検索・更新操作を無効にし、一覧を隠して当該セッションの一覧キャッシュを破棄し、閲覧権限エラーを表示。POST・DELETEならダイアログ内に操作権限エラーを表示 |
| POST／DELETEの403 | `CSRF_INVALID` | 既存の認証基盤のセッション復旧を案内する |
| DELETEの404 | `ANNOUNCEMENT_NOT_FOUND` | 「対象のお知らせを確認できません」と通知し、確認を閉じて一覧を再取得する |
| POSTの409 | `REQUEST_IN_PROGRESS` | 処理中と表示し、同じキー・入力で再試行できるようにする |
| POSTの409 | `IDEMPOTENCY_KEY_REUSED` | 「登録結果を一覧で確認してください」と案内し、キーを差し替えて送信する処理は行わない |
| GETの5xx・通信失敗 | `SERVER_ERROR` など | 「一覧を取得できませんでした」と表示。取得の再試行を提供する |
| POST／DELETEの5xx・通信失敗 | `SERVER_ERROR` など | 「操作結果を確認できませんでした」と表示。送信済みの登録キー・入力または削除対象IDでの再試行と、ダイアログを閉じて一覧を確認する操作を提供する |

POST結果が不明な間は送信済み入力を固定する。再試行は初回送信から24時間未満に限り同じキーで行う。期限を過ぎた場合や再試行を終了する場合は一覧を再取得し、利用者に結果確認を案内する。入力エラーなどで未登録が確定した場合は入力を編集でき、修正後の送信に新しいキーを使う。通信エラーにアプリケーションのJSONがない場合は画面側の定型文を表示する。取得中止によるエラー通知は行わない。

## 7. コンポーネントと表示設計

| コンポーネント | 主な入力・参照 | イベント・責務 |
| --- | --- | --- |
| `AnnouncementManagementPage.vue` | 認証状態、ルート、検索・更新のコンポーザブル | 画面構成、操作可否、検索・更新フロー、通知 |
| `AnnouncementSearchForm.vue` | 初期値、操作可否、検索の項目エラー | `search(filters)`、`clear`。検索フォームを所有 |
| `AnnouncementTable.vue` | 一覧、表示状態、削除可否 | `request-delete(id)`、`retry`。表、空結果、取得・エラー表示 |
| `PaginationControl.vue` | 現在ページ、総ページ数、操作可否 | `change(page)`。共通部品があれば再利用 |
| `AnnouncementCreateDialog.vue` | 開閉、送信状態、項目・操作エラー | `submit(values)`、`retry`、`cancel`。登録フォームを所有 |
| `AnnouncementDeleteDialog.vue` | 対象のお知らせ、送信状態、操作エラー | `confirm(id)`、`cancel`。失敗後の再試行でも対象IDを維持 |

狭い画面ではフォームを縦に並べ、表の領域だけを横スクロールできるようにする。表にはネイティブの `table` と列見出しを使用する。横スクロール領域はキーボードで操作できるようにし、名前とフォーカス表示を付ける。各フォーム項目にラベルと補足・エラーを関連付け、エラー欄に `aria-invalid`、関連付けに `aria-describedby` を利用する。件数・完了通知を `aria-live="polite"` の領域に表示し、一覧取得中は結果領域に `aria-busy` を付与する。本文はVueのテキスト補間で描画する。

モーダルは既存の共通部品かネイティブ `dialog` を使用し、タイトルとフォーカス移動を設定する。新規登録を開いたときは先頭欄、削除確認はキャンセルにフォーカスを移し、TabとShift+Tabを内部に収める。送信中を除きEscapeで閉じ、起点にフォーカスを戻す。起点となる削除ボタンが消える場合や一時無効の場合は一覧見出しへ移す。行の削除ボタンには対象が分かるアクセシブルネームを付ける。 [WAI-ARIA APGのモーダルダイアログ](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)

### 7.1 Tailwind CSS v4の配色

Viteに `@tailwindcss/vite` を組み込み、グローバルCSSでTailwindを読み込む。下記は見本の意味別トークン。既存プロジェクトに同じ用途のトークンがある場合は対応付ける。優先度ごとのクラスは完全な文字列で定義し、ラベルを併記する。WCAG 2.2 AAを目安に、通常文字は背景とのコントラスト比4.5:1以上、識別に必要な操作部品の境界・フォーカス表示は隣接色に対して3:1以上となることを確認する。 [Tailwind CSSのテーマ変数](https://tailwindcss.com/docs/theme) · [Tailwind CSSのVite連携](https://tailwindcss.com/docs/installation/using-vite) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

```css
@import "tailwindcss";

@theme {
  --color-notice-surface: #ffffff;
  --color-notice-text: #0f172a;
  --color-notice-border: #64748b;
  --color-notice-primary: #1e40af;
  --color-notice-on-action: #ffffff;
  --color-notice-danger: #991b1b;
  --color-notice-urgent-bg: #fee2e2;
  --color-notice-urgent-text: #991b1b;
  --color-notice-normal-bg: #dbeafe;
  --color-notice-normal-text: #1e3a8a;
  --color-notice-focus: #1d4ed8;
}
```

| 用途 | ユーティリティ例 |
| --- | --- |
| 画面背景、本文、入力枠 | `bg-notice-surface text-notice-text border-notice-border` |
| 検索・登録 | `bg-notice-primary text-notice-on-action` |
| 緊急バッジ | `bg-notice-urgent-bg text-notice-urgent-text` |
| 通常バッジ | `bg-notice-normal-bg text-notice-normal-text` |
| 削除確定／入力エラー | 削除は `bg-notice-danger text-notice-on-action`、エラー文は白背景に `text-notice-danger` |
| キーボードフォーカス | `focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-notice-focus` |

## 8. 技術選定とファイル配置案

| 技術 | 用途 |
| --- | --- |
| TypeScript、Vue 3（Composition API）、Vite | 画面実装、ビルド |
| Tailwind CSS v4、`@tailwindcss/vite` | テーマ、レスポンシブ表示 |
| OpenAPI 3.1.1、Orval、REST API、Axios | API契約、型・通信関数生成、HTTP接続 |
| TanStack Vue Query v5（`@tanstack/vue-query`） | サーバー状態、取得・更新、キャッシュ失効 |
| VeeValidate v4、Zod 3、`@vee-validate/zod` | フォーム状態と入力検証 |
| Vue Router、Luxon | ルーティングと認証ガード、タイムゾーンの明示的な変換 |
| Vitest、Vue Test Utils、Playwright | 単体・コンポーネント・E2Eテスト |

| 将来の配置 | 責務 |
| --- | --- |
| `src/features/announcements/AnnouncementManagementPage.vue`、`components/` | 画面とフォーム・表・ダイアログ |
| `src/features/announcements/useAnnouncementList.ts`、`useAnnouncementMutations.ts` | Query／Mutationの設定、操作後の再取得 |
| `src/features/announcements/announcementSchemas.ts`、`announcementDateTime.ts` | Zodスキーマ、日時変換、入力の正規化 |
| `openapi/announcements.yaml`、`orval.config.ts`、`src/api/generated/` | API契約、生成設定、生成物。契約変更時は再生成し型検査する |
| `src/api/httpClient.ts` | 共通Axiosインスタンス、CSRF、エラー変換 |
| `src/styles/main.css` | Tailwind CSSの読み込みとテーマ |

## 9. テスト観点

| ID | 対象 | 手段 | 受け入れ条件 |
| --- | --- | --- | --- |
| T-01 | F-01、F-03 | Playwright | 取得済みユーザーIDを表示し、優先度指定なしで1ページ目を取得する。未認証／閲覧権限なしでは一覧を表示しない |
| T-02 | F-02 | Vitest／API結合 | `ALL`、空欄を省略する。緊急・通常と期間・キーワードがANDで効く。`%`・`_` は文字として検索できる |
| T-03 | F-02、F-05 | Vitest／API結合 | うるう年、存在しない日、`24:00`、開始と終了の同値・逆転、片側だけの検索、JSTとUTCで日付が変わる入力を確認する。境界で接する期間は除外され、重なる期間は対象になる |
| T-04 | F-03 | Vue Test Utils／Playwright | 取得中・0件・成功・失敗を区別できる。条件Aの応答を遅らせてBを検索してもBの一覧が維持される。未適用のフォーム編集はページ移動に反映されない |
| T-05 | F-04 | Playwright／API結合 | キャンセルは通信なし。確認したIDだけを削除し、末尾ページ最後の1件を削除すると有効なページに戻る。再送は同じIDで204となる |
| T-06 | F-05 | Vue Test Utils／Playwright／API結合 | 空欄・上限超過・日時不正時にPOSTしない。201後は適用済み条件で一覧を再取得する。応答喪失後に同じキーで再送しても作成は1件で、異なる入力でのキー再利用は409となる |
| T-07 | F-03〜F-05 | Playwright | 登録・削除成功後にGETが失敗しても完了通知が残り、一覧の再試行はGETだけを実行する。削除の404、認証失効の401、操作権限なしの403を確認する |
| T-08 | F-02〜F-05 | Playwright／手動 | キーボードで検索・モーダル・横スクロールを操作できる。削除後にフォーカスが移り、件数と完了通知が読み上げられる。バッジをラベルで識別できる |

Vitestでは日時変換・正規化を純粋関数として検証し、組み合わせの境界をテーブル駆動で確認する。Playwrightでは遅延や通信失敗をルートモックで再現し、操作とリクエスト回数を照合する。テーブル結合・認可・更新の冪等性はサーバーを含む結合環境で検証する。

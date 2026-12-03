# お知らせ情報管理 詳細設計書

**プロジェクト名**: ウェブアプリ制作プロジェクト  
**ページ名称**: お知らせ情報管理  
**作成日**: 2026-12-03  
**ステータス**: WIP（見本版）

---

## 1. 概要

このドキュメントは、ウェブアプリのフロントエンドにおける「お知らせ情報管理」ページの詳細設計書です。
ログイン済みユーザーが、お知らせの検索・一覧表示・削除・新規登録を行うための画面を定義します。

---

## 2. ページ情報

| 項目 | 内容 |
|------|------|
| ページパス | `/announcements` |
| ページ名 | お知らせ情報管理 |
| 権限要件 | ログイン状態 (認証済み) |
| レスポンシブ対応 | モバイル、タブレット、デスクトップ対応 |

---

## 3. 画面構成

### 3.1 全体レイアウト

```
┌─────────────────────────────────────────────────┐
│  ヘッダー (ログインユーザーID表示)              │
├─────────────────────────────────────────────────┤
│                                                 │
│  タイトル: お知らせ情報管理                     │
│  新規登録ボタン [+ 新規登録]                    │
│                                                 │
│  ┌─────────────────────────────────────────┐   │
│  │ 【検索セクション】                      │   │
│  │  フィルター: □全て □緊急 □通常         │   │
│  │  有効期間: [YYYY/MM/DD hh:mm] ~ [...]  │   │
│  │  キーワード: [入力欄]                   │   │
│  │  [検索] [リセット]                       │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─────────────────────────────────────────┐   │
│  │ 【検索結果一覧】                        │   │
│  │  件数: 1-10 / 100件                     │   │
│  │  ┌─────────────────────────────────┐   │   │
│  │  │ ID │種別 │タイトル │作成者 │削除 │   │   │
│  │  ├─────────────────────────────────┤   │   │
│  │  │001│緊急 │シス...  │admin│ [×] │   │   │
│  │  │002│通常 │メン...  │user1│ [×] │   │   │
│  │  └─────────────────────────────────┘   │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
└─────────────────────────────────────────────────┘
```

---

## 4. 機能詳細

### 4.1 検索機能

#### 4.1.1 フィルター選択
- **種別フィルター**: チェックボックス形式
  - [ ] 全て (デフォルト: 選択)
  - [ ] 緊急
  - [ ] 通常
  - 複数選択可能
  - 「全て」を選択すると他のオプションは無視

#### 4.1.2 有効期間検索
- **形式**: `YYYY/MM/DD hh:mm`
- **開始日時**: 開始範囲を指定
- **終了日時**: 終了範囲を指定
- **バリデーション**:
  - 形式が正しいことを確認
  - 開始日時 ≤ 終了日時であることを確認
  - 未入力の場合は条件に含めない

#### 4.1.3 キーワード検索
- **対象フィールド**: タイトル、メッセージ内容
- **入力**: テキスト入力欄
- **マッチング**: 部分一致（大文字小文字区別なし）
- **複数キーワード**: スペース区切りで AND検索

#### 4.1.4 検索ボタン
- **検索**: 条件に基づいて API を呼び出し、結果を表示
- **リセット**: 全ての検索条件をクリアし、デフォルト状態に戻す
- **状態表示**: 検索中は「検索中...」と表示、読み込みスピナー表示

### 4.2 検索結果表示

#### 4.2.1 一覧表示
- **テーブル形式**で検索結果を表示
- **カラム構成**:
  | カラム | 幅 | 説明 |
  |--------|-----|------|
  | ID | 100px | お知らせID (clickable) |
  | 種別 | 80px | 緊急/通常 (カラーバッジ) |
  | タイトル | flex | お知らせタイトル |
  | 作成者 | 120px | 作成ユーザーID |
  | 作成日時 | 150px | YYYY/MM/DD hh:mm |
  | 操作 | 100px | 削除ボタン |

#### 4.2.2 ページネーション
- **表示件数**: 10件/ページ（設定可能）
- **ページネーション形式**: 「1 2 3 ... 10」形式
- **件数表示**: 「1-10 / 100件」

#### 4.2.3 ステータス表示
- **データなし**: 「検索条件に該当するお知らせはありません」と表示
- **読み込み中**: スピナーアニメーション表示

### 4.3 削除機能

#### 4.3.1 削除ボタン
- **配置**: 各行の最右列
- **操作**:
  1. 削除ボタン [×] をクリック
  2. 確認ダイアログを表示: 「本当に削除しますか？」
  3. 「削除する」をクリックで削除実行
  4. 削除成功時: トースト通知「削除しました」と表示
  5. 削除失敗時: エラーメッセージを表示
  6. 一覧を自動更新

#### 4.3.2 削除の権限
- 作成者本人とシステム管理者のみ削除可能
- 権限がない場合、削除ボタンは非表示またはディセーブル状態

### 4.4 新規登録機能

#### 4.4.1 ボタン配置
- ページ上部、タイトル横に配置
- テキスト: 「+ 新規登録」
- クリック時: 新規登録モーダルまたはページに遷移

#### 4.4.2 登録フォーム
- **フィールド**:
  | フィールド | 型 | 必須 | 検証 |
  |-----------|-----|-----|------|
  | タイトル | text | ○ | 1-200文字 |
  | メッセージ内容 | textarea | ○ | 1-2000文字 |
  | 種別 | select | ○ | 緊急 / 通常 |
  | 開始日時 | datetime | ○ | YYYY/MM/DD hh:mm |
  | 終了日時 | datetime | ○ | 開始日時以上 |

#### 4.4.3 登録後の処理
- 登録成功: トースト通知「登録しました」と表示後、一覧ページにリダイレクト
- 登録失敗: エラーメッセージ表示

---

## 5. UI/UXデザイン

### 5.1 カラーテーマ

**Tailwind CSS v4 テーマシステムを使用**

```
primary: brand-600 (メインカラー)
secondary: slate-500 (セカンダリ)
success: green-600 (成功・削除確認)
error: red-600 (エラー・緊急)
warning: amber-600 (警告・通常)
background: slate-50 (背景)
text-primary: slate-900 (メインテキスト)
text-secondary: slate-600 (サブテキスト)
border: slate-200 (ボーダー)
```

### 5.2 コンポーネント設計

#### 5.2.1 種別バッジ
```
緊急: bg-red-100 text-red-800 (赤系)
通常: bg-amber-100 text-amber-800 (黄系)
```

#### 5.2.2 ボタンスタイル
- **プライマリボタン** (検索、登録): `bg-primary-600 text-white hover:bg-primary-700`
- **セカンダリボタン** (リセット): `bg-slate-200 text-slate-900 hover:bg-slate-300`
- **デンジャーボタン** (削除): `bg-red-600 text-white hover:bg-red-700`
- **ディセーブル状態**: `opacity-50 cursor-not-allowed`

#### 5.2.3 入力フォーム
- **スタイル**: `border border-slate-300 rounded-md px-3 py-2 focus:ring-2 focus:ring-primary-600`
- **ラベル**: 上部に配置、必須は赤い「*」を付ける
- **エラーメッセージ**: 赤色で表示（`text-red-600`）

#### 5.2.4 ダイアログ
- **背景**: モーダルオーバーレイ (背景暗くする)
- **内容**: センター配置、ホワイトボックス
- **ボタン**: 「削除する」「キャンセル」

### 5.3 トースト通知

```
成功: 緑背景、白テキスト、3秒表示
エラー: 赤背景、白テキスト、5秒表示
情報: 青背景、白テキスト、3秒表示
```

---

## 6. データモデル

### 6.1 お知らせエンティティ

```typescript
interface Announcement {
  id: string;                 // お知らせID
  title: string;              // タイトル
  message: string;            // メッセージ内容
  type: 'urgent' | 'normal';  // 種別
  startDateTime: string;      // 開始日時 (ISO 8601形式)
  endDateTime: string;        // 終了日時 (ISO 8601形式)
  createdBy: string;          // 作成者ユーザーID
  createdAt: string;          // 作成日時
  updatedAt: string;          // 更新日時
}
```

### 6.2 検索リクエスト

```typescript
interface AnnouncementSearchRequest {
  types?: Array<'urgent' | 'normal'>;  // 種別フィルター
  startDateTimeFrom?: string;           // 開始日時（範囲: from）
  startDateTimeTo?: string;             // 開始日時（範囲: to）
  keyword?: string;                     // キーワード
  page?: number;                        // ページ番号（1〜）
  pageSize?: number;                    // 1ページあたりの件数
}
```

### 6.3 検索レスポンス

```typescript
interface AnnouncementSearchResponse {
  items: Announcement[];  // お知らせリスト
  total: number;          // 総件数
  page: number;           // 現在のページ
  pageSize: number;       // 1ページあたりの件数
}
```

---

## 7. API仕様

### 7.1 API エンドポイント

#### 検索
- **メソッド**: `GET`
- **エンドポイント**: `/api/announcements/search`
- **パラメータ**: AnnouncementSearchRequest
- **レスポンス**: AnnouncementSearchResponse

#### 削除
- **メソッド**: `DELETE`
- **エンドポイント**: `/api/announcements/{id}`
- **認可**: 作成者本人またはシステム管理者のみ
- **レスポンス**: `{ success: boolean, message: string }`

#### 新規登録
- **メソッド**: `POST`
- **エンドポイント**: `/api/announcements`
- **リクエストボディ**: AnnouncementCreateRequest
- **レスポンス**: Announcement

---

## 8. ステート管理

**TanStack Query を使用**

### 8.1 クエリ

```typescript
// 検索結果の取得
useQuery({
  queryKey: ['announcements', searchParams],
  queryFn: () => fetchAnnouncements(searchParams),
  staleTime: 60000,  // 1分間キャッシュ
  retry: 2,
})

// 削除操作
useMutation({
  mutationFn: (id: string) => deleteAnnouncement(id),
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['announcements'] })
  },
})

// 新規登録
useMutation({
  mutationFn: (data: AnnouncementCreateRequest) => createAnnouncement(data),
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['announcements'] })
  },
})
```

---

## 9. フォーム検証

**VeeValidate + Zod を使用**

### 9.1 検索フォーム検証

```typescript
const searchSchema = z.object({
  types: z.array(z.enum(['urgent', 'normal'])).optional(),
  startDateTimeFrom: z.string().datetime().optional().or(z.literal('')),
  startDateTimeTo: z.string().datetime().optional().or(z.literal('')),
  keyword: z.string().max(100).optional(),
}).refine(
  (data) => {
    if (data.startDateTimeFrom && data.startDateTimeTo) {
      return new Date(data.startDateTimeFrom) <= new Date(data.startDateTimeTo)
    }
    return true
  },
  { message: '開始日時は終了日時以前である必要があります' }
)
```

### 9.2 登録フォーム検証

```typescript
const createSchema = z.object({
  title: z.string().min(1).max(200),
  message: z.string().min(1).max(2000),
  type: z.enum(['urgent', 'normal']),
  startDateTime: z.string().datetime(),
  endDateTime: z.string().datetime(),
}).refine(
  (data) => new Date(data.startDateTime) <= new Date(data.endDateTime),
  { message: '開始日時は終了日時以前である必要があります' }
)
```

---

## 10. テスト戦略

**Vitest + Playwright を使用**

### 10.1 ユニットテスト (Vitest)

- バリデーション関数のテスト
- ユーティリティ関数のテスト
- コンポーザブル関数のテスト
- ストア（状態管理）のテスト

### 10.2 統合テスト (Vitest + Playwright)

- 検索フォーム入力と結果表示
- 削除確認ダイアログと削除実行
- 新規登録フォーム送信
- ページネーション操作
- エラーハンドリング

### 10.3 E2E テスト (Playwright)

- ユーザーの完全なワークフロー
  1. ログイン
  2. お知らせ管理ページへ遷移
  3. 検索実行
  4. 一覧から削除
  5. 新規登録

---

## 11. アクセシビリティ

- **WCAG 2.1 Level AA対応**
- 全ボタンに `aria-label` を付与
- テーブルに適切な見出し構造
- フォーム入力に `aria-describedby` でエラー説明
- キーボード操作: Tab キーで全要素に到達可能
- スクリーンリーダー対応: 動的な内容変更に `aria-live` 使用

---

## 12. パフォーマンス最適化

- 仮想スクロール: 大量データ表示時に活用
- 画像最適化: WebP 形式対応
- コード分割: ページコンポーネントの遅延ロード
- キャッシング: TanStack Query の設定最適化
- API リクエスト: デバウンス処理（キーワード検索時）

---

## 13. エラーハンドリング

### 13.1 通常エラー

```
- 404: 「お知らせが見つかりません」
- 403: 「削除権限がありません」
- 500: 「サーバーエラーが発生しました」
```

### 13.2 ネットワークエラー

```
- タイムアウト: 「通信がタイムアウトしました。再度お試しください」
- 接続エラー: 「インターネット接続を確認してください」
```

### 13.3 フォームエラー

```
- 検証エラー: 各フィールドの下に赤色でエラーメッセージ表示
- 送信エラー: トースト通知でエラー内容を表示
```

---

## 14. セキュリティ考慮事項

- **認証**: ページアクセス前に認証を確認
- **認可**: API リクエスト時にサーバー側で権限チェック
- **XSS対策**: ユーザー入力のサニタイズ（Vueが自動処理）
- **CSRF対策**: API リクエストに CSRF トークンを含める
- **タイムアウト**: セッションタイムアウト後は再認証が必要

---

## 15. 参照テーブル

### 15.1 お知らせ設定
- 種別の定義（緊急/通常）
- デフォルト表示件数
- 表示可能な期間上限

### 15.2 お知らせ管理
- お知らせの CRUD 操作
- 履歴管理
- 権限管理

---

## 16. 実装ガイドライン

### 16.1 ファイル構成

```
src/
├── pages/
│   └── announcements/
│       ├── AnnouncementsPage.vue
│       ├── composables/
│       │   ├── useAnnouncementSearch.ts
│       │   └── useAnnouncementMutation.ts
│       └── components/
│           ├── SearchForm.vue
│           ├── ResultList.vue
│           ├── DeleteDialog.vue
│           └── CreateModal.vue
├── api/
│   └── announcements.ts
├── types/
│   └── announcement.ts
├── validations/
│   └── announcementSchema.ts
└── __tests__/
    └── announcements/
        ├── SearchForm.test.ts
        └── AnnouncementsPage.e2e.ts
```

### 16.2 コンポーネント分割

- **AnnouncementsPage**: ページ全体のコンテナ
- **SearchForm**: 検索フォーム（検索条件入力）
- **ResultList**: 検索結果テーブル（ページネーション含む）
- **DeleteDialog**: 削除確認ダイアログ
- **CreateModal**: 新規登録モーダル

---

## 17. 納品物チェックリスト

- [ ] 実装したコンポーネント一式
- [ ] API 連携実装
- [ ] ユニットテスト
- [ ] E2E テスト
- [ ] デザイン確認（カラーリング、レイアウト）
- [ ] アクセシビリティチェック
- [ ] パフォーマンス計測
- [ ] ドキュメント

---

## 18. 参考資料

- Tailwind CSS v4 ドキュメント
- Vue.js 3 公式ドキュメント
- TanStack Query ドキュメント
- VeeValidate + Zod ガイド
- Vitest ドキュメント
- Playwright ドキュメント

---

**ドキュメント終了**

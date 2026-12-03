# フロントエンド詳細設計書の作成ガイド

このドキュメントは、フロントエンドプロジェクトにおいて、**詳細設計書（WIP見本）** をどのように作成するかのガイドラインです。

---

## 1. 詳細設計書の目的

詳細設計書は、以下の役割を担います：

1. **開発者の実装ガイド**: 実装に必要な全ての仕様を明確に定義
2. **デザイナーとの共通言語**: UI/UX要件を視覚的かつテキストで説明
3. **テスター向けチェックリスト**: 検証すべき機能と条件を定義
4. **ドキュメント**: 後続の保守・拡張時の参考資料

---

## 2. 作成のステップ

### Step 1: 要件のヒアリング

詳細設計書を作成する前に、以下の情報を整理します：

| 項目 | 説明 | 例 |
|------|------|-----|
| ページ名 | 画面の名称 | お知らせ情報管理 |
| 目的 | ページが果たす役割 | ユーザーがお知らせを管理できるようにする |
| 対象ユーザー | 利用者の想定 | 管理者、一般ユーザー |
| 主要機能 | 実装する主な機能 | 検索、表示、削除、登録 |
| 参照データ | 表示に必要なマスターデータ | お知らせテーブル、設定テーブル |
| 技術スタック | 使用する技術 | Vue.js、TypeScript、TailwindCSS等 |

**実例**: overview.md から抽出
```
- ページ名: お知らせ情報管理
- 機能: 検索、一覧表示、削除、新規登録
- 技術: Vue.js、TypeScript、TailwindCSS、TanStack Query等
```

---

### Step 2: 画面レイアウトの設計

#### 2.1 ラフスケッチ作成

テキストアート、図形ツール、またはデザインツール（Figma等）で画面全体のレイアウトを作成します。

**テキストアートの例**:
```
┌────────────────────────────────────────┐
│ ヘッダー                                │
├────────────────────────────────────────┤
│ タイトル + 新規登録ボタン              │
├────────────────────────────────────────┤
│ 検索セクション                          │
│ ┌──────────────────────────────────┐  │
│ │フィルター、日付範囲、キーワード   │  │
│ │[検索] [リセット]                  │  │
│ └──────────────────────────────────┘  │
├────────────────────────────────────────┤
│ 結果一覧                                │
│ ┌──────────────────────────────────┐  │
│ │ テーブル形式での結果表示          │  │
│ │ ページネーション                  │  │
│ └──────────────────────────────────┘  │
└────────────────────────────────────────┘
```

#### 2.2 セクション分割

各セクションの役割を明確化します：
- **ヘッダー**: ユーザー情報表示
- **タイトル行**: ページタイトル、アクション
- **検索セクション**: 条件入力
- **結果セクション**: データ表示

---

### Step 3: 機能仕様の詳細化

各機能について、以下の観点から詳細を記載します：

#### 3.1 機能フロー

**検索機能の例**:
```
ユーザーが条件を入力
     ↓
[検索]ボタンをクリック
     ↓
API リクエスト送信（読み込み状態を表示）
     ↓
API レスポンス受信
     ↓
結果テーブルに表示
     ↓
データ件数の表示
```

#### 3.2 入力フィールドの定義

各フィールドについて、以下の情報を記載します：

```
【フィルター選択】
- 型: チェックボックス
- 選択肢: 全て、緊急、通常
- デフォルト: 全て（選択済み）
- 複数選択: 可能
- 動作: 「全て」選択時は他をオフ
```

#### 3.3 バリデーション

入力値の妥当性をチェックするルールを明確にします：

```
【有効期間の開始日時】
- 形式チェック: YYYY/MM/DD hh:mm 形式であること
- 論理チェック: 終了日時以前であること
- 必須チェック: 空文字列でないこと
- エラーメッセージ: 「開始日時の形式が正しくありません」
```

#### 3.4 エラーハンドリング

エラーが発生した際の処理を定義します：

```
【API エラー時】
- 404: 「検索対象が見つかりません」
- 500: 「サーバーエラーが発生しました。管理者に連絡してください」
- タイムアウト: 「通信がタイムアウトしました」

【表示】
- トースト通知（画面右下、5秒表示）
- 色: 赤（エラー）
```

---

### Step 4: データモデルの定義

API との連携に必要なデータ構造を TypeScript インターフェースで定義します。

#### 4.1 エンティティ定義

```typescript
// 表示するデータの構造
interface Announcement {
  id: string;                       // 一意の識別子
  title: string;                    // ユーザーに表示されるテキスト
  message: string;
  type: 'urgent' | 'normal';        // 列挙値で状態を表現
  startDateTime: string;            // 日時は ISO 8601形式で統一
  endDateTime: string;
  createdBy: string;
  createdAt: string;
  updatedAt: string;
}
```

#### 4.2 リクエスト/レスポンス定義

```typescript
// API リクエスト
interface AnnouncementSearchRequest {
  types?: Array<'urgent' | 'normal'>;
  startDateTimeFrom?: string;
  startDateTimeTo?: string;
  keyword?: string;
  page?: number;
  pageSize?: number;
}

// API レスポンス
interface AnnouncementSearchResponse {
  items: Announcement[];  // 配列はitemでなくdata, records等命名も検討
  total: number;
  page: number;
  pageSize: number;
}
```

---

### Step 5: UI/UXデザイン仕様

#### 5.1 カラースキーム

Tailwind CSS v4 のテーマシステムを活用します：

```
【色の役割】
- Primary (brand-600): CTA ボタン、強調
- Success (green-600): 成功メッセージ、確認ボタン
- Error (red-600): エラーメッセージ、危険なアクション
- Warning (amber-600): 注意、通常の重要度表示
- Background (slate-50): ページ背景
- Border (slate-200): 要素間の区切り線
```

#### 5.2 コンポーネントスタイル

各要素のスタイルを統一します：

```
【ボタン】
- Primary: bg-brand-600 hover:bg-brand-700 text-white px-4 py-2 rounded-md
- Secondary: bg-slate-200 hover:bg-slate-300 text-slate-900
- Danger: bg-red-600 hover:bg-red-700 text-white

【入力欄】
- Border: border-slate-300 rounded-md
- Focus: ring-2 ring-brand-600
- Error: border-red-600

【バッジ】
- 緊急: bg-red-100 text-red-800
- 通常: bg-amber-100 text-amber-800
```

#### 5.3 トースト通知

フィードバックメッセージの表示方法を統一します：

```
【トースト通知の配置】
- 位置: 画面右下
- アニメーション: フェードイン/アウト
- 表示時間:
  - 成功: 3秒
  - エラー: 5秒

【例】
成功: 緑背景 + 「削除しました」テキスト
エラー: 赤背景 + 「削除に失敗しました」テキスト
```

---

### Step 6: API仕様の定義

#### 6.1 エンドポイント定義

各操作に対応する API エンドポイントを明確にします：

```
【REST API の原則】
- GET: データ取得（search は GET パラメータで条件指定）
- POST: データ新規登録
- PUT: データ更新
- DELETE: データ削除

【エンドポイント】
1. 検索: GET /api/announcements/search?type=urgent&keyword=...
2. 削除: DELETE /api/announcements/{id}
3. 登録: POST /api/announcements
   - Request Body: { title, message, type, startDateTime, endDateTime }
```

#### 6.2 ステータスコード

HTTP ステータスコードと対応する処理を定義します：

```
200 OK: リクエスト成功
201 Created: 新規作成成功
400 Bad Request: リクエスト形式が不正
403 Forbidden: 権限なし
404 Not Found: リソースなし
500 Internal Server Error: サーバーエラー
```

---

### Step 7: ステート管理戦略

#### 7.1 TanStack Query の活用

データ取得とキャッシング戦略を定義します：

```typescript
// 検索結果の取得とキャッシング
useQuery({
  queryKey: ['announcements', searchParams],  // キャッシュキー
  queryFn: () => fetchAnnouncements(searchParams),
  staleTime: 60000,  // 1分間はキャッシュを有効
  retry: 2,          // 失敗時に2回再試行
  enabled: !!userId, // ユーザーIDがあれば実行
})
```

#### 7.2 フォーム状態

VeeValidate でフォーム状態を管理します：

```typescript
const { values, errors, handleSubmit } = useForm({
  validationSchema: searchSchema,
  initialValues: { types: ['all'], keyword: '' }
})

// フォームの入力値に応じて UI を制御
const isSearchEnabled = computed(() => !Object.keys(errors.value).length)
```

---

### Step 8: テスト戦略

#### 8.1 ユニットテスト (Vitest)

```typescript
// バリデーション関数のテスト
describe('announcementSchema', () => {
  it('有効な開始日時と終了日時で検証成功', () => {
    const data = {
      startDateTime: '2024-01-01T10:00:00',
      endDateTime: '2024-01-02T10:00:00'
    }
    expect(() => announcementSchema.parse(data)).not.toThrow()
  })

  it('開始日時が終了日時より後の場合は検証失敗', () => {
    const data = {
      startDateTime: '2024-01-02T10:00:00',
      endDateTime: '2024-01-01T10:00:00'
    }
    expect(() => announcementSchema.parse(data)).toThrow()
  })
})
```

#### 8.2 E2E テスト (Playwright)

```typescript
describe('お知らせ情報管理ページ', () => {
  it('検索してお知らせを削除できる', async ({ page }) => {
    // ページを開く
    await page.goto('/announcements')

    // 検索条件を入力
    await page.fill('[data-testid=keyword-input]', 'システム')
    await page.click('[data-testid=search-button]')

    // 結果が表示されるまで待機
    await page.waitForSelector('[data-testid=result-table]')

    // 削除ボタンをクリック
    await page.click('[data-testid=delete-button-0]')

    // 確認ダイアログで「削除する」をクリック
    await page.click('[data-testid=confirm-delete]')

    // 成功トースト通知を確認
    await expect(page.getByText('削除しました')).toBeVisible()
  })
})
```

---

### Step 9: アクセシビリティ対応

#### 9.1 ARIA 属性

セマンティックな HTML と ARIA 属性で、スクリーンリーダー対応を実現します：

```html
<!-- フォームラベルの関連付け -->
<label for="keyword-input">キーワード:</label>
<input id="keyword-input" type="text" aria-describedby="keyword-help" />
<span id="keyword-help" class="text-sm text-slate-600">任意のキーワードを入力</span>

<!-- エラーメッセージの関連付け -->
<input aria-invalid="true" aria-describedby="error-message" />
<span id="error-message" role="alert" class="text-red-600">形式が不正です</span>

<!-- テーブルの見出し -->
<table role="table">
  <thead>
    <tr>
      <th scope="col">ID</th>
      <th scope="col">タイトル</th>
    </tr>
  </thead>
</table>

<!-- 動的な内容変更の通知 -->
<div aria-live="polite" aria-atomic="true">
  検索中...
</div>
```

#### 9.2 キーボード操作

全ての操作がキーボードで可能であることを確認します：

```
- Tab キー: フォーカスの移動
- Enter キー: ボタン実行、フォーム送信
- Escape キー: ダイアログを閉じる
- Space キー: チェックボックスを切り替え
```

---

### Step 10: パフォーマンス考慮

#### 10.1 画像最適化

```
- 形式: WebP（Fallback: PNG/JPG）
- サイズ: 応答性レスポンシブイメージ
- 遅延読み込み: loading="lazy" 属性
```

#### 10.2 コード分割

```typescript
// 動的インポート: 必要な時に読み込み
const CreateModal = defineAsyncComponent(() =>
  import('./CreateModal.vue')
)
```

#### 10.3 キャッシング戦略

```
- API キャッシュ: TanStack Query で 1分間キャッシュ
- ローカルストレージ: フォーム入力値の保存（オプション）
- Service Worker: オフライン対応（オプション）
```

---

## 3. 詳細設計書の構成チェックリスト

詳細設計書に含めるべき章立てを以下に示します。実装規模に応じて調整してください。

### 必須セクション
- [ ] 概要（ページの目的と基本情報）
- [ ] 画面構成（レイアウト図）
- [ ] 機能詳細（各機能の仕様）
- [ ] データモデル（エンティティとリクエスト/レスポンス）
- [ ] API仕様（エンドポイント）
- [ ] UI/UXデザイン（カラー、コンポーネント）

### 推奨セクション
- [ ] ステート管理（状態定義とライブラリ）
- [ ] フォーム検証（バリデーション規則）
- [ ] テスト戦略（テスト項目とアプローチ）
- [ ] アクセシビリティ（WCAG対応）
- [ ] エラーハンドリング（エラーケース）
- [ ] セキュリティ（認可、XSS対策等）

### オプショナルセクション
- [ ] パフォーマンス最適化
- [ ] ファイル構成（ディレクトリ構造）
- [ ] 参照テーブル（マスターデータ）
- [ ] 納品物チェックリスト
- [ ] 参考資料

---

## 4. ツール・リソース

### 4.1 設計支援ツール

| ツール | 用途 |
|--------|------|
| Figma | UI/UX デザイン |
| draw.io | ラフスケッチ、フロー図 |
| OpenAPI / Swagger | API 仕様 |
| Excalidraw | 画面設計（テキストベース） |

### 4.2 ドキュメントテンプレート

以下のテンプレートを使用して詳細設計書を作成すると効率的です。

**markdown テンプレート**:
```markdown
# [ページ名] 詳細設計書

## 1. 概要
## 2. ページ情報
## 3. 画面構成
## 4. 機能詳細
## 5. UI/UXデザイン
## 6. データモデル
## 7. API仕様
## 8. ステート管理
## 9. テスト戦略
## 10. その他
```

---

## 5. 詳細設計書の活用シーン

### 5.1 開発フェーズ

```
詳細設計書 ──→ フロント実装 ──→ API 連携 ──→ テスト
       ↑                                        ↓
       └────── 仕様確認・変更 ←──────────────┘
```

### 5.2 設計レビュー

詳細設計書を元にレビューミーティングを開催します：

- **参加者**: 開発者、デザイナー、テスター、プロダクトマネージャー
- **焦点**:
  - 機能漏れはないか
  - 実装可能な期間か
  - UX は適切か
  - テスト観点は網羅されているか

### 5.3 保守・拡張

プロダクト運用中の要件変更や機能追加の際に、詳細設計書を更新することで、ドキュメントを最新状態に保ちます。

---

## 6. ベストプラクティス

### 6.1 設計書の質を高めるために

1. **具体的に書く**: 曖昧な表現は避け、具体的なフローやメッセージを記載
2. **図を活用する**: テキストだけでなく、フロー図や画面図を含める
3. **実装者の視点**: 開発者が実装しやすいように、必要な詳細レベルで記載
4. **テスター視点**: テストケースを設計できるレベルで仕様を定義

### 6.2 レビュー＆更新

```
初稿作成 → 設計レビュー → 指摘への修正 → 最終版承認
                               ↓
                           実装中に仕様変更
                               ↓
                           ドキュメント更新
```

### 6.3 チーム共有

- **バージョン管理**: Git で詳細設計書を管理
- **共有方法**: Wiki、Confluence、或いは README リンク
- **アクセス制御**: チームメンバー全員が読める状態に

---

## 7. よくある質問（FAQ）

### Q1: 詳細設計書はいつ作成すればよい？
**A**: 実装開始前に完成させることが理想です。概要設計完了後、実装フェーズ開始前の期間に作成されることが多いです。

### Q2: 詳細設計書の粒度はどの程度？
**A**: 開発者が実装を開始できる、テスターが完全にテストケース設計できるレベルが目安です。ただし、プロジェクトの規模や特性に応じて調整します。

### Q3: 設計書の更新頻度は？
**A**: 実装中に仕様変更が生じた場合は即座に更新します。保守段階では、新機能追加や仕様変更の都度更新します。

### Q4: API ドキュメントとの関係は？
**A**: 詳細設計書の「API仕様」セクションは、OpenAPI/Swagger ドキュメントと連携します。詳細設計書は UI 中心、API ドキュメントはバックエンド中心という使い分けができます。

### Q5: アジャイル開発での活用は？
**A**: スプリント単位で、実装する機能の詳細設計書を作成します。スプリント計画時に軽量な設計書を、スプリント実行中に詳細化する、というアプローチが有効です。

---

## 8. 参考例

このリポジトリに含まれる `announcement-management-detailed-design.md` は、このガイドラインに従って作成された実例です。
参考にしてください。

---

**このガイドの終了**

**作成日**: 2026-12-03  
**バージョン**: 1.0

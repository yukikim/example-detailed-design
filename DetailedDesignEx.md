# トピック情報管理 - 詳細設計書

## 1. ページ概要

| 項目 | 説明 |
|------|------|
| ページ名称 | トピック情報管理 |
| 目的 | トピックの検索、一覧表示、削除、および新規登録を行うためのページ |
| ステータス | WIP（見本） |
| 対象ユーザー | ログイン済みユーザー |

---

## 2. 入力・出力仕様

### 2.1 ページ入力

#### 初期化パラメータ
- **ユーザーID**: ログイン認証後に取得済み、セッション/ストアより取得

#### ユーザー入力

| 項目 | 型 | 必須 | 説明 | バリデーション |
|------|-----|------|------|----------------|
| 優先度フィルター | enum | × | 全て/緊急/通常 | - |
| 有効期間（開始） | datetime | × | YYYY/MM/DD hh:mm形式 | ISO 8601形式、開始 < 終了 |
| 有効期間（終了） | datetime | × | YYYY/MM/DD hh:mm形式 | ISO 8601形式、開始 < 終了 |
| キーワード検索 | string | × | メッセージ内容検索 | 最大200文字、特殊文字エスケープ |

### 2.2 ページ出力

#### 検索結果一覧
- **トピックリスト**: 検索条件に合致したトピックの一覧表示
- **表示項目**:
  - トピックID
  - トピック名称
  - 優先度（バッジで色分け）
  - メッセージ内容（前100文字）
  - 有効期間（開始～終了）
  - 登録日時
  - 操作ボタン（削除、編集、詳細表示）

#### 状態表示
- 検索中インジケーター
- 結果件数
- エラーメッセージ
- 空結果メッセージ

---

## 3. クエリ設計

### 3.1 検索クエリビルダー

```typescript
// トピック検索リクエストの構造
interface TopicSearchQuery {
  userId: string;           // ログインユーザーID
  priority?: 'ALL' | 'URGENT' | 'NORMAL';
  validFromStart?: string;  // ISO 8601形式
  validFromEnd?: string;    // ISO 8601形式
  keyword?: string;         // メッセージ内容検索キーワード
  page?: number;            // ページネーション
  pageSize?: number;        // 1ページあたりの件数
  sortBy?: 'createdAt' | 'priority' | 'validFrom';
  sortOrder?: 'ASC' | 'DESC';
}
```

### 3.2 参照テーブル

| テーブル名 | 説明 | 主要カラム |
|-----------|------|----------|
| トピック設定 | トピックの設定値（優先度定義など） | id, label, value, color |
| トピック管理 | トピック情報のマスターテーブル | id, name, message, priority, validFrom, validTo, createdAt, createdBy |

### 3.3 クエリパフォーマンス考慮

- **インデックス**: `(userId, priority, validFrom, validTo)` 複合インデックス
- **キーワード検索**: FULLTEXT検索またはElasticsearchの活用を検討
- **ページネーション**: オフセット + リミット方式またはカーソルベース

---

## 4. API設計

### 4.1 エンドポイント定義

#### 4.1.1 トピック検索API

```
GET /api/v1/topics/search
```

**リクエスト**:
```typescript
interface SearchTopicsRequest {
  priority?: 'ALL' | 'URGENT' | 'NORMAL';
  validFromStart?: string;  // ISO 8601 (例: 2026-12-03T00:00:00Z)
  validFromEnd?: string;
  keyword?: string;
  page: number;             // 1から始まる
  pageSize: number;         // デフォルト: 20
  sortBy?: string;
  sortOrder?: 'ASC' | 'DESC';
}
```

**レスポンス (200 OK)**:
```typescript
interface SearchTopicsResponse {
  success: true;
  data: {
    total: number;
    page: number;
    pageSize: number;
    topics: Topic[];
  };
  timestamp: string;
}

interface Topic {
  id: string;
  name: string;
  message: string;
  priority: 'URGENT' | 'NORMAL';
  validFrom: string;        // ISO 8601
  validTo: string;          // ISO 8601
  createdAt: string;
  createdBy: string;
  updatedAt: string;
  status: 'ACTIVE' | 'INACTIVE';
}
```

**エラーレスポンス**:
```typescript
interface ErrorResponse {
  success: false;
  error: {
    code: string;           // 例: INVALID_QUERY, UNAUTHORIZED
    message: string;
    details?: Record<string, any>;
  };
  timestamp: string;
}
```

#### 4.1.2 トピック削除API

```
DELETE /api/v1/topics/{topicId}
```

**リクエスト**:
- Path Parameter: `topicId: string`

**レスポンス (204 No Content)**:
- 削除成功時のレスポンスボディなし

**エラーレスポンス (400, 404, 403)**:
- ErrorResponse参照

#### 4.1.3 トピック登録API

```
POST /api/v1/topics
```

**リクエスト**:
```typescript
interface CreateTopicRequest {
  name: string;             // 必須、最大100文字
  message: string;          // 必須、最大1000文字
  priority: 'URGENT' | 'NORMAL';  // 必須
  validFrom: string;        // 必須、ISO 8601
  validTo: string;          // 必須、ISO 8601
}
```

**レスポンス (201 Created)**:
```typescript
interface CreateTopicResponse {
  success: true;
  data: Topic;
  timestamp: string;
}
```

### 4.2 API接続設定

#### Axios インスタンス設定

```typescript
// apis/client.ts
import axios, { AxiosInstance, AxiosError } from 'axios';

const apiClient: AxiosInstance = axios.create({
  baseURL: process.env.VUE_APP_API_BASE_URL || 'https://api.example.com',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
  },
});

// リクエストインターセプター（トークン追加）
apiClient.interceptors.request.use((config) => {
  const token = sessionStorage.getItem('authToken');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// レスポンスインターセプター（エラーハンドリング）
apiClient.interceptors.response.use(
  (response) => response,
  (error: AxiosError) => {
    if (error.response?.status === 401) {
      // トークン有効期限切れ処理
      sessionStorage.removeItem('authToken');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default apiClient;
```

#### API呼び出しサービス

```typescript
// apis/topicService.ts
import apiClient from './client';

export const topicService = {
  searchTopics: (query: SearchTopicsRequest) =>
    apiClient.get<SearchTopicsResponse>('/topics/search', { params: query }),
  
  deleteTopic: (topicId: string) =>
    apiClient.delete(`/topics/${topicId}`),
  
  createTopic: (payload: CreateTopicRequest) =>
    apiClient.post<CreateTopicResponse>('/topics', payload),
};
```

### 4.3 OpenAPI/Swagger統合

- **OpenAPI仕様ファイル**: `specs/topics-api.yaml`
- **コード生成**: openapi-generatorを使用してTSクライアント自動生成
- **ドキュメント**: Swagger UIでAPI仕様を公開

---

## 5. バリデーション設計

### 5.1 フロントエンドバリデーション

**使用ライブラリ**: VeeValidate + Zod

```typescript
// validators/topicSchema.ts
import { z } from 'zod';

export const searchTopicSchema = z.object({
  priority: z.enum(['ALL', 'URGENT', 'NORMAL']).optional(),
  validFromStart: z.string().datetime().optional(),
  validFromEnd: z.string().datetime().optional(),
  keyword: z.string().max(200).optional(),
  page: z.number().min(1),
  pageSize: z.number().min(1).max(100),
}).refine(
  (data) => {
    if (data.validFromStart && data.validFromEnd) {
      return new Date(data.validFromStart) < new Date(data.validFromEnd);
    }
    return true;
  },
  {
    message: '開始日時が終了日時より前である必要があります',
    path: ['validFromEnd'],
  }
);

export const createTopicSchema = z.object({
  name: z.string().min(1).max(100),
  message: z.string().min(1).max(1000),
  priority: z.enum(['URGENT', 'NORMAL']),
  validFrom: z.string().datetime(),
  validTo: z.string().datetime(),
}).refine(
  (data) => new Date(data.validFrom) < new Date(data.validTo),
  {
    message: '有効期限の開始日時が終了日時より前である必要があります',
    path: ['validTo'],
  }
);

export type SearchTopicFormData = z.infer<typeof searchTopicSchema>;
export type CreateTopicFormData = z.infer<typeof createTopicSchema>;
```

### 5.2 バリデーションルール

| フィールド | ルール |
|-----------|-------|
| キーワード | 最大200文字、特殊文字エスケープ |
| 有効期間 | ISO 8601形式、開始 < 終了 |
| トピック名 | 最大100文字、空文字列不可 |
| メッセージ | 最大1000文字、空文字列不可 |
| 優先度 | URGENT または NORMAL |

### 5.3 バックエンドバリデーション

- サーバー側で全ての入力値を再検証（Zodスキーマと同等のルールをバックエンド実装言語で実装）
- SQLインジェクション対策：パラメータ化クエリ使用
- XSS対策：出力時にHTMLエスケープ

---

## 6. 状態管理設計

### 6.1 Pinia ストア設計

```typescript
// stores/topicStore.ts
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';
import { topicService } from '@/apis/topicService';

export const useTopicStore = defineStore('topic', () => {
  // State
  const topics = ref<Topic[]>([]);
  const totalCount = ref<number>(0);
  const currentPage = ref<number>(1);
  const pageSize = ref<number>(20);
  const isLoading = ref<boolean>(false);
  const error = ref<string | null>(null);

  // 検索条件（フォーム状態）
  const searchFilters = ref({
    priority: 'ALL' as 'ALL' | 'URGENT' | 'NORMAL',
    validFromStart: '' as string,
    validFromEnd: '' as string,
    keyword: '' as string,
  });

  // Getters
  const totalPages = computed(() =>
    Math.ceil(totalCount.value / pageSize.value)
  );

  const hasResults = computed(() => topics.value.length > 0);

  // Actions
  async function fetchTopics() {
    isLoading.value = true;
    error.value = null;

    try {
      const response = await topicService.searchTopics({
        ...searchFilters.value,
        page: currentPage.value,
        pageSize: pageSize.value,
      });

      topics.value = response.data.data.topics;
      totalCount.value = response.data.data.total;
    } catch (err: any) {
      error.value = err.response?.data?.error?.message || '検索に失敗しました';
    } finally {
      isLoading.value = false;
    }
  }

  async function deleteTopic(topicId: string) {
    try {
      await topicService.deleteTopic(topicId);
      topics.value = topics.value.filter(t => t.id !== topicId);
      totalCount.value--;
    } catch (err: any) {
      error.value = err.response?.data?.error?.message || '削除に失敗しました';
      throw err;
    }
  }

  async function createTopic(payload: CreateTopicFormData) {
    try {
      const response = await topicService.createTopic(payload);
      topics.value.unshift(response.data.data);
      totalCount.value++;
      return response.data.data;
    } catch (err: any) {
      error.value = err.response?.data?.error?.message || '登録に失敗しました';
      throw err;
    }
  }

  function setSearchFilters(filters: Partial<typeof searchFilters.value>) {
    searchFilters.value = { ...searchFilters.value, ...filters };
    currentPage.value = 1; // フィルター変更時は最初のページに戻す
  }

  function resetFilters() {
    searchFilters.value = {
      priority: 'ALL',
      validFromStart: '',
      validFromEnd: '',
      keyword: '',
    };
    currentPage.value = 1;
  }

  function setCurrentPage(page: number) {
    currentPage.value = page;
  }

  return {
    // State
    topics,
    totalCount,
    currentPage,
    pageSize,
    isLoading,
    error,
    searchFilters,
    // Getters
    totalPages,
    hasResults,
    // Actions
    fetchTopics,
    deleteTopic,
    createTopic,
    setSearchFilters,
    resetFilters,
    setCurrentPage,
  };
});
```

### 6.2 ストア使用パターン

```typescript
// コンポーネント内での使用
import { useTopicStore } from '@/stores/topicStore';

export default {
  setup() {
    const topicStore = useTopicStore();

    // 初期ロード
    onMounted(async () => {
      await topicStore.fetchTopics();
    });

    // フィルター変更時
    const handleSearchChange = (filters: any) => {
      topicStore.setSearchFilters(filters);
      await topicStore.fetchTopics();
    };

    return {
      topics: computed(() => topicStore.topics),
      isLoading: computed(() => topicStore.isLoading),
      handleSearchChange,
    };
  },
};
```

---

## 7. コンポーネント設計

### 7.1 コンポーネント構造

```
pages/
  TopicManagementPage.vue
    ├── components/
    │   ├── TopicSearchForm.vue
    │   ├── TopicList.vue
    │   │   └── TopicListItem.vue
    │   ├── TopicCreateModal.vue
    │   ├── TopicDeleteConfirmModal.vue
    │   └── PaginationControl.vue
    └── layouts/
        └── TopicManagementLayout.vue
```

### 7.2 コンポーネント詳細

#### TopicSearchForm.vue
- 検索条件入力フォーム
- 優先度セレクトボックス
- 有効期間日時ピッカー
- キーワード入力フィールド
- VeeValidateによる入力値検証
- リセットボタン

```typescript
interface Props {
  initialFilters?: SearchTopicFormData;
  isLoading?: boolean;
}

interface Emits {
  (e: 'search', filters: SearchTopicFormData): void;
  (e: 'reset'): void;
}
```

#### TopicList.vue
- トピックの一覧表示
- テーブルまたはカード形式での表示
- 優先度バッジの色分け表示
- 操作ボタン（削除、編集、詳細表示）

```typescript
interface Props {
  topics: Topic[];
  isLoading?: boolean;
  totalCount?: number;
}

interface Emits {
  (e: 'delete', topicId: string): void;
  (e: 'edit', topic: Topic): void;
  (e: 'detail', topicId: string): void;
}
```

#### TopicListItem.vue
- 個別のトピック行コンポーネント
- 優先度別カラーリング

#### TopicCreateModal.vue
- トピック新規登録モーダルダイアログ
- CreateTopicFormの実装
- Zodバリデーション連携
- サーバー送信処理

#### TopicDeleteConfirmModal.vue
- 削除確認ダイアログ
- トピック情報の表示
- 確認・キャンセルボタン

#### PaginationControl.vue
- ページネーション UI
- ページネーション状態の管理
- 前ページ/次ページボタン

### 7.3 カラーリング設計（Tailwind v4テーマシステム）

```css
/* globals.css */
@theme {
  --color-priority-urgent: #ef4444;    /* red-500 */
  --color-priority-normal: #3b82f6;    /* blue-500 */
  --color-status-active: #10b981;      /* emerald-500 */
  --color-status-inactive: #9ca3af;    /* gray-400 */
  --color-bg-primary: #ffffff;
  --color-bg-secondary: #f9fafb;       /* gray-50 */
  --color-text-primary: #111827;       /* gray-900 */
  --color-text-secondary: #6b7280;     /* gray-500 */
  --color-border: #e5e7eb;             /* gray-200 */
}
```

```vue
<!-- 優先度バッジ例 -->
<div
  :class="[
    'px-3 py-1 rounded-full text-sm font-semibold',
    topic.priority === 'URGENT'
      ? 'bg-red-100 text-red-800'
      : 'bg-blue-100 text-blue-800'
  ]"
>
  {{ topic.priority === 'URGENT' ? '緊急' : '通常' }}
</div>
```

---

## 8. エラーハンドリング

### 8.1 エラーカテゴリ

| エラーコード | ステータス | 説明 | 対応 |
|-----------|----------|------|------|
| INVALID_QUERY | 400 | リクエストパラメータが無効 | ユーザーに入力エラーを表示 |
| UNAUTHORIZED | 401 | 認証トークン有効期限切れ | ログインページへリダイレクト |
| FORBIDDEN | 403 | 操作権限なし | エラーメッセージ表示 |
| NOT_FOUND | 404 | トピックが見つからない | リスト画面に戻す |
| CONFLICT | 409 | 重複登録 | エラーメッセージ表示 |
| SERVER_ERROR | 500 | サーバーエラー | リトライ提案 |

### 8.2 エラー表示UI

- **グローバルエラー**: ページ上部にトースト/アラートで表示
- **フィールドエラー**: フォームフィールドの直下に表示
- **モーダルエラー**: モーダルダイアログ内でメッセージ表示

---

## 9. ローディング・スケルトン

### 9.1 ローディング表示

- 検索実行中：スピナーアイコン
- リスト読み込み中：スケルトンローダー
- 削除処理中：ボタン無効化 + スピナー表示

### 9.2 スケルトンコンポーネント

```vue
<!-- TopicListSkeleton.vue -->
<div v-for="i in 5" :key="i" class="animate-pulse">
  <div class="h-12 bg-gray-200 rounded mb-3"></div>
</div>
```

---

## 10. アクセシビリティ対応

### 10.1 ARIA対応

- `aria-label`: ボタンや機能的な要素に対して
- `aria-busy`: ローディング状態を表示
- `aria-live="polite"`: ステータスメッセージの告知
- `role="table"`: テーブル構造の明示化

### 10.2 キーボード操作

- Tab キーでの遷移可能性
- Enter キーでの送信/確認
- Escape キーでのモーダルクローズ

---

## 11. パフォーマンス最適化

### 11.1 最適化戦略

- **仮想スクロール**: 大量のリスト表示時に活用
- **Lazy Loading**: 画像やコンポーネントの遅延ロード
- **キャッシング**: 検索結果のクライアント側キャッシュ（キャッシュ有効期限設定）
- **デバウンス**: キーワード検索入力のデバウンス処理

### 11.2 デバウンス実装例

```typescript
// composables/useDebounce.ts
import { ref, watch } from 'vue';

export function useDebounce<T>(value: Ref<T>, delay: number = 300) {
  const debouncedValue = ref<T>(value.value);

  const timerId = watch(value, (newVal) => {
    setTimeout(() => {
      debouncedValue.value = newVal;
    }, delay);
  });

  return debouncedValue;
}
```

---

## 12. セキュリティ対応

### 12.1 XSS対策

- Vue.jsのテンプレートインターポレーションは自動エスケープ
- v-htmlを使用する場合は入力値のサニタイズが必須

### 12.2 CSRF対策

- APIリクエスト時にCSRFトークンをヘッダーに含める
- SameSite Cookie属性を設定

### 12.3 認証・認可

- JWT トークンを使用した認証
- APIエンドポイントでの権限検証
- トークン有効期限の管理と更新

---

## 13. テスト戦略

### 13.1 ユニットテスト

```typescript
// __tests__/stores/topicStore.spec.ts
import { describe, it, expect, vi } from 'vitest';
import { useTopicStore } from '@/stores/topicStore';

describe('topicStore', () => {
  it('検索時にトピックを取得できる', async () => {
    const store = useTopicStore();
    // モック設定
    // fetchTopics呼び出し
    // 結果の検証
  });
});
```

### 13.2 コンポーネントテスト

- VueTest Utilsを使用したコンポーネント単体テスト
- ユーザーインタラクションのシミュレーション

### 13.3 E2Eテスト

- Playwrightまたはcypressを使用したエンドツーエンドテスト
- 実際のユーザーフローのテスト

---

## 14. ファイル構成

```
src/
├── apis/
│   ├── client.ts                      # Axios設定
│   └── topicService.ts                # API呼び出しサービス
├── components/
│   ├── TopicSearchForm.vue
│   ├── TopicList.vue
│   ├── TopicListItem.vue
│   ├── TopicCreateModal.vue
│   ├── TopicDeleteConfirmModal.vue
│   ├── PaginationControl.vue
│   └── TopicListSkeleton.vue
├── composables/
│   └── useDebounce.ts
├── pages/
│   └── TopicManagementPage.vue
├── stores/
│   └── topicStore.ts
├── validators/
│   └── topicSchema.ts
├── types/
│   └── topic.ts                       # 型定義
├── layouts/
│   └── TopicManagementLayout.vue
├── styles/
│   └── globals.css                    # Tailwind v4テーマ
└── App.vue
```

---

## 15. 環境設定

### 15.1 環境変数（.env）

```env
VUE_APP_API_BASE_URL=https://api.example.com
VUE_APP_API_TIMEOUT=10000
VUE_APP_PAGE_SIZE=20
VUE_APP_DEBUG=false
```

### 15.2 ビルド設定（vite.config.ts）

```typescript
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';
import path from 'path';

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
  server: {
    proxy: {
      '/api': {
        target: process.env.VUE_APP_API_BASE_URL,
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  },
});
```

---

## 16. 追加パッケージ

### 16.1 推奨パッケージ

| パッケージ | 用途 |
|-----------|------|
| `axios` | HTTP クライアント |
| `pinia` | 状態管理 |
| `vee-validate` | フォームバリデーション |
| `zod` | スキーマバリデーション |
| `tailwindcss` | CSS フレームワーク |
| `vue-router` | ルーティング |
| `date-fns` | 日時処理 |
| `lodash-es` | ユーティリティ |
| `@headlessui/vue` | UI コンポーネント |
| `@heroicons/vue` | アイコン |

---

## 17. 導入ロードマップ

| フェーズ | タスク | 完了目安 |
|--------|-------|--------|
| Phase 1 | API仕様確定、基本コンポーネント実装 | 1週間 |
| Phase 2 | 状態管理、バリデーション実装 | 1週間 |
| Phase 3 | 統合テスト、UI調整 | 1週間 |
| Phase 4 | ユーザーテスト、本番環境対応 | 1週間 |

---

## 18. まとめ

本詳細設計書は、トピック情報管理ページの完全な実装ガイドを提供しています。TypeScript、Vue.js、TailwindCSSを活用した最新のフロントエンド開発ベストプラクティスを反映しており、スケーラビリティ、保守性、ユーザー体験を考慮した設計となっています。

各セクションに記載された仕様に従い、段階的に実装を進めることで、堅牢で拡張可能なトピック管理機能の構築が実現できます。

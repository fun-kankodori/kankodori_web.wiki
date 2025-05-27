# **観光地検索支援システムのweb**

```
src/
├── app/                    # Next.js App Router
│   ├── layout.tsx          # レイアウト設定
│   ├── page.tsx            # メインページ
│   └── globals.css         # グローバルスタイル
├── components/             # UIコンポーネント
│   ├── Header.tsx          # ヘッダーコンポーネント
│   ├── SearchCard.tsx      # 検索フォーム
│   ├── SearchResults.tsx   # 検索結果表示
│   ├── TouristSpotApp.tsx  # メインアプリ
│   └── dialogs/            # ダイアログコンポーネント
│       ├── AddPlaceDialog.tsx  # 観光地追加
│       ├── ImageDialog.tsx     # 画像選択
│       └── RuleDialog.tsx      # 使い方説明
├── hooks/                  # カスタムフック
│   ├── useApi.ts           # API通信
│   └── useAppState.ts      # 状態管理
├── types/                  # TypeScript型定義
│   └── index.ts            # 共通型
└── constants/              # 定数定義
    └── index.ts            # アプリ設定
```
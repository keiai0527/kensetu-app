# Cham - 勤怠管理・給与計算システム

## 概要
建設会社（株式会社敬愛興業）向けの勤怠管理・給与計算Webアプリ。日本語/ベトナム語バイリンガル対応。

## 技術スタック
- Next.js 14.2.21 (App Router) / React 18 / TypeScript 5
- Supabase (PostgreSQL) - Project ID: yophqxsevhsylcxewjcp
- Tailwind CSS 3.3.0
- ExcelJS (請求書Excel出力), JSZip

## デプロイ
- Vercel: https://kensetu-app-kappa.vercel.app
- GitHub: keiai0527/kensetu-app

## ローカルパス
- **このリポジトリのローカル位置: `~/dev/cham-app`**（iMac）／Windows では `C:\dev\cham-app` を推奨
- `.env.local` は GitHub に無い（公開リポジトリのため絶対にコミットしない）。別PCで使う時は手で移す
- 複数PCで編集するので、作業前に `git pull`、作業後に `git push` すること
- ⚠️ `~/Desktop` 配下に置くと iCloud Drive 同期と Next.js のファイル監視がぶつかり、`next dev` が「Starting...」のまま無限ハングする。Desktopには置かないこと（2026-05-08 に発生して修正済み）

## コマンド
```bash
npm run dev    # 開発サーバー (localhost:3100)
npm run build  # ビルド
```

## 開発サーバー運用ルール（厳守）

このマシンには複数の Next.js プロジェクトが同時稼働している。**他プロジェクトを巻き込まないため**、以下のルールを必ず守ること。

- **ポートは 3100 を使う**（3000 は他プロジェクト [diet-map] が使用中で、絶対に奪わない）
- `package.json` の `dev`/`start` スクリプトは `-p 3100` 指定済み。書き換えない
- 起動: `npm run dev` または `next dev -p 3100`（PORT環境変数の上書き禁止）
- 停止: **`lsof -ti:3100 | xargs kill -9 2>/dev/null` だけを使う**
- **`pkill -f "next dev"` / `pkill -f next` は絶対に使わない**（他プロジェクトの dev サーバまで殺してしまう）
- ポートが使われているか調べる時は `lsof -i :3100`（PIDだけ欲しいなら `lsof -ti:3100`）

## 環境変数
```
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
```

## ディレクトリ構成
```
src/app/
├── page.tsx              # 従業員選択画面（トップ）
├── attendance/page.tsx   # 出勤入力フォーム
├── history/page.tsx      # 入力履歴（編集機能あり）
└── admin/
    ├── login/page.tsx    # 管理者ログイン
    ├── page.tsx          # ダッシュボード
    ├── employees/        # 従業員マスタ
    ├── clients/          # 取引先マスタ
    ├── attendance/       # 出勤記録管理
    ├── monthly/          # 月次集計
    ├── payroll/          # 給与計算
    ├── payslip/          # 給与明細
    └── invoice/          # 請求書生成
src/lib/supabase.ts       # Supabaseクライアント
```

## DBテーブル
| テーブル | 用途 |
|---------|------|
| employees | 従業員マスタ（賃金・手当・控除設定含む） |
| clients | 取引先マスタ（単価・夜勤/出張フラグ含む） |
| attendance | 出勤記録（employee_id, client_id, date, shift_type, overtime等） |
| admin_users | 管理者認証 |
| payroll_adjustments | 月次給与調整（前渡し・罰金等） |

## 重要パターン
- 全ページ `'use client'` でクライアントサイドレンダリング
- sessionStorageで従業員ID/管理者ログイン状態を保持
- shift_type: 'day' / 'night' / 'trip_day' / 'trip_night'
- 給与計算: 基本日給×日数 + 夜勤手当 + 残業代 + 各種手当 - 各種控除
- 請求書はExcelJSで生成、消費税10%加算

## 開発ルール
- 実装優先、説明最小限
- 日本語/ベトナム語の両方のラベルを維持すること
- 既存コードを壊さないこと重視
- DB構造変更・公開設定変更は必ず確認

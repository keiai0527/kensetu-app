# Cham - 勤怠管理・給与計算システム

## 基本情報

| 項目 | 内容 |
|------|------|
| アプリ名 | Cham |
| 種類 | 勤怠管理・給与計算Webアプリ |
| 会社 | 株式会社敬愛興業 |
| 本番URL | https://kensetu-app-kappa.vercel.app |
| GitHub | keiai0527/kensetu-app (public) |
| Supabase | プロジェクトID: yophqxsevhsylcxewjcp |

## 技術スタック

- Next.js 14.2.21 (App Router)
- React 18 + TypeScript 5
- Tailwind CSS 3.3.0
- Supabase (PostgreSQL)
- ExcelJS (請求書Excel生成)
- JSZip (ファイル圧縮)
- Vercelデプロイ

## ページ構成

### 従業員向け（認証なし）

| パス | ファイル | 機能 |
|------|---------|------|
| `/` | `src/app/page.tsx` | 従業員選択画面（日本語+ベトナム語対応） |
| `/attendance` | `src/app/attendance/page.tsx` | 出勤入力フォーム（日勤/夜勤/出張/残業） |
| `/history` | `src/app/history/page.tsx` | 個人の出勤履歴閲覧（月別） |

### 管理者向け（ログイン必要）

| パス | ファイル | 機能 |
|------|---------|------|
| `/admin/login` | `src/app/admin/login/page.tsx` | 管理者ログイン |
| `/admin` | `src/app/admin/page.tsx` | 管理ダッシュボード |
| `/admin/employees` | `src/app/admin/employees/page.tsx` | 従業員マスター（基本情報・給与設定・固定控除） |
| `/admin/clients` | `src/app/admin/clients/page.tsx` | 取引先マスター（単価・請求期間設定） |
| `/admin/attendance` | `src/app/admin/attendance/page.tsx` | 全出勤記録の閲覧・削除 |
| `/admin/monthly` | `src/app/admin/monthly/page.tsx` | 月次集計（取引先別売上・従業員別出勤数） |
| `/admin/payroll` | `src/app/admin/payroll/page.tsx` | 給与計算（収入・控除・調整・手取り算出） |
| `/admin/payslip` | `src/app/admin/payslip/page.tsx` | 給与明細表示・印刷 |
| `/admin/invoice` | `src/app/admin/invoice/page.tsx` | 請求書・出面表Excel生成 |

## データベーステーブル

### employees（従業員）
- 基本情報: name, name_vi（ベトナム語名）, display_order, is_active
- 給与: base_daily_wage, night_allowance_per_day, night_wage, overtime_hourly
- 手当: position_allowance, trip_allowance, special_allowance
- 固定控除: rent_deduction, utilities_deduction, safety_association_fee, japanese_study_fee, wifi_deduction

### clients（取引先）
- 基本: name, honorific_name, address, contact_person
- 単価: day_rate, night_rate, overtime_rate, trip_day_rate, trip_night_rate
- 請求: billing_day_start, billing_day_end, closing_day
- フラグ: has_night_shift, has_trip, is_active

### attendance（出勤記録）
- employee_id, client_id, date, site_name
- shift_type: 'day' / 'night' / 'trip_day' / 'trip_night'
- has_overtime, overtime_hours（0.5刻み）
- is_holiday, note

### admin_users（管理者）
- username, password_hash

### payroll_adjustments（給与調整）
- employee_id, year_month
- advance_payment（前渡し）, fine_amount, fine_reason, other_deduction, memo

## 給与計算ロジック

```
【収入】
基本給 = base_daily_wage × 日勤日数
夜勤手当 = night_allowance_per_day × 夜勤日数
残業代 = overtime_hourly × 残業時間合計
手当合計 = 役職手当 + 出張手当 + 特別手当
総支給額 = 基本給 + 夜勤手当 + 残業代 + 手当合計

【控除】
固定控除 = 家賃 + 光熱費 + 安全協会費 + 日本語学習費 + WiFi
変動控除 = 前渡し + 罰金 + その他控除
控除合計 = 固定控除 + 変動控除

手取り = 総支給額 - 控除合計
```

## 請求書ロジック

- 取引先ごとに請求期間（billing_day_start〜billing_day_end）を設定
- 期間内の出勤記録を集計
- 売上 = (日勤数 × day_rate) + (夜勤数 × night_rate) + (残業時間 × overtime_rate)
- 消費税10%を加算
- ExcelJSで書式付きExcelファイルを生成（請求書・出面表）

## 会社情報（請求書に記載）

- 株式会社敬愛興業
- 〒606-8117 京都市左京区一乗寺里の前町85-14
- TEL/FAX: 075-600-2475
- Email: keiai0527@gmail.com
- 適格請求書発行事業者番号: T5130001074190
- 振込先: 京都信用金庫 修学院支店 普通 3030674 カ）ケイアイコウギョウ

## 特徴

- 日本語 + ベトナム語の二言語対応（外国人労働者向け）
- PWA対応（スマホからアプリとして使用可能）
- セッションストレージで従業員ID・管理者状態を保持

## 環境変数（.env.local）

```
NEXT_PUBLIC_SUPABASE_URL=（Supabase URL）
NEXT_PUBLIC_SUPABASE_ANON_KEY=（Supabase匿名キー）
```

## 起動方法

```bash
cd ~/dev/cham-app   # Windows: C:\dev\cham-app
npm install
npm run dev
# http://localhost:3100 でアクセス
```

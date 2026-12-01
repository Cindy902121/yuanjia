# Yuanjia B2B / B2C Integrated Website

元家企業與宅鮮配的整合網站作品集。專案以單一 Next.js 應用整合公開 B2C 商品體驗、公司級 B2B 型錄與詢價流程，以及內部管理後台與 B2B Analytics。

> 本專案由三人團隊開發。本文中的個人分工依專案成員 C 的實際工作範圍整理；功能狀態與驗收證據請以文件索引連結的規格和測試紀錄為準。

## Project Overview

企業網站與購物網站原先分散，企業客戶查詢品項及提出需求仍仰賴人工溝通。專案將公開品牌與商品內容、企業客戶型錄和詢價流程整合到單一網站，並提供管理者維護資料及查看 B2B 使用情形的工具。

本專案的 B2B 資料以公司為單位。網站不串接 ERP、不保存 ERP 採購或成本資料；B2C 結帳與訂單流程屬展示用體驗，不代表正式金流或出貨。

## Core Features

- **B2C 商品與品牌內容**：商品瀏覽、分類、搜尋、商品詳情、購物車、展示用結帳，以及食安、品牌與媒體內容。
- **B2B 企業專區**：以公司帳號登入、瀏覽私有型錄、搜尋與篩選商品、建立並送出詢價。
- **Admin 管理後台**：管理商品、企業會員及詢價資料，並依角色權限限制管理功能。
- **B2B Analytics**：收集白名單事件、呈現聚合指標與漏斗，並依權限及企業數門檻保護資料。

## Architecture

~~~mermaid
flowchart LR
  Browser[Browser] --> Next[Next.js App Router]
  Next --> B2C[B2C public pages]
  Next --> B2B[B2B company area]
  Next --> Admin[Admin console]
  Next --> API[Server-side APIs]
  API --> Auth[Supabase Auth]
  API --> DB[PostgreSQL and RLS]
  API --> Storage[Private Supabase Storage]
  Admin --> Analytics[B2B aggregated analytics]
~~~

## Tech Stack

- Next.js 16 App Router、React 19、TypeScript
- Tailwind CSS 4
- Supabase Auth、PostgreSQL、Row Level Security、Storage
- Node.js contract tests、Playwright
- GitHub Pull Requests、GitHub Actions CI

## My Contribution — Team Member C

主要負責資料、管理後台與系統整合相關工作：

- Supabase schema、migrations 與 seed data
- API 與資料契約
- Admin 管理後台
- B2B Analytics 與行為追蹤
- 權限驗證、RLS 與資料隔離
- Contract/integration tests、CI、文件與系統整合

PR、測試與文件入口整理於[文件索引](docs/README.md)，可用來追溯需求、決策、實作範圍及驗收證據。

## Quality and Verification

從 repository root 可執行：

    pnpm lint
    pnpm test:contracts
    pnpm test:contracts:static

需要隔離 Supabase/Auth fixture 的整合驗證與操作前提，請參考[Contract Test 操作說明](tests/contracts/README.md)。CI 執行項目可見 [.github/workflows/ci.yml](.github/workflows/ci.yml)。測試命令或測試檔存在不等於每個功能都已驗收；Analytics 驗收狀態請查看[Admin 互動規則與驗收紀錄](docs/admin-interaction-rules-and-acceptance.md)。

## Scope and Known Limitations

- B2C 結帳與訂單是展示流程，不處理正式付款或配送。
- B2B 以公司為帳號與資料歸屬單位，無法辨識同一公司內的個別採購者。
- 不串接 ERP，也不提供 CRM、業務接洽管理或真實銷售額分析。
- Analytics 擴充的驗收文件在 2026-09-12 記錄了排程時點、告警恢復與 UI scope 序列化待補驗證；完成重新驗收前，不應將這些項目描述為已完全通過。
- 公開 Demo、操作影片與整理過的系統截圖尚待補入；目前不提供未驗證的展示連結。

## Documentation

先從[文件索引](docs/README.md)查看需求、設計、決策、驗收、測試與維運文件。

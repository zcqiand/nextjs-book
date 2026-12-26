# Next.js從入門到專案實踐 - 程式碼清單

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [Deutsch](README.de.md) | [Español](README.es.md)

## 關於本書

《Next.js從入門到專案實踐》是一本「應用驅動型」的 Next.js 全棧開發實戰書，帶你從敲下第一行程式碼走到獨立交付企業級 Web 應用。全書 42 章分四卷：基礎入門篇講 App Router 架構、頁面與元件、連結導航、樣式系統、圖片與字型最佳化、預渲染與水合、佈局模板；路由與渲染進階篇深入動態路由與 generateStaticParams、路由組、平行路由與中斷路由、中介軟體、服務端與客戶端元件、快取策略、use cache 指令、重新驗證機制與 Server Actions；第三卷補齊表單、Route Handlers、錯誤與載入邊界等全棧基本功；第四捲進入雙案例實戰與測試收官，覆蓋 SSO 登入、多租戶身份、RBAC 許可權矩陣、OAuth 授權碼流、vitest 測試策略與全書架構覆盤。

技術棧與版本：基於 Next.js 15.x (App Router) 與 React 19.x，TypeScript strict 模式，配套 Tailwind CSS 4、Drizzle ORM 0.36.x 連線 PostgreSQL、Zustand 5、Vitest 2，執行環境為 Node.js 20 LTS；案例篇貫穿兩個真實工程——建築工程實驗室管理系統與 SaaS 多租戶多應用身份平臺。

目標讀者：具備 HTML/CSS/JavaScript 基礎、瞭解 React 基本概念的前端開發者。學完本書，你將能獨立構建包含認證（SSO/OAuth）、資料庫與多租戶許可權等功能的企業級全棧應用，掌握從專案初始化到生產部署的完整流程。

## 本書特點

**第一，應用驅動型寫作。** 每章都有明確的應用目標，強調「學完本章你能交付什麼」，圍繞真實應用場景給出完整解決方案，而非功能清單的羅列。

**第二，決策引導型內容。** 每章都設決策框架節，講清「在什麼場景下選擇什麼方案」——App Router 與 Pages Router 的取捨、SSR/SSG/ISR 的適用邊界、服務端元件與客戶端元件的劃分。

**第三，生產級可執行程式碼。** 所有程式碼都是完整可執行的工程程式碼，拒絕虛擬碼；案例篇以兩個可 clone 可執行的真實倉庫貫穿，每個知識點都配有可操作的練習。

**第四，版本新、話題全。** 基於 Next.js 15.x 與 React 19.x 編寫，涵蓋 App Router、Server Components、Server Actions、use cache 指令、Partial Prerendering 等新特性，並延伸到 SSO、多租戶 RBAC、測試策略等工程化主題。

## 案例倉庫

| 倉庫名 | 說明 |
| :--- | :--- |
| [lab-management-system-nextjs](https://github.com/zcqiand/lab-management-system-nextjs) @ v0.3.86-20260926 | 建築工程實驗室管理系統：Next.js 15.x (App Router) + React 19.x + TypeScript 5.6.x strict + Drizzle ORM 0.36.x（postgres-js / PostgreSQL）+ Zustand 5.x + Tailwind CSS 4.x + Vitest 2.x，Node 20 LTS |
| [saas-identity-platform-nextjs](https://github.com/zcqiand/saas-identity-platform-nextjs) @ v0.7.69-20260926 | SaaS 多租戶多應用身份平臺：Next.js 15.x (App Router) + React 19.x + TypeScript 5.6.x strict + Drizzle ORM 0.36.x（pg-core / PostgreSQL）+ Zustand 5.x + Tailwind CSS 4.x + Vitest 2.x，Node 20 LTS |

> 配套案例倉庫為獨立可跑工程，已凍結 tag，含完整測試與 CI，clone 即跑。

## 程式碼清單說明

本書所有程式碼清單均收錄於本目錄，對應書稿中「程式碼清單 N-M」標題塊。

### 執行環境

```bash
# 本书代码清单以 TSX/TypeScript 为主，多为 Next.js 项目内的页面与组件文件，需 Node.js 20 LTS 与 npm
# 在案例仓（或 create-next-app 新建的项目）目录安装依赖
npm install
# 将清单放入对应路由或组件后，启动开发服务器编译运行
npm run dev
```

### 目錄結構

```
src/
├── 代码清单1-* … 代码清单41-*   # 第 1-41 章，共 366 个清单文件（命名「代码清单N-M_ 描述.扩展名」）
└── extracted_code_manifest.json   # 全部清单索引（title/lang/chapter_file/line/extracted_file/source）
```

# Next.js 入門からプロジェクト実践まで - コードリスト

[English](README.md) | 日本語 | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | [Español](README.es.md)

## 本書について

『Next.js 入門からプロジェクト実践まで』は「アプリケーション駆動型」の Next.js フルスタック開発実践書であり、最初の 1 行のコードを書くところから、エンタープライズ級 Web アプリケーションを独力で納品できるところまで導きます。全 42 章は 4 巻構成です。基礎入門編では App Router アーキテクチャ、ページとコンポーネント、リンクナビゲーション、スタイリングシステム、画像とフォントの最適化、プリレンダリングとハイドレーション、レイアウトテンプレートを解説します。ルーティングとレンダリング応用編では、動的ルートと generateStaticParams、ルートグループ、パラレルルートとインターセプトルート、ミドルウェア、サーバーコンポーネントとクライアントコンポーネント、キャッシュ戦略、use cache ディレクティブ、再検証の仕組み、Server Actions を掘り下げます。第 3 巻ではフォーム、Route Handlers、エラー境界とローディング境界などフルスタックの基礎を補完します。第 4 巻では 2 つのケースによる実践とテストの締めくくりに入り、SSO ログイン、マルチテナント認証、RBAC 権限マトリクス、OAuth 認可コードフロー、vitest のテスト戦略、全書のアーキテクチャ振り返りを扱います。

技術スタックとバージョン：Next.js 15.x (App Router) と React 19.x をベースに、TypeScript strict モード、Tailwind CSS 4、Drizzle ORM 0.36.x（PostgreSQL 接続）、Zustand 5、Vitest 2 を組み合わせ、実行環境は Node.js 20 LTS です。ケース編では 2 つの実プロジェクト——建築工学ラボ管理システムと SaaS マルチテナント・マルチアプリケーション認証プラットフォーム——を通して解説します。

対象読者：HTML/CSS/JavaScript の基礎があり、React の基本概念を理解しているフロントエンド開発者。本書を学び終えると、認証（SSO/OAuth）、データベース、マルチテナント権限などを備えたエンタープライズ級フルスタックアプリケーションを独力で構築できるようになり、プロジェクト初期化から本番デプロイまでの一連の流れをマスターできます。

## 本書の特徴

**第一に、アプリケーション駆動型の執筆。** 各章に明確なアプリケーション目標があり、「この章を学び終えたら何を納品できるか」を重視し、機能の列挙ではなく実際のアプリケーション場面を軸に完全なソリューションを示します。

**第二に、意思決定を導く内容。** 各章に意思決定フレームワークの節を設け、「どのような場面でどの方式を選ぶか」を明らかにします——App Router と Pages Router の取捨選択、SSR/SSG/ISR の適用範囲、サーバーコンポーネントとクライアントコンポーネントの区分です。

**第三に、本番品質で実行可能なコード。** すべてのコードは完全に実行できるプロジェクトコードであり、擬似コードはありません。ケース編では clone して実行できる 2 つの実リポジトリを貫き、各知識ポイントに操作可能な演習を用意しています。

**第四に、新しいバージョンと幅広いトピック。** Next.js 15.x と React 19.x をベースに執筆し、App Router、Server Components、Server Actions、use cache ディレクティブ、Partial Prerendering などの新機能をカバーし、SSO、マルチテナント RBAC、テスト戦略といったエンジニアリング主題にも踏み込みます。

## ケースリポジトリ

| リポジトリ名 | 説明 |
| :--- | :--- |
| [lab-management-system-nextjs](https://github.com/zcqiand/lab-management-system-nextjs) @ v0.3.86-20260926 | 建築工学ラボ管理システム：Next.js 15.x (App Router) + React 19.x + TypeScript 5.6.x strict + Drizzle ORM 0.36.x（postgres-js / PostgreSQL）+ Zustand 5.x + Tailwind CSS 4.x + Vitest 2.x、Node 20 LTS |
| [saas-identity-platform-nextjs](https://github.com/zcqiand/saas-identity-platform-nextjs) @ v0.7.69-20260926 | SaaS マルチテナント・マルチアプリケーション認証プラットフォーム：Next.js 15.x (App Router) + React 19.x + TypeScript 5.6.x strict + Drizzle ORM 0.36.x（pg-core / PostgreSQL）+ Zustand 5.x + Tailwind CSS 4.x + Vitest 2.x、Node 20 LTS |

> 同梱のケースリポジトリは独立して実行できるプロジェクトで、タグは凍結済みです。完全なテストと CI を含み、clone すればすぐに実行できます。

## コードリストについて

本書のすべてのコードリストは本ディレクトリに収録されており、原稿中の「代码清单 N-M」の見出しブロックに対応しています。

### 実行環境

```bash
# 本書のコードリストは TSX/TypeScript が中心で、Next.js プロジェクト内のページやコンポーネントファイルがほとんどです。Node.js 20 LTS と npm が必要です
# ケースリポジトリ（または create-next-app で新規作成したプロジェクト）のディレクトリで依存関係をインストールします
npm install
# リストを対応するルートやコンポーネントに配置した後、開発サーバーを起動してコンパイル・実行します
npm run dev
```

### ディレクトリ構造

```
src/
├── 代码清单1-* … 代码清单41-*   # 第 1-41 章、合計 366 個のリストファイル（命名は「代码清单N-M_ 描述.扩展名」、すなわち ListingN-M_description.ext）
└── extracted_code_manifest.json   # 全リストのインデックス（title/lang/chapter_file/line/extracted_file/source）
```

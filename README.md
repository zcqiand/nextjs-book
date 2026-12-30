# Next.js from Basics to Project Practice - Code Listings

## 📖 Buy the Book · 购买本书

This repository is the companion code for the book. All editions & purchase links: **[https://author.xiangru.uk/books/nextjs](https://author.xiangru.uk/books/nextjs)**

- Kindle (English): https://www.amazon.com/dp/B0HKLXF1VQ
- Kindle (日本語): https://www.amazon.co.jp/dp/B0HFTPKRLG
- Kindle（繁體中文）: https://www.amazon.com/dp/B0H32SXR49
- Paperback (English): https://www.amazon.com/dp/B0HSPF7JX4
- Paperback (日本語): https://www.amazon.co.jp/dp/B0HSPGGNGV

English | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | [Español](README.es.md)

## About This Book

*Next.js from Basics to Project Practice* is an application-driven, hands-on guide to full-stack development with Next.js that takes you from your first line of code to independently delivering enterprise-grade web applications. Its 42 chapters are organized into four volumes: the fundamentals volume covers App Router architecture, pages and components, link navigation, the styling system, image and font optimization, prerendering and hydration, and layout templates; the routing and rendering volume goes deep into dynamic routes and generateStaticParams, route groups, parallel and intercepting routes, middleware, server and client components, caching strategies, the use cache directive, revalidation, and Server Actions; the third volume fills in the full-stack essentials such as forms, Route Handlers, and error and loading boundaries; and the fourth volume moves into two real-world case studies and a testing wrap-up, covering SSO login, multi-tenant identity, the RBAC permission matrix, the OAuth authorization code flow, vitest testing strategies, and a full-book architecture review.

Tech stack and versions: built on Next.js 15.x (App Router) and React 19.x, TypeScript in strict mode, together with Tailwind CSS 4, Drizzle ORM 0.36.x with PostgreSQL, Zustand 5, and Vitest 2, running on Node.js 20 LTS. The case-study volume runs through two real projects: a construction engineering laboratory management system and a SaaS multi-tenant multi-app identity platform.

Target audience: front-end developers with a foundation in HTML/CSS/JavaScript and a basic understanding of React. After finishing the book, you will be able to independently build enterprise-grade full-stack applications with features such as authentication (SSO/OAuth), databases, and multi-tenant permissions, and you will master the complete flow from project initialization to production deployment.

## What Makes This Book Different

**First, application-driven writing.** Every chapter has a clear application goal and emphasizes "what you will be able to deliver by the end of this chapter." It gives a complete solution around a real application scenario rather than a list of features.

**Second, decision-oriented content.** Every chapter includes a decision framework section that explains "which option to choose in which scenario": the trade-offs between App Router and Pages Router, the applicable boundaries of SSR/SSG/ISR, and how to divide server components from client components.

**Third, production-grade runnable code.** All code is complete, runnable project code — no pseudocode; the case-study volume runs through two real, cloneable, runnable repositories, and every knowledge point comes with a hands-on exercise.

**Fourth, current versions and comprehensive topics.** Written for Next.js 15.x and React 19.x, it covers new features such as App Router, Server Components, Server Actions, the use cache directive, and Partial Prerendering, and extends into engineering topics such as SSO, multi-tenant RBAC, and testing strategy.

## Case Repositories

| Repository | Description |
| :--- | :--- |
| [lab-management-system-nextjs](https://github.com/zcqiand/lab-management-system-nextjs) @ v0.3.86-20260926 | Construction engineering laboratory management system: Next.js 15.x (App Router) + React 19.x + TypeScript 5.6.x strict + Drizzle ORM 0.36.x (postgres-js / PostgreSQL) + Zustand 5.x + Tailwind CSS 4.x + Vitest 2.x, Node 20 LTS |
| [saas-identity-platform-nextjs](https://github.com/zcqiand/saas-identity-platform-nextjs) @ v0.7.69-20260926 | SaaS multi-tenant multi-app identity platform: Next.js 15.x (App Router) + React 19.x + TypeScript 5.6.x strict + Drizzle ORM 0.36.x (pg-core / PostgreSQL) + Zustand 5.x + Tailwind CSS 4.x + Vitest 2.x, Node 20 LTS |

> The companion case repositories are standalone runnable projects with frozen tags, full tests, and CI — clone and run.

## About the Code Listings

All code listings in this book are collected in this directory and correspond to the "代码清单 N-M" (Listing N-M) caption blocks in the manuscript.

### Environment

```bash
# The code listings in this book are mainly TSX/TypeScript, mostly page and component files inside a Next.js project; Node.js 20 LTS and npm are required
# Install dependencies in the case repository (or in a project created with create-next-app)
npm install
# Place the listing into the corresponding route or component, then start the development server to compile and run
npm run dev
```

### Directory Structure

```
src/
├── 代码清单1-* … 代码清单41-*   # Chapters 1-41, 366 listing files in total (named 「代码清单N-M_ 描述.扩展名」, i.e. ListingN-M_description.ext)
└── extracted_code_manifest.json   # Index of all listings (title/lang/chapter_file/line/extracted_file/source)
```

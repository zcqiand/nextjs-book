# Next.js von den Grundlagen bis zur Projektpraxis - Codelistings

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | Deutsch | [Español](README.es.md)

## Über dieses Buch

»Next.js von den Grundlagen bis zur Projektpraxis« ist ein anwendungsgetriebenes Praxisbuch zur Full-Stack-Entwicklung mit Next.js, das Sie von der ersten Codezeile bis zur eigenständigen Auslieferung unternehmensfähiger Webanwendungen begleitet. Das Buch umfasst 42 Kapitel in vier Bänden: Der Grundlagenband behandelt die App-Router-Architektur, Seiten und Komponenten, Link-Navigation, das Styling-System, Bild- und Schriftoptimierung, Prerendering und Hydration sowie Layout-Vorlagen. Der Band zu Routing und Rendering vertieft dynamische Routen und generateStaticParams, Routengruppen, parallele und abfangende Routen, Middleware, Server- und Client-Komponenten, Caching-Strategien, die use-cache-Direktive, Revalidierungsmechanismen und Server Actions. Der dritte Band ergänzt die Full-Stack-Grundlagen wie Formulare, Route Handlers sowie Fehler- und Ladegrenzen. Der vierte Band widmet sich zwei Praxisprojekten und dem Testabschluss und deckt SSO-Login, Mandantenfähigkeit, die RBAC-Berechtigungsmatrix, den OAuth-Autorisierungscode-Flow, Vitest-Teststrategien und eine Architekturrückschau über das gesamte Buch ab.

Technologie-Stack und Versionen: basiert auf Next.js 15.x (App Router) und React 19.x, TypeScript im Strict-Modus, zusammen mit Tailwind CSS 4, Drizzle ORM 0.36.x für PostgreSQL, Zustand 5 und Vitest 2; die Laufzeitumgebung ist Node.js 20 LTS. Der Praxisteil führt durch zwei echte Projekte – ein Laborverwaltungssystem für das Bauwesen und eine SaaS-Identitätsplattform für mehrere Mandanten und Anwendungen.

Zielgruppe: Frontend-Entwickler mit Grundkenntnissen in HTML/CSS/JavaScript und einem Verständnis der React-Grundbegriffe. Nach dem Buch können Sie eigenständig unternehmensfähige Full-Stack-Anwendungen mit Authentifizierung (SSO/OAuth), Datenbank und mandantenfähigen Berechtigungen bauen und beherrschen den gesamten Ablauf von der Projektinitialisierung bis zur Produktionsbereitstellung.

## Merkmale dieses Buchs

**Erstens: anwendungsgetriebenes Schreiben.** Jedes Kapitel hat ein klares Anwendungsziel und betont die Frage »Was können Sie am Ende dieses Kapitels liefern?«. Es bietet eine vollständige Lösung für ein reales Anwendungsszenario statt einer Aufzählung von Funktionen.

**Zweitens: entscheidungsorientierte Inhalte.** Jedes Kapitel enthält einen Abschnitt zum Entscheidungsrahmen, der erklärt, »welche Option in welchem Szenario zu wählen ist« – die Abwägung zwischen App Router und Pages Router, die Einsatzgrenzen von SSR/SSG/ISR und die Trennung von Server- und Client-Komponenten.

**Drittens: produktionsreifer, lauffähiger Code.** Der gesamte Code ist vollständiger, lauffähiger Projektcode – kein Pseudocode. Der Praxisteil führt durch zwei echte, klonbare und lauffähige Repositories, und jeder Lernpunkt ist mit einer praktischen Übung versehen.

**Viertens: aktuelle Versionen, breite Themen.** Geschrieben für Next.js 15.x und React 19.x, behandelt das Buch neue Funktionen wie App Router, Server Components, Server Actions, die use-cache-Direktive und Partial Prerendering und reicht bis zu Engineering-Themen wie SSO, mandantenfähiges RBAC und Teststrategien.

## Fall-Repositories

| Repository | Beschreibung |
| :--- | :--- |
| [lab-management-system-nextjs](https://github.com/zcqiand/lab-management-system-nextjs) @ v0.3.86-20260926 | Laborverwaltungssystem für das Bauwesen: Next.js 15.x (App Router) + React 19.x + TypeScript 5.6.x strict + Drizzle ORM 0.36.x (postgres-js / PostgreSQL) + Zustand 5.x + Tailwind CSS 4.x + Vitest 2.x, Node 20 LTS |
| [saas-identity-platform-nextjs](https://github.com/zcqiand/saas-identity-platform-nextjs) @ v0.7.69-20260926 | SaaS-Identitätsplattform für mehrere Mandanten und Anwendungen: Next.js 15.x (App Router) + React 19.x + TypeScript 5.6.x strict + Drizzle ORM 0.36.x (pg-core / PostgreSQL) + Zustand 5.x + Tailwind CSS 4.x + Vitest 2.x, Node 20 LTS |

> Die begleitenden Fall-Repositories sind eigenständig lauffähige Projekte mit eingefrorenen Tags, vollständigen Tests und CI – klonen und sofort starten.

## Zu den Codelistings

Alle Codelistings dieses Buchs sind in diesem Verzeichnis gesammelt und entsprechen den Überschriftenblöcken "代码清单 N-M" (Listing N-M) im Manuskript.

### Laufzeitumgebung

```bash
# Die Codelistings dieses Buchs sind überwiegend TSX/TypeScript, meist Seiten- und Komponentendateien in einem Next.js-Projekt; erforderlich sind Node.js 20 LTS und npm
# Abhängigkeiten im Verzeichnis des Fall-Repositories (oder eines mit create-next-app erstellten Projekts) installieren
npm install
# Listing in die entsprechende Route bzw. Komponente einfügen und dann den Entwicklungsserver starten, um zu kompilieren und auszuführen
npm run dev
```

### Verzeichnisstruktur

```
src/
├── 代码清单1-* … 代码清单41-*   # Kapitel 1-41, insgesamt 366 Listing-Dateien (Benennung „代码清单N-M_ 描述.扩展名“, d. h. ListingN-M_description.ext)
└── extracted_code_manifest.json   # Index aller Listings (title/lang/chapter_file/line/extracted_file/source)
```

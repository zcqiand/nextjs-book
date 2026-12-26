# Next.js desde los fundamentos hasta la práctica de proyectos - Listados de código

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | Español

## Sobre este libro

*Next.js desde los fundamentos hasta la práctica de proyectos* es un libro práctico de desarrollo full stack con Next.js orientado a aplicaciones («application-driven»), que te lleva desde escribir la primera línea de código hasta entregar de forma autónoma aplicaciones web de nivel empresarial. Sus 42 capítulos se organizan en cuatro volúmenes: el primer volumen, de fundamentos, cubre la arquitectura App Router, páginas y componentes, navegación con enlaces, el sistema de estilos, optimización de imágenes y fuentes, prerenderizado e hidratación y plantillas de diseño; el segundo, de routing y renderizado avanzados, profundiza en rutas dinámicas y generateStaticParams, grupos de rutas, rutas paralelas e interceptadas, middleware, componentes de servidor y de cliente, estrategias de caché, la directiva use cache, mecanismos de revalidación y Server Actions; el tercer volumen completa los fundamentos full stack como formularios, Route Handlers y límites de error y carga; y el cuarto entra en dos casos prácticos y el cierre de pruebas, y abarca el inicio de sesión SSO, la identidad multiinquilino, la matriz de permisos RBAC, el flujo de código de autorización OAuth, las estrategias de pruebas con vitest y la revisión de la arquitectura de todo el libro.

Tecnologías y versiones: basado en Next.js 15.x (App Router) y React 19.x, con TypeScript en modo strict, junto con Tailwind CSS 4, Drizzle ORM 0.36.x conectado a PostgreSQL, Zustand 5 y Vitest 2; el entorno de ejecución es Node.js 20 LTS. La parte de casos recorre dos proyectos reales: un sistema de gestión de laboratorios de ingeniería civil y una plataforma de identidad SaaS multiinquilino y multiaplicación.

Público objetivo: desarrolladores frontend con conocimientos básicos de HTML/CSS/JavaScript y nociones de React. Al terminar el libro podrás construir de forma autónoma aplicaciones full stack de nivel empresarial con autenticación (SSO/OAuth), base de datos y permisos multiinquilino, y dominarás el flujo completo desde la inicialización del proyecto hasta el despliegue en producción.

## Características del libro

**Primero, escritura orientada a aplicaciones.** Cada capítulo tiene un objetivo de aplicación claro y hace hincapié en «qué podrás entregar al terminar este capítulo»; ofrece una solución completa en torno a un escenario real en lugar de una lista de funcionalidades.

**Segundo, contenido orientado a decisiones.** Cada capítulo incluye una sección de marco de decisión que explica «qué opción elegir en cada escenario»: la disyuntiva entre App Router y Pages Router, los límites de aplicación de SSR/SSG/ISR y la división entre componentes de servidor y de cliente.

**Tercero, código de nivel productivo y ejecutable.** Todo el código es código de proyecto completo y ejecutable, sin pseudocódigo; la parte de casos recorre dos repositorios reales, clonables y ejecutables, y cada punto de conocimiento incluye un ejercicio práctico.

**Cuarto, versiones actuales y temas completos.** Escrito para Next.js 15.x y React 19.x, cubre novedades como App Router, Server Components, Server Actions, la directiva use cache y Partial Prerendering, y se extiende a temas de ingeniería como SSO, RBAC multiinquilino y estrategias de pruebas.

## Repositorios de ejemplo

| Repositorio | Descripción |
| :--- | :--- |
| [lab-management-system-nextjs](https://github.com/zcqiand/lab-management-system-nextjs) @ v0.3.86-20260926 | Sistema de gestión de laboratorios de ingeniería civil: Next.js 15.x (App Router) + React 19.x + TypeScript 5.6.x strict + Drizzle ORM 0.36.x (postgres-js / PostgreSQL) + Zustand 5.x + Tailwind CSS 4.x + Vitest 2.x, Node 20 LTS |
| [saas-identity-platform-nextjs](https://github.com/zcqiand/saas-identity-platform-nextjs) @ v0.7.69-20260926 | Plataforma de identidad SaaS multiinquilino y multiaplicación: Next.js 15.x (App Router) + React 19.x + TypeScript 5.6.x strict + Drizzle ORM 0.36.x (pg-core / PostgreSQL) + Zustand 5.x + Tailwind CSS 4.x + Vitest 2.x, Node 20 LTS |

> Los repositorios de ejemplo que acompañan al libro son proyectos independientes y ejecutables, con etiquetas congeladas, pruebas completas y CI: clónalos y ejecútalos.

## Sobre los listados de código

Todos los listados de código del libro están recopilados en este directorio y corresponden a los bloques de título "代码清单 N-M" (Listado N-M) del manuscrito.

### Entorno de ejecución

```bash
# Los listados de código de este libro son principalmente TSX/TypeScript, en su mayoría archivos de páginas y componentes dentro de un proyecto Next.js; se requieren Node.js 20 LTS y npm
# Instala las dependencias en el directorio del repositorio de ejemplo (o en un proyecto nuevo creado con create-next-app)
npm install
# Coloca cada listado en la ruta o el componente correspondiente y arranca el servidor de desarrollo para compilar y ejecutar
npm run dev
```

### Estructura de directorios

```
src/
├── 代码清单1-* … 代码清单41-*   # Capítulos 1-41, 366 archivos de listado en total (nomenclatura «代码清单N-M_ 描述.扩展名», es decir, ListingN-M_description.ext)
└── extracted_code_manifest.json   # Índice de todos los listados (title/lang/chapter_file/line/extracted_file/source)
```

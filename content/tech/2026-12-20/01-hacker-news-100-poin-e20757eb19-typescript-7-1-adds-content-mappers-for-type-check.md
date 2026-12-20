---
id: e20757eb19
title: TypeScript 7.1 adds Content Mappers for type-checking .sql and .vue imports
original_title: TypeScript's new Content Mapper API is a big deal
url: https://colinhacks.com/essays/typescript-content-mappers
source: Hacker News (100+ points)
kind: community
section: languages-and-tools
date: "2026-12-20"
published_at: "2026-12-20T07:48:49.000Z"
authors:
  - colinmcd
comments: https://news.ycombinator.com/item?id=50974454
tags:
  - typescript
  - compilers
  - plugins
  - type-safety
  - dev-tools
  - community
why_read: >-
  The original shows the config wiring, worked examples of typed .sql, .toml and .vue imports, and
  the diagnostics and span-mapping behaviour in an editor.
rank: 1
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

TypeScript 7.1 includes Content Mappers, a first-party plugin system built into the compiler. Projects can import .sql, .toml and .vue files directly from .ts code and get full type information. Mappers are registered in tsconfig.json; the package declares a launch command and its file extensions in its own package.json. tsc and the editor talk to the mapper over JSON-RPC on stdio, sending file contents and receiving a virtual TypeScript module. Types update on save, with no .d.ts files on disk and no background watcher.

This removes a decade of workarounds. Until now the compiler only understood .ts, .js and .json, so teams ran codegen watchers such as prisma generate and graphql-codegen, or wrapper compilers like vue-tsc and svelte-check. TypeScript 7's move to Go broke the JS monkey-patching those wrappers relied on. Content Mappers give frameworks a supported path into stock tsc, and give everyone else typed imports of SQL, config and schema files without generated code.

Two features make editing feel native. Diagnostics let a mapper surface a bad SQL column as a normal tsc error at the right line and column. Span mappings tie virtual TypeScript ranges back to the original file, so hover, go-to-definition and rename work inside .vue or .sql files without a dedicated language server like Volar. Because mappers execute external code, CLI runs require --runExternalCode and VS Code gates them behind workspace trust.

Content Mappers only cover type checking. tsc will not emit JavaScript for mapped files, so you still need a bundler plugin such as Vite or webpack, or a Node --import loader, at runtime. The stdio protocol does mean a mapper need not be JavaScript; it can shell out to Rust or Go, or talk to a live database.

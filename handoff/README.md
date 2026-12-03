# Handoff do twig

## Escopo

Monorepo dos frontends da Pitaiya: o app web (integrações, configurações e débitos técnicos) e o app desktop (grafo de serviços e documentação).

## Decisões

O desenho completo está em [docs/architecture.md](../docs/architecture.md). O essencial:

- pnpm + Turborepo; nada publicado no npm.
- Feature nasce no app e vira pacote no segundo uso.
- React, Vite, TanStack Router e Query, shadcn/ui, Tailwind, i18n em português e inglês.
- Login obrigatório com Firebase; organizações e papéis no `ms-provider`.
- APIs descritas em OpenAPI no `contracts`.
- O desktop edita só o conteúdo dos documentos, nunca metadados.

## Estado

Só o scaffold do electron-vite, na raiz, ainda com npm. A próxima etapa é a fundação do monorepo, que começa quando a pessoa dona do repo pedir.

## Onde começar

[docs/architecture.md](../docs/architecture.md), seções "Ordem de construção" e "A validar na montagem".

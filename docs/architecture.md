# Arquitetura do twig

Decidida em uma entrevista de desenho em 2026-12-02. **Nada disto está implementado:** o repo ainda tem o scaffold do electron-vite.

## Produto

O `twig` é o monorepo dos dois frontends da Pitaiya.

| App | Para quê |
| --- | --- |
| web | integrações, configurações e débitos técnicos |
| desktop | leitura do grafo de serviços, visualização e edição da documentação |

Tudo no produto exige login. Uma landing page pública pode vir depois, como outro app (`apps/site`), sem mudar este desenho.

## Monorepo

pnpm + Turborepo. Os pacotes são consumidos dentro do repo e **não** são publicados no npm.

```
apps/
  web/                React SPA com Vite
    src/features/
  desktop/            Electron (electron-vite)
    src/main/  src/preload/
    src/renderer/features/
packages/
  ui/                 componentes e tema, com o Storybook
  feature-auth/       login, usado pelos dois apps
  api-client/         clientes gerados dos OpenAPI, com respostas falsas (MSW)
  config/             TypeScript, ESLint e Prettier compartilhados
```

A transformação de documentos em grafo fica em um pacote próprio, puro e testado, que o leitor local e o servidor alimentam.

### Onde mora uma feature

Nasce dentro do app. Vai para `packages/feature-<nome>` quando o segundo app precisar dela.

```
features/<nome>/
  api/          chamadas e hooks do Query
  components/   componentes só desta feature
  hooks/
  model/        tipos, validação e regras puras
  locales/      pt-BR.json e en.json
  index.ts      única porta de entrada
```

Pastas vazias não são criadas. As rotas ficam no app e apenas montam features.

### Regras de importação (cobradas pelo lint)

| Quem | Pode importar | Não pode |
| --- | --- | --- |
| app | pacotes | o outro app |
| pacote de feature | `ui` e pacotes de base | apps e outras features |
| `ui` | só utilitários | features e chamadas de API |
| feature dentro do app | pacotes | o interior de outra feature do mesmo app |

## Pilha

| Tema | Escolha |
| --- | --- |
| Rotas | TanStack Router |
| Dados do servidor | TanStack Query, nunca copiados para um store |
| Filtros e paginação | na URL |
| Estado global do app | Zustand, só quando precisar |
| Componentes | shadcn/ui com Tailwind CSS |
| Formulários | React Hook Form com Zod |
| Idiomas | react-i18next, português e inglês |
| Editor | Milkdown (visual) |
| Grafo | React Flow, com posições calculadas pelo ELK |

## Tema

Começa neutro. A identidade vem em uma leva posterior, com referência no gitbybit: ar de desenho animado e cores dessaturadas. Para isso ser barato, cor, fonte, raio de borda, espessura de contorno e sombra vêm **sempre** de variáveis do tema, com modo claro e escuro.

## Padrão de código

- TypeScript `strict`, sem `any`, uma só versão no repo (a que o typescript-eslint suportar oficialmente na montagem).
- ESLint + Prettier.
- Arquivos em `kebab-case`; componentes em `PascalCase`; hooks `useAlgo`; o resto em `camelCase`.
- Exportações nomeadas, sem `export default` (salvo exigência de ferramenta).
- Pacote e feature só são acessados pelo `index.ts`, sem `export *`.
- Entrada externa (formulários, IPC, arquivos locais) é validada com Zod na borda.
- Código e commits em inglês; textos da interface pelos arquivos de tradução.

## Contas e autenticação

- Pessoas entram com **e-mail e senha pelo Firebase Auth**.
- Organizações, membros e papéis ficam no **`ms-provider`**, que confere o token do Firebase. Os outros serviços conferem o token e perguntam ao provider o que a pessoa pode fazer.
- Papéis iniciais: dono (convida, instala o observer, mexe em integrações) e membro. Uma pessoa pode estar em várias organizações.
- O token administrativo do `ms-provider` nunca vai para o navegador.
- Web: sessão do SDK do Firebase, com CSP rígida. Desktop: sessão lembrada por **7 dias** sem conexão; com conexão, conferida a cada abertura. Essa trava protege o uso do app e os dados do servidor, não os arquivos no disco.

## APIs

Os apps chamam os serviços diretamente. Os arquivos **OpenAPI ficam no `contracts`**, e o `api-client` é gerado deles. Código gerado não é editado à mão. Enquanto um serviço não existe, as telas usam respostas falsas (MSW).

## Desktop

O app lê repos locais e o grafo da organização (do `ms-context-manager`) e **edita apenas o conteúdo** dos documentos. Não edita metadados (`service.yaml` e frontmatter), que são assunto do `sdk-writer`; isso pode vir depois. O app não faz commit nem push.

```
processo principal:  escolhe pasta, lê e grava arquivos, valida com os schemas do contracts
        │  IPC tipado, com poucas operações nomeadas
renderer:            recebe documentos e grafo prontos, sem acesso a disco ou Node
```

O `sandbox` do Electron fica ligado. Markdown de um repo é conteúdo não confiável: nada de HTML executado.

### Editor

O risco de um editor visual é reescrever o Markdown e sujar o diff do cliente. São requisitos:

- só o texto abaixo do frontmatter muda; o cabeçalho volta byte a byte;
- só os blocos editados são reescritos;
- o que o editor não entende permanece intacto, como bloco de código;
- blocos `<!-- pitaiya:begin id -->` ficam travados;
- há alternância para o modo texto;
- salvar é explícito, e uma mudança no disco desde a abertura é mostrada em vez de sobrescrita;
- um teste de ida e volta com documentos reais exige resultado idêntico.

A preservação por blocos é trabalho nosso. Por isso há um **protótipo antes das telas**.

### Grafo

A visão padrão mostra só serviços e dependências. Selecionar um serviço abre os documentos dele e destaca a vizinhança. Há filtros por criticidade e tipo de relação e busca. Uma referência quebrada aparece como nó apagado.

## Testes e CI

| Camada | Ferramenta |
| --- | --- |
| regras puras | Vitest |
| componentes e features | Vitest, Testing Library e MSW |
| componentes do `ui` | Storybook, com checagem de acessibilidade |
| ponta a ponta | Playwright, na web e no Electron, nos fluxos essenciais |

Cada PR exige formatação, lint, tipos, testes com cobertura mínima de 80% nos pacotes e nas pastas `model/`, cliente de API atualizado, traduções completas nos dois idiomas, build dos apps e ponta a ponta. Sem comparação de imagens por enquanto.

## Entrega

- Web na Cloudflare, com prévia por PR, staging e produção, cada ambiente com seu projeto no Firebase.
- Desktop para **Windows e Linux**, por GitHub Releases, com atualização automática. Instaladores só em releases.
- Assinatura de código fica para depois, antes de entregar a clientes. macOS entra junto com a conta de desenvolvedor Apple.

## Ordem de construção

| Etapa | Entrega | Depende de |
| --- | --- | --- |
| 1. Fundação | monorepo, configurações e CI; o scaffold vai para `apps/desktop` preservando o histórico; nasce o `apps/web` | |
| 2. Design system | `ui` com tema neutro, Storybook e i18n | 1 |
| 3. Protótipo do editor | ida e volta de documentos reais | 1 |
| 4. Desktop lê | repos locais, documentos e grafo | 2 |
| 5. Desktop edita | editor com as proteções | 3 e 4 |
| 6. Contas | Firebase, organizações e convites | 2; projeto no Firebase criado pela pessoa dona do repo |
| 7. Web | débitos e integrações | 6 |
| 8. Grafo do servidor | grafo da organização no desktop | `ms-context-manager` |

Até a etapa 6 o login fica atrás de uma interface com uma versão falsa de desenvolvimento, e nada é publicado.

## A validar na montagem

- electron-builder com pnpm: gerar um instalador logo na etapa 1.
- Versão do TypeScript suportada pelo typescript-eslint.
- Milkdown com preservação por blocos (etapa 3).

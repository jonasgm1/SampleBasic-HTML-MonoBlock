# Repository agent instructions

## GitHub Actions / CI policy

- Do not add, restore, generate, or enable GitHub Actions workflows under `.github/workflows/*.yml` or `.github/workflows/*.yaml`.
- Do not add CI, CD, scheduled Actions, release Actions, deploy Actions, quality-gate Actions, or other GitHub-hosted workflow automation unless the repository owner explicitly requests it in the current task.
- Run lint, tests, builds, audits, packaging, and release validation locally instead of GitHub Actions.
- PRs should record the local validation commands and results when relevant.
- This restriction is intentional to avoid consuming the account's GitHub Actions minutes quota.
- Keep `.github/workflows/` free of executable YAML workflow files. Do not remove or weaken this policy without explicit owner approval.

## GitHub Actions: proibido

- Não use GitHub Actions neste repositório: não crie, não reative e não altere arquivos em `.github/workflows/`, nem para CI, deploy, testes, capturas de tela ou tarefas agendadas. Os workflows consumiram toda a cota gratuita do dono e foram removidos em 06/12/2026.
- Rode testes, builds e verificações localmente.
- O GitHub Actions está desligado nas configurações do repositório. Não religue.

## Template MonoBlock: regras para editar o `index.html`

O `index.html` é um template de arquivo único (HTML + CSS + JS). O `README.md` explica cada decisão. Ao editar:

1. **Tokens:** use apenas as variáveis de `@layer tokens` (`var(--cor-*)`, `var(--esp-*)`, `var(--texto-*)`, `var(--raio)`...). Nada de hex ou px soltos em componentes. Nova cor? Crie o token nos **dois** temas (claro e escuro) com contraste WCAG AA.
2. **Camadas:** o CSS novo vai na `@layer` certa (`tokens, reset, base, layout, components, utilities`). Não use `!important` (exceto no reset de movimento e em `.visually-hidden`).
3. **BEM:** componentes seguem `bloco__elemento--modificador`. Prefira as primitivas `.container`, `.stack`, `.cluster`, `.grid-auto` e `.section` antes de criar CSS novo.
4. **Blocos:** cada seção fica entre `<!-- ┌─ BLOCO: nome ... -->` e `<!-- └─ /BLOCO: nome ... -->`. Seções usam `<section aria-labelledby="id-do-h2">`. Um único `<h1>` por página; títulos em ordem.
5. **Semântica:** `<button>` para ações, `<a href>` para navegação, `<label for>` em todo campo, `alt` em imagens informativas, `aria-hidden="true"` em SVGs decorativos. ARIA só quando o HTML nativo não resolve.
6. **JavaScript:** ligue comportamento por `data-js="..."`, nunca por classe. Cada comportamento é um módulo com `init()` que retorna cedo se o elemento não existir, registrado na lista do final do script.
7. **Progressive enhancement:** a página deve continuar utilizável sem JavaScript.
8. **Sem dependências:** sem frameworks, bibliotecas, CDNs ou etapa de build.
9. **Comentários:** explique o "POR QUÊ" de decisões não óbvias, em português.
10. **Validação local:** abra no navegador, teste só com teclado, no celular (DevTools) e nos dois temas; rode o W3C Validator e o Lighthouse. Nunca via GitHub Actions.
11. Ao criar ou remover um bloco, atualize o mapa do arquivo e o catálogo de blocos no `README.md`.

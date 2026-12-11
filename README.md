# MonoBlock: template HTML de arquivo único

> **Um arquivo. Zero dependências. Tudo explicado.**
> Um template de página (landing page) em **HTML, CSS e JavaScript puros, dentro de um único `index.html`**, organizado em **blocos reaproveitáveis**, acessível, responsivo, com tema claro e escuro. Cada decisão vem comentada no código e explicada aqui, com o **porquê**, o **motivo de UX/design** e **referências** (W3Schools, MDN, W3C e sites de webdesign) para você estudar.

Projeto open source para **desenvolvedores júnior**, **estudantes** e **assistentes de IA** que precisam de uma base sólida e consistente.

---

## Sumário

1. [O que é "monoblock"?](#1-o-que-é-monoblock)
2. [Comece em 5 minutos](#2-comece-em-5-minutos)
3. [Mapa do arquivo](#3-mapa-do-arquivo)
4. [O design pattern: 6 regras](#4-o-design-pattern-6-regras)
5. [Passo a passo do HTML](#5-passo-a-passo-do-html)
6. [Passo a passo do CSS](#6-passo-a-passo-do-css)
7. [Passo a passo do JavaScript](#7-passo-a-passo-do-javascript)
8. [Decisões de UX e design (e as leis por trás delas)](#8-decisões-de-ux-e-design)
9. [Acessibilidade: checklist](#9-acessibilidade-checklist)
10. [Receitas: criar, remover e personalizar blocos](#10-receitas)
11. [Usando com IA](#11-usando-com-ia)
12. [Antes de publicar: validação e publicação](#12-antes-de-publicar)
13. [Antes e depois: aprendendo com o exemplo antigo](#13-antes-e-depois)
14. [Referências para estudar](#14-referências-para-estudar)
15. [Glossário](#15-glossário)
16. [Como contribuir e licença](#16-como-contribuir-e-licença)

---

## 1. O que é "monoblock"?

**Mono** (um) + **block** (bloco): o site inteiro em **um arquivo**, dividido internamente em **blocos** independentes.

| Vantagem | Por quê importa |
|---|---|
| Abre com dois cliques | Não precisa de Node, npm, build nem servidor. Funciona até com `file://`. |
| Fácil de entender | HTML, CSS e JS lado a lado: você vê como as três linguagens se conectam. |
| Fácil de publicar | Basta enviar um arquivo para qualquer hospedagem estática. |
| Ótimo para IA | Um assistente lê o contexto inteiro de uma vez e segue os padrões já existentes. |

**Quando NÃO usar:** sites com muitas páginas, times grandes ou CSS/JS que passam de ~1.500 linhas. Nesse caso, separe em `styles.css` e `script.js`. O arquivo já está organizado em camadas para facilitar essa separação (veja a [receita](#separar-em-arquivos-quando-o-projeto-crescer)).

---

## 2. Comece em 5 minutos

1. **Baixe ou clone** o repositório:
   ```bash
   git clone https://github.com/jonasgm1/SampleBasic-HTML-MonoBlock.git
   ```
2. **Abra o `index.html`** no navegador (clique duplo). Aperte `Tab` logo ao abrir: aparece o link "Pular para o conteúdo".
3. **Abra o mesmo arquivo no editor** (recomendado: [VS Code](https://code.visualstudio.com/) com a extensão *Live Server*, que recarrega a página sozinha ao salvar).
4. **Troque a marca:** edite as variáveis em `@layer tokens` (cores, fontes, raios).
5. **Troque o conteúdo:** procure no código por `BLOCO:` e edite, apague ou duplique os blocos.
6. **Valide e publique** (seção [12](#12-antes-de-publicar)).

> **Dica:** use o DevTools do navegador (`F12`). Na aba *Elements* você vê o HTML e o CSS aplicado; na aba *Console*, os erros de JS. Guia: [Chrome DevTools](https://developer.chrome.com/docs/devtools/overview).

---

## 3. Mapa do arquivo

```
index.html
│
├── <head>                         1. METADADOS
│   ├── charset, viewport, title, description, Open Graph
│   ├── color-scheme, theme-color, favicon (SVG embutido)
│   ├── <script> mínimo            → classe .js + tema salvo (evita "piscar")
│   └── <style>                    2. CSS EM CAMADAS
│       ├── @layer tokens          → variáveis de design (cores, fontes, espaços)
│       ├── @layer reset           → zera diferenças entre navegadores
│       ├── @layer base            → estilo das tags puras (body, h1, a...)
│       ├── @layer layout          → primitivas: .container .stack .cluster .grid-auto .section
│       ├── @layer components      → .btn .card .nav .hero .faq .form ... (BEM)
│       └── @layer utilities       → .visually-hidden .text-center .list-reset
│
├── <body>                         3. BLOCOS
│   ├── BLOCO: skip-link
│   ├── BLOCO: site-header         → logo, <nav>, botão de tema, botão de menu
│   ├── <main id="conteudo">
│   │   ├── BLOCO: hero            → título, proposta de valor, CTAs
│   │   ├── BLOCO: features        → grade de cards
│   │   ├── BLOCO: steps           → passo a passo numerado
│   │   ├── BLOCO: testimonial     → depoimento (prova social)
│   │   ├── BLOCO: faq             → acordeão nativo <details>
│   │   ├── BLOCO: contact         → formulário acessível com validação
│   │   └── BLOCO: cta             → chamada final
│   ├── BLOCO: site-footer
│   └── <script>                   4. JAVASCRIPT
│       └── módulos: Tema, Menu, LinkAtivo, Formulario, Ano
```

Cada bloco começa e termina com um comentário bem visível:

```html
<!-- ┌─ BLOCO: hero ───────────────┐ -->
<section class="hero" ...> ... </section>
<!-- └─ /BLOCO: hero ──────────────┘ -->
```

**Por quê?** Fica fácil achar (`Ctrl+F` → `BLOCO:`), copiar o bloco inteiro sem esquecer a tag de fechamento e explicar a uma IA qual parte mudar.

---

## 4. O design pattern: 6 regras

Seguir estas regras é o que mantém o template organizado quando ele cresce. Elas valem para pessoas **e** para IAs.

### Regra 1: Tokens primeiro (Design Tokens)
Nenhum valor visual "solto". Use `var(--cor-primaria)`, nunca `#4338ca`; use `var(--esp-4)`, nunca `17px`.
**Por quê:** muda-se a marca inteira em um só lugar, e a consistência visual vem de graça.
📚 [W3Schools: CSS Variables](https://www.w3schools.com/css/css3_variables.asp) · [MDN: Custom properties](https://developer.mozilla.org/pt-BR/docs/Web/CSS/Using_CSS_custom_properties) · [Design Tokens (W3C Community Group)](https://www.designtokens.org/)

### Regra 2: CSS em camadas (`@layer`)
A ordem `tokens → reset → base → layout → components → utilities` decide quem vence um conflito, não a especificidade do seletor.
**Por quê:** acaba com a "guerra de `!important`". Um utilitário como `.text-center` sempre vence um componente, porque está em uma camada posterior.
📚 [MDN: @layer](https://developer.mozilla.org/pt-BR/docs/Web/CSS/@layer) · [CSS-Tricks: Cascade Layers](https://css-tricks.com/css-cascade-layers/)

### Regra 3: Nomes BEM nos componentes
`bloco__elemento--modificador` → `.card`, `.card__title`, `.btn--secondary`.
**Por quê:** o nome mostra a qual componente a classe pertence, sem conflitos e sem aninhamentos profundos.
📚 [getbem.com](https://getbem.com/) · [CSS Guidelines (Harry Roberts)](https://cssguidelin.es/#bem-like-naming)

### Regra 4: Layout com primitivas reutilizáveis
Antes de escrever CSS novo, combine `.container`, `.stack`, `.cluster`, `.grid-auto` e `.section`.
**Por quê:** cinco peças resolvem quase todos os layouts e o CSS para de crescer a cada seção nova.
📚 [Every Layout](https://every-layout.dev/) · [CUBE CSS](https://cube.fyi/)

### Regra 5: JavaScript ligado por `data-js`, nunca por classe
```html
<button class="btn btn--ghost" data-js="menu-toggle">
```
**Por quê:** classes são do CSS. Se alguém renomear `.btn--ghost` para mudar o visual, o JS continua funcionando. Cada atributo tem uma responsabilidade.

### Regra 6: Melhoria progressiva (Progressive Enhancement)
A página funciona **sem JavaScript**: o menu aparece aberto, o FAQ abre e fecha, e o formulário usa a validação nativa. O JS só **melhora** a experiência.
**Por quê:** JS pode falhar (rede ruim, bloqueadores, erro em outro script). O conteúdo nunca deve depender dele.
📚 [MDN: Progressive Enhancement](https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement) · [GOV.UK: Building a resilient frontend](https://www.gov.uk/service-manual/technology/using-progressive-enhancement)

---

## 5. Passo a passo do HTML

### 5.1 `<!DOCTYPE html>` e `<html lang="pt-BR">`
- **O que faz:** o doctype ativa o modo padrão do navegador (sem ele, o navegador entra em *quirks mode* e imita bugs antigos). O `lang` informa o idioma.
- **Por quê:** o leitor de tela pronuncia em português, o tradutor automático funciona e o Google entende o idioma.
- 📚 [W3Schools: DOCTYPE](https://www.w3schools.com/tags/tag_doctype.asp) · [W3Schools: atributo lang](https://www.w3schools.com/tags/att_global_lang.asp)

### 5.2 O `<head>`: metadados
| Tag | Para quê | Referência |
|---|---|---|
| `<meta charset="UTF-8">` | Acentos corretos. Deve ser a **primeira** tag. | [W3Schools: charset](https://www.w3schools.com/html/html_charset.asp) |
| `<meta name="viewport">` | Sem ela, o celular exibe a página encolhida como um desktop. É a base do design responsivo. | [W3Schools: Viewport](https://www.w3schools.com/css/css_rwd_viewport.asp) |
| `<title>` | Aba, favoritos e resultado do Google. Padrão: `Página \| Marca`. | [W3Schools: title](https://www.w3schools.com/tags/tag_title.asp) |
| `<meta name="description">` | Texto abaixo do título no Google (~155 caracteres). | [W3Schools: meta](https://www.w3schools.com/tags/tag_meta.asp) |
| `og:*` (Open Graph) | O "cartão" do link no WhatsApp, LinkedIn etc. | [ogp.me](https://ogp.me/) |
| `color-scheme` | Barras de rolagem e campos nativos seguem o tema. | [MDN: color-scheme](https://developer.mozilla.org/pt-BR/docs/Web/CSS/color-scheme) |
| `theme-color` | Cor da barra do navegador no celular. | [MDN: theme-color](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta/name/theme-color) |
| `<link rel="icon">` | Favicon em SVG embutido (`data:`): nenhum arquivo extra. | [W3Schools: Favicon](https://www.w3schools.com/html/html_favicon.asp) |

📚 Visão geral: [W3Schools: HTML Head](https://www.w3schools.com/html/html_head.asp)

### 5.3 O script pequeno dentro do `<head>`
Ele faz só duas coisas, antes de a página aparecer:
1. adiciona a classe `js` no `<html>`, para o CSS saber que o JS está ativo;
2. aplica o tema salvo, evitando o **flash** de tema claro antes do escuro (FOUC).

**Por quê no `<head>`?** Se rodasse no fim da página, o visitante veria o tema errado por uma fração de segundo. **Por quê pequeno?** Script no `<head>` bloqueia a renderização: só o essencial fica ali.

### 5.4 Landmarks: o "esqueleto" semântico
```html
<a class="skip-link">   → pular para o conteúdo
<header>                → topo do site
  <nav aria-label="Principal">
<main id="conteudo">    → conteúdo único da página (só UM por página)
  <section aria-labelledby="...">  → cada bloco
<footer>                → rodapé
```
- **Por quê:** leitores de tela listam essas regiões e deixam o usuário pular direto para elas. Buscadores também entendem melhor a página. `<div>` não comunica nada; tags semânticas comunicam.
- 📚 [W3Schools: Semantic Elements](https://www.w3schools.com/html/html5_semantic_elements.asp) · [W3Schools: header](https://www.w3schools.com/tags/tag_header.asp) · [nav](https://www.w3schools.com/tags/tag_nav.asp) · [main](https://www.w3schools.com/tags/tag_main.asp) · [section](https://www.w3schools.com/tags/tag_section.asp) · [article](https://www.w3schools.com/tags/tag_article.asp) · [footer](https://www.w3schools.com/tags/tag_footer.asp) · [W3C WAI: Landmarks](https://www.w3.org/WAI/ARIA/apg/practices/landmark-regions/)

### 5.5 BLOCO: skip-link
Primeiro link da página, invisível até receber foco pelo `Tab`. Leva direto ao `<main>`.
- **Por quê (UX):** quem usa teclado ou leitor de tela não precisa passar por todos os links do menu em cada página. É exigido pela WCAG (critério 2.4.1).
- **Detalhe:** o `<main>` tem `tabindex="-1"` para poder receber o foco enviado pelo link.
- 📚 [WebAIM: Skip Navigation Links](https://webaim.org/techniques/skipnav/)

### 5.6 BLOCO: site-header
- **Logo como link para o início:** convenção que todo usuário já espera (Lei de Jakob).
- **`<nav aria-label="Principal">`:** o rótulo diferencia este menu do menu do rodapé.
- **Botões são `<button>`, não `<div onclick>`:** `<button>` já é focável, responde a Enter e Espaço e é anunciado como "botão". Uma `<div>` não faz nada disso.
- **`aria-expanded` e `aria-controls`** no botão de menu: o leitor de tela anuncia "Menu, recolhido/expandido". O CSS e o JS usam esse mesmo atributo, então há uma só fonte de verdade.
- **Ícones SVG com `aria-hidden="true"`:** são decorativos; o texto ou o `aria-label` do botão já dizem o que ele faz.
- **`position: sticky`:** o menu acompanha a rolagem sem sair do fluxo da página.
- 📚 [W3Schools: button](https://www.w3schools.com/tags/tag_button.asp) · [W3Schools: SVG](https://www.w3schools.com/graphics/svg_intro.asp) · [W3C APG: Disclosure (menu)](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/) · [MDN: aria-expanded](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-expanded)

### 5.7 BLOCO: hero
- **Um único `<h1>` por página:** é o assunto principal (acessibilidade e SEO). Depois vem `<h2>` para cada seção e `<h3>` dentro delas. **Nunca pule níveis** só pelo tamanho da fonte: tamanho é trabalho do CSS.
- **Estrutura:** etiqueta ("eyebrow") → título → texto de apoio → **uma** ação principal + uma secundária.
- **Por quê (UX):** em poucos segundos o visitante decide se fica. O hero responde "o que é?" e "o que eu faço agora?".
- **Texto do botão = verbo + resultado** ("Começar agora"), nunca "Clique aqui": o texto deve fazer sentido fora do contexto.
- **Imagem decorativa** → `aria-hidden="true"` (ou `alt=""` em `<img>`). **Imagem informativa** → `alt` descrevendo o conteúdo.
- 📚 [W3Schools: Headings](https://www.w3schools.com/html/html_headings.asp) · [W3Schools: alt](https://www.w3schools.com/tags/att_img_alt.asp) · [W3C WAI: Alt decision tree](https://www.w3.org/WAI/tutorials/images/decision-tree/) · [NN/g: Above the fold](https://www.nngroup.com/articles/scrolling-and-attention/)

### 5.8 BLOCO: features
- **`<ul>` de cards:** são itens do mesmo tipo, então o leitor de tela anuncia "lista, 6 itens" e o usuário sabe quanto conteúdo há.
- **`role="list"`:** o Safari tira a semântica de lista quando removemos os marcadores com CSS; o `role` a devolve.
- **Cada card é um `<article>`:** conteúdo que faz sentido sozinho.
- **Por quê (design):** cards em grade são fáceis de escanear (padrão de leitura em "F" e "Z"). Ícone + título curto + 1 ou 2 linhas.
- 📚 [W3Schools: Lists](https://www.w3schools.com/html/html_lists.asp) · [W3Schools: article](https://www.w3schools.com/tags/tag_article.asp) · [NN/g: F-Shaped Pattern](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/)

### 5.9 BLOCO: steps
- **`<ol>`** (lista ordenada) porque a **ordem importa**. Os números redondos vêm de um **contador CSS** (`counter-reset` / `counter-increment`), e não de texto digitado.
- **Por quê (UX):** quebrar uma tarefa em etapas curtas reduz a carga cognitiva (Lei de Miller).
- 📚 [W3Schools: ol](https://www.w3schools.com/tags/tag_ol.asp) · [W3Schools: CSS Counters](https://www.w3schools.com/css/css_counters.asp)

### 5.10 BLOCO: testimonial
- **`<figure>` + `<blockquote>` + `<figcaption>`** é a forma semântica de citar alguém e dar o crédito.
- **Por quê (UX):** prova social reduz a incerteza de quem visita. Use depoimentos **reais**, com nome e contexto.
- 📚 [W3Schools: blockquote](https://www.w3schools.com/tags/tag_blockquote.asp) · [figure](https://www.w3schools.com/tags/tag_figure.asp) · [figcaption](https://www.w3schools.com/tags/tag_figcaption.asp)

### 5.11 BLOCO: faq
- **`<details>` + `<summary>`:** acordeão **nativo**. Abre e fecha sem JS, funciona com teclado e é anunciado corretamente.
- **`name="faq"`:** nos navegadores atuais, abrir um item fecha o outro (acordeão exclusivo). Navegadores antigos ignoram o atributo sem quebrar nada.
- **Por quê (UX):** o FAQ responde objeções sem poluir a página: o usuário só abre o que interessa (divulgação progressiva).
- 📚 [W3Schools: details](https://www.w3schools.com/tags/tag_details.asp) · [summary](https://www.w3schools.com/tags/tag_summary.asp) · [NN/g: Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/)

### 5.12 BLOCO: contact (formulário)
| Decisão | Por quê |
|---|---|
| `<label for="id">` em todo campo | Clicar no texto foca o campo; o leitor de tela lê o rótulo. **Placeholder não é rótulo**: ele some quando a pessoa digita. |
| `type="email"`, `autocomplete`, `inputmode` | Teclado certo no celular e preenchimento automático (menos digitação). |
| `required`, `minlength` | Validação nativa do navegador, que funciona mesmo sem JS. |
| `aria-describedby` | Liga o campo à dica e à mensagem de erro, que são lidas junto com o rótulo. |
| `aria-invalid="true"` | Informa que o campo tem erro e serve também de gancho para o CSS. |
| Erro com cor **+** ícone **+** texto | Nunca só pela cor: daltônicos não distinguem vermelho e verde (WCAG 1.4.1). |
| `role="status"` no aviso de sucesso | O leitor de tela anuncia a mensagem sem mover o foco. |
| `method="post"` | Os dados não aparecem na URL. |
| Poucos campos | Cada campo a mais reduz a taxa de conclusão. Peça só o que vai usar. |

📚 [W3Schools: HTML Forms](https://www.w3schools.com/html/html_forms.asp) · [label](https://www.w3schools.com/tags/tag_label.asp) · [input types](https://www.w3schools.com/html/html_form_input_types.asp) · [autocomplete](https://www.w3schools.com/tags/att_input_autocomplete.asp) · [W3C WAI: Forms Tutorial](https://www.w3.org/WAI/tutorials/forms/) · [Baymard: Form Usability](https://baymard.com/blog/checkout-flow-average-form-fields) · [GOV.UK: Validation pattern](https://design-system.service.gov.uk/patterns/validation/)

> **Para enviar de verdade:** troque `action="#"` pelo endereço do seu back-end ou de um serviço de formulários, e apague o `e.preventDefault()` no módulo `Formulario` (ou envie com `fetch`, como mostra o comentário no código).

### 5.13 BLOCO: cta e BLOCO: site-footer
- **CTA final:** repete a ação principal no fim da página. Quem leu tudo já está convencido, então não precisa rolar de volta ao topo.
- **`<time>`** no rodapé deixa a data legível por máquinas; o JS atualiza o ano sozinho.
- **Segunda `<nav aria-label="Rodapé">`:** o rótulo diferencia os dois menus.
- 📚 [W3Schools: time](https://www.w3schools.com/tags/tag_time.asp) · [W3Schools: footer](https://www.w3schools.com/tags/tag_footer.asp)

---

## 6. Passo a passo do CSS

### 6.1 Tokens (`@layer tokens`)
- **Cores** com contraste testado (WCAG AA: mínimo **4.5:1** para texto normal). Teste as suas no [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/).
- **Fontes do sistema** (`system-ui`): zero download, carregamento instantâneo e visual nativo em cada aparelho. Para usar uma fonte do Google Fonts, veja a [receita](#trocar-a-fonte).
- **Tipografia fluida com `clamp(mín, ideal, máx)`:** a fonte cresce suavemente entre celular e desktop, sem media queries. Gere a sua escala em [utopia.fyi](https://utopia.fyi/).
- **Espaçamento em grade de 8px:** múltiplos fixos criam ritmo visual e o olho percebe a ordem.
- **`--largura-texto: 65ch`:** linhas de 45 a 75 caracteres são as mais confortáveis de ler.
- 📚 [W3Schools: clamp()](https://www.w3schools.com/cssref/func_clamp.php) · [W3Schools: CSS Units](https://www.w3schools.com/cssref/css_units.php) · [Butterick: Line length](https://practicaltypography.com/line-length.html) · [Material Design: 8dp grid](https://m2.material.io/design/layout/spacing-methods.html)

### 6.2 Tema claro e escuro
Três camadas de decisão:
1. **Padrão:** segue o sistema via `@media (prefers-color-scheme: dark)`.
2. **Escolha do usuário:** o botão grava `data-theme="dark"` ou `"light"` no `<html>` e no `localStorage`.
3. **`:root:not([data-theme="light"])`:** garante que a escolha "claro" vence o sistema escuro.

**Por quê (design):** no tema escuro não basta inverter as cores. A cor primária fica **mais clara** (para manter o contraste) e as sombras ficam **mais fortes**.
📚 [W3Schools: Dark mode (How To)](https://www.w3schools.com/howto/howto_js_toggle_dark_mode.asp) · [web.dev: prefers-color-scheme](https://web.dev/articles/prefers-color-scheme)

### 6.3 Reset (`@layer reset`)
- `box-sizing: border-box`: a largura passa a incluir padding e borda, o que é muito mais previsível. 📚 [W3Schools: box-sizing](https://www.w3schools.com/css/css3_box-sizing.asp)
- Imagens com `max-width: 100%` nunca estouram a tela.
- `font: inherit` nos campos de formulário (por padrão eles usam outra fonte).
- **`prefers-reduced-motion`:** desliga animações para quem pediu "menos movimento" ao sistema (pessoas com labirintite, enxaqueca ou TDAH). 📚 [web.dev: prefers-reduced-motion](https://web.dev/articles/prefers-reduced-motion)
- 📚 [Josh Comeau: A Modern CSS Reset](https://www.joshwcomeau.com/css/custom-css-reset/)

### 6.4 Base (`@layer base`)
- `line-height: 1.6` no texto e `1.15` nos títulos: texto longo precisa de respiro, títulos grandes precisam de linhas próximas.
- `text-wrap: balance` nos títulos evita uma palavra sozinha na última linha.
- **`:focus-visible`:** contorno de foco forte para quem usa teclado, sem incomodar quem clica. **Nunca use `outline: none` sem colocar outro indicador no lugar.**
- `scroll-padding-top`: links com âncora (`#contato`) não ficam escondidos atrás do header fixo.
- 📚 [W3Schools: Pseudo-classes](https://www.w3schools.com/css/css_pseudo_classes.asp) · [MDN: :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible)

### 6.5 Layout (`@layer layout`)
| Classe | O que faz | Truque |
|---|---|---|
| `.container` | Centraliza e limita a largura | `width: min(100% - 2*margem, máximo)` faz tudo em uma linha |
| `.stack` | Espaço vertical entre filhos | Seletor "coruja" `* + *`; varie com `.stack--sm` / `.stack--lg` |
| `.cluster` | Itens lado a lado que quebram linha | `flex-wrap` + `gap` |
| `.grid-auto` | Grade responsiva **sem media query** | `repeat(auto-fit, minmax(min(16rem, 100%), 1fr))` |
| `.section` | Respiro padrão entre blocos | `--esp-secao` fluido |

📚 [W3Schools: Flexbox](https://www.w3schools.com/css/css3_flexbox.asp) · [W3Schools: Grid](https://www.w3schools.com/css/css_grid.asp) · [CSS-Tricks: Guia de Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) · [CSS-Tricks: Guia de Grid](https://css-tricks.com/snippets/css/complete-guide-grid/) · [Flexbox Froggy (jogo)](https://flexboxfroggy.com/#pt-br) · [Grid Garden (jogo)](https://cssgridgarden.com/#pt-br)

### 6.6 Componentes (`@layer components`)
- **Botões com 44×44px no mínimo:** área de toque confortável para o dedo (WCAG 2.5.5 e Apple HIG). Lei de Fitts: alvos maiores são mais rápidos de acertar.
- **Hierarquia de botões:** `.btn` (primário, cheio), `.btn--secondary` (contorno), `.btn--ghost` (só texto). **Um** primário por área.
- **Hover sutil** (`translateY(-1px)` + sombra): o elemento "responde" ao usuário (feedback).
- **Menu mobile:** escondido só com `.js .nav:not(.is-open)`. Sem JS, o menu fica sempre visível.
- 📚 [W3Schools: Media Queries](https://www.w3schools.com/css/css_rwd_mediaqueries.asp) · [W3Schools: Transitions](https://www.w3schools.com/css/css3_transitions.asp) · [Inclusive Components](https://inclusive-components.design/)

### 6.7 Utilitários (`@layer utilities`)
- `.visually-hidden`: esconde da tela, mas **mantém para leitores de tela**. `display: none` esconderia de todo mundo.
- 📚 [The A11Y Project: Hide content](https://www.a11yproject.com/posts/how-to-hide-content/)

---

## 7. Passo a passo do JavaScript

O script fica no fim do `<body>`, então quando ele roda o HTML já existe. Está dentro de uma **IIFE** `(function(){ ... })()` para não criar variáveis globais.

### O padrão "módulo com `init()`"
```js
var Menu = {
  init: function () {
    var botao = $('menu-toggle');
    if (!botao) return;   // ← o bloco não existe? não faz nada.
    // ...
  }
};
[Tema, Menu, LinkAtivo, Formulario, Ano].forEach(function (m) { m.init(); });
```
**Por quê:** você pode **apagar qualquer bloco HTML** sem gerar erro no console. Para criar um comportamento novo, escreva um objeto com `init()` e adicione-o à lista.

| Módulo | O que faz | Detalhe de UX/acessibilidade |
|---|---|---|
| `Tema` | Alterna claro/escuro e salva no `localStorage` | Respeita o sistema até o usuário escolher |
| `Menu` | Abre e fecha o menu mobile | Atualiza `aria-expanded`; `Esc` fecha e devolve o foco ao botão; clicar num link fecha |
| `LinkAtivo` | Destaca no menu a seção visível | `IntersectionObserver` (eficiente, sem escutar o scroll); define `aria-current` |
| `Formulario` | Validação com mensagens humanas | Valida ao **sair** do campo (não a cada tecla); após um erro, revalida enquanto a pessoa corrige; no envio, leva o foco ao primeiro erro |
| `Ano` | Atualiza o ano do rodapé | Nunca mais "© 2019" esquecido |

📚 [W3Schools: HTML DOM](https://www.w3schools.com/js/js_htmldom.asp) · [W3Schools: addEventListener](https://www.w3schools.com/js/js_htmldom_eventlistener.asp) · [W3Schools: Web Storage](https://www.w3schools.com/js/js_api_web_storage.asp) · [W3Schools: Validation API](https://www.w3schools.com/js/js_validation_api.asp) · [W3Schools: data-* attributes](https://www.w3schools.com/tags/att_data-.asp) · [MDN: IntersectionObserver](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) · [javascript.info (em português)](https://pt.javascript.info/)

> **Por que `var` e `function` em vez de `const` e arrow functions?** Para que o código rode em qualquer navegador sem transpilar e para ficar explícito para iniciantes. Em projetos próprios, `const`/`let` e `=>` são ótimos; troque à vontade.

---

## 8. Decisões de UX e design

| Princípio | Onde aparece no template | Leia mais |
|---|---|---|
| **Lei de Jakob:** usuários preferem o que já conhecem | Logo no canto esquerdo leva ao início; menu no topo; rodapé com links | [lawsofux.com/jakobs-law](https://lawsofux.com/jakobs-law/) |
| **Lei de Hick:** mais opções = decisão mais lenta | Um CTA primário por área; menu com 4 itens | [lawsofux.com/hicks-law](https://lawsofux.com/hicks-law/) |
| **Lei de Fitts:** alvos grandes e próximos são mais fáceis | Botões com 44px ou mais; menu mobile com links grandes | [lawsofux.com/fittss-law](https://lawsofux.com/fittss-law/) |
| **Lei de Miller:** memória de curto prazo é limitada | Passo a passo em 4 etapas; FAQ recolhido | [lawsofux.com/millers-law](https://lawsofux.com/millers-law/) |
| **Proximidade (Gestalt):** itens próximos parecem relacionados | Rótulo, dica e erro colados ao campo; espaço maior entre seções | [lawsofux.com/law-of-proximity](https://lawsofux.com/law-of-proximity/) |
| **Hierarquia visual** | Tamanho, peso e cor guiam o olhar: h1 → texto → CTA | [NN/g: Visual Hierarchy](https://www.nngroup.com/articles/visual-hierarchy-ux-definition/) |
| **Feedback e visibilidade do status** | Hover, foco, mensagem de sucesso, erro imediato | [NN/g: 10 Heurísticas de Nielsen](https://www.nngroup.com/articles/ten-usability-heuristics/) |
| **Espaço em branco** | `--esp-secao` generoso; cards com padding | [Refactoring UI](https://www.refactoringui.com/) |
| **Prevenção de erros** | `type="email"`, `autocomplete`, mensagens que dizem **como** corrigir | [NN/g: Error Messages](https://www.nngroup.com/articles/error-message-guidelines/) |
| **Prova social** | Bloco de depoimento | [lawsofux.com](https://lawsofux.com/) |

---

## 9. Acessibilidade: checklist

O template já cumpre todos os itens abaixo. Mantenha-os ao editar.

- [ ] `lang` correto no `<html>`
- [ ] Um `<h1>`; títulos em ordem (h1 → h2 → h3), sem pular níveis
- [ ] Skip link funcionando (aperte `Tab` ao abrir a página)
- [ ] Toda a página navegável **só com teclado** (`Tab`, `Shift+Tab`, `Enter`, `Espaço`, `Esc`)
- [ ] Foco sempre visível
- [ ] Contraste mínimo de 4.5:1 no texto (3:1 em textos grandes e ícones)
- [ ] Imagens informativas com `alt`; decorativas com `alt=""` ou `aria-hidden="true"`
- [ ] Todo campo com `<label>`; erros em texto, não só em cor
- [ ] Botões são `<button>`; links são `<a href>`. (Navega para outro lugar? Link. Faz uma ação? Botão.)
- [ ] Animações respeitam `prefers-reduced-motion`
- [ ] Zoom de 200% sem quebrar o layout

> **Regra de ouro do ARIA:** *nenhum ARIA é melhor que ARIA ruim*. Use primeiro o elemento HTML nativo certo; ARIA só onde o HTML não dá conta. 📚 [W3C: First rule of ARIA](https://www.w3.org/TR/using-aria/#rule1)

📚 [W3Schools: Accessibility](https://www.w3schools.com/accessibility/index.php) · [W3C WAI: WCAG 2.2 resumo](https://www.w3.org/WAI/standards-guidelines/wcag/) · [The A11Y Project: Checklist](https://www.a11yproject.com/checklist/) · [Guia WCAG em português (Movimento Web para Todos)](https://guia-wcag.com/) · [eMAG (padrão do governo brasileiro)](https://emag.governoeletronico.gov.br/)

---

## 10. Receitas

### Criar um bloco novo
1. Copie um bloco parecido (do `┌─ BLOCO:` até o `└─ /BLOCO:`).
2. Renomeie o comentário e o `id` da seção. Use `aria-labelledby` apontando para o `id` do `<h2>`.
3. Monte o layout com as primitivas (`.container`, `.stack`, `.grid-auto`...).
4. Precisa de estilo novo? Crie um componente BEM dentro de `@layer components` **usando só tokens**:
   ```css
   .pricing { display: grid; gap: var(--esp-5); }
   .pricing__price { font-size: var(--texto-2xl); color: var(--cor-primaria); }
   .pricing--destaque { border-color: var(--cor-primaria); }
   ```
5. Precisa de JS? Adicione `data-js="nome"` no HTML e um módulo com `init()`.
6. Adicione o link no menu (`.nav__list`) se a seção for importante.
7. Teste com teclado, no celular e no tema escuro.

### Remover um bloco
Apague do `┌─ BLOCO:` ao `└─ /BLOCO:` e o link correspondente no menu. O JS não quebra, porque cada módulo verifica se o elemento existe.

### Trocar as cores da marca
Edite `--cor-primaria`, `--cor-primaria-hover` e `--cor-destaque` **nos dois temas** (claro e escuro) e confira o contraste. Ferramentas: [Realtime Colors](https://www.realtimecolors.com/), [Coolors](https://coolors.co/), [Huemint](https://huemint.com/).

### Trocar a fonte
1. Escolha no [Google Fonts](https://fonts.google.com/) e cole o `<link>` gerado no `<head>`, antes do `<style>`.
2. Troque o token: `--fonte-base: "Inter", system-ui, sans-serif;`
3. Combine no máximo **duas** famílias. Inspiração: [Fontpair](https://www.fontpair.co/).

### Adicionar uma imagem real
```html
<img src="foto.webp" alt="Descrição do que a imagem mostra"
     width="800" height="600" loading="lazy" decoding="async">
```
`width`/`height` evitam que o layout "pule" enquanto a imagem carrega (CLS); `loading="lazy"` só carrega quando a imagem chega perto da tela. 📚 [W3Schools: img](https://www.w3schools.com/tags/tag_img.asp) · [W3Schools: picture](https://www.w3schools.com/tags/tag_picture.asp) · [web.dev: CLS](https://web.dev/articles/cls) · Comprima com [Squoosh](https://squoosh.app/).

### Separar em arquivos quando o projeto crescer
1. Recorte o conteúdo do `<style>` para `styles.css` e troque por `<link rel="stylesheet" href="styles.css">`.
2. Recorte o último `<script>` para `script.js` e troque por `<script src="script.js" defer></script>`.
3. **Mantenha** o script pequeno do `<head>` embutido (ele precisa rodar antes da página aparecer).

---

## 11. Usando com IA

O repositório tem um [`AGENTS.md`](AGENTS.md) com as regras do template, que assistentes como Claude Code, Codex e Cursor leem automaticamente. Se a sua ferramenta não lê esse arquivo, cole o prompt abaixo:

```text
Você vai editar o index.html do template MonoBlock (HTML+CSS+JS em um arquivo).
Regras obrigatórias:
1. Use somente os tokens de @layer tokens (var(--cor-*), var(--esp-*), var(--texto-*)).
   Nunca escreva cores em hex ou tamanhos em px soltos.
2. CSS novo vai na @layer correta; componentes usam BEM (bloco__elemento--modificador).
3. Cada seção nova fica entre os comentários "┌─ BLOCO: nome" e "└─ /BLOCO: nome".
4. Use HTML semântico (section com aria-labelledby, h2/h3 em ordem, button para ações, a para navegação).
5. JS: ligue pelo atributo data-js, crie um módulo com init() que sai cedo se o elemento não existir,
   e registre-o na lista do final.
6. A página deve continuar funcionando sem JavaScript.
7. Sem frameworks, bibliotecas ou CDNs.
8. Mantenha contraste AA, foco visível e área de toque de 44px; teste os temas claro e escuro.
9. Comente o "POR QUÊ" de decisões não óbvias, em português.
Tarefa: <descreva aqui, ex.: "crie um BLOCO: pricing com 3 planos, o do meio em destaque">
```

**Dica:** peça uma mudança de cada vez ("crie o bloco X", "troque a paleta para verde") e revise o resultado no navegador antes de pedir a próxima.

---

## 12. Antes de publicar

### Validação (tudo gratuito e local/no navegador)
| Ferramenta | O que verifica |
|---|---|
| [W3C Markup Validator](https://validator.w3.org/#validate_by_input) | Erros de HTML (cole o código em *Validate by Direct Input*) |
| [W3C CSS Validator](https://jigsaw.w3.org/css-validator/) | Erros de CSS |
| Lighthouse (DevTools → aba *Lighthouse*) | Performance, acessibilidade, SEO e boas práticas |
| [WAVE](https://wave.webaim.org/) / extensão [axe DevTools](https://www.deque.com/axe/devtools/) | Problemas de acessibilidade |
| Teclado | Navegue a página inteira só com `Tab` |
| DevTools → *Toggle device toolbar* (`Ctrl+Shift+M`) | Telas de celular e tablet |

### Publicação
Como é um arquivo estático, qualquer hospedagem estática serve: [Netlify Drop](https://app.netlify.com/drop) (arraste a pasta), [Cloudflare Pages](https://pages.cloudflare.com/), [Vercel](https://vercel.com/) ou a sua hospedagem atual por FTP.

> ⚠️ **Neste repositório o GitHub Actions está desligado** (veja o `AGENTS.md`). Não crie workflows; faça as validações localmente, como descrito acima.

---

## 13. Antes e depois

A pasta [`exemplos/antes-hotmonkey/`](exemplos/antes-hotmonkey/) guarda a primeira versão deste repositório. Compare com o template atual para ver cada conceito na prática:

| Antes | Depois | Por quê |
|---|---|---|
| `lang="en"` em página de outro idioma | `lang="pt-BR"` | Pronúncia e tradução corretas |
| `<img>` sem `alt` | `alt` descritivo ou `aria-hidden` | Leitores de tela e SEO |
| O mesmo `id="monkey-content"` repetido 4 vezes | `id` único; classes para repetir estilo | `id` deve ser único na página |
| `<div class="div-corpo">` | `<main>`, `<section>` | Semântica e landmarks |
| Cores soltas (`#14281D`) | Tokens `var(--cor-*)` | Manutenção em um só lugar |
| Tamanhos fixos (`250px`) | `clamp()`, `max-width: 100%`, grid fluida | Responsividade |
| Imagens hospedadas em sites externos | SVG embutido | Sem dependência externa |
| Nomes misturados (`logoImg`, `bloco-logo`) | BEM consistente | Previsibilidade |

📚 [W3Schools: id](https://www.w3schools.com/html/html_id.asp) · [W3Schools: class](https://www.w3schools.com/html/html_classes.asp)

---

## 14. Referências para estudar

### Documentação e tutoriais
- [W3Schools: HTML](https://www.w3schools.com/html/) · [CSS](https://www.w3schools.com/css/) · [JavaScript](https://www.w3schools.com/js/) · [How To (receitas)](https://www.w3schools.com/howto/): ótimo para começar, com exemplos editáveis
- [MDN Web Docs (português)](https://developer.mozilla.org/pt-BR/): a referência mais completa e precisa
- [web.dev Learn](https://web.dev/learn): cursos gratuitos do Google de [HTML](https://web.dev/learn/html), [CSS](https://web.dev/learn/css), [Acessibilidade](https://web.dev/learn/accessibility) e [Design Responsivo](https://web.dev/learn/design)
- [W3C HTML Living Standard (WHATWG)](https://html.spec.whatwg.org/): a especificação oficial
- [Can I use](https://caniuse.com/): qual navegador suporta cada recurso
- [freeCodeCamp](https://www.freecodecamp.org/portuguese/): certificações gratuitas em português

### Acessibilidade
- [W3C WAI](https://www.w3.org/WAI/) · [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) · [WebAIM](https://webaim.org/) · [The A11Y Project](https://www.a11yproject.com/) · [Inclusive Components](https://inclusive-components.design/)

### UX e design
- [Laws of UX](https://lawsofux.com/) · [Nielsen Norman Group](https://www.nngroup.com/articles/) · [Refactoring UI](https://www.refactoringui.com/) · [Butterick's Practical Typography](https://practicaltypography.com/) · [Smashing Magazine](https://www.smashingmagazine.com/) · [UX Collective](https://uxdesign.cc/)

### Design systems para estudar
- [GOV.UK Design System](https://design-system.service.gov.uk/) (referência em acessibilidade) · [Material Design 3](https://m3.material.io/) · [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines) · [Atlassian Design](https://atlassian.design/) · [Carbon (IBM)](https://carbondesignsystem.com/) · [Gov.br Design System](https://www.gov.br/ds/)

### CSS moderno e arquitetura
- [Every Layout](https://every-layout.dev/) · [CUBE CSS](https://cube.fyi/) · [BEM](https://getbem.com/) · [CSS-Tricks](https://css-tricks.com/) · [Josh W. Comeau](https://www.joshwcomeau.com/) · [Modern CSS Solutions](https://moderncss.dev/) · [Utopia (tipografia fluida)](https://utopia.fyi/)

### Inspiração visual
- [Land-book](https://land-book.com/) · [Lapa Ninja](https://www.lapa.ninja/) · [Godly](https://godly.website/) · [Awwwards](https://www.awwwards.com/) · [Dribbble](https://dribbble.com/) · [Mobbin](https://mobbin.com/)

### Ferramentas
- Cores: [Realtime Colors](https://www.realtimecolors.com/) · [Coolors](https://coolors.co/) · [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- Ícones SVG gratuitos: [Lucide](https://lucide.dev/) · [Heroicons](https://heroicons.com/) · [Tabler Icons](https://tabler.io/icons)
- Ilustrações: [unDraw](https://undraw.co/) · Imagens: [Unsplash](https://unsplash.com/) · Compressão: [Squoosh](https://squoosh.app/)
- Fontes: [Google Fonts](https://fonts.google.com/) · [Fontpair](https://www.fontpair.co/)

---

## 15. Glossário

| Termo | Significado |
|---|---|
| **Acessibilidade (a11y)** | Fazer o site funcionar para todos, inclusive pessoas com deficiência. "a11y" = a + 11 letras + y. |
| **ARIA** | Atributos (`aria-*`, `role`) que dão informação extra a tecnologias assistivas. |
| **BEM** | Bloco, Elemento, Modificador: convenção de nomes de classes CSS. |
| **Cascata** | A regra que o CSS usa para decidir qual estilo vence. O "C" de CSS. |
| **CTA** | *Call to Action*: o botão da ação que você quer que o visitante faça. |
| **Design token** | Variável que guarda uma decisão de design (cor, espaço, fonte). |
| **FOUC** | *Flash of Unstyled Content*: a página "pisca" com o estilo errado antes de carregar. |
| **Hero** | A primeira seção, grande, no topo da página. |
| **Landmark** | Região da página (`header`, `nav`, `main`, `footer`) que o leitor de tela lista. |
| **Leitor de tela** | Software que lê a página em voz alta (NVDA, VoiceOver, TalkBack). |
| **Progressive enhancement** | Começar pelo que funciona em qualquer lugar e acrescentar melhorias por cima. |
| **Responsivo** | Layout que se adapta a qualquer tamanho de tela. |
| **Semântica** | Usar a tag que descreve o *significado* do conteúdo, não a aparência. |
| **WCAG** | Diretrizes internacionais de acessibilidade do W3C. O nível **AA** é o mais exigido por leis. |

---

## 16. Como contribuir e licença

Contribuições são bem-vindas, especialmente de quem está aprendendo.

1. Faça um *fork* e crie um branch: `git checkout -b meu-bloco-novo`
2. Siga as [6 regras](#4-o-design-pattern-6-regras) e o checklist de [acessibilidade](#9-acessibilidade-checklist).
3. Valide localmente (W3C Validator + Lighthouse + teste de teclado).
4. Abra um *Pull Request* explicando **o que** mudou e **por quê**, com as validações que você rodou.

Ideias de contribuição: novos blocos (preços, equipe, galeria, linha do tempo, estatísticas), tradução do README, melhorias de acessibilidade e correções de texto.

Distribuído sob a licença [MIT](LICENSE): use, copie, modifique e venda, mantendo o aviso de licença.

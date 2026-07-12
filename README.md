# Meu Blog

Blog pessoal feito com [Hugo](https://gohugo.io/) e o tema
[Hextra](https://github.com/imfing/hextra), instalado como **módulo Hugo**
(via Go Modules — sem submódulo git).

- **Home (`/`)**: lista todos os posts **agrupados por mês** (mais recente
  primeiro), mostrando apenas o título.
- **Posts**: ficam organizados em `content/posts/`, mas são publicados na
  **raiz** do site (ex.: `/meu-primeiro-post/`). A rota `/posts` não existe.

## Requisitos

- **Hugo Extended** ≥ 0.145 (testado com 0.164). O tema usa SCSS, então
  precisa ser a versão *extended*.
- **Go** ≥ 1.20 (para baixar/atualizar o tema via módulos).

Instalação no macOS (Homebrew):

```bash
brew install hugo go
hugo version   # deve conter "+extended"
```

## Como rodar localmente

```bash
hugo server
```

Abra <http://localhost:1313/>. O servidor recarrega automaticamente ao salvar
arquivos (*live reload*).

Opções úteis:

| Comando | Para quê |
| --- | --- |
| `hugo server` | Sobe o site em modo desenvolvimento com live reload |
| `hugo server -D` | Inclui posts marcados como `draft: true` |
| `hugo server --port 3000` | Usa outra porta |
| `Ctrl+C` | Para o servidor |

Na primeira execução o Hugo baixa o módulo do tema automaticamente. Para
forçar/atualizar:

```bash
hugo mod get -u github.com/imfing/hextra   # atualiza o tema
hugo mod tidy                              # limpa o go.mod/go.sum
```

## Estrutura do projeto

```
blog/
├── hugo.toml                 # Configuração do site (comentada)
├── go.mod / go.sum           # Módulo Hugo + tema Hextra como dependência
├── .gitignore                # Ignora public/, resources/, node_modules/…
│
├── archetypes/
│   └── default.md            # Modelo de front matter para `hugo new`
│
├── layouts/
│   └── index.html            # Home CUSTOMIZADA: arquivo de posts por mês
│
└── content/
    ├── _index.md             # Texto de introdução exibido no topo da home
    ├── about.md              # Página "Sobre"  -> /about/
    ├── exemplo.md            # Página de exemplo (callouts, cards) -> /exemplo/
    └── posts/
        ├── _index.md         # Config da seção (NÃO gera a rota /posts)
        ├── 2025-01-01-primeiro-post/     # 1 post = 1 pasta (page bundle)
        │   ├── index.md      # Conteúdo + front matter do post
        │   └── capa.png      # Imagem do post (fica junto do index.md)
        └── 2025-06-15-segundo-post/
            ├── index.md
            └── capa.png
```

> `public/` e `resources/` são gerados pelo Hugo e **não** são versionados
> (estão no `.gitignore`).

## Como criar um novo post

Cada post é um **page bundle**: uma pasta com um `index.md` dentro. As pastas
usam o prefixo de data `AAAA-MM-DD-titulo` só para organização — quem controla
a ordem é o campo `date:` do front matter.

**Passo a passo (manual, recomendado):**

1. Crie a pasta em `content/posts/AAAA-MM-DD-titulo-do-post/`.
2. Crie o arquivo `index.md` dentro dela com o front matter:

   ```yaml
   ---
   title: "Título do Post"
   date: 2026-07-12
   description: "Resumo curto (aparece no SEO e nos metadados)."
   tags: [tag1, tag2]
   draft: false        # true = rascunho, não publica no build final
   # slug: "url-custom"  # opcional: fixa a URL independente do título
   ---

   Conteúdo do post em Markdown...
   ```

3. (Opcional) Coloque imagens **na mesma pasta** e referencie pelo nome:

   ```markdown
   ![texto alternativo](capa.png)
   ```

**Alternativa via comando** (gera a partir do `archetypes/default.md`; depois
renomeie a pasta com o prefixo de data e mova as imagens para dentro dela):

```bash
hugo new content posts/2026-07-12-meu-post/index.md
```

### Onde colocam-se as imagens

Sempre **dentro da pasta do próprio post**, ao lado do `index.md`. Como é um
page bundle, a referência é só o nome do arquivo (`![alt](capa.png)`), sem
caminho absoluto. No site publicado a imagem fica em `/titulo-do-post/capa.png`.

## Como os posts são publicados (URLs e listagem)

Configurado em `hugo.toml` e `content/posts/_index.md`:

- **URL na raiz** — `hugo.toml` tem:

  ```toml
  [permalinks]
    posts = "/:slug/"
  ```

  Então `content/posts/2025-01-01-primeiro-post/` é publicado como
  **`/meu-primeiro-post/`** (o `:slug` cai para uma versão amigável do título
  quando não há `slug:` no front matter). Acentos são removidos por
  `removePathAccents = true`.

- **Rota `/posts` desativada** — `content/posts/_index.md` tem:

  ```yaml
  build:
    render: never   # não gera a página /posts
    list:   never   # não aparece em sitemap/listagens
  cascade:
    type: blog      # faz os posts usarem o layout de post do Hextra
  ```

- **Listagem na home** — `layouts/index.html` pega todos os posts
  (`where site.RegularPages "Section" "posts"`), agrupa por mês com
  `GroupByDate` (ordem decrescente) e mostra só os títulos, no formato
  `Ano - Mês` (ex.: `2025 - Junho`).

## Deploy (build de produção)

Gere o site estático:

```bash
hugo --gc --minify
```

Isso cria a pasta **`public/`** com todo o HTML/CSS/JS. É só publicar o
conteúdo de `public/` em qualquer host estático (Netlify, Vercel, GitHub Pages,
Cloudflare Pages, S3, etc.).

> **Antes do deploy real**, ajuste o `baseURL` no `hugo.toml` para a URL final
> do site. Flags: `--gc` limpa cache não usado, `--minify` reduz o tamanho dos
> arquivos.

## Arquivos de configuração principais

| Arquivo | O que faz |
| --- | --- |
| `hugo.toml` | Título, idioma (pt-br), menu, navbar, footer, permalinks, syntax highlight |
| `content/posts/_index.md` | Desativa a rota `/posts` e aplica `type: blog` aos posts |
| `layouts/index.html` | Home customizada: arquivo de posts agrupado por mês |
| `archetypes/default.md` | Front matter padrão de novos posts |

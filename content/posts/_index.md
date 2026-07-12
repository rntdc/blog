---
# _index.md da seção de posts.
# Os posts continuam organizados fisicamente em content/posts/ (boa prática),
# mas:
#   - a rota /posts NÃO é renderizada (ver _build abaixo);
#   - cada post é servido na RAIZ via [permalinks] no hugo.toml (ex.: /titulo/).
# A listagem de todos os posts fica na HOME (layouts/index.html).
title: Blog
toc: false
# ------------------------------------------------------------------------
# cascade: aplica 'type: blog' a TODOS os posts filhos, para que usem o
# layout de POST individual do Hextra (com data, tags, etc.).
cascade:
  type: blog
# ------------------------------------------------------------------------
# build: impede que ESTA página de seção gere a rota /posts.
#   render: never -> não gera /posts/index.html (rota /posts deixa de existir)
#   list:   never -> não aparece em listagens/sitemap
# Isso afeta SOMENTE a página de listagem; os posts filhos continuam sendo
# renderizados normalmente (na raiz, por causa dos permalinks).
build:
  render: never
  list: never
---

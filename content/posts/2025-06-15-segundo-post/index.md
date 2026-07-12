---
# ---- Front matter do segundo post --------------------------------------
# Data POSTERIOR à do primeiro post: por isso ele aparece ANTES na
# listagem /posts (ordenação por data decrescente).
title: "Organização Cronológica de Posts"
date: 2025-06-15
description: "Como o Hugo ordena posts por data e por que este aparece antes do primeiro."
tags:
  - hugo
  - organizacao
---

Este é o **segundo post**, publicado em **15 de junho de 2025**.

Como a data dele é mais recente que a do primeiro post (01/01/2025), ele
aparece **no topo** da listagem em `/posts`. Essa ordenação por data
decrescente é o comportamento padrão do Hugo — não precisa configurar nada.

## Sobre a nomenclatura das pastas

As pastas dos posts usam o prefixo de data `AAAA-MM-DD-titulo`:

```text
content/posts/
├── _index.md
├── 2025-01-01-primeiro-post/
│   ├── index.md
│   └── capa.png
└── 2025-06-15-segundo-post/
    ├── index.md
    └── capa.png
```

Esse prefixo é só uma convenção de organização no sistema de arquivos.
Quem realmente controla a ordem é o campo `date:` do front matter.

![Imagem de capa do segundo post](capa.png)

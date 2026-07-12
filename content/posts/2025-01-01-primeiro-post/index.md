---
# ---- Front matter do primeiro post -------------------------------------
title: "Meu Primeiro Post"
# A data abaixo é o que o Hugo usa para ORDENAR e EXIBIR o post.
date: 2025-01-01
description: "O post inaugural do blog, mostrando como usar page bundles e imagens no Hextra."
tags:
  - hugo
  - hextra
  - blog
# authors: ["Renato"]   # opcional
# draft: true            # deixe assim para esconder o post até publicar
---

Este é o **primeiro post** do blog. Ele está organizado como um
_page bundle_: uma pasta própria (`2025-01-01-primeiro-post/`) contendo o
`index.md` e todos os recursos usados por ele (como imagens).

## Imagem de capa

Como a imagem fica na MESMA pasta do `index.md`, basta referenciá-la pelo
nome do arquivo, sem caminho absoluto:

![Imagem de capa do primeiro post](capa.png)

O Markdown acima usa a sintaxe `![alt](capa.png)`. Por estar num page
bundle, o Hugo resolve `capa.png` como um recurso da própria página.

## Bloco de código

O realce de sintaxe já vem configurado no `hugo.toml`:

```go
package main

import "fmt"

func main() {
    fmt.Println("Olá, Hextra!")
}
```

Pronto! A partir daqui é só escrever.

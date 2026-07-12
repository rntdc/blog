---
title: Página de Exemplo
description: "Uma página avulsa demonstrando recursos do tema Hextra."
toc: true
---

Esta é uma **página de exemplo** (não é um post do blog). Ela fica em
`content/exemplo.md` e é acessível em `/exemplo`.

## Callouts (avisos)

O Hextra oferece caixas de destaque via shortcode:

{{< callout type="info" >}}
  Isto é um aviso informativo.
{{< /callout >}}

{{< callout type="warning" >}}
  Atenção: isto é um alerta.
{{< /callout >}}

{{< callout emoji="✅" >}}
  Você também pode usar um emoji personalizado.
{{< /callout >}}

## Cards

{{< cards >}}
  {{< card link="/posts" title="Blog" icon="book-open" subtitle="Veja todos os posts." >}}
  {{< card link="/about" title="Sobre" icon="user" subtitle="Quem escreve aqui." >}}
{{< /cards >}}

## Bloco de código

```bash
# Rodar o site localmente
hugo server
```

## Tabela

| Recurso   | Onde configurar        |
| --------- | ---------------------- |
| Menu      | `hugo.toml` → `[menu]` |
| Tema      | `go.mod` (módulo)      |
| Posts     | `content/posts/`       |

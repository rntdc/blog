---
# Modelo (archetype) usado por `hugo new`. Ajuste antes de publicar.
title: '{{ replace .File.ContentBaseName "-" " " | title }}'
date: {{ .Date }}
description: ""
tags: []
draft: true
---

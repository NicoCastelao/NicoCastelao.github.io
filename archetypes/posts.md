---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ .Date }}
tags: []
summary: ""
draft: true
---

Texto de la nota. Las fórmulas van en LaTeX: $x^2$ en línea, y en bloque

$$
\int_0^1 f(x)\,dx
$$

Un video guardado en static/videos/:

{{</* video "/videos/NOMBRE/v1.mp4" */>}}

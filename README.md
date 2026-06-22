# Leticia Cacheada

Site institucional / páginas da Leticia Rodrigues, reconstruídas em código (HTML/CSS/JS puro) a partir das páginas originais.

## Páginas

| Rota | Descrição |
|------|-----------|
| `/links` | Página de links (bio) — clone fiel da `bio.site/leticiarodriguescss`, com animação de entrada e movimento contínuo das folhas, e cards maiores no desktop. |

## Estrutura

```
.
├── links/index.html   # página /links
├── css/links.css      # estilos da página de links
├── assets/            # imagens (fundo, capa, perfil, miniaturas dos cards)
└── server.cjs         # servidor estático local para preview
```

## Rodar localmente

```bash
node server.cjs
# abre em http://localhost:5500/links/
```

## Stack

- HTML, CSS e JavaScript puro (sem frameworks)
- Fontes: Lora + Open Sans
- Fácil de hospedar em qualquer serviço estático (Netlify, Vercel, GitHub Pages)

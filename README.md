# Portfólio — lusqdev.tech

Meu site pessoal: portfólio, experiência, stack e atividade no GitHub. **https://www.lusqdev.tech/** (também em https://lucastrombinibatista.github.io/)

## O que tem

- **Hero com terminal ASCII** — o `ascii-laptop.js` desenha um laptop em caracteres, com animação que respeita `prefers-reduced-motion`
- **Trabalhos selecionados** — projetos com link para o repositório
- **Experiência e formação** — linha do tempo
- **Stack** — tecnologias do dia a dia
- **Atividade no GitHub** — número de contribuições, atualizado por bot
- **Bilíngue** — PT-BR em `index.html`, EN em `en/index.html`, com `hreflang` e troca de idioma
- **Tema** — escuro, com paleta em variáveis CSS

## Detalhes técnicos

- HTML, CSS e JavaScript puros; nenhum framework e nenhuma etapa de build
- `meta` **Content-Security-Policy** restritiva: `default-src 'self'`, sem `unsafe-inline` em scripts
- Acessibilidade: marcos semânticos, `aria-label` na navegação e foco visível
- **GitHub Action** (`github-stats.yml`): todo dia às 6h, `.github/scripts/fetch-github-stats.mjs` consulta a API do GitHub com o token do repositório/`GH_STATS_TOKEN`, grava `data/github.json` e commita se mudou — sem actions de terceiros, só `git` e `node`

```bash
python3 -m http.server 8000     # ou qualquer servidor estático
```

## Estrutura

```
index.html, en/index.html   PT e EN
styles.css, script.js
ascii-laptop.js
data/github.json            estatísticas geradas pelo workflow
.github/workflows/          atualização diária
```

> Código do site. A versão pública fica em https://www.lusqdev.tech/ e uma cópia no GitHub Pages. O conteúdo dos projetos fica nos repositórios linkados.

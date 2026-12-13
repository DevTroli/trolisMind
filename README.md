# Troli's Mind

> **Produto digital, gestão tech e decisões de engenharia na prática — do discovery ao deploy.**

Blog pessoal de **Pablo Troli**, construído com [Hugo](https://gohugo.io/) e o tema [Hextra](https://imfing.github.io/hextra/), hospedado na **Vercel** em [blog.pablotroli.com](https://blog.pablotroli.com) e integrado ao portfólio [pablotroli.com](https://pablotroli.com).

---

## Pilares Editoriais

- **Produto (`/posttype/produto/`)** — discovery, UX, priorização, escopo, métricas e estudos de caso
- **Gestão & Delivery (`/posttype/gestao/`)** — agilidade, trade-offs, ROI técnico, processos e liderança
- **Engenharia (`/posttype/engenharia/`)** — arquitetura, infraestrutura, experimentos técnicos e IA aplicada
- **Carreira (`/posttype/carreira/`)** — transição dev → produto, mercado e bastidores

---

## Stack e Infraestrutura

- **Gerador estático:** Hugo (`0.161.0` via `vercel.json`)
- **Tema:** Hextra (`v0.11.1` via Hugo Modules / `go.mod`)
- **Busca local:** FlexSearch
- **Feed RSS:** `/index.xml` (consumido pelo portfólio `pablotroli.com`)
- **Hospedagem e DNS:** Vercel + Cloudflare

---

## Como Rodar Localmente

```bash
git clone https://github.com/DevTroli/trolisMind
cd trolisMind
hugo server -D
# http://localhost:1313
```

### Criar um novo post

```bash
hugo new posts/2026/12/meu-novo-post/index.md
```

---

## Links

- **Blog:** https://blog.pablotroli.com
- **Portfólio:** https://pablotroli.com
- **LinkedIn:** https://www.linkedin.com/in/pablotroli/
- **Contato:** contato@pablotroli.com

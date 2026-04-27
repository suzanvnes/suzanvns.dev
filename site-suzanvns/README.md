# suzanvns.dev

Portfolio profissional de **Suzan Viviane Nunes e Silva** — Analytics Engineer baseada em Florianópolis, SC, Brasil.

🌐 **Live:** [suzanvns.dev](https://suzanvns.dev) (em deploy)
🗣️ **Idiomas:** PT-BR · EN · ES

---

## Sobre

Site estático trilíngue construído como ferramenta de busca ativa por vagas em Analytics / Data Engineering. Apresenta:

- 4+ anos de experiência em pipelines, BigQuery, Prefect, Power BI, Looker Studio
- Domínios: FP&A, conciliação financeira, wealth management, mídia, marketing analytics
- Publicação peer-reviewed em [Scientific Reports (Nature)](https://www.nature.com/articles/s41598-024-72719-y)
- Desenvolvimento de agentes de IA com Claude (Anthropic)

## Stack

Sem framework. Apenas HTML, CSS e JavaScript vanilla.

- **Tipografia:** Fraunces (serif), Inter (sans), JetBrains Mono (mono) — via Google Fonts
- **Hospedagem:** Cloudflare Pages
- **Analytics:** Cloudflare Web Analytics (privacy-first, sem cookies)
- **i18n:** PT/EN/ES via `data-i18n-*` attributes + URL query params (`?lang=en`)
- **SEO:** JSON-LD `Person` + `ScholarlyArticle` schemas, hreflang dinâmico, OG/Twitter cards

## Estrutura

```
.
├── index.html                      # Site completo (single-page, single-file)
├── assets/                         # PDFs e imagens
│   ├── PT_Suzan_Nunes_e_Silva.pdf
│   ├── EN_Suzan_Nunes_e_Silva.pdf
│   ├── ES_Suzan_Nunes_e_Silva.pdf
│   ├── Cover_Letter_Templates_PT_EN_ES.pdf
│   └── Dossie_Certificacoes_Suzan.pdf
├── og-image.png                    # Open Graph preview (1200×630)
├── favicon.svg                     # Favicon vetorial
├── favicon.png                     # Fallback raster
├── apple-touch-icon.png            # Ícone iOS
├── site.webmanifest                # PWA manifest mínimo
├── robots.txt                      # Permite buscadores, bloqueia bots de IA
├── sitemap.xml                     # 3 URLs com hreflang
├── EDITAR_DEPOIS.md                # Guia de placeholders a preencher
└── README.md
```

## Desenvolvimento local

```bash
# Servir localmente (qualquer servidor estático funciona)
python3 -m http.server 8000
# ou
npx serve .
```

Abra `http://localhost:8000`.

## Deploy

Conectado ao Cloudflare Pages. Push pra `main` = deploy automático em ~30 segundos.

- Branch principal: `main`
- Build command: *(vazio — site estático)*
- Output directory: `/`

## Contato

- 📧 suzanvns@gmail.com
- 💼 [linkedin.com/in/suzanvns](https://linkedin.com/in/suzanvns)
- 🐙 [github.com/suzanvns](https://github.com/suzanvns)
- 🆔 [ORCID 0000-0002-1635-7835](https://orcid.org/0000-0002-1635-7835)

---

Construído com HTML, café e Claude.

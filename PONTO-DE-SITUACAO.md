# Santana Consultoria de Trânsito — Ponto de situação (pasta S2Advogados)

> Arquivo de "boot" para novas conversas e para agentes (Antigravity, Orca, Claude, Codex).

## O que é
Site institucional e de conversão da **Santana Consultoria de Trânsito** (Dra. Marcela Santana) — advocacia e consultoria jurídica especializada em Direito de Trânsito.

**Stack:** Astro 7 (`astro@^7.2.6`) + Lucide Icons (`@lucide/astro`) + CSS customizado.
**Repo:** `~/Projetos/S2Advogados` (`hevertonmac1/santana-consultoria`, deploy automático Vercel via `main`).

---

## 🔁 Migração de domínio — concluída em 17/12/2026
- Domínio oficial: `https://www.santanajuridico.com.br` (commit 2509049 no `main`, publicado).
- Vercel: `s2advogados.com.br` e `www.s2advogados.com.br` redirecionam com 301 para o domínio novo, mantendo o caminho e os parâmetros.
- Search Console (hevertonmac@gmail.com): dois domínios verificados, sitemap novo processado (4 páginas) e Mudança de endereço enviada em 17/12/2026.
- Nome único do escritório desde 17/12/2026: **Santana Consultoria de Trânsito** (site, blog, mensagens de WhatsApp e GA4). "S2" fica só em nomes internos (`s2_event`, tag do GTM, pasta, pacote).
- GA4: nome da propriedade, do fluxo e URL atualizados em 17/12/2026.
- Falta: links e nomes no Google Ads (campanhas pausadas), Perfil da Empresa no Google (sem acesso, pedir como Gerente), outros perfis do escritório, acompanhar indexação por 4 a 8 semanas e renovar `s2advogados.com.br` antes de 21/10/2027.

## 📌 Status Atual (26/11/2026)
- **Endereço profissional atualizado:** `R. Manoel Serralha, 569 — Santa Mônica, Uberlândia/MG, 38408-246` no rodapé (`Footer.astro`) e no JSON-LD (`Layout.astro`).
- **Otimização de imagens (`astro:assets` + `sharp`):**
  - Componente reutilizável `src/components/OptimizedPicture.astro` (`<Picture>` com AVIF/WebP + fallback JPEG, suporte a `priority`, `widths` e `sizes`).
  - Qualidade configurada por formato no `astro.config.mjs` (AVIF 60, WebP 75, JPEG 80).
  - `og:image` e `twitter:image` apontando para `https://www.s2advogados.com.br/escritorio-santana.jpg`.
- **Infraestrutura do Blog (`/blog`):**
  - Constantes centralizadas em `src/data/site.ts` (`SITE_URL`, `WHATSAPP_NUMBER`, `buildWhatsAppUrl`) e autores em `src/data/autores.ts` (Dra. Marcela Santana, cargo `Advogada`, OAB/MG 220.180).
  - Coleção de conteúdo `blog` em `src/content.config.ts` (`astro:content`, `astro/loaders`, `astro/zod`) com `draft: true` por padrão.
  - Páginas `src/pages/blog/index.astro` (listagem com estado vazio amigável e preview de rascunhos em DEV) e `src/pages/blog/[...slug].astro` (artigo com breadcrumb, metadados, selo condicional `revisadoEm`, capa opcional via `OptimizedPicture`, corpo ~720px, CTA intermediário e final com WhatsApp `(Ref: blog-<slug>)`, FAQ `<details>`, relacionados, paginação e JSON-LD `@graph`).
  - `Layout.astro` estendido com props opcionais (`type`, `canonical`, `ogImage`, `publishedTime`, `modifiedTime`, `articleAuthor`, `articleTags`, `includeFaqSchema`, `robots`, `pageVariant`, `articleSlug`, `articleCluster` e `<slot name="head" />`), preservando a home intacta.
  - Navegação atualizada (`Header.astro` e `Footer.astro`) com link "Blog" e âncoras `/#...`; `MobileFloatWpp.astro` incluído nas páginas do blog.
  - SEO técnico: `src/pages/sitemap.xml.ts` (sem dependência externa, excluindo rascunhos) e `public/robots.txt`.
  - Tracking (`public/s2-tracking.js` e `tracking/EVENTOS-TRACKING.md`) estendido para o blog (`blog`, `artigo`, `cta_artigo_meio`, `cta_artigo_final`, `faq_artigo`, `artigo_meio`, `artigo_final`, `page_variant`, `article_slug`, `article_cluster`).
  - Artigo técnico de teste em `src/content/blog/_teste-infra.md` (`draft: true`, só aparece em DEV).
  - Pasta `.seo/revisao/` criada.

## ⏳ Pendências / Decisões abertas
- Adicionar os anexos `.seo/perfil.md` e `.seo/pauta.md` (não estavam em `~/Downloads` durante a execução).
- Confirmar domínio principal (`https://s2advogados.com.br` vs `https://www.s2advogados.com.br`) e unificar `og:image`.
- Confirmar com a Dra. Marcela o cargo exibido na assinatura dos artigos (atualmente `Advogada`).
- Revisar com a Dra. Marcela o texto do FAQ da home (linguagem de promessa no `faqSchema` / `Faq.astro`).
- Cadastrar `page_variant`, `article_slug` e `article_cluster` como dimensões personalizadas no GA4 se desejar relatórios por artigo.
- Remover `src/content/blog/_teste-infra.md` antes ou depois de publicar o primeiro artigo real (com `draft: true` ele nunca vai para produção).

---

## 📋 Regras de Trabalho
- **Atualização Automática:** Atualizar este arquivo ao encerrar cada sessão relevante.

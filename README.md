# Melhores Aplicativos para IPTV em 2027 — Top 10

Página guia em português (pt-BR) para GitHub Pages: ranking dos 10 melhores aplicativos para IPTV em 2027, como instalar cada um em cada aparelho, preços e solução para os problemas mais comuns.

**Status:** arquivos locais prontos. Nada foi enviado ao GitHub nem publicado — o push e a ativação do GitHub Pages ficam com o agente principal.

## Arquivos

- `index.html` — página única, CSS inline, sem JS externo e sem fontes externas (~40 KB). Leve, mobile-first, largura máxima 880px.
- `robots.txt` — `User-agent: *`, `Allow: /`, linha de sitemap com URL placeholder (substituir após o push — ver TODO).
- `sitemap.xml` — 1 URL com loc placeholder `https://REPO-URL-PLACEHOLDER/` (substituir após o push — ver TODO).

## Ranking (nesta ordem)

1. TiviMate — melhor no geral (Android TV/Firestick, EPG, gravação no Premium)
2. IPTV Smarters Pro (Smarters Player) — melhor multiplataforma/iniciantes
3. XCIPTV Player — melhor grátis
4. OTT Navigator — usuário avançado (Stalker)
5. IBO Player Pro — melhor para Samsung Tizen e LG webOS
6. Smart IPTV (SIPTV) — clássica de Smart TV
7. Flix IPTV — Smart TV com visual polido
8. GSE Smart IPTV — melhor para iPhone/iPad
9. Kodi + PVR IPTV Simple Client — usuário avançado/PC
10. VLC Media Player — reserva universal gratuita

Cada app tem: selo de posição + ícone de letra inicial colorido, "Melhor para", plataformas, preço, "Como instalar" passo a passo e "Problemas comuns e como resolver" (2–3 pares).

## Precisão dos passos de instalação

- Smarters Pro original **não** está na Google Play (removido em jan/2023) — APK no site do desenvolvedor getiptvsmarters.com via Downloader; iOS é o Smarters Player Lite na App Store.
- TiviMate está na Google Play (desenvolvedor Armobsoft FZE).
- XCIPTV está na Google Play (desenvolvedor OTTRUN).
- Smart IPTV foi removido da Google Play — APK em apk.siptv.app / site siptv.app.
- IBO Player Pro e Smart IPTV/Flix IPTV nas TVs usam ativação por endereço MAC no site do desenvolvedor.

## SEO

- Título e meta description de cauda longa, Open Graph + Twitter (sem `og:url` e sem canonical — a URL do repo ainda é desconhecida; adicionar após o push).
- JSON-LD: Article + ItemList (10 itens, position/name) + FAQPage (6 perguntas).
- Semântica H1/H2/H3, índice com âncoras, tabelas de comparativo e de problemas, FAQ em `<details>`.
- `robots.txt` + `sitemap.xml` incluídos.
- Página leve: CSS inline, sem JS, sem fontes externas.

## Backlinks — exatamente 4, dofollow, para mundocross.com.br

1. Âncora **"IPTV"** — parágrafo de abertura (hero).
2. Âncora **"teste IPTV"** — seção "Como escolher o app certo para o seu aparelho".
3. Âncora **"fazer um teste"** — seção "Problemas comuns em qualquer app de IPTV".
4. Âncora **"testar IPTV"** — conclusão.

Nenhuma outra ocorrência dessas palavras está linkada no `index.html`. Não adicionar mais links sem revisar a contagem.

## TODO após o push no GitHub

1. Criar o repositório e enviar estes 3 arquivos para a branch principal, na raiz.
2. Ativar o GitHub Pages: Settings → Pages → Source: Deploy from a branch → branch `main`, pasta `/ (root)`.
3. Anotar a URL real do GitHub Pages (formato `https://<usuario>.github.io/<repo>/`) e substituir o placeholder em:
   - `sitemap.xml` — trocar `https://REPO-URL-PLACEHOLDER/` pela URL real (com a barra final).
   - `robots.txt` — trocar `https://REPO-URL-PLACEHOLDER/sitemap.xml` pela URL real do sitemap.
4. Adicionar no `index.html`: `<link rel="canonical" href="URL-REAL">` e `og:url` com a URL real (hoje omitidos de propósito).
5. Confirmar a página ao vivo (200, título, sitemap e robots acessíveis) e, se quiser, cadastrar a propriedade no Google Search Console e enviar o sitemap.

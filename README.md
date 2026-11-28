# VittaHaus Eventos

Site de divulgação do espaço de eventos VittaHaus (página única, HTML/CSS/JS puro).

## Estrutura
- `index.html`: o site
- `img/`: fotos e logos
- `Dockerfile` + `nginx.conf`: servidor nginx para deploy

## Deploy no Dokploy
1. Create Application → Provider: GitHub → repositório `Vitta-eventos`, branch `main`.
2. Build Type: **Dockerfile** (caminho `./Dockerfile`).
3. Em Domains, adicione o domínio e use a porta **80**. Ative HTTPS (Let's Encrypt).
4. Deploy.

## Editar
- Número do WhatsApp e mensagem: procure `PHONE` e `MSG` no fim do `index.html`.
- Preços: seção `#valores` e o cartão do topo (`hero-card`).

# Echenique Systems

Páginas da Echenique Systems, hospedadas no Cloudflare Pages.

## Estrutura

- `index.html`: página inicial
- `404.html`: página de erro
- `assets/`: estilos, imagens e scripts
- `_headers`: cabeçalhos de segurança e cache do Cloudflare Pages

Cada pasta com um `index.html` vira uma rota. Exemplo: `diagnostico/index.html` responde em `/diagnostico`.

## Publicação

Cloudflare Pages ligado à branch `main`. Sem comando de compilação; diretório de saída `/`.
Cada envio para a `main` publica o site automaticamente.

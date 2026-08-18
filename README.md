# Manga Mecânica — site

Site estático de página única para a Manga Mecânica, pronto para publicar no Cloudflare Pages.

## Estrutura

- `index.html` — a página inteira (HTML, CSS e JS embutidos). Sem framework, sem build, sem npm.

## Onde entram os vídeos e as capas

Os vídeos e capas da grade e do comparador de cor ainda são placeholders (URLs externas). Cada um está marcado no código com o comentário `[SUBSTITUIR]`, em cima do `<video poster="...">` e do `<source src="...">` correspondentes.

Para usar os arquivos reais, o mais simples é colocá-los dentro do próprio repositório:

1. Crie as pastas `assets/covers/` e `assets/videos/` na raiz do projeto.
2. Suba as capas (`.jpg`/`.webp`, leves) em `assets/covers/` e os clipes (`.mp4`, mudos, curtos — 5 a 10s) em `assets/videos/`.
3. Em `index.html`, troque cada `[SUBSTITUIR]` pelo caminho local correspondente, por exemplo:

   ```html
   <video poster="assets/covers/santo-andre-lupa.jpg" ...>
     <source src="assets/videos/santo-andre-lupa.mp4" type="video/mp4" />
   </video>
   ```

O Cloudflare Pages publica qualquer arquivo do repositório automaticamente — não precisa de configuração extra para servir os vídeos e imagens.

Também precisam ser trocados (mesmo comentário `[SUBSTITUIR]`): os títulos dos trabalhos, o telefone/WhatsApp, o e-mail e o @ do Instagram no rodapé.

## Publicar no Cloudflare Pages

1. Suba este repositório para o GitHub.
2. No painel do Cloudflare Pages, conecte o repositório.
3. Build command: nenhum. Output directory: `/` (raiz).

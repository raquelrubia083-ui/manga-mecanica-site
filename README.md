# Manga Mecânica Filmes — site

Portfólio da Manga Mecânica. Site estático de uma página, publicado pelo Cloudflare Pages a partir deste repositório (branch `main`). Sem build, sem npm.

## Estrutura

```
index.html                 a página inteira (HTML, CSS e JS)
assets/
  logo-manga-mecanica.png  logo (topo, rodapé, favicon)
  videos/                  loops sem som: abertura e capa de cada trabalho
                           (NOME-loop.mp4 = 1080p, NOME-loop-720.mp4 = celular)
  frames/                  frames de cada trabalho (NOME.jpg = grande, NOME-s.jpg = miniatura)
  cor/                     imagens do comparador de cor (Log / Rec.709 / cor final)
```

## Como adicionar ou mudar um trabalho

A lista de trabalhos fica no `index.html`, na constante `WORKS`. Cada trabalho segue o mesmo padrão:
1 vídeo em loop na capa + 4 frames embaixo.

```js
{ t: 'Nome', type: 'Filme', roles: ['Cor', 'Motion'],
  cover: 'nome-1', loop: 'nome-loop', frames: ['nome-2', 'nome-3', 'nome-4', 'nome-5'],
  link: 'https://vimeo.com/...' }   // link é opcional
```

- `roles` alimenta os filtros (Direção, Direção de arte, Montagem, Cor, Motion, Coordenação de pós).
- A ordem da lista é a ordem no site.

## Limites

- Cada arquivo precisa ter menos de 25 MB (limite do Cloudflare Pages). Os loops ficam entre 2 e 8 MB.
- Vídeos completos com som ficam no Vimeo; o site só aponta o link.

## Publicação

Cloudflare Pages → projeto ligado a este repositório
- Production branch: `main`
- Build command: (vazio)
- Build output directory: `/`

Todo push na `main` publica sozinho em 1–2 minutos.

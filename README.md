# Site pessoal: Izabela Mamede

Site estático (HTML + JavaScript), sem build: funciona direto no GitHub Pages.

## Arquivos

- `index.html`: o site inteiro (textos, estilos e o código da rede)
- `data.js`: artigos e coautores, que alimentam a rede e a lista de publicações
- `.nojekyll`: avisa o GitHub Pages para servir os arquivos como estão

## Publicar no GitHub Pages

1. Crie um repositório chamado `SEU-USUARIO.github.io` (com o seu usuário do GitHub).
2. Suba estes arquivos na raiz do repositório (pelo botão "Add file > Upload files" ou com `git push`).
3. Em **Settings > Pages**, escolha "Deploy from a branch", branch `main`, pasta `/ (root)`.
4. Em um ou dois minutos o site fica no ar em `https://SEU-USUARIO.github.io`.

Para ver no seu computador antes de subir, basta abrir o `index.html` no navegador.

## Adicionar um artigo

Abra o `data.js` e acrescente uma linha em `PAPERS`:

```js
{"pmid": "12345678", "doi": "10.xxxx/xxxxx", "title": "Título do artigo", "journal": "Nome da revista",
 "year": 2027, "theme": "isoforms", "first": true, "preprint": false, "authors": [-1, 12, 40]}
```

- `authors` é a lista de autores, na ordem, usando a posição de cada pessoa em `PEOPLE` (a primeira é 0). Você é `-1`.
- Para um coautor novo, acrescente `{"name": "Nome Sobrenome", "inst": "UFMG"}` no fim de `PEOPLE` e use o número da posição dele.
- Se o trabalho não tiver DOI ainda, deixe `"doi": ""` e use `"url": "https://..."` com o link (como no NaVscape).
- `theme` pode ser: `isoforms`, `lncrna`, `tools`, `singlecell`, `pregnancy`, `mirna`, `virus`, `other`.

A rede, os contadores e a lista de publicações se atualizam sozinhos.

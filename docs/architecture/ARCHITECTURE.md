# Arquitetura

O projeto e uma aplicacao front-end estatica organizada em `public`.

- `public/assets/styles`: estilos compartilhados e da tela de login.
- `public/assets/scripts`: JavaScript das telas.
- `public/pages`: HTML e CSS especificos.
- `index.html`: ponto de entrada na raiz.

Cada pagina HTML carrega seus estilos/scripts diretamente. Os scripts acessam o DOM e usam `localStorage`; nao existe servidor ou API no estado atual.
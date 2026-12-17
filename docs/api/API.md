# API

Este projeto nao possui API ou backend. `public/assets/scripts/usuarios.js` e `public/assets/scripts/produtos.js` persistem dados diretamente em `localStorage`.

Uma evolucao do projeto pode substituir essas leituras/escritas por endpoints REST e adicionar validacao no servidor. Isso exige atualizar scripts, estados de carregamento/erro e documentacao de contratos.
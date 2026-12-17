# Treinamento Fullstack JavaScript

Projeto didatico de painel administrativo em HTML, CSS e JavaScript, baseado no conteudo da pasta `public`.

## Executar

1. Abra a pasta no VS Code.
2. Inicie um servidor local (por exemplo, Live Server).
3. Acesse `index.html`.

Credenciais de demonstracao:

- E-mail: `aluno@fullstack.dev`
- Senha: `123456`

## Estrutura

```text
index.html
public/
  assets/
    img/
    scripts/
    styles/
  pages/
    dashboard/
    usuarios/
    produtos/
    configuracoes/
    feat/
docs/
```

## Funcionalidades

- Login demonstrativo.
- Dashboard com metricas calculadas a partir do `localStorage`.
- Cadastro, edicao e exclusao de usuarios.
- Cadastro, edicao e exclusao de produtos.
- Calculos de unidades e valor em estoque.
- Pagina de configuracoes.

## Persistencia

Os dados ficam apenas no navegador:

- `usuarios_dashboard`
- `produtos_dashboard`

Este projeto nao possui backend, API ou banco de dados. Consulte [docs](docs/) para arquitetura, implementacao e regras.

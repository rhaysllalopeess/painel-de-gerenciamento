# Depuracao

1. Abra o DevTools do navegador.
2. Use o Console para erros de JavaScript e o Network para recursos nao encontrados.
3. Confira Application > Local Storage para as chaves `usuarios_dashboard` e `produtos_dashboard`.
4. Teste pelo servidor local, nao apenas pelo sistema de arquivos.

Problemas comuns sao caminhos relativos incorretos, marcadores de conflito restantes, IDs HTML diferentes dos usados pelos scripts e dados JSON invalidos no `localStorage`.
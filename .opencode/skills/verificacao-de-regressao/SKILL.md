---
name: verificacao-de-regressao
description: Use when fixing a bug to ensure verification comes before code changes by writing a failing test first and keeping it permanently.
---

# Verificação de Regressão

1. Quando alguém relatar um bug, a verificação vem antes do conserto, sempre.
2. Escreva a verificação que reproduz o bug e que FALHA, rodando-a para **ver a verificação falhar antes de tocar no código** (se ela passa de primeira, está errada e não está testando o bug).
3. A verificação deve afirmar sobre `corpo.erro.codigo`, nunca sobre o texto da mensagem (mensagem muda, código não).
4. A verificação nasce e fica, mesmo depois do bug morto.

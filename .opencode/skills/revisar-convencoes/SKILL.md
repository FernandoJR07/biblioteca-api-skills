---
name: revisar-convencoes
description: Use before declaring a change ready to review conventions through a checklist including package.json diff, controller imports, and passing tests.
---

# Revisar Convenções

1. Realizar a revisão antes de dar uma mudança por pronta utilizando uma lista de conferência estruturada por item, forma de conferir e ação em caso de falha.
2. **Dependências:** Conferir o `git diff` do `package.json` — nenhuma dependência nova pode ter entrado (zero dependências). Se falhar, remover a dependência e reescrever com módulos nativos do Node.js.
3. **Camadas:** Conferir que o controlador não importa o repositório (jeito mais rápido de flagrar camada pulada). Se falhar, desacoplar a lógica movendo o acesso a dados para o repositório e intermediando pelo serviço.
4. **Testes:** Executar `npm test` e verificar se está verde **POR INTEIRO**. Se falhar, investigar e corrigir o código ou teste até 100% de sucesso.

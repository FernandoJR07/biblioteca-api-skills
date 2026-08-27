# AGENTS.md

## Commands
- **Dev Server:** `npm run dev` (Port 3000, configurable via `PORTA`)
- **Tests:** `npm test` (Executes `node --test verificacoes/**/*.spec.js`)
- **Single Test:** `node --test verificacoes/livros.spec.js`

## Architecture & Conventions
- **Module System & Naming:** ES Modules (`"type": "module"` in `package.json`), with all source and test filenames in `kebab-case`.
- **Zero Dependencies:** Pure Node.js (>=20) using built-in modules (`node:http`, `node:test`, `node:assert`, `node:crypto`).
- **In-Memory Storage:** Data is stored in memory and resets on server restart or `reiniciar()`.
- **Validation & Errors:**
  - Validation errors return HTTP status `422` with code `DADOS_INVALIDOS`.
  - Domain error response format: `{ erro: { codigo: string, mensagem: string } }`.
  - **Identifiers:** Generated via `novoIdentificador(prefixo)`, formatted as `${prefixo}_${randomBytes(4).toString('hex')}` (e.g. `liv_1234abcd`).
- **Directory Structure & New Features:**
  - `src/servidor.js`: HTTP server and routing.
  - `src/rotas/`: Route definitions with regex.
  - `src/controladores/`: Request handlers.
  - `src/servicos/`: Business logic.
  - `src/repositorios/`: In-memory data persistence.
  - `verificacoes/`: Acceptance tests using Node.js test runner.
  - New features must follow this established structural separation across layers.

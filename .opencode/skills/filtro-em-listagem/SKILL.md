---
name: filtro-em-listagem
description: Use when adding a query string filter to an existing listing, following the GET /livros model with service-level filtering and case-insensitive matching.
---

# Filtro em Listagem

1. Adicionar um filtro por query string numa listagem que já existe, seguindo o modelo do `GET /livros` que já aceita `?autor=`.
2. O controlador apenas lê `consulta.get('campo')` e repassa o parâmetro para o serviço.
3. Quem realiza a filtragem é exclusivamente a camada de serviço.
4. Parâmetro ausente devolve a lista inteira, e não uma lista vazia.
5. Realizar a comparação sem diferenciar maiúsculas de minúsculas, utilizando `includes`, igual ao comportamento de `?autor=`.
6. Criar verificação nova que cobre obrigatoriamente os dois caminhos (com filtro e sem filtro).

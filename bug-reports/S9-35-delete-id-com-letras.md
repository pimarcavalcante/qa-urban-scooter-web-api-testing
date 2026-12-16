# S9-35: DELETE de entregador com ID contendo letras retorna 500

- **Tipo:** API
- **Prioridade:** Grande
- **Caso de teste:** TA-32
- **Endpoint:** `DELETE api/v1/courier/{id}`

## Passos para reproduzir

1. Enviar uma requisição `DELETE api/v1/courier/abc` (ID com letras no lugar do número)

## Resultado esperado

`400 Bad Request`, indicando que o ID informado é inválido.

## Resultado real

`500 Internal Server Error`.

## Observação

O mesmo comportamento ocorre com IDs com caracteres especiais (`@#%`, S9-36) e com letras e números (`12abc`, S9-37). Entrada inválida do cliente não deveria gerar erro interno do servidor.

---
*Relatório reproduzido a partir da planilha de testes. O original foi registrado no Jira durante o projeto.*



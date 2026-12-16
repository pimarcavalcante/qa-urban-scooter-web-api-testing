# S9-22: Criação de entregador aceita login com 11 caracteres

- **Tipo:** API
- **Prioridade:** Grande
- **Caso de teste:** TA-8
- **Endpoint:** `POST api/v1/courier`

## Passos para reproduzir

1. Garantir que não exista entregador com o login informado
2. Enviar uma requisição `POST api/v1/courier` com o corpo:

```json
{
  "login": "abcdefghijk",
  "password": "1234",
  "firstName": "saske"
}
```

## Resultado esperado

`400 Bad Request`, porque o login tem 11 caracteres e o limite é de 10.

## Resultado real

`201 Created`: o entregador é criado normalmente.

---
*Relatório reproduzido a partir da planilha de testes. O original foi registrado no Jira durante o projeto.*



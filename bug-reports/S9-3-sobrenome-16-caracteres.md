# S9-3: Campo "Sobrenome" aceita 16 caracteres

- **Tipo:** Web
- **Prioridade:** Pequeno
- **Caso de teste:** TW-23
- **Ambiente:** Google Chrome e Opera, resolução 1280x720

## Passos para reproduzir

1. Acessar o Urban Scooter e abrir a tela "Fazer pedido" (formulário "Para quem é a scooter")
2. Digitar 16 caracteres no campo "Sobrenome": `abcdefghijklmnop`
3. Sair do campo

## Resultado esperado

Exibir a mensagem de erro "Insira um nome válido" e destacar o campo em vermelho (o limite do campo é de 15 caracteres).

## Resultado real

O sobrenome é aceito, sem mensagem de erro.

---
*Relatório reproduzido a partir da planilha de testes. O original foi registrado no Jira durante o projeto.*



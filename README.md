# Urban Scooter: Projeto Final de QA

Projeto final do bootcamp de QA da TripleTen. O objetivo foi testar o **Urban Scooter**, aplicativo de aluguel de patinetes, aplicando as técnicas de design de teste em duas frentes: interface web e API de backend.

## Objetivo

Projetar, executar e documentar casos de teste positivos e negativos para as funcionalidades de maior prioridade do produto, registrando os defeitos encontrados.

## Escopo

**Web: formulário "Fazer pedido" (tela "Para quem é a scooter")**
- Campos: nome, sobrenome, endereço, estação de metrô, telefone, data de entrega e período de locação
- Navegadores: Google Chrome e Opera (1280x720)

**API: gerenciamento de entregadores**
- `POST api/v1/courier` (criação de entregador)
- `DELETE api/v1/courier/:id` (exclusão de entregador)

## Resultados

| Frente | Casos de teste | Aprovados | Reprovados | Bugs registrados |
|---|---|---|---|---|
| Web | 92 | 77 | 15 | 15 |
| API | 35 | 19 | 16 | 16 |
| **Total** | **127** | **96** | **31** | **31** |

### Exemplos de bugs encontrados

**Web**
- Campos de nome e sobrenome aceitam apenas espaços ou apenas traços
- Sobrenome aceita 16 caracteres (limite: 15)
- Telefone aceita 13 caracteres e número sem o sinal de "+"
- Calendário permite selecionar a data atual e datas passadas, e permite digitar a data manualmente

**API**
- Login aceita 1 caractere, 11 caracteres, números, caracteres especiais e letras não latinas
- Senha aceita 3 e 5 dígitos, letras e caracteres especiais
- `DELETE` com ID contendo letras ou caracteres especiais retorna `500 Internal Server Error` em vez de `400 Bad Request`

## Técnicas e Ferramentas

- **Técnicas de design de teste:** classes de equivalência, análise de valores-limite, testes positivos e negativos
- **Testes de API:** Postman
- **Gestão de defeitos:** Jira (relatórios com título, passos, resultado esperado, resultado real e prioridade)
- **Documentação:** Google Sheets
- **Testes web:** Google Chrome e Opera

## Conteúdo do Repositório

- `Urban_Scooter_Casos_de_Teste.xlsx`: planilha com os casos de teste, dados de teste e resultados (abas Web e API)
- `bug-reports/`: relatórios de bug de exemplo (reproduzidos a partir da planilha; os originais foram registrados no Jira)

## O que aprendi

- Derivar casos de teste a partir de requisitos usando classes de equivalência e valores-limite
- Validar códigos de resposta HTTP (201, 400, 404, 409, 500) e identificar quando a API não segue o contrato esperado
- Documentar defeitos de forma reproduzível e priorizá-los
- Distribuir o tempo de teste entre tarefas com prioridades diferentes

## Melhorias Possíveis

- Automatizar a regressão dos casos de API
- Ampliar a cobertura com testes de layout e testes mobile
- Incluir testes de segurança e de desempenho nos endpoints

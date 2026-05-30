
## Parte 2: Documentação de API

 **O Contrato da API (Avaliando o Exemplo Prático)**
🎙️ **Explicação do Professor:** "Antes de começar a escrever o código de uma API, um Engenheiro de Software precisou desenhar a 'planta baixa' dele. Nós chamamos isso de Contrato da API. Esse contrato ajuda a garantir que sigamos um padrão corretamente, e serve de base para que a equipe do Front-end (React) saiba como conversar com o nosso Back-end. Cada definição de rota no nosso contrato **precisa obrigatoriamente** responder a 5 perguntas:

1. **Verbo HTTP:** Qual é a intenção da ação (GET, POST, DELETE)?
2. **Rota (URI):** Qual é o endereço do recurso (sempre no plural)?
3. **Responsabilidade:** Um resumo rápido do que essa rota faz.
4. **Corpo da Requisição (Payload):** O que o Front-end precisa nos enviar (em JSON) para que a rota funcione?
5. **Status Code e Resposta:** O que nós vamos devolver se der certo? E se der errado?

**Exemplo:**

```markdown
# 🏥 Documentação API SmartQueue (Versão de Demonstração)

## 1. Verificação de Saúde do Sistema (Healthcheck)
- **Verbo HTTP:** GET
- **Rota (URI):** `/api/status`
- **Responsabilidade:** Verifica se o servidor está online e respondendo.
- **Corpo da Requisição:** (Vazio) 
- **Status e Resposta Esperada:** - `200 OK` -> `{ "status": "Online", "mensagem": "..." }`


## 2. ROTA DE LEITURA (Listar todos os pacientes)
- **Verbo HTTP:** GET
- **Rota (URI):** `/api/pacientes`
- **Responsabilidade:** Listar os pacientes de acordo com nome, idade e prioridade
- **Corpo da Requisição:** (Vazio) 
- **Status e Resposta Esperada:** - `200 OK` -> `filaDePacientes`


## 3. ROTA DE ESTATÍSTICAS (Exemplo de endpoint diferente)
- **Verbo HTTP:** GET
- **Rota (URI):** `/api/estatisticas`
- **Responsabilidade:** Listar a quantidade de pacientes
- **Corpo da Requisição:** (Vazio) 
- **Status e Resposta Esperada:** - `200 OK` -> `{ totalNaEspera: total }`


## 4. ROTA DE CRIAÇÃO (Adicionar novo paciente na fila)
- **Verbo HTTP:** POST
- **Rota (URI):** `/api/pacientes`
- **Responsabilidade:** Adicionar um paciente
- **Corpo da Requisição:** `{"nome" : "Henrique", "idade" : "67", "urgencia" : "Baixa",}` 
- **Status e Resposta Esperada:** - `201 Created` -> `novoPaciente`


## 5. ROTA DE EXCLUSÃO (Simulando o médico chamando o paciente)
- **Verbo HTTP:** DELETE
- **Rota (URI):** `/api/pacientes/...`
- **Responsabilidade:** Excluir um paciente da fila
- **Corpo da Requisição:** (vazio)
- **Status e Resposta Esperada:** - `200 OK` -> `{ mensagem: "Paciente encaminhado ao consultório.", paciente: pacienteChamado[0] }`


## 6. ROTA DE ERRO PADRÃO (Para qualquer outra URL)
- **Verbo HTTP:** /?
- **Rota (URI):** `/?`
- **Responsabilidade:** Código de erro para página não encontrada
- **Corpo da Requisição:** (vazio)
- **Status e Resposta Esperada:** - `404 Not Found` -> `{ erro: "Rota ou método não suportado pela API." }`

```

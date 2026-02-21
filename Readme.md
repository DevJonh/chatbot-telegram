# Chatbot de Consulta Climática com n8n, Telegram, OpenWeather e Gemini

## 1. Descrição do Projeto

Este projeto implementa um chatbot integrado ao Telegram para consulta de condições climáticas em tempo real. O fluxo foi desenvolvido utilizando o n8n como ferramenta de automação e orquestração de serviços.

O sistema recebe o nome de uma cidade enviado pelo usuário, consulta a API OpenWeather para obter os dados meteorológicos e retorna a informação formatada via Telegram. Opcionalmente, o fluxo utiliza o modelo Gemini para melhorar a construção textual da resposta.

A arquitetura foi projetada com tratamento de erros e fluxo alternativo (fallback), garantindo funcionamento mesmo em caso de falha do modelo de IA.

---

## 2. Arquitetura do Workflow

O fluxo implementado no n8n segue a seguinte estrutura:

### Etapas principais:

1. **Telegram Trigger**  
   Recebe a mensagem enviada pelo usuário.

2. **Edit Fields**  
   Realiza o tratamento inicial do texto (normalização da cidade).

3. **HTTP Request (OpenWeather)**  
   Consulta a API meteorológica.

4. **Switch (controle de fluxo)**  
   Avalia o resultado da requisição e direciona o fluxo para:
   - Caminho principal (sucesso)
   - Caminhos alternativos (erro ou tratamento específico)

---

### Caminho Principal (Sucesso)

- Edit Fields "Sucesso"
- Code in "Format Weather"
- Message a Model (Gemini)
- Code in "Gemini Fallback"
- Send a Text Message

Neste caminho, os dados climáticos são:

1. Estruturados;
2. Enviados ao modelo Gemini para reformulação textual;
3. Ajustados no nó de código final;
4. Enviados ao usuário pelo Telegram.

---

### Caminhos Alternativos (Fallback)

Caso ocorra erro na requisição ou condição específica definida no Switch:

- Edit Fields "Erro credencial" / Edit Fields "Not Found"
- Code in "Format Message Erro Interno" ou Code in "Format Message City not found"
- Send a Text Message

Esses caminhos garantem que o usuário receba uma resposta adequada mesmo sem o processamento do Gemini.

---

## 3. Importando o Workflow no n8n

1. Baixe os arquivos `workflow-chatbot-telegram.json` e o `docker-compose.yml` (se for utilizaro docker)
1. Acesse o painel do n8n.
1. Vá até **Workflows**.
1. Clique em **Import from File**.
1. Selecione o arquivo `workflow-chatbot-telegram.json` do projeto.
1. Conclua a importação.

Antes de ativar o fluxo, configure as credenciais.

---

## 4. Configuração das Credenciais

⚠️ Importante:  
Não incluir chaves de API no repositório.

---

### 4.1 Telegram

#### Criar o Bot

1. No Telegram, buscar por `@BotFather`.
2. Executar:

```
 /newbot
```

3. Seguir as instruções até receber o token.

#### Configurar no n8n

- Criar credencial do tipo **Telegram API**.
- Inserir o token gerado.
- Associar ao nó **Telegram Trigger** e ao nó **Send a Text Message**.

---

### 4.2 OpenWeather

1. Criar conta em: https://openweathermap.org/api
2. Gerar uma API Key.

#### Configurar no n8n

- Criar credencial do tipo **Query Auth**.
  - **Name =** appid.
  - **Value =** `token_gerado`
- Associar ao nó **HTTP Request**.

---

### 4.3 Gemini (Opcional)

O nó **Message a Model** (Gemini) está localizado no caminho principal do fluxo, após o tratamento dos dados meteorológicos e antes do envio final ao Telegram.

Para ativá-lo:

1. Criar credencial correspondente à API do Gemini no n8n.
2. Inserir a API Key.
3. Associar ao nó.
4. Garantir que o fluxo esteja conectado corretamente.
5. Ativar o workflow.

Caso não configurado, o fluxo continuará operando através dos caminhos alternativos.

---

## 5. Estrutura do Ambiente com Docker Compose

O projeto utiliza Docker Compose para orquestração dos seguintes serviços:

- n8n-editor (interface principal)
- n8n-worker (execução em modo fila)
- PostgreSQL
- Redis
- Ngrok

A execução ocorre em **Queue Mode**, permitindo separação entre editor e worker.

---

## 6. Configuração de Variáveis de Ambiente

⚠️ Importante:  
Nenhuma credencial deve estar diretamente no arquivo `docker-compose.yml`.

Todas as variáveis sensíveis devem ser definidas em um arquivo `.env` na raiz do projeto.

---

### 6.1 Criar o arquivo `.env`

Criar um arquivo chamado `.env` na raiz do projeto com o seguinte conteúdo:

```
========================
DATABASE
========================

POSTGRES_DB=seu_banco
POSTGRES_HOST=seu_hosts
POSTGRES_USER=seu_usuario
POSTGRES_PASSWORD=sua_senha_aqui

========================
N8N
========================

N8N_HOST=seu-dominio.ngrok-free.dev
N8N_PORT=sua_porta
WEBHOOK_URL=https://seu-dominio.ngrok-free.dev

========================
NGROK
========================

NGROK_AUTHTOKEN=seu_token_ngrok
```

---

## 7. Ajustes no docker-compose.yml

O `docker-compose.yml` deve utilizar as variáveis definidas no `.env`, por exemplo:

```
DB_POSTGRESDB_DATABASE=${POSTGRES_DB}
DB_POSTGRESDB_HOST=${POSTGRES_HOST}
DB_POSTGRESDB_USER=${POSTGRES_USER}
DB_POSTGRESDB_PASSWORD=${POSTGRES_PASSWORD}
N8N_HOST=${N8N_HOST}
N8N_PORT=${N8N_PORT}
WEBHOOK_URL=${WEBHOOK_URL}
NGROK_AUTHTOKEN=${NGROK_AUTHTOKEN}
```

Isso evita exposição de credenciais no repositório.

---

## 8. Subindo o Ambiente

Após configurar o `.env`, executar:
`docker-compose up -d`

Isso iniciará todos os serviços necessários:

- n8n-editor
- n8n-worker
- PostgreSQL
- Redis
- Ngrok

A interface do n8n ficará disponível em:
`http://localhost:5678` ou na sua `url_ngrok`

---

## 9. Execução do Chatbot

1. Ativar o workflow no n8n.
2. Abrir o bot no Telegram.
3. Enviar o nome de uma cidade.

### Exemplo de entrada:

Rio de Janeiro

### Exemplo de resposta:

No Rio de Janeiro, o céu está limpo, com temperatura de 31°C.

Se o Gemini estiver ativo, a resposta pode apresentar variação textual mantendo as mesmas informações.

---

## 10. Exemplos para Teste

- São Paulo
- Rio de Janeiro,RJ
- Paris,FR
- New York,US
- Buenos Aires

---

## 11. Considerações Técnicas

- O nó Switch é responsável pelo controle de cenários.
- O fluxo possui fallback para evitar dependência exclusiva do modelo de IA.
- As credenciais são configuradas externamente por segurança.
- O tratamento de texto garante padronização do input do usuário.

---

## 12. Tecnologias Utilizadas

- n8n (automação de workflows)
- Telegram Bot API
- OpenWeather API
- Google Gemini (opcional)
- JavaScript (manipulação de dados)
- PostgreSQL (persistência)
- Redis (fila de execução em modo Queue)
- Ngrok (exposição do webhook)

---

## 13. Conclusão

O projeto demonstra a integração entre APIs externas e automação de fluxos com n8n, incluindo tratamento de erro e uso opcional de modelo de linguagem para melhoria da experiência do usuário.

A arquitetura modular permite evolução futura sem impactar o funcionamento principal do sistema.
